# Assignment 5 — Deploy a Highly Available Two-Tier Application on AWS (VPC + ALB + ASG + Multi-AZ RDS)

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will design and deploy a highly available two-tier web application on AWS: highly available networking across two Availability Zones, an Application Load Balancer, an Auto Scaling Group for the web tier, and a private Multi-AZ RDS database. You must prove high availability with real failure tests.

---

# Task 1 — Create HA Networking (VPC + 4 Subnets + IGW + NAT + Route Tables)

## Goal

Build a VPC (10.0.0.0/16) with two public and two private subnets across two Availability Zones, an Internet Gateway, a NAT Gateway, and the matching public/private route tables.

### Evidence

#### Screenshot 1 — VPC details showing CIDR 10.0.0.0/16

<img width="1730" height="737" alt="Screenshot 2026-12-01 190728" src="https://github.com/user-attachments/assets/e14b6808-9776-40ca-957c-05887b9e1bd4" />


---

#### Screenshot 2 — Subnets list showing four subnets and their Availability Zones

<img width="1371" height="706" alt="Screenshot 2026-12-01 190812" src="https://github.com/user-attachments/assets/958d1ceb-45bf-4ec8-b62c-05b5b32f27a0" />


---

#### Screenshot 3 — Public route table showing the Internet Gateway route and both public-subnet associations

<img width="1530" height="732" alt="Screenshot 2026-12-01 191120" src="https://github.com/user-attachments/assets/4c08760d-9eb6-4960-b62b-847703e7b2c9" />


---

#### Screenshot 4 — Private route table showing the NAT Gateway route and both private-subnet associations

<img width="1582" height="762" alt="Screenshot 2026-12-01 191136" src="https://github.com/user-attachments/assets/d9682c63-e548-42ff-837d-eeb0d34b94d8" />


---

#### Screenshot 5 — NAT Gateway status showing Available and the Elastic IP

<img width="1331" height="742" alt="Screenshot 2026-12-01 191153" src="https://github.com/user-attachments/assets/468a4507-5a19-4e59-ba47-addb1372b5c3" />

---

# Task 2 — Create Security Groups (ALB, EC2, RDS) with Least Privilege

## Goal

Create `ha-alb-sg` (HTTP public), `ha-web-sg` (HTTP only from `ha-alb-sg`, SSH from your IP), and `ha-db-sg` (database port only from `ha-web-sg`).

### Evidence

#### Screenshot 6 — ALB Security Group inbound rules

<img width="818" height="520" alt="Screenshot 2026-12-01 191852" src="https://github.com/user-attachments/assets/5bde9328-8ef0-4470-9805-129ffd279db4" />

---

#### Screenshot 7 — EC2 Security Group inbound rules showing the ALB Security Group reference and SSH from your IP

<img width="1371" height="717" alt="Screenshot 2026-12-01 191923" src="https://github.com/user-attachments/assets/0146646f-1aff-4409-b8dc-16eb5d0601d5" />


---

#### Screenshot 8 — RDS Security Group inbound rule showing the database port allowed only from the EC2 Security Group

<img width="1627" height="661" alt="Screenshot 2026-12-01 192059" src="https://github.com/user-attachments/assets/ca0cd0ce-4597-4e5f-8707-f6169c5e9e13" />


---

# Task 3 — Deploy Database Tier (RDS Multi-AZ in Private Subnets)

## Goal

Launch a private, Multi-AZ RDS database (MySQL or PostgreSQL) using the private DB Subnet Group and `ha-db-sg`.

### Evidence

#### Screenshot 9 — RDS summary showing Multi-AZ = Yes and Publicly accessible = No

<img width="1308" height="729" alt="Screenshot 2026-12-01 192117" src="https://github.com/user-attachments/assets/5bed7a81-33a3-4d2a-9c96-a5d220972258" />


---

#### Screenshot 10 — RDS connectivity section showing the DB Subnet Group and Security Group

<img width="1323" height="574" alt="Screenshot 2026-12-01 192206" src="https://github.com/user-attachments/assets/709415ce-64b1-47c8-9210-c5ccaf6d3317" />


---

# Task 4 — Build a Launch Template (User Data Installs App + Connects to DB)

## Goal

Create a Launch Template whose user data installs the web-server runtime, deploys the application, configures the database connection, and starts the required services.

### Evidence

#### Screenshot 11 — Launch Template details showing that user data exists, including a visible snippet

<img width="1115" height="612" alt="Screenshot 2026-12-01 192221" src="https://github.com/user-attachments/assets/9ff55f5b-c540-4992-b5e1-2c4d34a03233" />


---

#### Screenshot 12 — A running instance created from the template showing that the application responds on port 80 through a local test or browser using its public IP

<img width="1161" height="448" alt="Screenshot 2026-12-01 192509" src="https://github.com/user-attachments/assets/76390675-5e0c-4b19-afcb-d731c1224aa8" />


---

# Task 5 — Create an Application Load Balancer (ALB) Across 2 Public Subnets

## Goal

Create an internet-facing ALB across both public subnets with an HTTP listener and a healthy instance target group.

### Evidence

#### Screenshot 13 — ALB details showing two public subnets in two Availability Zones

<img width="898" height="698" alt="Screenshot 2026-12-01 192532" src="https://github.com/user-attachments/assets/1c5c37c9-cf7e-4edd-a7d5-f4f3105d6e3c" />


---

#### Screenshot 14 — Target group showing at least one healthy target

<img width="1383" height="793" alt="Screenshot 2026-12-01 192657" src="https://github.com/user-attachments/assets/7eb335fb-d4ec-4068-a9cc-55a5c1aa3420" />

<img width="1064" height="651" alt="Screenshot 2026-12-01 192713" src="https://github.com/user-attachments/assets/50bc093c-6f67-48b6-893b-3f0be04c24fa" />

---

# Task 6 — Create Auto Scaling Group (ASG) in 2 Public Subnets

## Goal

Create an Auto Scaling Group from the Launch Template across both public subnets, with desired capacity 2, minimum 2, and maximum 4, registered to the ALB target group.

### Evidence

#### Screenshot 15 — Auto Scaling Group showing desired, minimum, and maximum capacity and the selected subnet Availability Zones

<img width="1064" height="665" alt="Screenshot 2026-12-01 192826" src="https://github.com/user-attachments/assets/fdd3e4a0-184c-4009-80b5-269167765423" />


---

#### Screenshot 16 — EC2 instances list showing two running instances in different Availability Zones

<img width="1152" height="748" alt="Screenshot 2026-12-01 192840" src="https://github.com/user-attachments/assets/8e6a2676-b65f-43d8-aa7c-445909e684e3" />

<img width="1374" height="656" alt="Screenshot 2026-12-01 192901" src="https://github.com/user-attachments/assets/8eb9d534-df8a-4ade-95ed-c6c09d03b7f0" />

---

# Task 7 — Configure App to Use RDS + Validate Read/Write

## Goal

Confirm the application communicates with the RDS database through the ALB DNS name with at least one read and one write operation.

### Evidence

#### Screenshot 17 — Browser showing the application loaded through the ALB DNS name with the URL visible

<img width="1129" height="422" alt="Screenshot 2026-12-01 193015" src="https://github.com/user-attachments/assets/b5c26e2f-c987-41b5-9c5c-041303b78e38" />


---

#### Screenshot 18 — Proof of a database write through a UI message or database query output

<img width="1011" height="650" alt="Screenshot 2026-12-01 193034" src="https://github.com/user-attachments/assets/fe3a694d-ff56-426f-92df-36d4dc1ce6cb" />


---

# Task 8 — High Availability Tests (Must Do Both)

## Goal

Test A: terminate one web instance and confirm the Auto Scaling Group replaces it automatically without interrupting the ALB.

Test B: simulate an Availability Zone impact (stop, detach, or reduce desired capacity in one AZ) and confirm the application stays available.

### Evidence

#### Screenshot 19 — EC2 showing the terminated instance and the newly launched instance; timestamps are helpful

<img width="1453" height="605" alt="Screenshot 2026-12-01 193128" src="https://github.com/user-attachments/assets/e958ac75-847b-4a50-b294-2215cffcba97" />


---

#### Screenshot 20 — Target group showing healthy targets after replacement

<img width="1246" height="761" alt="Screenshot 2026-12-01 193144" src="https://github.com/user-attachments/assets/205275a0-221b-44a6-bb0f-bcf87cf4a0c5" />


---

#### Screenshot 21 — Evidence that an instance was removed, detached, placed in Standby, or stopped in one Availability Zone

<img width="1720" height="597" alt="Screenshot 2026-12-01 193211" src="https://github.com/user-attachments/assets/c32374cc-997c-4457-b25c-79c11295c336" />


---

#### Screenshot 22 — Browser showing that the ALB DNS endpoint still works during the change

<img width="1267" height="715" alt="Screenshot 2026-12-01 193238" src="https://github.com/user-attachments/assets/c016cc05-b03f-4795-b717-61f07c83fe03" />


---

# Task 9 — Architecture and Test-Results Summary

## Goal

Summarize the VPC/subnet layout, the ALB and Auto Scaling Group setup, the private Multi-AZ RDS setup, and the results of both high-availability tests.

### Evidence

#### Screenshot 23 — A simple architecture diagram, which may be hand-drawn, or an AWS console overview showing the components

<img width="1122" height="751" alt="Screenshot 2026-12-01 193516" src="https://github.com/user-attachments/assets/311086fd-ff6d-4e74-8d12-02dd68d1dbfc" />

<img width="1134" height="733" alt="Screenshot 2026-12-01 193851" src="https://github.com/user-attachments/assets/6bba39f6-f9ba-44b0-a0bf-c141eb351c73" />

---

### Notes

Summarize the VPC and subnets across the two Availability Zones.

Created a VPC with CIDR block 10.0.0.0/16 across two Availability Zones to provide high availability. Created four subnets: two public subnets (10.0.1.0/24 and 10.0.2.0/24) and two private subnets (10.0.11.0/24 and 10.0.12.0/24). Configured an Internet Gateway for public internet access and a NAT Gateway to allow private subnet resources to access the internet securely. Configured separate public and private route tables.

Summarize the ALB and Auto Scaling Group setup.

Created an internet-facing Application Load Balancer named ha-wordpress-alb across both public subnets. Configured the target group ha-wordpress-tg to distribute incoming HTTP traffic on port 80 to the web instances. Created an Auto Scaling Group named ha-wordpress-asg using the launch template ha-wordpress-template. Configured the minimum and desired capacity to 2 and maximum capacity to 4 across two Availability Zones. Enabled Elastic Load Balancing health checks to maintain application availability.

Summarize the private Multi-AZ RDS setup.

Created an Amazon RDS MySQL database named ha-wordpress-db with database name appdb. Configured the private DB subnet group ha-private-db-subnet-group using two private subnets across different Availability Zones. Enabled Multi-AZ deployment for database high availability and automatic failover. Disabled public accessibility and configured the security group ha-db-sg to allow MySQL traffic on port 3306 only from authorized application resources.

Summarize the results of both high-availability tests.

Test A – Instance Failure: Terminated one web server instance to test automatic recovery. The Auto Scaling Group was expected to detect the missing instance and launch a replacement automatically. The Application Load Balancer was expected to continue routing traffic through the remaining healthy instance.

Test B – Standby Instance Test: Placed one web server instance into Standby mode and reduced the desired capacity to 1. Verified whether the remaining instance in the other Availability Zone continued serving application traffic. Restored the desired and minimum capacity to 2 after testing.

Overall: These tests were designed to verify automatic instance recovery, load balancing, and application availability during web-tier failures.

---

# LinkedIn Post (Required)

## Goal

Publish a LinkedIn post about the high-availability build, including the ALB URL (or a redacted screenshot), three to five lines on what you built and how you tested high availability, and one proof screenshot.

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/etu-mksQ

---

#### Screenshot of LinkedIn post

<img width="1465" height="846" alt="Screenshot 2026-12-02 111403" src="https://github.com/user-attachments/assets/c3072c8e-a477-4d8d-9e8d-cfc99310ac56" />


---

# Submission Instructions

- Add all required screenshots in your submission
- Do not expose passwords, connection strings, private keys, or account IDs

---

# Completion Checklist

- [✅] Task 1: VPC, four subnets, IGW, NAT Gateway, and route tables created (Screenshots 1–5)
- [✅] Task 2: Least-privilege ALB, EC2, and RDS security groups created (Screenshots 6–8)
- [✅] Task 3: Private Multi-AZ RDS created (Screenshots 9–10)
- [✅] Task 4: Self-configuring Launch Template created and tested (Screenshots 11–12)
- [✅] Task 5: ALB created across both public subnets (Screenshots 13–14)
- [✅] Task 6: Auto Scaling Group running two instances across two AZs (Screenshots 15–16)
- [✅] Task 7: Application verified through the ALB with a database read and write (Screenshots 17–18)
- [✅] Task 8: Both high-availability tests completed (Screenshots 19–22)
- [✅] Task 9: Architecture and test-results summary completed (Screenshot 23 & Notes)
- [✅] LinkedIn post published and URL submitted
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
