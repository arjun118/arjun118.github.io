---
title: "OCR Lab"
date: 2026-10-19T12:00:00+05:30
status: "Completed"
description: "High-Throughput Local Document Intelligence & Hybrid Presentation OCR powered by Indra ONNX Runtime."
github: "https://github.com/arjun118/ocrlab"
# ascii:
#   piece: "skeleton"
#   options: '{"lines":3,"image":true,"avatar":true}'
---

{{< ascii piece="skeleton" options='{"lines":3,"image":true,"avatar":true}' >}}

### Overview

**OCR Lab** is a high-throughput local document intelligence and hybrid presentation OCR engine powered by Datalab's **Indra OCR** (~1M parameter ONNX Runtime model).

It runs 100% locally on CPU with zero GPU requirement, unlimited batch file processing, and persistent SQLite storage.

### Key Highlights

- **Local & Private**: Runs entirely on local CPU with ONNX Runtime. No cloud APIs, no external telemetry, zero data leakage.
- **Hybrid Native + Vision Extraction**: Fast digital text extraction with selective vision OCR fallback for complex diagram/slide layouts.
- **Slide & Presentation Intelligence**: Handles presentation decks, code snippets, architecture diagrams, and multi-column tables.
- **Batch Processing Engine**: Multi-file queue with progress tracking, stage metrics, and instant preview.
- **Persistent Storage**: SQLite WAL with content-addressable hash deduplication.

### Architecture

- **Model**: Datalab Indra OCR (~1M params, ONNX CPU)
- **Backend**: Python 3.12+, FastAPI, SQLite WAL
- **Deployment**: Docker & Docker Compose ready
