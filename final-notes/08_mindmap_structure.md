---
layout: default
title: "Part 8: AWS Mindmap Structure"
---

# Part 8: AWS Mindmap Structure

This document outlines the hierarchical structure for a visual mindmap of the AWS CCP exam material.

## Core Node: AWS Cloud Practitioner
### Branch 1: Cloud Concepts
*   Characteristics (Elasticity, Agility, High Availability)
*   Pricing Models (CapEx -> OpEx, Pay-as-you-go)
*   Architecture Principles (Design for failure, Decouple)
*   Shared Responsibility Model (AWS vs Customer)

### Branch 2: Compute
*   **EC2** (IaaS, Virtual Servers)
    *   Pricing: On-Demand, Spot, Reserved, Dedicated
*   **Containers**
    *   ECS (Docker orchestration)
    *   ECR (Image registry)
    *   Fargate (Serverless containers)
*   **Serverless**
    *   Lambda (FaaS, 15m limit)
*   **PaaS**
    *   Elastic Beanstalk (Code deployment)

### Branch 3: Storage
*   **Object Storage**
    *   S3 (Standard, IA, Intelligent-Tiering)
    *   Glacier (Flexible, Deep Archive)
*   **Block Storage**
    *   EBS (Attached to single EC2)
*   **File Storage**
    *   EFS (Shared across EC2s)
*   **Data Transfer**
    *   Snow Family (Snowball, Snowmobile)
    *   Storage Gateway (Hybrid)

### Branch 4: Databases
*   **Relational (SQL)**
    *   RDS (Multi-AZ, Read Replicas)
    *   Aurora (High performance)
*   **NoSQL**
    *   DynamoDB (Key-Value, single-digit ms)
*   **Data Warehouse**
    *   Redshift (Analytics, OLAP)
*   **Caching**
    *   ElastiCache (Redis/Memcached)

### Branch 5: Networking & Content Delivery
*   **VPC** (Virtual Private Cloud, Subnets, IGW, NAT)
*   **Security** (Security Groups, NACLs)
*   **Connectivity** (Direct Connect, VPN, VPC Peering)
*   **DNS & Edge**
    *   Route 53 (DNS)
    *   CloudFront (CDN)
    *   Global Accelerator

### Branch 6: Security, Identity & Compliance
*   **IAM** (Users, Roles, Policies, MFA)
*   **Threat Protection**
    *   WAF (Layer 7)
    *   Shield (DDoS)
    *   GuardDuty (Threat detection)
    *   Macie (PII in S3)
*   **Compliance & Audit**
    *   Artifact (Reports)
    *   CloudTrail (API Auditing)
    *   Inspector (Vulnerabilities)
*   **Encryption** (KMS, CloudHSM)

### Branch 7: Management & Monitoring
*   **Monitoring**
    *   CloudWatch (Metrics, Alarms, Logs)
    *   Config (Resource history)
*   **Automation/IaC**
    *   CloudFormation (Templates)
*   **Guidance**
    *   Trusted Advisor (Cost, Sec, Perf)

### Branch 8: Billing & Pricing
*   **Account Management**
    *   AWS Organizations (Consolidated billing)
*   **Tools**
    *   Cost Explorer (Visualize)
    *   Budgets (Alerts)
    *   Pricing Calculator (Estimate)
*   **Support Plans**
    *   Basic, Developer, Business, Enterprise (TAM)

### Branch 9: Application Integration
*   **SQS** (Queues, Decoupling)
*   **SNS** (Pub/Sub notifications)

