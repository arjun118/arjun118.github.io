---
title: "jobq"
date: 2026-11-03T23:00:00+05:30
status: "Completed"
description: "A Go job queue prototype with PostgreSQL persistence, leases, retries, per-queue limits, and a worker SDK."
github: "https://github.com/arjun118/system_design_implementations/tree/main/jobq"
ascii:
  piece: "spinners"
  options: '{"names":[],"labels":true,"speed":1}'
---

{{< ascii piece="spinners" options='{"names":[],"labels":true,"speed":1}' >}}

### Overview

**jobq** is a production-inspired job queue prototype written in Go. It stores jobs in PostgreSQL and exposes an HTTP API that producers and workers use to submit, claim, and update jobs. The project is implemented as a single-node service, with the database coordinating leases and claims.

### What it does

- Accepts jobs with a queue, job type, JSON payload, priority, attempt limit, and optional scheduled run time.
- Claims runnable jobs using PostgreSQL row locks and `SKIP LOCKED`; claims include a lease owner, expiry, and fencing token.
- Provides a Go SDK with a worker loop, handler registration, heartbeats, acknowledgements, and failure reporting.
- Recovers expired leases and retries failed jobs with capped exponential backoff and full jitter. Permanent failures and exhausted jobs move to the dead-letter state.
- Supports optional per-queue pending-depth and active-lease concurrency limits.
- Exposes job status, queue statistics, dead-letter inspection and retry endpoints, health checks, and Prometheus metrics.

### Current scope

The service and SDK cover the main submit, claim, heartbeat, ack/nack, retry, and observability paths. The repository includes Docker Compose setup, PostgreSQL migrations, integration coverage, and HTTP-based end-to-end workload tools.

This is a learning project and a single-node implementation, not a production-ready managed queue. In particular, the cancel route is present but cancellation behavior is not implemented yet.

### Completed work

- [x] PostgreSQL-backed job submission and migrations
- [x] Worker claim protocol, leases, heartbeats, and expired-lease recovery
- [x] Acknowledgements, retries, delayed jobs, and dead-letter handling
- [x] Per-queue depth and concurrency policies
- [x] Go SDK worker loop and handler dispatch
- [x] Health, queue/job inspection, and Prometheus metrics endpoints
