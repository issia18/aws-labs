# Lab 04 — Databases on AWS (EC2 + RDS MySQL)

## Real-World Scenario
A web application requires a secure and reliable relational database to store application data.
For security reasons, the database must not be exposed to the public internet and should only be accessible from the application servers running inside the same AWS VPC.

This lab simulates how companies typically deploy and secure databases in AWS.

---

## Architecture Overview
User → EC2 (Debian + Apache/PHP) → Amazon RDS MySQL (Private)

The application runs on an EC2 instance, while the database is hosted on Amazon RDS.
Network access is controlled using security groups to ensure private, internal communication only.

---

## AWS Services Used
- Amazon EC2 (Debian Linux)
- Amazon RDS (MySQL)
- Amazon VPC and Security Groups
- Apache and PHP
- MySQL client
- Nmap (network validation)

---

## Key Design Decisions
- The RDS database was deployed with **Public access disabled**
- Database access was restricted to the EC2 instance using security groups
- No inbound database traffic was allowed from the public internet
- Connectivity was validated using both internal and external testing

These decisions align with common production security practices.

---

## Security Validation
To confirm the database was properly secured:

- A port scan from the Kali workstation confirmed MySQL port 3306 was **not publicly accessible**
- A port scan from the EC2 instance inside the VPC confirmed MySQL was **reachable internally**
- Database access was verified using the MySQL client from the EC2 instance

This approach validates security through testing rather than assumption.

---

## What This Lab Demonstrates
- Secure deployment of a cloud-based relational database
- Separation of application and database tiers
- Proper use of VPC networking and security groups
- Real-world validation of network security controls
- Basic operational verification of database connectivity

---

## Lessons Learned
- Databases should not be exposed directly to the internet
- Network-level controls are critical for securing cloud resources
- Validating access with tools like Nmap is essential
- Separating compute and database tiers simplifies scaling and security

---

## Production Improvements
If this system were deployed in production, the following improvements would be added:
- Multi-AZ RDS deployment for high availability
- Automated backups with retention policies
- Secure credential storage using AWS Secrets Manager
- Monitoring and alerts with Amazon CloudWatch
- Infrastructure as Code using Terraform or CloudFormation

---

## Cleanup
All AWS resources were terminated after validation to avoid unnecessary costs.

