# Ananya Saras

**Software Engineer · Backend & Cloud** · B.Tech Data Science @ MIT Manipal (2028)

*I build reliable backend systems and serverless cloud infrastructure, and I test them until they break.*

[![Email](https://img.shields.io/badge/Email-ananyasaras050666@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ananyasaras050666@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ananya-saras-244b1b37b/)
[![AWS SAA](https://img.shields.io/badge/AWS-Solutions%20Architect%20Associate-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://www.credly.com/badges/0690fb7d-9da6-490e-9c5e-e49233dfa1f1/linked_in_profile)

---

## About

I'm a third-year Data Science undergraduate with a strong foundation in data structures, algorithms and operating systems. I like problems where correctness matters: concurrency, delivery guarantees, failure recovery and cloud architecture.

- 🔭 Looking for **Software Engineering / Cloud Engineering** roles and internships
- ☁️ **AWS Certified** (Solutions Architect Associate, Cloud Practitioner)
- 🧪 My projects ship with tests that cover failure paths, not just the happy path

---

## Toolkit

![Tech stack](https://skillicons.dev/icons?i=py,java,cpp,c,js,html,css,docker,redis,git,linux,aws,terraform,githubactions,postgres)

| Area | Tools |
| --- | --- |
| **Languages** | Python, Java, C++, C, JavaScript, SQL |
| **Cloud (AWS)** | Lambda, API Gateway, DynamoDB, S3, CloudFront, CloudWatch, IAM, EC2 / Auto Scaling, ALB, VPC, RDS, CodeDeploy, SAM / CloudFormation |
| **Infrastructure & CI/CD** | Terraform, GitHub Actions, AWS CodeDeploy, OIDC-based AWS auth |
| **Backend & Data** | REST APIs, Redis, PostgreSQL, concurrency & multithreading, distributed queues |
| **Foundations** | Data Structures & Algorithms, OOP, Databases, Operating Systems, Computer Networks, ML |
| **Tools** | Git, Docker, Linux, pytest |

---

## Featured Projects

| Project | What it does | Stack |
| --- | --- | --- |
| [**Serverless URL Shortener**](https://github.com/ananyasaras/aws-url-shortener) | Serverless shortener with a CloudFront CDN in front of API Gateway. Per-function least-privilege IAM, a CloudWatch dashboard with 3 alarms (Lambda errors, throttles, API 5xx) feeding SNS, X-Ray tracing, DynamoDB TTL link expiry, point-in-time recovery and encryption at rest. The whole stack is Infrastructure as Code. 8 moto-mocked tests. | Lambda, API Gateway, DynamoDB, CloudFront, IAM, CloudWatch, SAM |
| [**Distributed Task Queue**](https://github.com/ananyasaras/distributed-task-queue) | Redis-backed queue using the reliable-queue (BRPOPLPUSH) pattern for at-least-once delivery across concurrent producers and workers. Automatic retries, a dead-letter queue, and a visibility-timeout reaper that recovers tasks from crashed workers. 10 tests cover retry, dead-letter and crash recovery. | Python, Redis |
| [**LRU / LFU Cache Library**](https://github.com/ananyasaras/lfu-lru-cache) | Thread-safe, O(1) LRU and LFU caches built from first principles (hash map + doubly linked list; frequency buckets with a min-frequency pointer). 20 tests including multi-threaded stress. Benchmarked at 800K+ ops/sec single-threaded and 740K+ ops/sec across 16 threads with zero errors. | Python, Multithreading |
| [**Pathfinding Visualizer**](https://github.com/ananyasaras/pathfinding-visualizer) | Interactive SFML grid that animates Dijkstra's and A* cell by cell. The algorithm core has no rendering dependency, so it is tested headlessly. On a 20x20 open grid, A* visits 157 cells versus Dijkstra's 400 for the same optimal path. | C++, SFML, CMake |

### Cloud & Infrastructure

| Project | What it does | Stack |
| --- | --- | --- |
| [**CI/CD Pipeline on AWS**](https://github.com/ananyasaras/CI-CD-pipeline-aws) | GitHub Actions pipeline: build, test, package to S3, deploy with CodeDeploy. Tests gate deployment, AWS auth uses OIDC instead of stored access keys, and a failed health check triggers an automatic rollback to the last good revision. | GitHub Actions, CodeDeploy, S3, IAM, Python |
| [**Terraform AWS Infrastructure**](https://github.com/ananyasaras/terraform-aws) | Three-tier AWS architecture in Terraform: VPC across 2 AZs, ALB in public subnets, an Auto Scaling group of EC2 instances in private subnets (CPU target tracking), and a private RDS Postgres database. Chained security groups, credentials in Secrets Manager, IMDSv2 enforced, SSM instead of SSH. | Terraform, VPC, ALB, EC2, RDS, Secrets Manager |

The two projects compose: the pipeline deploys onto the Auto Scaling group that the Terraform project provisions.

---

## Certifications

- ☁️ [AWS Certified Solutions Architect – Associate](https://www.credly.com/badges/0690fb7d-9da6-490e-9c5e-e49233dfa1f1/linked_in_profile)
- ☁️ AWS Certified Cloud Practitioner
- 🌐 Google Cloud Digital Leader
- 🤖 Retrieval Augmented Generation (RAG), DeepLearning.AI
- 📊 IBM Data Analysis Foundation

---

## Community

**Member, AWS Cloud Computing Club, MIT Manipal.** I work with other students on cloud projects, join workshops, and discuss architecture and deployment approaches.

---

📫 **Open to opportunities.** Email me at [ananyasaras050666@gmail.com](mailto:ananyasaras050666@gmail.com)
