# OLTP Vs OLAP

## OLTP vs OLAP

### OLTP (Online Transaction Processing)

- Handles day-to-day operations (insert/update/delete).

- Current, detailed, operational data.

- Short, frequent queries with high concurrency.

- Examples: MySQL, MongoDB, Postgres.

### OLAP (Online Analytical Processing)

- Handles analytics & reporting (aggregations, large scans).

- Historical, summarized, aggregated data.

- Complex queries for trends & BI.

- Examples: ClickHouse, Snowflake, BigQuery.

## OLTP in ClickHouse

- ClickHouse is OLAP-first (columnar storage, fast analytics).

- Recently supports light OLTP-like workloads (real-time inserts, deduplication, ReplacingMergeTree, etc.).

- Useful for real-time analytics where transactions flow continuously (e.g., ads, IoT, fraud detection).

- Not a full OLTP replacement (like MySQL/Postgres), but can handle hybrid workloads.

## MySQL and OLTP

- MySQL is naturally OLTP (great for transactions, budgets, applications).

- Not used for OLAP → row-based storage makes analytical queries slow.

- Typical setup: MySQL (OLTP) + ClickHouse (OLAP).

## Real-world Example: Programmatic Job Ad System

- Publishers: AppCast, Indeed, ZipRecruiter, Talroo.

- Factors: Traffic, budget, quality, conversions.
### OLTP (MySQL/MongoDB):

- Stores job ads, budgets, transactions.

- Tracks real-time events: clicks, impressions, applications.

### OLAP (ClickHouse):

- Runs analytics on billions of events.

- Measures CTR, conversion rates, spend vs budget.

- Optimizes which publisher gets more spend.

#### Flow:
- Job Ads → OLTP (MySQL/MongoDB) → Kafka → ClickHouse (OLAP) → Dashboard/Optimizer

## Why Kafka and not RabbitMQ?

### Kafka:

- High-throughput, event streaming (100K+ msgs/sec).

- Durable, replayable logs → perfect for analytics pipelines.

- Ecosystem for ETL/streaming (Kafka Connect, kSQL).

### RabbitMQ:

- Message broker for task distribution (RPC, job queues).

- Deletes messages after consumption, less scalable for analytics.

- 👉 Kafka = best for streaming job events to OLAP.

## ✅ In Summary

- OLTP (MySQL/MongoDB): Store job ads, budgets, transactions.

- OLAP (ClickHouse): Analyze traffic quality, ROI, publisher performance.

- Kafka: Connects OLTP → OLAP reliably, handles scale.

- Combined system = real-time optimization of ad budgets across publishers.