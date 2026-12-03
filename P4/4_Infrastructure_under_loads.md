# 4. Infrastructure under different loads

## Baseline and alternative

The baseline uses Docker Compose locally and ECS Fargate, SQS and RDS PostgreSQL on AWS. The AWS deployment starts with two API tasks, one dispatcher, two worker tasks (0.5 vCPU and 1 GiB RAM each) and a Single-AZ PostgreSQL instance (2 vCPU, 4 GiB RAM, 50 GB initial storage).

A single EC2 instance running Docker Compose with persistent EBS storage is a cheaper alternative for 100 batches per shift. However, it concentrates processing, storage and networking on one host. The baseline costs more but allows independent worker scaling, durable queueing, managed database backups and automatic task replacement. Single-AZ RDS and one NAT gateway remain availability limitations.

## Load comparison

All scenarios use the same one-hour processing window (06:00–07:00) and 1,000 readings per batch. The baseline assumes all 100 batches are available by 06:00, with a peak of ten simultaneous submissions.

Assume one worker completes a batch in two seconds, including database operations. At 70% effective utilisation, one worker can process approximately `3,600 × 0.7 / 2 = 1,260 batches/hour`. This is a sizing assumption, not a measured benchmark.

| Batches / hour | Readings | Estimated bottleneck | Proposed resources | Worker cost / hour |
|---:|---:|---|---|---:|
| 1 | 1,000 | Fixed service overhead | 1 worker sufficient | $0.025 |
| 5 | 5,000 | Fixed service overhead | 1 worker sufficient | $0.025 |
| 50 | 50,000 | Database transaction latency | 1 worker sufficient | $0.025 |
| **100 (baseline)** | **100,000** | Concurrent writes and queue backlog | 2 workers, baseline RDS | $0.049 |
| 10,000 | 10 million | Worker throughput, database writes and connections | 8 workers, bulk inserts, connection pooling and larger RDS if needed | $0.20 |
| 1–2 million | 1–2 billion | Database write throughput, storage, network and service quotas | 794–1,588 equivalent workers,partitioned processing and redesigned storage | $19.60–39.20 |

Worker costs assume the listed workers run for the full hour. The million-batch estimates are theoretical compute-only extrapolations: a single database cannot be assumed to sustain that load.

## Scaling and cost

Scale workers when queue age and backlog indicate that the remaining batches may miss the 07:00 deadline. Increase API capacity when request latency rises. If database CPU, connections or write latency become the bottleneck, optimise bulk writes, pool connections and increase database capacity before adding more workers.

Assuming approximately 500 bytes of retained storage per reading (original input, normalised row, indexes and proportional metadata), the baseline generates about 50 MB per shift, or 18.25 GB over 365 daily shifts. The initial 50 GB allows additional headroom. At one million batches, a single window generates approximately 500 GB, recurring loads at this scale would justify storing immutable inputs and detailed results in S3 and partitioning transactional metadata by team or batch. This would require redesigning the persistence and publication mechanism while preserving the original acceptance requirements.

Illustrative AWS on-demand costs:

- Baseline: five Fargate tasks at 0.0247€/hour each (~90€/month), RDS db.t4g.medium (~47€/month), ALB (~16€/month fixed charge), NAT gateway (~33€/month), plus storage and public IPv4 addresses (~17€/month assumed): approximately **200–210€/month before variable charges**.
- Single EC2 alternative: a t3.large (2 vCPU, 8 GiB) costs approximately 61€/month for compute, plus EBS, public IP, backups and any managed identity charges. It reduces infrastructure cost but increases maintenance and recovery responsibilities.
- Each additional Fargate worker costs about $0.025/hour. Database upgrades, additional storage, SQS requests, logging, traffic, load-balancer usage and backups increase the total cost. At millions of batches, storage architecture and database capacity must be estimated separately after load testing.

Pricing references (checked 3 December 2026): [AWS Fargate](https://aws.amazon.com/fargate/pricing/), [RDS PostgreSQL](https://aws.amazon.com/rds/postgresql/pricing/), [RDS instance rate reference](https://www.cloudroutehq.com/aws/rds-pricing), [Elastic Load Balancing](https://aws.amazon.com/elasticloadbalancing/pricing/), [Amazon VPC](https://aws.amazon.com/vpc/pricing/), [EC2 T3](https://aws.amazon.com/ec2/instance-types/t3/), [Amazon SQS](https://aws.amazon.com/sqs/pricing/).
