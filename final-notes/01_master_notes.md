---
layout: default
title: "Part 1: Master AWS CCP Notes"
---

# Part 1: Master AWS CCP Notes (Consolidated Study Guide)

## Domain 1: Cloud Concepts
*   **What is Cloud Computing?** On-demand delivery of IT resources over the internet with pay-as-you-go pricing.
*   **Benefits:** High Availability, Elasticity (scaling automatically), Agility (speed to market), Security, Reliability, Economy of Scale (lower costs from AWS's massive volume), Global Reach.
*   **Cloud Architecture Principles:**
    *   **Design for failure:** Assume things will break (use Multi-AZ, ELB).
    *   **Decouple components:** Use microservices, SQS, SNS to decouple so a failure in one tier doesn't affect others.
    *   **Elasticity:** Scale out (add instances) rather than scale up (increase instance size) where possible. Auto Scaling.
    *   **Think Parallel:** Process data concurrently.
*   **Cloud Economics:**
    *   **CapEx vs OpEx:** Shift from Capital Expenses (buying hardware upfront) to Operational Expenses (pay for what you use).
    *   **Total Cost of Ownership (TCO):** Reduces labor costs for data centers, power, cooling, and software licensing.

## Domain 2: Security & Compliance
*   **Shared Responsibility Model:**
    *   **Customer:** Security *IN* the Cloud (Data, IAM, OS patches on EC2, Security Groups, encryption).
    *   **AWS:** Security *OF* the Cloud (Hardware, Data centers, physical security, network infrastructure).
    *   *Note: Responsibility shifts based on service type. For RDS/Lambda, AWS manages the OS and patching.*
*   **IAM (Identity & Access Management):**
    *   Users, Groups (collections of users), Roles (assumable by services like EC2 or users, temporary credentials).
    *   **Least Privilege:** Grant only the permissions needed.
    *   **MFA:** Multi-Factor Authentication (vital for Root account).
*   **Security Services:**
    *   **WAF (Web Application Firewall):** Protects against Layer 7 attacks (SQL injection, XSS).
    *   **Shield:** Protects against DDoS attacks. Shield Advanced for 24/7 support.
    *   **Inspector:** Automated vulnerability management for EC2 and ECR.
    *   **GuardDuty:** Intelligent threat detection (analyzes CloudTrail, VPC flow logs).
    *   **Macie:** Data security and data privacy service using ML to discover PII in S3.
    *   **Artifact:** Access to AWS compliance reports (e.g., SOC, PCI).

## Domain 3: Technology & Global Infrastructure
*   **Global Infrastructure:**
    *   **Regions:** Physical locations with multiple Availability Zones. Used for data sovereignty and latency.
    *   **Availability Zones (AZs):** One or more discrete data centers with redundant power, networking, and connectivity. Crucial for High Availability (HA).
    *   **Edge Locations:** Used by CloudFront (CDN) and Route 53 to cache content closer to end users.
*   **Compute:**
    *   **EC2:** Virtual servers (IaaS).
    *   **Lambda:** Serverless compute (FaaS). Max 15 minutes.
    *   **ECS / Fargate:** Container management. Fargate is serverless.
    *   **Elastic Beanstalk:** PaaS. Developers deploy code, AWS handles the rest.
*   **Storage:**
    *   **S3:** Object storage. Classes: Standard, IA (Infrequent Access), One Zone-IA, Glacier (archival, cheap), Intelligent-Tiering.
    *   **EBS:** Block storage attached to EC2 instances. Network drive.
    *   **EFS:** File storage, shared across multiple EC2 instances (Linux).
    *   **Storage Gateway:** Hybrid storage linking on-premises to S3.
    *   **Snow Family:** Physical devices to migrate petabytes of data (Snowball, Snowmobile).
*   **Networking:**
    *   **VPC (Virtual Private Cloud):** Logically isolated section of AWS.
    *   **Subnets:** Public (has IGW) and Private (no IGW, use NAT Gateway).
    *   **Security Groups:** Instance-level firewall, stateful.
    *   **NACL:** Subnet-level firewall, stateless.
    *   **Route 53:** DNS service, domain registration, routing policies.
    *   **CloudFront:** Global CDN.
*   **Databases:**
    *   **RDS:** Relational database (SQL). Supports Multi-AZ (HA) and Read Replicas (scalability).
    *   **DynamoDB:** NoSQL key-value database, serverless, single-digit millisecond latency.
    *   **Aurora:** AWS-proprietary relational DB, MySQL/PostgreSQL compatible, high performance.
    *   **Redshift:** Data warehouse for OLAP and analytics.
    *   **ElastiCache:** In-memory caching (Redis/Memcached).

## Domain 4: Billing and Pricing
*   **Pricing Models:**
    *   **On-Demand:** Pay by the second/hour. No commitment. (Good for unpredictable workloads).
    *   **Reserved Instances:** 1 or 3-year commitment. Big discount (up to 72%). (Good for steady-state).
    *   **Spot Instances:** Bidding on spare capacity. Up to 90% discount. Can be terminated with 2 min warning. (Good for fault-tolerant, batch jobs).
    *   **Savings Plans:** Commit to spending a certain amount per hour for 1/3 years.
*   **Billing Tools:**
    *   **AWS Organizations:** Consolidated billing. Volume discounts. SCPs (Service Control Policies).
    *   **Cost Explorer:** Visualize costs and forecast future usage.
    *   **AWS Budgets:** Set custom budgets and receive alerts when limits are exceeded.
    *   **Pricing Calculator:** Estimate costs before deploying resources.
    *   **Cost Allocation Tags:** Organize resources and track costs by department/project.
*   **Support Plans:**
    *   **Basic:** Free. Customer service, Trusted Advisor (core checks), Health Dashboard.
    *   **Developer:** Email support, response < 12-24 hours.
    *   **Business:** 24/7 phone/chat, production system impaired < 4h, down < 1h. Full Trusted Advisor.
    *   **Enterprise:** TAM (Technical Account Manager), Concierge, 15-min response for mission-critical.

