---
layout: default
title: "Part 7: One-Page Cheat Sheet"
---

# Part 7: One-Page Cheat Sheet

## 1. Cloud Principles & Economics
*   **Value Proposition:** Agility, Elasticity, High Availability, Pay-as-you-go, Global Reach, Economy of Scale.
*   **OpEx vs CapEx:** Cloud is OpEx (no upfront hardware costs).
*   **Shared Responsibility:**
    *   **AWS:** Security *OF* the Cloud (Hardware, facilities, networking, hypervisor).
    *   **Customer:** Security *IN* the Cloud (Data, IAM, OS patching, encryption, firewall rules).
*   **Well-Architected Pillars:** Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.

## 2. Core Services
*   **Compute:**
    *   **EC2:** Virtual servers (IaaS).
    *   **Lambda:** Serverless code execution.
    *   **Fargate:** Serverless containers.
    *   **Elastic Beanstalk:** PaaS code deployment.
*   **Storage:**
    *   **S3:** Object storage (Standard, IA, Intelligent, Glacier).
    *   **EBS:** Block storage attached to ONE EC2.
    *   **EFS:** Shared file storage for MULTIPLE EC2s (Linux).
    *   **Storage Gateway:** Hybrid cloud storage.
*   **Database:**
    *   **RDS:** Relational (SQL), Multi-AZ.
    *   **DynamoDB:** NoSQL (Key-Value), serverless.
    *   **Redshift:** Data Warehouse (Analytics).
    *   **ElastiCache:** In-memory cache (Redis/Memcached).
*   **Network:**
    *   **VPC:** Virtual network.
    *   **Route 53:** DNS.
    *   **CloudFront:** CDN (caching at edge).
    *   **Direct Connect:** Private physical connection.

## 3. Security & Compliance
*   **IAM:** Users, Groups, Roles (assumable, temporary), Policies. Principle of Least Privilege.
*   **WAF:** Protects against Web Exploits (SQLi, XSS).
*   **Shield:** Protects against DDoS.
*   **Inspector:** EC2/ECR Vulnerability scanning.
*   **GuardDuty:** Intelligent threat detection.
*   **Macie:** PII detection in S3 via ML.
*   **Artifact:** Compliance reports (SOC, PCI).
*   **KMS:** AWS managed encryption keys.

## 4. Monitoring & Management
*   **CloudWatch:** Metrics, Alarms, Logs (Performance).
*   **CloudTrail:** API call auditing (Who did what).
*   **Config:** Resource configuration history.
*   **CloudFormation:** Infrastructure as Code (IaC).
*   **Trusted Advisor:** Checks Cost, Security, Performance, Fault Tolerance, Limits.

## 5. Billing & Pricing
*   **EC2 Pricing:**
    *   **On-Demand:** No commitment, flexible.
    *   **Reserved:** 1 or 3 yr commit, steady-state.
    *   **Spot:** Cheap, interruptible (batch jobs).
    *   **Dedicated Hosts:** Bring Your Own License (BYOL).
*   **Organizations:** Consolidated billing across multiple accounts.
*   **Cost Explorer:** Visualize past/future costs.
*   **Budgets:** Set alerts for spend thresholds.

## 6. Integration
*   **SQS:** Message queue (pull), decouples applications.
*   **SNS:** Notification service (push), pub/sub.

