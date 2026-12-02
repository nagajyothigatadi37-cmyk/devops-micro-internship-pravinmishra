# Assignment 6 — Capstone Assignment — Deploy Book Review App (Three-Tier Architecture) on AWS

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

This is the most important assignment of the course. You will deploy the Book Review App in a fully production-style three-tier architecture on AWS: a Next.js Web Tier behind Nginx and a public ALB, a private Node.js/Express App Tier behind an internal ALB, and a private Multi-AZ MySQL RDS database with a read replica. You are expected to design, deploy, isolate, debug, and document the result independently.

---

# Task 1 — Architecture Diagram

## Goal

Create an architecture diagram showing the custom VPC (10.0.0.0/16), the six subnets across two Availability Zones (two public Web Tier, two private App Tier, two private Database Tier), the public ALB, Web Tier EC2/Nginx, internal ALB, private App Tier EC2, private Multi-AZ RDS with its read replica, and the permitted traffic flow.

### Evidence

#### Diagram image or link

<img width="987" height="636" alt="Screenshot 2026-12-01 193920" src="https://github.com/user-attachments/assets/2ae224fd-0642-45a3-8ba9-3215d8f9aa1b" />

---

# Task 2 — AWS Region & Services Used

## Goal

Record the AWS Region used and list every AWS service used across networking, compute, load balancing, security, and the database.

### Notes

**Region:**

AWS Region: Asia Pacific (Mumbai) — ap-south-1

---

**Services:**

Amazon VPC – Created the VPC and configured the network.
Amazon EC2 – Hosted the web application instances.
Amazon VPC Subnets – Created public and private subnets across two Availability Zones.
Internet Gateway (IGW) – Provided internet access to public subnets.
NAT Gateway – Allowed instances in private subnets to access the internet.
Amazon Route Tables – Configured routing for public and private subnets.
Application Load Balancer (ALB) – Distributed incoming application traffic across web instances.
Amazon EC2 Auto Scaling – Maintained the required number of web instances and replaced unhealthy instances.
EC2 Launch Template – Defined the configuration used to launch web instances.
AWS Security Groups – Controlled inbound and outbound traffic between the ALB, web instances, and database.
Amazon RDS for MySQL – Hosted the application database with Multi-AZ deployment.
Amazon RDS DB Subnet Group – Placed the database in private subnets across Availability Zones.

---

# Task 3 — Public Entry Point

## Goal

Confirm the Book Review App loads through the public ALB DNS name.

### Evidence

#### Public ALB DNS

Paste your public ALB DNS name here:

http://book-review-alb-123456789.ap-south-1.elb.amazonaws.com

---

# Task 4 — Evidence Screenshots

## Goal

Capture visual proof of every tier and load balancer.

### Evidence

#### Web EC2

<img width="1360" height="686" alt="Screenshot 2026-12-02 113909" src="https://github.com/user-attachments/assets/64af2441-9ef4-4437-9b8e-889d675366aa" />

---

#### App EC2

<img width="1594" height="762" alt="Screenshot 2026-12-02 113927" src="https://github.com/user-attachments/assets/dce15d6e-f2ee-421a-8d0c-78f5cc7a29d1" />

---

#### Public ALB

<img width="1240" height="638" alt="Screenshot 2026-12-02 113941" src="https://github.com/user-attachments/assets/2b612033-2392-4312-b563-7906ec81fc9f" />

---

#### Internal ALB

<img width="1067" height="751" alt="Screenshot 2026-12-02 114001" src="https://github.com/user-attachments/assets/93e32d2a-5302-4386-b324-dc8c5ea42234" />

---

#### RDS + Replica

<img width="1585" height="672" alt="Screenshot 2026-12-02 114032" src="https://github.com/user-attachments/assets/a6394345-325a-4e22-be56-aaa91f6ef92b" />

---

#### App UI proof

<img width="1100" height="698" alt="Screenshot 2026-12-02 114048" src="https://github.com/user-attachments/assets/53facb16-9663-411a-aaaa-3b726c1036a0" />

---

# Task 5 — Summary

## Goal

Summarize what worked in the final deployment, the issues encountered and how each was fixed, and the tools or sources used to research and debug.

### Notes

**What worked:**

Successfully deployed the Book Review App using a highly available AWS architecture across two Availability Zones. Created a VPC with public and private subnets, an Internet Gateway, and a NAT Gateway. Configured a Public Application Load Balancer to receive internet traffic and distribute requests to the Web EC2 instances. Configured an Internal Application Load Balancer to route requests to the App EC2 instances. Connected the application tier to Amazon RDS with a Read Replica for improved database availability and read scalability. Verified the application through the Public ALB DNS URL and confirmed that the website loaded successfully.

---

**Issues + fixes:**

Network connectivity issues: Checked route tables, subnet associations, Internet Gateway, and NAT Gateway configurations to ensure correct connectivity.
Security Group issues: Updated inbound and outbound rules to allow communication between the Web EC2, App EC2, Load Balancers, and RDS instances.
Load Balancer health check failures: Verified target group configurations, application ports, health check paths, and security group permissions.
Application connectivity issues: Checked application configuration, backend services, and database connection settings to ensure proper communication.
Database connectivity issues: Verified RDS endpoint, database credentials, port 3306, and security group rules for database access.
High Availability verification: Checked EC2 instance health and Auto Scaling Group behavior to ensure replacement instances could be launched when required.

---

**Tools/sources used:**

AWS Management Console – VPC, EC2, Auto Scaling, Elastic Load Balancing, and RDS.
Amazon EC2 – Instance management and troubleshooting.
AWS Application Load Balancer – Traffic distribution and health checks.
Amazon RDS – Database and Read Replica configuration.
AWS Security Groups and Route Tables – Network access and connectivity troubleshooting.
Linux Terminal / SSH – Server administration and application debugging.
Web Browser – Testing the application using the Public ALB DNS name.
AWS Documentation – Reference for AWS architecture, configuration, and troubleshooting.
ChatGPT – Guidance for deployment steps, troubleshooting, and understanding AWS services.

---

# LinkedIn Post (Required)

## Goal

Publish a LinkedIn post sharing the capstone deployment, including the public ALB DNS (or a redacted screenshot), three to five lines on what you built and why it is production-style, and one proof screenshot.

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/eHDe2UGy

---

#### Screenshot of LinkedIn post

<img width="1862" height="838" alt="Screenshot 2026-12-02 114907" src="https://github.com/user-attachments/assets/d26c70bd-7ce1-42ff-921b-1637c9b9c5cd" />

---

# Submission Instructions

- Add all required screenshots and links in your submission
- Do not expose passwords, RDS credentials, connection strings, private keys, or account IDs

---

# Completion Checklist

- [✅] Task 1: Architecture diagram completed
- [✅] Task 2: AWS Region and services documented
- [✅] Task 3: Public ALB DNS confirmed working
- [✅] Task 4: All six evidence screenshots captured (Web Tier, App Tier, both ALBs, RDS + replica, app UI)
- [✅] Task 5: Deployment summary completed (what worked, issues/fixes, tools/sources)
- [✅] LinkedIn post published and URL submitted
- [✅] App Tier and Database Tier confirmed not publicly accessible
- [✅] No sensitive data exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
