\# PayNest AWS Cloud Security Project



\## Overview

PayNest is a simulated fintech payment platform created to demonstrate practical AWS cloud security implementation, monitoring, and misconfiguration remediation.



The project covers secure cloud architecture, network controls, identity and access management, data protection, compliance monitoring, and automated security alerts.



\## Project Objectives

\- Design and implement a secure AWS environment.

\- Apply network segmentation and security controls.

\- Protect sensitive data stored in Amazon S3.

\- Secure EC2 access using AWS Systems Manager.

\- Identify and remediate common cloud misconfigurations.

\- Implement monitoring and automated alerts.



\## AWS Services Used

\- Amazon EC2

\- Amazon VPC

\- Amazon S3

\- AWS IAM

\- AWS Systems Manager

\- Elastic Load Balancing

\- AWS Config

\- Amazon CloudWatch

\- Amazon SNS

\- Amazon EventBridge

\- Amazon EBS



\## Project Implementation



\### Part A — AWS Account Setup

Foundational AWS account security, budget configuration, S3 security controls, and initial infrastructure setup.



\### Part B — Secure Cloud Architecture

\- Created a dedicated PayNest VPC.

\- Configured security groups for the load balancer, application, data, and endpoints.

\- Deployed a private EC2 application server.

\- Configured Systems Manager Session Manager for secure access.

\- Applied S3 encryption, versioning, and public access restrictions.

\- Configured VPC endpoints.

\- Enforced IMDSv2 and EBS encryption.



\### Part C — Misconfiguration and Remediation

Conducted controlled security exercises using test resources and synthetic data:

\- Public S3 access.

\- Overly permissive security group rules.

\- Excessive IAM permissions.

\- Unencrypted EBS storage and snapshot sharing.

\- CloudTrail logging interruption.



Each exercise included remediation and verification.



\### Part D — Monitoring and Alerting

\- Configured AWS Config managed security rules.

\- Identified and remediated an unencrypted EC2 root volume.

\- Created a CloudWatch CPU utilization alarm.

\- Configured SNS email notifications.

\- Created an EventBridge rule for EC2 instance stop events.

\- Tested alert delivery and application recovery.



\## AWS Regions

The initial account setup was documented in US East (N. Virginia), `us-east-1`.



The main PayNest infrastructure and subsequent monitoring activities were implemented in Europe (Stockholm), `eu-north-1`.



\## Repository Structure

\- `Architecture/` — AWS architecture diagram.

\- `Final-Report/` — Project report.

\- `Part-A-Account-Setup/` — Account setup evidence.

\- `Part-B-Secure-Architecture/` — Architecture implementation evidence.

\- `Part-C-Misconfiguration-Remediation/` — Security testing and remediation evidence.

\- `Part-D-Monitoring/` — Monitoring and alerting evidence.



\## Limitations

\- GuardDuty and Security Hub could not be enabled because of AWS account setup restrictions.

\- A NAT Gateway was not deployed due to cost considerations.

\- S3 encryption used SSE-S3 rather than SSE-KMS.

\- The default network ACL configuration was retained.

\- Final AWS resource cost review and cleanup remain outstanding.



\## Skills Demonstrated

\- AWS Cloud Security

\- VPC and Network Security

\- IAM and Access Management

\- EC2 Administration

\- S3 Data Protection

\- EBS Encryption

\- AWS Config Compliance Monitoring

\- CloudWatch Monitoring

\- SNS Notifications

\- EventBridge Automation

\- Security Documentation



\## Disclaimer

This is an independent educational portfolio project using a simulated fintech scenario and synthetic test data. It is not a production payment platform.



\## Author

\*\*Eldaone\*\*



GitHub: https://github.com/Eldaone

