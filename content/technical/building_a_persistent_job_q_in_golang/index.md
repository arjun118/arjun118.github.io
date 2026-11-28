+++
date = '2026-11-28T15:14:12+05:30'
draft = false
title = 'Building a Persistent Job Queue in Golang'
tags=['technical']
+++

Hello, and a warm one at that. This blog has been long pending, breaking a promise I made to myself over and over because there are no consequences (there are, though; I pay for them with my dreams and ambitions of not achieving them).

Anyway, in this blog, let’s discuss a simple yet careful project: building a persistent job queue in Golang.

# Parts

1. Job queue server
2. A database to store job details
3. SDK (golang for now)

# Functional Requirements

Let’s detail the basic functional requirements.

1. Should be able to submit jobs with
   1. queue
   2. job type
   3. payload
   4. max attempts
   5. run at (a time in the future at which the user wants this job to be runnable)
2. Should be able to claim jobs
3. Should accept valid acks (job completions) and nacks (job failures) from workers, and reject invalid acks and nacks

There are also queue policies that should be configurable per queue, with max depth and max concurrency. We will visit these definitions later.

# Non-functional requirements
1. A job should have at-least-once delivery. 
2. A submitted job should be persistent.
3. The system should be available, etc.

We are not focusing much on non-functional requirements here, since that will be a major part of the HLD. Let’s focus on writing application code and making it work on a single node.

# Stack

The programming language is Golang (shocker, I know), and I went with Postgres because I wanted to get some hands-on experience with its features. For the web server/router, I chose `chi`. Docker handles deployment.

# Code

We will talk about the high-level parts of our code and dive into each one: what I chose, why I chose it, and why it might be bad.

## Setup

The user needs to set up multiple parts before using the SDK to submit or claim jobs. 

### Database and Migrations

The database setup is fairly simple: it is a Postgres container with a health check that other services can use to see whether Postgres is up and healthy.

```yaml
postgres:
    image: postgres:16-alpine
    container_name: postgres
    restart: always
    ports:
      - "5433:5432"
    environment:
      POSTGRES_USER: jobq
      POSTGRES_PASSWORD: durable
      POSTGRES_DB: jobq
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 5s
```


The migrations create tables and indexes and alter tables to add columns. We execute them at startup, so we use:

```yaml
migrate:
    image: migrate/migrate:v4.18.3
    depends_on:
      postgres:
        condition: service_healthy
    volumes:
      - ./migrations:/migrations
    command:
      [
        "-path", "/migrations",
        "-database", "${DATABASE_URL}",
        "up"
      ]
```

This waits for Postgres to become healthy, then runs the up migrations. 

### Job Queue Server

Take a look at our `src/Dockerfile` and `docker-compose.yaml`.

```yaml
server:
    build:
      context: .
    command: ["./api"]
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: ${DATABASE_URL}
      MAX_PAYLOAD_BYTES: "1024"
      MAX_JOB_REQUEST_BYTES: "2048"
    container_name: jobq-server
    depends_on:
      migrate:
        condition: service_completed_successfully
      postgres:
        condition: service_healthy
```

> Quick note on queue policies: okay so we can configure policies for our queues , we can control 2 things from our policy,
>   1. max queue depth
>   2. max concurrency

> max queue depth: the maximum number of pending jobs in a queue at a given time (including jobs scheduled for a later retry)
> max concurrency: the maximum number of active, unexpired running leases for a queue

If a request would exceed either limit, the server rejects the submission or leaves the claim unfulfilled. A claim at the concurrency limit is returned as no job available.

We can set queue policies as an environment variable on the job server using `QUEUE_POLICIES`, a JSON value that our server parses into a map of policies.
```json
QUEUE_POLICIES='{"queue1":{"max_concurrency":5,"max_depth":10},"queue2":{"max_concurrency":10,"max_depth":20}}'
```
Run Docker Compose, and everything will be set up.

## Individual Parts

### SDK Setup

Let’s look at the client.

```golang
type Client struct {
	httpClient *http.Client
	baseURL    string
}
```
This is fairly simple: we create a new SDK client using `NewClient` and configure the base URL of our jobq server, something like `http://localhost:8080`.

That is all the configuration we need to get going.

### Submitting Jobs

Now that the database and jobq server are set up, the user can configure an SDK client that connects to the server.

With an SDK client, say `c`, we can call `c.SubmitJob` with a `SubmitJobRequest` filled in with the relevant details.

We will focus on the Postgres side of things for this discussion.

The piece of code responsible for creating a job in the DB is `store.CreateJob`.

When creating a job, if the queue has no positive max depth configured, we insert the job directly.

```sql
INSERT INTO jobs (queue, job_type, payload, priority, max_attempts, run_at)
        VALUES ($1, $2, $3, $4, $5, $6)
        RETURNING id
```

If this queue has a positive max depth configured, we will:

1. Create a transaction with isolation level `ReadCommitted`, which is Postgres’s default. Postgres does not allow dirty reads; `READ UNCOMMITTED` behaves like `READ COMMITTED`.
```golang
 	tx, err := s.pool.BeginTx(ctx, pgx.TxOptions{IsoLevel: pgx.ReadCommitted})
```
2. We set a lock timeout for the lock we are about to acquire. If we do not acquire the lock in this time, the submission fails.
```golang
var lockTimeout string
	if err := tx.QueryRow(ctx,
		`SELECT set_config('lock_timeout', $1, true)`, "250ms",
	).Scan(&lockTimeout); err != nil {
		return fmt.Errorf("set submit lock timeout: %w", err)
	}
```
3. Now the interesting part: acquire a transaction-scoped advisory lock. Read more about this at: https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS 
```golang
lockKey := s.advisoryKey("submit", jobDetails.Queue)
	if _, err := tx.Exec(ctx, `SELECT pg_advisory_xact_lock($1)`, lockKey); err != nil {
		var pgErr *pgconn.PgError
		if errors.As(err, &pgErr) && pgErr.Code == "55P03" {
			return fmt.Errorf("%w for queue %q", ErrQueueLockTimeout, jobDetails.Queue)
		}
		return fmt.Errorf("acquire submit lock for queue %q: %w", jobDetails.Queue, err)
	}
```
4. We use `pg_advisory_xact_lock`, which obtains an exclusive transaction-level advisory lock and waits if necessary. The configured lock timeout is 250 ms. 
5. If we cannot acquire the lock within 250 ms, we return an error. Another transaction may be taking longer than that while holding the submit lock for this queue.
6. If acquired, we count the current pending jobs and insert a job only if the depth is below the configured maximum, all in the same transaction.
```sql
	WITH pending AS MATERIALIZED (
			SELECT COUNT(*) AS depth
			FROM jobs
			WHERE queue = $1 AND status = 'pending'
		),
		inserted AS (
			INSERT INTO jobs (queue, job_type, payload, priority, max_attempts, run_at)
			SELECT $1, $2, $3, $4, $5, $6
			FROM pending
			WHERE pending.depth < $7
			RETURNING id
		)
		SELECT id FROM inserted
```

> One thing to keep in mind: if you enforce a depth policy for a queue, concurrent submissions to that queue are serialized. This is because we acquire transaction-level advisory locks using `pg_advisory_xact_lock`. Submissions to different queues can proceed concurrently.

We will discuss how we choose the `lockKey` so submissions to different queues do not block each other.

I think that clears up submitting a job.

### Claiming Jobs and Keeping them alive (heartbeat)

First, you need to configure a worker to claim jobs and process them. There are three things to consider:

1. How to configure a worker
2. Which queues the worker claims from
3. Which job types this worker can handle (remember, creating a job only requires a job type)

#### How to configure a worker and how it works (partly!)

```golang
type Worker struct {
	workerID string
	client   *Client
	handlers map[string]Handler
	config   WorkerConfig
}

type WorkerConfig struct {
	WorkerID          string
	Queues            []string
	Concurrency       int
	PollInterval      time.Duration
	LeaseDuration     time.Duration //how long server hold the lease for us
	HeartbeatInterval time.Duration //how frequently we send heartbeats to extend lease
	Logger            zerolog.Logger
	JobTimeout        time.Duration
}
```
A worker can claim jobs from multiple queues. Let’s define some terms from the config:
1. Queues: all the queues that the worker can claim work from.
2. Concurrency: the maximum number of jobs this worker handles at once.
3. Poll interval: how long to wait before trying to claim again when no job is available or a queue is at its limit.
4. Lease duration: how long the worker asks the server to hold a lease when it claims a job.
5. Heartbeat interval: how often the worker asks the jobq server to extend the lease while the job is still running.
6. Logger: a `zerolog.Logger` instance for the worker to log its activity.
7. Job timeout: the maximum time a job should run.

Now, for job types: you can register a function to handle a job type in your worker using:

```golang
// already defined in the sdk for you
type Handler func(ctx context.Context, payload json.RawMessage) error
// use w.Handle to register a handler for job type
func (w *Worker) Handle(jobType string, h Handler) {
	w.handlers[jobType] = h
}
```

and then you can just start your worker using

```golang
worker.Run(ctx)
```
this will keep up to `WorkerConfig.Concurrency` job-handler goroutines running

One thing to note: the worker does not launch a poller per worker goroutine. `Worker.Run` claims jobs in its main loop, then starts a goroutine for each claimed job while keeping concurrency slots available.

```golang
job, err := w.client.Claim(ctx, w.config.Queues, w.ID(), int(w.config.LeaseDuration.Seconds()))
```
inside `Worker.Run`. It acquires a concurrency slot before claiming, then starts a goroutine to handle an available job.

That is a handful. We will not dive into the concurrency, cancellation, and downstream context propagation implemented in this worker pattern here; I will detail them in a different blog.


#### Claim Logic

Let’s jump into the DB implementation: `storage.ClaimPendingJob`.

There are two paths here: one for a queue with a positive `MaxConcurrency` policy and one without. The latter is simpler.

If we do not have a max concurrency limit set on a queue, here is how we claim:

```sql
WITH candidate AS (
			SELECT j.id
			FROM jobs j
			WHERE j.queue = $1
			  AND j.status = 'pending'
			  AND j.run_at <= now()
			  AND j.attempts < j.max_attempts
			ORDER BY j.priority DESC, j.created_at ASC
			FOR UPDATE SKIP LOCKED
			LIMIT 1
		)
		UPDATE jobs j
		SET status = 'running',
		    lease_owner = $2,
		    lease_until = now() + ($3 * INTERVAL '1 second'),
		    attempts = j.attempts + 1,
		    lease_token = j.lease_token + 1,
		    updated_at = now()
		FROM candidate c
		WHERE j.id = c.id
		RETURNING j.id, j.queue, j.job_type, j.payload, j.status,
		          j.priority, j.attempts, j.max_attempts,
		          j.lease_owner, j.lease_until, j.lease_token, j.last_error,
		          j.run_at, j.created_at, j.updated_at
```

This is straightforward to read. We will discuss `lease_owner`, `lease_until`, and `lease_token`, and why we use them, in a future blog.

The more involved path is claiming from a concurrency-limited queue. We need to keep the active leases below the configured maximum while allowing claims from different queues to proceed independently.

1. We start a `ReadCommitted` transaction and try to acquire a transaction-scoped advisory lock for this queue. We use `pg_try_advisory_xact_lock`, so we do not wait if another claim for this queue is already checking the limit.
2. If the lock is busy, this request moves on to the next queue (if there is one). This avoids having two claim requests both read the same running count and exceed the limit.
3. With the lock, we count running jobs whose leases have not expired, then look for a runnable pending job. Runnable means its `run_at` has passed and it has attempts remaining.
4. If there is a job and the active count is below `MaxConcurrency`, we claim it in the same transaction. The update marks it `running`, records the worker and lease expiry, and increments both `attempts` and `lease_token`.
5. If the queue has runnable work but is already at its limit, we report that the queue is at its limit. If it has no runnable work, we report it as empty. The HTTP endpoint responds with `204 No Content` for either case.

The advisory lock makes the count-and-claim decision for a limited queue sequential. Claims from different queues use different lock keys, so they can still run concurrently. The row lock with `SKIP LOCKED` also prevents competing claimers from taking the same job.

#### Keeping them alive

When you start a worker with `Worker.Run`, each job gets a heartbeat goroutine. At each `WorkerConfig.HeartbeatInterval`, it asks the server to extend the lease. The handler context is cancelled when the job completes or its `JobTimeout` expires. Honestly, that is all there is to it for now. We will discuss context handling and cancelling the goroutine if something fails or the worker bails out with an error in a separate blog.


### Acknowledge - Mark Complete, Mark Failure, Jitter, and Backoff

A worker claims a job, fine. It should also let us know whether it failed or completed the job successfully.

On the SDK side, the user can use `c.Ack` and `c.NAck` to mark completion and failure, respectively.

Stale updates are gated using `lease_token`, `lease_until`, and `status` (and heartbeats also check `lease_owner`).

> `storage.MarkComplete(ctx context.Context, jobID uuid.UUID, leaseToken int)`

```golang
	update jobs
		set status='completed',
		lease_until = NULL,
		updated_at = now()
	where id=$1 and status = 'running' and lease_token=$2
	  and lease_until > clock_timestamp()
	RETURNING queue, job_type;
```
We acknowledge completion only if the status is `running`, the `lease_token` matches the token sent by the worker, and the lease has not expired. If the token does not match, the job has moved out of this worker’s hands or changed state. We reject the update to avoid corrupting the job state.

The same lease checks apply to nack. Permanent failures, dead jobs, backoff, jitter, and rescheduling also come into the picture.

> `storage.MarkFailure(ctx context.Context, jobID uuid.UUID, leaseToken int, errMsg string, permanent bool)`

Here is the flow of nack:

1. Check `attempts` and `maxAttempts`.
2. If the worker marks the failure permanent, or the job is out of attempts (`attempts >= maxAttempts`), mark it dead.
```sql
	UPDATE jobs
			SET status = 'dead',
			    last_error = $2,
			    lease_owner = NULL,
			    lease_until = NULL,
			    updated_at = now()
			WHERE id = $1 AND lease_token = $3 AND status = 'running'
			  AND lease_until > clock_timestamp()
			RETURNING queue, job_type;
```
3. Otherwise, compute a delay using `scheduler.ComputeBackoff`
```golang
// ComputeBackoff uses configured base/max delays and caps the exponent.
// `attempts` is the number of attempts made so far (including this failure).
temp := min(maxDelay, baseDelay * (1 << attempts))
delay := time.Duration(rand.Int64N(int64(temp) + 1))
```
This follows the full-jitter approach described here (the AWS SDK also uses this strategy): https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/

$$
\begin{aligned}
\text{temp} &= \min(\text{cap},\ \text{base} \times 2^{\text{attempt}}) \\
\text{sleep} &= \text{random\_between}(0,\ \text{temp})
\end{aligned}
$$

4. Mark the job `pending` and set `run_at` to a later time, after the backoff delay.
```sql
	UPDATE jobs
		SET status = 'pending',
		    run_at = now() + ($2 * INTERVAL '1 second'),
		    last_error = $3,
		    lease_owner = NULL,
		    lease_until = NULL,
		    updated_at = now()
		WHERE id = $1 AND lease_token = $4 AND status = 'running'
		  AND lease_until > clock_timestamp()
		RETURNING queue, job_type;
```

Alright, that is it for now. In the coming blog, we will look at:


1. Concurrency control in `Worker` and clean goroutine management using context
2. Prometheus for application metrics
3. Graceful shutdown in the main application
4. Profiling our jobq server on various paths, such as Submit, Claim, and Ack, and finding bottlenecks (I am still in the learning stage for this).

Thanks for reading. Have a great time building!

Code: https://github.com/arjun118/system_design_implementations/tree/main/jobq

P.S. This blog was written by a human; AI was used to enhance it and correct the grammar.