---
layout: default
title: "Part 9: Wrong Answer Analysis"
---

# Part 9: Wrong Answer Analysis

On the AWS CCP Exam, eliminating the "distractor" answers is just as important as knowing the correct answer. This document breaks down the common wrong answers presented in multiple choice questions and explains *why* they are incorrect in specific contexts.

## 1. CloudTrail vs. CloudWatch
*   **Scenario:** You need to monitor CPU utilization of an EC2 instance.
*   **Wrong Answer:** CloudTrail.
*   **Why it's wrong:** CloudTrail only monitors *API calls* (e.g., someone clicked "Terminate Instance"). It does not monitor performance metrics like CPU, RAM, or Network throughput. For performance, always choose **CloudWatch**.

## 2. Security Groups vs. Network ACLs
*   **Scenario:** You need to explicitly block IP address 192.168.1.1 from accessing your server.
*   **Wrong Answer:** Security Group.
*   **Why it's wrong:** Security Groups *cannot* contain DENY rules. They are default-deny and only support ALLOW rules. To explicitly block an IP, you must use a **Network ACL (NACL)** which supports explicit DENY rules at the subnet level.

## 3. S3 vs. EBS for Database Hosting
*   **Scenario:** You need to migrate a high-performance relational database and need file-level lock storage.
*   **Wrong Answer:** Amazon S3.
*   **Why it's wrong:** S3 is an *object* store, not a block store. You cannot format S3 with an operating system file system, and it is not suitable for running active databases. You need **Amazon EBS (Elastic Block Store)**.

## 4. WAF vs. Shield
*   **Scenario:** You are experiencing a massive influx of UDP traffic designed to overwhelm your network bandwidth.
*   **Wrong Answer:** AWS WAF.
*   **Why it's wrong:** This is a volumetric DDoS attack (Layer 3/4). WAF only protects against Layer 7 application attacks (like SQL injection or Cross-Site Scripting). For DDoS, you need **AWS Shield**.

## 5. Cost Explorer vs. AWS Budgets
*   **Scenario:** You want an email notification sent to the finance team when your monthly spend exceeds $500.
*   **Wrong Answer:** AWS Cost Explorer.
*   **Why it's wrong:** Cost Explorer is a visualization and reporting tool. You look at it to see trends. It does not have an alerting mechanism. For proactive alerts, you must use **AWS Budgets**.

## 6. Spot Instances vs. Reserved Instances
*   **Scenario:** You are running a mission-critical web server that must be available 24/7, and you want to reduce costs.
*   **Wrong Answer:** Spot Instances.
*   **Why it's wrong:** Spot instances can be terminated by AWS at any time with a 2-minute warning. They are completely unsuitable for mission-critical, continuous workloads. You should use **Reserved Instances** for a steady-state workload to save money.

## 7. CloudFront vs. Global Accelerator
*   **Scenario:** You want to route traffic over the AWS global network using static IP addresses without caching content.
*   **Wrong Answer:** Amazon CloudFront.
*   **Why it's wrong:** CloudFront is a Content Delivery Network specifically designed to *cache* data at edge locations. If you don't want caching and need static IPs (Anycast), you must use **AWS Global Accelerator**.

## 8. Inspector vs. GuardDuty
*   **Scenario:** You want to analyze VPC Flow Logs and DNS logs for unusual communication with known malicious IP addresses.
*   **Wrong Answer:** Amazon Inspector.
*   **Why it's wrong:** Inspector looks *inside* an EC2 instance to find software vulnerabilities and missing patches (CVEs). It does not analyze VPC Flow Logs or monitor active network threats. That is the job of **Amazon GuardDuty**.

## 9. S3 Glacier vs. S3 Standard-IA
*   **Scenario:** You need to store backup data that is rarely accessed, but when a disaster strikes, you need to retrieve it within milliseconds.
*   **Wrong Answer:** Amazon S3 Glacier.
*   **Why it's wrong:** Glacier is for archival data and standard retrieval takes hours (even expedited takes 1-5 minutes). If you need immediate, millisecond access to infrequent data, you must use **S3 Standard-IA (Infrequent Access)**.

