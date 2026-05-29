---
layout: default
title: "Part 4: Service Comparison Matrix"
---

# Part 4: Service Comparison Matrix

The exam frequently tests your ability to distinguish between two highly similar services. This matrix breaks down the exact differences used to separate them on the test.

| Service A | Service B | Key Distinction |
| :--- | :--- | :--- |
| **CloudTrail** | **CloudWatch** | **CloudTrail** audits API calls ("who did what"). **CloudWatch** monitors performance metrics, alarms, and logs ("how is the system doing"). |
| **AWS Shield** | **AWS WAF** | **Shield** is for DDoS protection (Layer 3/4). **WAF** is for Web Application firewalls to block Layer 7 exploits (SQL injection, XSS). |
| **GuardDuty** | **Macie** | **GuardDuty** detects network threats/malicious activity using logs. **Macie** protects sensitive data (PII) specifically in S3 buckets. |
| **Inspector** | **Trusted Advisor** | **Inspector** scans EC2 and containers for software vulnerabilities/CVEs. **Trusted Advisor** provides account-wide advice on cost, performance, and best practices. |
| **KMS** | **CloudHSM** | **KMS** provides AWS-managed encryption keys (multi-tenant). **CloudHSM** provides customer-managed hardware security modules (single-tenant hardware). |
| **EBS** | **EFS** | **EBS** (Elastic Block Store) attaches to ONE EC2 instance at a time in a single AZ. **EFS** (Elastic File System) can be attached to MULTIPLE EC2 instances simultaneously across multiple AZs (Linux only). |
| **S3** | **EBS** | **S3** is Object storage (flat namespace, accessed via HTTP/API). **EBS** is Block storage (formatted with an OS file system, acts like a hard drive). |
| **CloudFront** | **Global Accelerator** | **CloudFront** caches content (CDN) at the edge. **Global Accelerator** does *not* cache; it routes traffic over the AWS backbone to improve speed/reliability using static Anycast IPs. |
| **SNS** | **SQS** | **SNS** is a notification (push) service to multiple subscribers (Pub/Sub). **SQS** is a message queue (pull) service to decouple applications. |
| **Security Groups** | **NACLs** | **Security Groups** act at the *instance* level, are stateful, and support *allow* rules only. **NACLs** act at the *subnet* level, are stateless, and support *allow and deny* rules. |
| **Cost Explorer** | **AWS Budgets** | **Cost Explorer** is for visualizing data and forecasting. **Budgets** is specifically for setting thresholds and sending *alerts/notifications*. |
| **Elastic Beanstalk**| **CloudFormation** | **Beanstalk** is a PaaS where you upload code and AWS provisions the stack (easier, less control). **CloudFormation** is Infrastructure as Code where you explicitly declare all resources (more control, complex). |
| **AWS Managed AD** | **AD Connector** | **AWS Managed AD** creates a new AD inside AWS. **AD Connector** acts as a proxy/gateway to redirect auth requests to your *existing* on-premises AD. |
| **Spot Instances** | **Reserved Instances**| **Spot** is for cheap, interruptible tasks (batch processing). **Reserved** is for cheap, steady-state, continuous tasks (1/3 year commit). |
| **Direct Connect** | **Site-to-Site VPN** | **Direct Connect** is a physical, private fiber connection (expensive, weeks to set up, highly reliable). **VPN** goes over the public internet (encrypted, fast to set up, subject to internet congestion). |

