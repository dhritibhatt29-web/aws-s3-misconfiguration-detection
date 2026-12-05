# AWS S3 Bucket Misconfiguration Detection – Leaky Buckets

**Project by:** Dhriti Bhatt  
**Batch:** 2026  
**Domain:** Cloud Security  
**Training Program:** Labmentix Cybersecurity Training Program

## About the Project

This project focuses on identifying and fixing security misconfigurations in AWS S3 buckets using Python and boto3.

A simulated AWS S3 environment was created using Docker and LocalStack to identify common security issues such as public access ACLs, wildcard bucket policies and disabled public access blocks.

## Objectives

- Create a simulated AWS S3 environment.
- Identify publicly accessible S3 buckets.
- Detect wildcard bucket policies and insecure permissions.
- Classify sensitive data using pattern detection.
- Calculate bucket risk levels.
- Apply security fixes and verify them through rescanning.

## Technologies Used

- Python
- boto3
- AWS S3
- Docker
- Docker Compose
- LocalStack 4.14.0
- PowerShell

## Key Findings

Four simulated S3 buckets were created, including three intentionally misconfigured buckets and one secure bucket.

The scanner identified:
- Public READ ACL.
- Wildcard bucket policy.
- Public WRITE ACL.
- Disabled public access protection.

## Results

**Before Remediation:**
- 3 buckets classified as CRITICAL.
- 1 secure bucket.

**After Remediation:**
- Public ACLs removed.
- Wildcard policy deleted.
- Public access block enabled.
- All buckets passed the security checks.

## Project Environment

This project was conducted in a local simulated environment using LocalStack. All sensitive data used during testing was fake. No real AWS account or production data was used.

## Learning Outcomes

- Understanding AWS S3 security.
- Detecting cloud storage misconfigurations.
- Using Python and boto3 for security automation.
- Performing data classification and risk assessment.
- Applying remediation and validating security improvements.

## Future Improvements

- CSV/HTML security reports.
- Additional S3 security checks.
- Integration with real AWS using read-only IAM permissions.
- Automated security alerts.

---

**Author:** Dhriti Bhatt  
**Cybersecurity | Cloud Security | Ethical Hacking**
