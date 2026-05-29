---
layout: default
title: "Part 5: Exam Trap Analysis"
---

# Part 5: Exam Trap Analysis

This document catalogs common pitfalls and trick questions used on the AWS CCP Exam to test your precise understanding of AWS constraints and definitions.

## 1. "Availability" vs "Durability"
*   **Trap:** The question asks for a service that provides 99.999999999% (11 9s) of *Availability*.
*   **Correction:** S3 provides 11 9s of **Durability** (your file will not be lost). S3 Standard provides 99.99% **Availability** (the service will be up and running). Do not confuse the two.

## 2. Global vs Regional vs AZ-scoped Services
*   **Trap:** Assuming all services are global.
*   **Global Services:** IAM, Route 53, CloudFront, WAF, Organizations, Global Accelerator.
*   **Regional Services:** S3 (Global namespace, but regional data storage), EC2, DynamoDB, RDS, VPC.
*   **AZ-Scoped Services:** Subnets, EBS Volumes. (You cannot move an EBS volume to another AZ without taking a snapshot first).

## 3. Dedicated Instances vs Dedicated Hosts
*   **Trap:** Choosing Dedicated Instances when the question mentions "Bring Your Own License (BYOL)".
*   **Correction:** **Dedicated Hosts** allow you to bring your own per-socket, per-core, or per-VM software licenses because you have visibility into the underlying physical server. **Dedicated Instances** run on hardware dedicated to you, but you don't get physical server visibility.

## 4. Cost Explorer vs AWS Budgets
*   **Trap:** Using Cost Explorer to send an email when your bill reaches $100.
*   **Correction:** **AWS Budgets** sends alerts/notifications based on thresholds. **Cost Explorer** is used to *view* and *forecast* data, but it does not send proactive alerts.

## 5. Security Groups vs NACLs
*   **Trap:** Attempting to create a "Deny" rule in a Security Group.
*   **Correction:** **Security Groups** only support ALLOW rules. To explicitly DENY traffic (e.g., block a specific IP), you MUST use a **Network ACL (NACL)**. Furthermore, SGs are stateful (return traffic is automatically allowed) while NACLs are stateless (return traffic must be explicitly evaluated).

## 6. Spot Instances for Databases
*   **Trap:** Running a primary RDS database or a critical steady-state web server on a Spot Instance to save money.
*   **Correction:** **Spot Instances** can be terminated by AWS with a 2-minute warning. They should *never* be used for stateful, critical, or continuous workloads. Use them for batch jobs, rendering, or flexible containerized workloads.

## 7. Inspector vs GuardDuty
*   **Trap:** Using GuardDuty to find software vulnerabilities on an EC2 instance.
*   **Correction:** **Inspector** assesses applications for vulnerabilities and deviations from best practices (CVEs). **GuardDuty** monitors network activity and logs (CloudTrail, VPC Flow Logs, DNS logs) for malicious behavior and unauthorized behavior.

## 8. IAM Role vs IAM User
*   **Trap:** Hardcoding IAM User credentials (Access Key / Secret Key) into an EC2 instance to access S3.
*   **Correction:** Never hardcode credentials. You should assign an **IAM Role** to the EC2 instance, which provides temporary, auto-rotated credentials.

## 9. S3 Storage Classes
*   **Trap:** Storing data accessed daily in S3 Glacier to save money.
*   **Correction:** S3 Glacier has retrieval times of minutes to hours and charges per retrieval. Frequent access data belongs in **S3 Standard**. Only use Glacier for long-term archiving.

## 10. Data Migration: Direct Connect vs Snowball
*   **Trap:** Using Direct Connect to migrate 50 Petabytes of data in a week.
*   **Correction:** Even over a 10Gbps Direct Connect line, petabytes of data take months to transfer. For massive offline data migrations, use the **AWS Snow Family (Snowball, Snowmobile)**.

