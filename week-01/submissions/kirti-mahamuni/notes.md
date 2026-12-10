# Week 01 Notes - Cloud Foundations & IAM

## Before You Start (In My Own Words)
- **What is a Region?** A distinct physical geographic area around the world (e.g., `ap-south-1` in Mumbai or `eu-central-1` in Frankfurt) where AWS groups multiple isolated data centers.
- **What is an Availability Zone (AZ)?** One or more discrete, physically separated data centers inside an AWS Region with independent power, cooling, and networking, connected by low-latency private fiber links.
- **What is one thing AWS secures?** Security **of** the cloud—physical data centers, host servers, hypervisors, physical networking, and managed service infrastructure.
- **What is one thing you must secure?** Security **in** the cloud—IAM users/roles, MFA, least-privilege policies, data encryption, Security Groups/NACLs, and EC2 guest OS patching.

## Key Takeaways
- **Global Infrastructure:** Deploy across multiple Availability Zones for high availability; use Edge Locations (CloudFront) for low-latency content delivery.
- **Root User Best Practices:** Enable MFA immediately, configure billing alerts on Day 1, and use IAM users or temporary IAM roles (STS/OIDC) instead of Root for daily tasks.
