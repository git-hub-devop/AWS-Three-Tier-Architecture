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
## Project Screenshots

### 1. VPC Network Architecture
![VPC](screenshots/01-vpc.webp.png)

### 2. EC2 Instances
![EC2](screenshots/02-ec2.webp.png)

### 3. Application Load Balancers
![ALB](screenshots/03-load-balancers.webp.png)

### 4. RDS MySQL Database
![RDS](screenshots/04-rds.webp.png)

### 5. Application Target Group
![App Target Group](screenshots/05-app-target-group.png)

### 6. Web Target Group
![Web Target Group](screenshots/06-web-target-group.webp.png)

### 7. Auto Scaling and Self-Healing
Successfully tested scale-out, scale-in and automatic
replacement of unhealthy EC2 instances.

![Auto Scaling](screenshots/07-auto-scaling-self-healing.webp.png)

### 8. CloudWatch Monitoring
![CloudWatch](screenshots/08-cloudwatch.webp.png)

### 9. SNS Email Notification
![SNS](screenshots/09-sns.webp.png)

### 10. Successful Application Deployment
![Website](screenshots/10-website.png)

## Project Status

- Infrastructure deployment: Completed
- Database connectivity: Verified
- Auto Scaling: Successfully tested
- Self-Healing: Successfully tested
- Monitoring and notifications: Verified
- AWS resource cleanup: Completed

AWS resources were deleted after successful testing
to avoid unnecessary cloud charges.
