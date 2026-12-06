# AWS Three-Tier Architecture

## Project Overview

Designed and deployed a scalable, self-healing three-tier
cloud infrastructure using Amazon Web Services (AWS).

## Architecture

```mermaid
flowchart TD
    A[Internet Users] --> B[Public Application Load Balancer]
    B --> C[Web Tier - EC2 Nginx]
    C --> D[Internal Application Load Balancer]
    D --> E[Application Tier - Python Flask]
    E --> F[Database Tier - RDS MySQL]
    G[Secrets Manager] --> E
    C --> H[CloudWatch]
    E --> H
    F --> H
    H --> I[SNS Email Notifications]
```

## AWS Services Used

- Amazon VPC
- Amazon EC2
- Amazon EBS
- AWS IAM
- Application Load Balancer
- EC2 Auto Scaling
- Amazon RDS MySQL
- AWS Secrets Manager
- AWS Systems Manager
- Amazon CloudWatch
- Amazon SNS

## Key Features

- Public and private subnet architecture
- Secure communication using security groups
- Private web and application servers
- Database credential management
- CPU-based automatic scaling
- Automatic unhealthy instance replacement
- CloudWatch monitoring
- SNS email notifications

## Technologies Used

- Amazon Linux 2023
- Nginx
- Python Flask
- Gunicorn
- MySQL
- HTML, CSS and JavaScript

## Testing Results

| Test | Result |
|---|---|
| Website Deployment | Passed |
| Application Connectivity | Passed |
| Database Connectivity | Passed |
| Automatic Scale-Out | Passed |
| Automatic Scale-In | Passed |
| Self-Healing Recovery | Passed |
| CloudWatch Monitoring | Passed |
| SNS Email Notification | Passed |

## Project Outcome

Successfully deployed and tested an AWS three-tier
architecture with automatic scaling, self-healing,
database connectivity and monitoring.

## Limitations

This is a learning and portfolio project.
HTTPS and full multi-AZ database availability
were not implemented.

## Project Status

Completed Successfully.
