---
layout: default
title: "Part 2: High Frequency Exam Topics"
---

# Part 2: High Frequency Exam Topics

This document isolates the absolute highest frequency topics and concepts tested on the AWS Certified Cloud Practitioner exam, based on aggregate pattern analysis.

## 1. The Shared Responsibility Model
*Always tested.* Distinguish between AWS managing the physical hardware, hypervisor, and data center facilities ("Security OF the cloud") versus the customer managing their data, IAM, OS patches for EC2, and encryption ("Security IN the cloud").

## 2. Global Infrastructure (Regions, AZs, Edge Locations)
*   **Regions:** Used to meet **data residency / sovereignty** requirements, and for minimizing latency for global users.
*   **Availability Zones (AZs):** Used for **High Availability (HA)** and Fault Tolerance within a region.
*   **Edge Locations:** Used for **caching** (CloudFront) and **DNS routing** (Route 53) to minimize latency globally.

## 3. Support Plans & Trusted Advisor
*   **Trusted Advisor:** Five pillars of checks (Cost Optimization, Performance, Security, Fault Tolerance, Service Limits).
*   **Enterprise Support Plan:** The *only* plan that includes a designated **Technical Account Manager (TAM)** and a **Concierge Support Team**.
*   **Business Support Plan:** 24/7 phone/chat access and full Trusted Advisor checks.

## 4. EC2 Pricing Models
*   **Spot Instances:** The key to "most cost-effective" for workloads that can be interrupted (batch jobs, image rendering, stateless workloads).
*   **Reserved Instances:** The key for steady, predictable, long-term workloads (1 or 3 years).
*   **On-Demand:** The key for short-term, unpredictable workloads that cannot be interrupted.
*   **Dedicated Hosts:** The key for strict compliance/regulatory requirements that mandate physically isolated hardware or for bringing your own software licenses (BYOL).

## 5. Security Services Identity
*   **AWS WAF vs. AWS Shield:** WAF protects against layer-7 attacks (SQL injection, XSS) and uses web ACLs. Shield protects against DDoS attacks.
*   **AWS Artifact:** Automatically linked to terms like "compliance reports," "SOC," "PCI DSS," and "ISO."
*   **Amazon GuardDuty:** The go-to answer for "intelligent threat detection" or "identifying malicious activity."
*   **AWS Macie:** The go-to answer for protecting sensitive data/PII in S3 using Machine Learning.

## 6. S3 Storage Classes
*   **S3 Standard:** Frequent access, default.
*   **S3 Intelligent-Tiering:** Unknown or changing access patterns (moves data automatically).
*   **S3 Standard-IA (Infrequent Access):** Accessed less than once a month, but requires rapid retrieval.
*   **S3 One Zone-IA:** Lowest cost for infrequent access, but not resilient to an AZ failure (recreatable data).
*   **Amazon S3 Glacier (Flexible / Deep Archive):** Data archiving, regulatory retention, retrieval takes hours. Lowest cost.

## 7. Decoupling & Microservices
*   **Amazon SQS:** Decouples components by holding messages in a queue until processed.
*   **Amazon SNS:** Pub/sub notification system (push). Sends messages to multiple subscribers (email, SMS, Lambda).

## 8. Database Selection
*   **Amazon RDS:** Relational, SQL, complex joins. Includes Multi-AZ (HA) and Read Replicas.
*   **Amazon DynamoDB:** NoSQL, Key-Value, single-digit millisecond latency, serverless.
*   **Amazon Redshift:** Data Warehousing, OLAP, analyzing historical data.
*   **Amazon ElastiCache:** In-memory caching to improve read performance of databases (Redis/Memcached).

## 9. Cost Management Tools
*   **AWS Cost Explorer:** *Visualize* costs and *forecast* future usage.
*   **AWS Budgets:** Receive *alerts* when costs exceed a threshold.
*   **AWS Organizations:** Consolidated billing across multiple accounts, Volume pricing discounts.
*   **Cost Allocation Tags:** Categorize and track AWS costs by department or project.

## 10. Serverless Compute
*   **AWS Lambda:** Run code without provisioning servers. Time limit is 15 minutes. Best for event-driven computing.
*   **AWS Fargate:** Serverless compute engine for containers (ECS/EKS) without managing EC2 instances.

