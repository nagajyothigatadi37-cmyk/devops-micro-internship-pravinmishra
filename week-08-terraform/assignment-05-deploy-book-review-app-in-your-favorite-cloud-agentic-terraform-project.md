# Capstone Assignment — Deploy the Book Review App Using Terraform and Claude Code Agentic AI

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Student Details

**Full Name:** Gatadi Nagajyothi

**Cloud Platform:** AWS 

**GitHub Repository URL:** https://github.com/nagajyothigatadi37-cmyk/devops-micro-internship-pravinmishra

                           https://github.com/pravinmishraaws/theepicbook
                           
**Public Application URL / Load-Balancer DNS:**  http://54.252.208.227 

---

## Purpose

Deploy the Book Review App using Terraform on AWS or Azure in a secure, highly available, production-style three-tier architecture. Use Claude Code, specialized subagents, Terraform MCP, and validation hooks to support the engineering workflow while keeping all infrastructure-changing operations under human control.

---

# Task 0 — Prepare the Project and Agentic AI Environment

## Goal

Prepare the Book Review App project and configure the provided Claude Code Agentic AI starter kit with project context, specialized subagents, Terraform MCP, validation hooks, and safety guardrails.

## Evidence

### Screenshot 1 — Project `CLAUDE.md`

Add a screenshot of the project `CLAUDE.md` showing the three-tier architecture, security boundaries, Terraform requirements, and human-approval rules.

<img width="1416" height="1010" alt="Screenshot 2026-12-06 182544" src="https://github.com/user-attachments/assets/9b82fa83-4c3c-4ef6-9c8d-4c92f8d6dc73" />

---

### Screenshot 2 — Terraform Engineer Subagent

Add a screenshot showing the Terraform Engineer subagent configuration.

<img width="1517" height="981" alt="Screenshot 2026-12-06 182737" src="https://github.com/user-attachments/assets/e386d67f-036e-4fe5-b452-0d9975abbab9" />

---

### Screenshot 3 — Architecture and Security Reviewer Subagent

Add a screenshot showing the Architecture and Security Reviewer subagent configuration.

<img width="1492" height="985" alt="Screenshot 2026-12-06 182909" src="https://github.com/user-attachments/assets/4cda6883-3763-43ad-ab17-eb0c93f05310" />

---

### Screenshot 4 — Terraform MCP Connection

Add a screenshot showing Terraform MCP connected and available.

<img width="1330" height="940" alt="Screenshot 2026-12-06 183039" src="https://github.com/user-attachments/assets/bce318e6-fccd-4f53-bbae-d85950ff452e" />

---

### Screenshot 5 — Validation Hooks

Add a screenshot showing the configured Claude Code validation hooks.

<img width="1446" height="1012" alt="Screenshot 2026-12-06 183202" src="https://github.com/user-attachments/assets/f3f519f5-cff8-42da-ac75-e9a5cf71d5e5" />

---

# Task 1 — Design the Three-Tier Architecture

## Goal

Design the required secure, highly available three-tier architecture and create an architecture diagram before building the infrastructure.

The diagram must show:

- VPC or VNet
- Availability Zones or equivalent availability locations
- Six subnets
- Internet connectivity
- NAT or outbound design
- Public load balancer
- Web Tier
- Internal load balancer
- Application Tier
- Managed MySQL
- Read replica
- Main traffic flow

## Architecture Diagram

<img width="1918" height="1013" alt="Screenshot 2026-12-06 184153" src="https://github.com/user-attachments/assets/75e0f2f6-6226-49ed-93b1-4b8ea9262172" />

<img width="1277" height="707" alt="Screenshot 2026-12-06 183758" src="https://github.com/user-attachments/assets/30066304-6004-47a9-85c6-139e1ddad4e1" />

---

# Task 2 — Build the Terraform Networking and Security Layers

## Goal

Create the modular Terraform project and implement the network and security layers across the required public and private subnets.

## Evidence

### Screenshot 6 — Modular Terraform Project Structure

Add a screenshot showing the modular Terraform project structure.

<img width="1918" height="1015" alt="Screenshot 2026-12-06 184409" src="https://github.com/user-attachments/assets/cbd5f819-3bcf-40d8-baa8-a217c1f05ce7" />

---

### Screenshot 7 — Six-Subnet Architecture

Add a screenshot showing the six-subnet architecture across two availability locations.

<img width="952" height="642" alt="Screenshot 2026-12-06 184526" src="https://github.com/user-attachments/assets/b20b23e3-a3e3-478d-8587-66b545f0273c" />

<img width="1283" height="832" alt="Screenshot 2026-12-06 184635" src="https://github.com/user-attachments/assets/65119d6c-601b-4142-a97d-a62460483cbc" />

---

### Screenshot 8 — Public and Private Tier Separation

Add a screenshot showing the public and private tier separation, including routing and security boundaries.

<img width="977" height="652" alt="Screenshot 2026-12-06 185033" src="https://github.com/user-attachments/assets/99576d21-b31d-40b5-889e-4cb33950725a" />

---

# Task 3 — Build the Load-Balancing and Compute Layers

## Goal

Deploy the public and internal load balancers and the Web and Application compute resources required by the Book Review App.

## Evidence

### Screenshot 9 — Web and Application Compute

Add a screenshot showing the Web and Application compute resources in their required subnets.

<img width="963" height="647" alt="Screenshot 2026-12-06 185337" src="https://github.com/user-attachments/assets/64f9a24f-0f2a-40e1-806b-b1ec053d7878" />

---

### Screenshot 10 — Public Load Balancer

Add a screenshot showing the internet-facing public load balancer.

<img width="946" height="647" alt="Screenshot 2026-12-06 185449" src="https://github.com/user-attachments/assets/16f51bf1-beeb-4d72-9ff4-f020257ef6f2" />

---

### Screenshot 11 — Internal Load Balancer

Add a screenshot showing the private internal load balancer.

<img width="966" height="647" alt="Screenshot 2026-12-06 185559" src="https://github.com/user-attachments/assets/9cb83ac5-8f77-4f4a-a30d-64a0dbde021d" />

---

### Screenshot 12 — Healthy Targets

Add a screenshot showing healthy target groups or backend pools.

<img width="987" height="461" alt="Screenshot 2026-12-06 185831" src="https://github.com/user-attachments/assets/6021cf31-6627-4ce7-a418-2045abdc1afd" />

---

# Task 4 — Build the Managed MySQL Database Layer

## Goal

Deploy a private, highly available managed MySQL database with a read replica and restrict database connectivity to the Application Tier.

## Evidence

### Screenshot 13 — Managed MySQL Database

Add a screenshot showing the managed MySQL database deployment.

<img width="957" height="582" alt="Screenshot 2026-12-06 190032" src="https://github.com/user-attachments/assets/3fe5ec2b-a393-4381-998f-01008f520b5d" />

---

### Screenshot 14 — High Availability

Add a screenshot showing the Multi-AZ or high-availability configuration.

<img width="966" height="605" alt="Screenshot 2026-12-06 190230" src="https://github.com/user-attachments/assets/bdf2cfb8-934d-4b68-a212-62004cf8c8da" />

---

### Screenshot 15 — Read Replica

Add a screenshot showing the read replica configuration.

<img width="922" height="562" alt="Screenshot 2026-12-06 190323" src="https://github.com/user-attachments/assets/a987c30b-6ca6-48a7-8936-3a81e28bd29d" />

---

### Screenshot 16 — Private Database Access

Add a screenshot showing that the database is private and accepts MySQL traffic only from the Application Tier.

<img width="920" height="527" alt="Screenshot 2026-12-06 190417" src="https://github.com/user-attachments/assets/dc3d5a06-94da-4d6e-baff-76024e245f73" />

---

# Task 5 — Validate, Review, and Apply the Terraform Configuration

## Goal

Validate the Terraform configuration, review the execution plan using both Agentic AI and human judgment, and apply the infrastructure changes only after all required checks pass.

## Evidence

### Screenshot 17 — Terraform Validation

Add a screenshot showing successful `terraform validate` output.

<img width="980" height="93" alt="Screenshot 2026-12-06 125222" src="https://github.com/user-attachments/assets/7cfc9f16-5598-4220-9375-bedb824987ef" />

---

### Screenshot 18 — Terraform Plan

Add a screenshot showing the Terraform plan output.

<img width="966" height="166" alt="Screenshot 2026-12-06 125233" src="https://github.com/user-attachments/assets/74a9f97a-2c59-47ee-ada9-d77b35bbc6b7" />

---

### Screenshot 19 — Terraform Apply

Add a screenshot showing successful `terraform apply` completion.

<img width="975" height="240" alt="Screenshot 2026-12-06 125243" src="https://github.com/user-attachments/assets/217c128c-911e-4785-b8f3-57b1c52e7a5c" />

---

# Task 6 — Deploy and Configure the Book Review Application

## Goal

Deploy and configure the Book Review App across the Web, Application, and Database tiers and verify the complete application functionality.

## Evidence

### Screenshot 20 — Homepage

Add a screenshot showing the Book Review App homepage through the public endpoint.

<img width="972" height="577" alt="Screenshot 2026-12-06 190633" src="https://github.com/user-attachments/assets/ddeae3a8-c96c-4769-811e-cc3c3ed587be" />

---

### Screenshot 21 — Login or Authentication

Add a screenshot showing successful login or authentication.

<img width="906" height="482" alt="Screenshot 2026-12-06 190712" src="https://github.com/user-attachments/assets/08c2e705-a118-46cf-9f0f-29bf0dc611be" />

---

### Screenshot 22 — Book Data

Add a screenshot showing the book listing or book details.

<img width="1115" height="640" alt="Screenshot 2026-12-06 190802" src="https://github.com/user-attachments/assets/27195d10-ff11-4d8f-b4d8-7a55addb96e5" />

---

### Screenshot 23 — Review Functionality

Add a screenshot showing the review functionality working successfully.

<img width="877" height="508" alt="Screenshot 2026-12-06 190854" src="https://github.com/user-attachments/assets/aa9853af-871b-4ca9-9b02-500e4f860906" />

---

### Screenshot 24 — Backend or API Evidence

Add a screenshot showing that the backend or API is working successfully.

<img width="1027" height="552" alt="Screenshot 2026-12-06 190937" src="https://github.com/user-attachments/assets/cda21e20-7c23-4971-a66d-27f9cedf2ceb" />

---

### Screenshot 25 — Database Reads and Writes

Add a screenshot showing successful database reads and writes.

<img width="936" height="525" alt="Screenshot 2026-12-06 191004" src="https://github.com/user-attachments/assets/b81327c5-80bf-443c-bb35-5049000b8c82" />


## Public Application URL

**Public Application URL / DNS:** http://54.252.208.227 

---

# Task 7 — Demonstrate the Agentic AI Workflow

## Goal

Demonstrate how Claude Code assisted with Terraform generation, architecture and security review, and evidence-based troubleshooting while infrastructure-changing decisions remained under human control.

You do not need to submit your complete Claude Code conversation history. Include only focused evidence.

## Evidence

### Screenshot 26 — AI-Assisted Terraform Generation

Add a screenshot showing one useful example of AI-assisted Terraform generation or improvement.

<img width="928" height="490" alt="Screenshot 2026-12-06 191149" src="https://github.com/user-attachments/assets/d40394e7-dd40-4e9b-b66e-2878f9668916" />

---

### Screenshot 27 — Architecture or Security Review

Add a screenshot showing one structured architecture or security review result.

<img width="1032" height="568" alt="Screenshot 2026-12-06 191220" src="https://github.com/user-attachments/assets/4e17ab61-cbb7-40b8-9e04-29c201f230ce" />

---

### Screenshot 28 — AI-Assisted Troubleshooting

Add a screenshot showing one AI-assisted troubleshooting interaction based on collected evidence.

<img width="926" height="417" alt="Screenshot 2026-12-06 191311" src="https://github.com/user-attachments/assets/ea912fbf-18ff-472e-9b31-03c17393b85b" />

---

# Task 8 — Complete the Final Architecture Review

## Goal

Review the completed infrastructure against the original capstone requirements and resolve significant architecture, security, reliability, and cost issues.

Confirm that the final review covers:

- Tier separation
- Availability
- Public exposure
- Routing
- Security rules
- Load balancing
- Database privacy
- Secrets
- Terraform quality
- Module structure
- Reliability
- Obvious cost risks

Use Screenshot 27 as the focused evidence for the structured architecture or security review.

<img width="1267" height="722" alt="Screenshot 2026-12-06 191515" src="https://github.com/user-attachments/assets/d9818ed5-9854-497c-b1e8-aef3e43dd758" />

---

# Task 9 — Answer the Reflection Questions

## Goal

Reflect on the architecture, Terraform implementation, and Agentic AI workflow. Answer each question briefly in your own words.

## Architecture

### 1. Why did you separate the Web, Application, and Database tiers?

The three tiers are separated to improve security, scalability, and maintainability. The Web Tier handles incoming user requests, the Application Tier processes business logic, and the Database Tier stores application data. This separation ensures that each tier performs its own responsibility independently and makes the architecture easier to manage and scale.

### 2. Why is the Application Tier private?

The Application Tier is placed in private subnets to prevent direct access from the internet. It receives requests only from the Web Tier through controlled security group rules. This reduces the attack surface and protects application code and services from unauthorized access.

### 3. Why is MySQL private?

MySQL is placed in private subnets because databases contain sensitive application information. Keeping it private prevents direct public internet access. Only authorized application servers can connect to the database through restricted security group rules, improving data security.

### 4. Why are multiple Availability Zones used?

Multiple Availability Zones are used to achieve high availability and fault tolerance. If one Availability Zone experiences a failure, resources in another Availability Zone can continue serving users. This reduces downtime and improves application reliability.

### 5. What is the difference between Multi-AZ/high availability and a read replica?

Multi-AZ / High Availability:
- Maintains a standby database in another Availability Zone.
- Provides automatic failover if the primary database becomes unavailable.
- Mainly improves availability and disaster recovery.
- The standby database is not normally used for read traffic.
Read Replica:
- Creates a copy of the primary database for read operations.
- Helps distribute read traffic and improve database performance.
- Can be used to scale read-heavy applications.
- Does not provide the same automatic failover functionality as a Multi-AZ standby by default.
Conclusion: Multi-AZ is mainly used for high availability, while Read Replicas are mainly used to improve read performance and scalability.

## Terraform

### 6. How did you divide your Terraform into modules?

I divided the Terraform configuration into separate reusable modules based on infrastructure responsibilities. The modules included the VPC module for networking, Web Tier module for public-facing resources, Application Tier module for private application servers, and Database module for the private MySQL RDS instance. This modular structure makes the code organized, reusable, and easier to maintain.

### 7. How do the modules communicate through variables and outputs?

Terraform modules communicate using input variables and outputs. Variables pass required information such as VPC IDs, subnet IDs, security group IDs, and configuration values into modules. Outputs return important resource details from one module to another. This allows modules to work together without duplicating resource configurations.

### 8. What did you specifically check in `terraform plan`?

I checked the terraform plan output to verify which AWS resources would be created, modified, or destroyed. I also checked the VPC, public and private subnets, security groups, EC2 instances, and RDS configuration. I verified that the database was private, resources were deployed across multiple Availability Zones, and no unexpected changes or resource deletions were planned before applying.

## Agentic AI

### 9. What was the purpose of `CLAUDE.md`?

CLAUDE.md provided project-specific instructions and guidelines to Claude Code. It explained the project architecture, Terraform module structure, naming conventions, AWS requirements, security rules, and deployment workflow. It helped the AI understand the project context and generate consistent Terraform configurations while following the required guidelines.

### 10. What work did the Terraform Engineer subagent perform?

The Terraform Engineer subagent helped design and organize the Terraform infrastructure into reusable modules. It assisted in creating Terraform resources, defining input variables and outputs, configuring networking, EC2 instances, security groups, and the private MySQL RDS database. It also helped review the Terraform configuration and identify potential issues before deployment.

### 11. What did the Architecture and Security Reviewer identify?

The Architecture and Security Reviewer examined the Terraform configuration to identify security risks and architectural issues. It checked whether the Web, Application, and Database tiers were properly separated, whether private resources were protected from public internet access, whether security group rules were restrictive, and whether resources were distributed across multiple Availability Zones. It also suggested improvements to follow AWS security best practices.

### 12. Why did you use Terraform MCP instead of relying only on Claude's existing Terraform knowledge?

I used Terraform MCP to provide Claude with more accurate, structured, and up-to-date Terraform information. It helped validate Terraform configurations, understand resource arguments, identify deprecated or incorrect attributes, and follow official Terraform documentation. This reduced the chances of configuration errors compared with relying only on the AI model's existing knowledge.

### 13. What was the purpose of your validation hooks?

Validation hooks were used to automatically check Terraform files before execution. They helped identify formatting problems, syntax errors, and configuration issues early. They also encouraged consistent coding practices and prevented invalid configurations from progressing to deployment.

### 14. Describe one real issue Claude helped you troubleshoot.

One issue I faced was an incorrect reference to a subnet ID between Terraform modules. Claude helped me trace the issue by checking the module variables and outputs. I corrected the output reference and passed the correct subnet ID to the dependent module. After making the correction, I ran terraform validate and terraform plan again to confirm that the configuration was working correctly.

### 15. Describe one recommendation you reviewed, modified, or rejected instead of accepting blindly.

Claude recommended allowing broader inbound access to simplify connectivity between infrastructure components. Instead of accepting it blindly, I reviewed the security requirements and modified the security group rules to allow traffic only from the required source security groups and ports. This followed the principle of least privilege and improved the security of the infrastructure.

---

# Task 10 — Publish the Mandatory LinkedIn Post

## Goal

Publish a LinkedIn post describing the capstone, the technical work completed, the Agentic AI workflow, and the lessons learned.

Write the post in your own words, include at least one project image or other proof, and ensure that it can be viewed by the submission reviewer.

## LinkedIn Post URL

**LinkedIn Post URL:** Add your LinkedIn post URL here

---

# Submission Instructions

- Complete Tasks 0–10 in sequence.
- Include all Screenshots 1–28 exactly as specified.
- Ensure that your full name is visible in the required screenshots.
- Include the selected cloud platform.
- Include the completed architecture diagram.
- Include the modular Terraform project structure.
- Include the working public application URL or public load-balancer DNS.
- Include all required Agentic AI workflow evidence.
- Answer all 15 reflection questions briefly in your own words.
- Include the published LinkedIn post URL.
- Do not expose cloud credentials, database passwords, SSH private keys, JWT secrets, access tokens, account IDs, Terraform state containing sensitive values, or other confidential information.
- Review all screenshots and project files carefully before submitting through GitHub.

---

# Completion Checklist

- [✅] Selected AWS or Azure
- [✅] Added and reviewed the Agentic AI starter files
- [✅] Configured `CLAUDE.md`
- [✅] Configured the Terraform Engineer subagent
- [✅] Configured the Architecture and Security Reviewer subagent
- [✅] Connected Terraform MCP
- [✅] Configured validation hooks and safety guardrails
- [✅] Created the architecture diagram
- [✅] Created the six-subnet design
- [✅] Configured public Web Tier routing
- [✅] Kept the Application Tier private
- [✅] Kept the Database Tier private
- [✅] Configured tier-specific Security Groups or NSGs
- [✅] Restricted backend port `3001`
- [✅] Restricted MySQL port `3306` to the Application Tier
- [✅] Created the public load balancer
- [✅] Created the internal load balancer
- [✅] Configured listeners and health checks
- [✅] Deployed the Web Tier compute resources
- [✅] Deployed the private Application Tier compute resources
- [✅] Provisioned private managed MySQL
- [✅] Configured Multi-AZ or high availability
- [✅] Configured a read replica
- [✅] Created the modular Terraform project
- [✅] Used variables, outputs, and module dependencies
- [✅] Used current Terraform documentation through MCP
- [✅] Used hooks for deterministic validation
- [✅] Completed `terraform fmt`
- [✅] Completed `terraform validate`
- [✅] Reviewed `terraform plan`
- [✅] Completed the Terraform Engineer review
- [✅] Completed the Architecture and Security review
- [✅] Applied the infrastructure only after human approval
- [✅] Deployed and configured the backend
- [✅] Deployed and configured the frontend
- [✅] Configured Nginx where required
- [✅] Configured the internal backend endpoint
- [✅] Configured the public frontend endpoint
- [✅] Verified the homepage
- [✅] Verified login or authentication
- [✅] Verified book data
- [✅] Verified review functionality
- [✅] Verified the backend API
- [✅] Verified database reads and writes
- [✅] Verified healthy load-balancer targets
- [✅] Included AI-assisted Terraform generation evidence
- [✅] Included one architecture or security review
- [✅] Included one AI-assisted troubleshooting example
- [✅] Completed the final architecture review
- [✅] Answered all 15 reflection questions
- [✅] Published the mandatory LinkedIn post
- [✅] Added the LinkedIn post URL
- [✅] Captured all 28 required screenshots
- [✅] Confirmed that my full name is visible in the required screenshots
- [✅] Checked that no secrets or sensitive information are exposed

---

## About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory), focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations through hands-on experience.

---

## Resources

- Book Review App Repository: [https://github.com/pravinmishraaws/book-review-app](https://github.com/pravinmishraaws/book-review-app)
- DMI Official Website: [https://dmi.pravinmishra.com](https://dmi.pravinmishra.com)
- University: [https://university.pravinmishra.com](https://university.pravinmishra.com)
- Discord Community: [https://discord.pravinmishra.com](https://discord.pravinmishra.com)
- Blog: [https://dmi.pravinmishra.com/blog](https://dmi.pravinmishra.com/blog)
- YouTube Playlist: [https://www.youtube.com/playlist?list=PLFeSNDtI4Cho](https://www.youtube.com/playlist?list=PLFeSNDtI4Cho)
- Pravin Mishra on LinkedIn: [https://www.linkedin.com/in/pravin-mishra-aws-trainer/](https://www.linkedin.com/in/pravin-mishra-aws-trainer/)
- CloudAdvisory on LinkedIn: [https://www.linkedin.com/company/thecloudadvisory/](https://www.linkedin.com/company/thecloudadvisory/)

---

*This submission is part of the DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
