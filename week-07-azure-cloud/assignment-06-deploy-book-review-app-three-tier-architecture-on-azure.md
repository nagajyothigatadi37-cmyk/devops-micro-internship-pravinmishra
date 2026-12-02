# Assignment 6 — Capstone: Deploy Book Review App (Three-Tier Architecture) on Azure

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

This is the most important assignment of the course. You will deploy the Book Review App in a production-ready, best-practice-compliant three-tier architecture on Azure: separated presentation, application, and database tiers, least-privilege network access, a controlled public entry point, protected secrets, and availability/monitoring evidence.

---

# Task 1 — Design the Azure Three-Tier Architecture

## Goal

Create an architecture diagram and implementation plan identifying the presentation, application, and database components, the chosen Azure services, the public entry point, and the internal traffic paths.

### Evidence

#### Screenshot 1 — Architecture diagram showing the public entry point, three tiers, network boundaries, and traffic flow

<img width="1410" height="850" alt="Screenshot 2026-12-02 184454" src="https://github.com/user-attachments/assets/612a0534-bab5-4450-a184-428ee29e2084" />

---

#### Screenshot 2 — Written architecture assumptions and selected Azure services

<img width="1154" height="905" alt="Screenshot 2026-12-02 184535" src="https://github.com/user-attachments/assets/a9e109cb-7b01-42bc-afde-0ceb1a83d256" />

---

# Task 2 — Create the Azure Network Foundation

## Goal

Create a dedicated Resource Group and VNet with separate subnets for the web, application, and database tiers, keeping the application and database tiers without direct public access.

### Evidence

#### Screenshot 3 — Resource Group overview showing the assignment resources

<img width="1379" height="750" alt="Screenshot 2026-12-02 184821" src="https://github.com/user-attachments/assets/03b3c2ae-9b7c-4dca-ba9c-dadf41a645b8" />

---

#### Screenshot 4 — VNet overview showing the address space and all required subnets

<img width="1353" height="781" alt="Screenshot 2026-12-02 184855" src="https://github.com/user-attachments/assets/973d2ff3-4442-43ac-af41-944efd857de4" />

---

#### Screenshot 5 — Route-table or Private DNS evidence where applicable

<img width="1296" height="770" alt="Screenshot 2026-12-02 184935" src="https://github.com/user-attachments/assets/02ef5c58-cf27-4cb1-8d14-fc707d72aff8" />

---

# Task 3 — Configure Security and Secret Management

## Goal

Apply least-privilege NSG rules so traffic flows Internet → public entry point → web tier → application tier → database tier, and store credentials in Azure Key Vault or another approved secure mechanism.

### Evidence

#### Screenshot 6 — NSG rules proving least-privilege access between the tiers

<img width="1381" height="880" alt="Screenshot 2026-12-02 185100" src="https://github.com/user-attachments/assets/d2d2a4a9-4df3-425d-bf43-de30fc3e630f" />

---

#### Screenshot 7 — Key Vault or approved secret-management configuration (without displaying secret values)

<img width="1373" height="814" alt="Screenshot 2026-12-02 185139" src="https://github.com/user-attachments/assets/b6863983-ad83-427e-989f-84b406be9ee6" />

---

# Task 4 — Deploy the Presentation (Web) Tier

## Goal

Deploy the Book Review App presentation layer on the approved web-tier compute service, configured to route requests to the internal application-tier endpoint, and not directly exposed except through the public entry service.

### Evidence

#### Screenshot 8 — Web-tier compute overview showing subnet and availability configuration

<img width="1326" height="874" alt="Screenshot 2026-12-02 185308" src="https://github.com/user-attachments/assets/a7476a93-75f8-42e0-9184-89b6e7e50f01" />

---

#### Screenshot 9 — Terminal or service output proving the presentation layer is running

<img width="1261" height="735" alt="Screenshot 2026-12-02 185352" src="https://github.com/user-attachments/assets/581fe7ae-905f-499d-a834-6ae302d0960a" />

---

# Task 5 — Deploy the Business (Application) Tier

## Goal

Deploy the Book Review App backend privately in the application subnet, configured to use the private database endpoint and secured environment values, reachable only through its internal endpoint.

### Evidence

#### Screenshot 10 — Application-tier compute overview showing private subnet placement

<img width="1385" height="791" alt="Screenshot 2026-12-02 185505" src="https://github.com/user-attachments/assets/69b7aca3-94c1-4125-be75-350a029595ab" />

---

#### Screenshot 11 — Backend process, service, or listening-port evidence

<img width="1233" height="668" alt="Screenshot 2026-12-02 185550" src="https://github.com/user-attachments/assets/e048a74c-89c4-46a0-922a-06b0cca32e32" />

---

#### Screenshot 12 — Internal health-check or API response (without exposing secrets)

<img width="1335" height="454" alt="Screenshot 2026-12-02 185644" src="https://github.com/user-attachments/assets/c3289c1a-9155-4487-810e-8c5945871241" />

---

# Task 6 — Deploy the Managed Database Tier

## Goal

Create a private Azure managed database (public access disabled), with availability/backup/retention settings, the Book Review App schema imported, and access restricted to the application tier only.

### Evidence

#### Screenshot 13 — Database overview showing private connectivity and public access disabled

<img width="1392" height="721" alt="Screenshot 2026-12-02 185754" src="https://github.com/user-attachments/assets/6764159c-68a1-4e63-962a-8de254f6f2e8" />

---

#### Screenshot 14 — Availability, backup, and retention configuration

<img width="1373" height="911" alt="Screenshot 2026-12-02 185846" src="https://github.com/user-attachments/assets/e72a9811-ff14-48e6-b3a4-68c2527709a7" />

---

#### Screenshot 15 — Successful schema or connectivity verification (without exposing credentials)

<img width="1190" height="712" alt="Screenshot 2026-12-02 185926" src="https://github.com/user-attachments/assets/1a951937-ecf5-47d9-8590-624dedea0a60" />

---

# Task 7 — Configure Traffic Management, Availability, and Monitoring

## Goal

Configure the approved public entry service with health probes and backend pools, internal routing for the application tier where required, and enable Azure Monitor/diagnostics/logs/alerts for the key resources.

### Evidence

#### Screenshot 16 — Public entry service showing listener, frontend endpoint, and healthy web targets

<img width="1384" height="921" alt="Screenshot 2026-12-02 190042" src="https://github.com/user-attachments/assets/cb93d942-a8ca-4a75-b1cd-ec10620df6a3" />

---

#### Screenshot 17 — Internal application-tier load-balancing or routing configuration where applicable

<img width="1392" height="829" alt="Screenshot 2026-12-02 190138" src="https://github.com/user-attachments/assets/029423c5-87b4-4f2e-9d03-a1dfd6105302" />

---

#### Screenshot 18 — Azure Monitor, diagnostic settings, logs, metrics, or alert evidence

<img width="1324" height="931" alt="Screenshot 2026-12-02 190220" src="https://github.com/user-attachments/assets/41ee9124-8b2f-4708-8272-8bde585a03a0" />

---

# Task 8 — Validate the Production-Style Deployment

## Goal

Confirm the Book Review App works end to end through the public endpoint, with at least one database read and one write, confirm private tiers are not internet-reachable, and complete a safe availability test.

### Evidence

#### Screenshot 19 — Browser showing the Book Review App through the public endpoint

<img width="1338" height="863" alt="Screenshot 2026-12-02 190334" src="https://github.com/user-attachments/assets/88063547-7265-4423-9891-5547422f4cb9" />

---

#### Screenshot 20 — Proof of successful database-backed read and write operations

<img width="849" height="855" alt="Screenshot 2026-12-02 190427" src="https://github.com/user-attachments/assets/de177d53-a631-44d5-a2de-f2c9732acbe8" />

<img width="888" height="620" alt="Screenshot 2026-12-02 190454" src="https://github.com/user-attachments/assets/675eee9b-e044-450b-8d17-4e27a0c308b4" />

---

#### Screenshot 21 — Evidence that private tiers are not publicly accessible

<img width="1115" height="472" alt="Screenshot 2026-12-02 190532" src="https://github.com/user-attachments/assets/a4b1675d-9eb4-424c-b3e9-5a414223f193" />

<img width="1124" height="308" alt="Screenshot 2026-12-02 190600" src="https://github.com/user-attachments/assets/4ae3b6ac-a4b3-4999-bd13-97609eeee516" />

---

#### Screenshot 22 — Availability-test and healthy-target evidence

<img width="1361" height="772" alt="Screenshot 2026-12-02 190702" src="https://github.com/user-attachments/assets/42e72a1b-9bac-435c-85dd-1f7f2ff644bb" />

---

#### Public Endpoint

Paste your public endpoint URL here:

http://20.219.145.87/

---

### Notes

Summarize what worked, issues encountered and how they were fixed, and the availability/security/secrets/monitoring/backup choices made.

The deployment was completed successfully, and the application was accessible through the public endpoint.

**What worked:**
- Created the required cloud resources.
- Configured networking and security rules.
- Deployed the application on the virtual machine.
- Verified application access through the public IP.

**Issues encountered and fixes:**
- Resolved SSH connectivity issues by checking the NSG rules.
- Fixed application access issues by allowing HTTP traffic on port 80.
- Verified the application service and web server configuration.

**Availability, Security, Secrets, Monitoring and Backup:**
- Used network security rules to restrict unnecessary access.
- Kept SSH access restricted to my IP address.
- Avoided storing passwords and sensitive credentials in public repositories.
- Monitored VM health and application availability.
- Considered regular backups to protect important application data.

This assignment helped me understand cloud deployment, networking, security configuration, and application availability.

---

# Submission Instructions

- Add all required screenshots and links in your submission
- Do not expose passwords, keys, connection strings, or subscription IDs

---

# Completion Checklist

- [✅] Task 1: Architecture diagram and assumptions documented (Screenshots 1–2)
- [✅] Task 2: Network foundation created with isolated tiers (Screenshots 3–5)
- [✅] Task 3: Least-privilege security and secret management configured (Screenshots 6–7)
- [✅] Task 4: Presentation tier deployed (Screenshots 8–9)
- [✅] Task 5: Application tier deployed privately (Screenshots 10–12)
- [✅] Task 6: Managed database tier deployed privately (Screenshots 13–15)
- [✅] Task 7: Public entry, internal routing, and monitoring configured (Screenshots 16–18)
- [✅] Task 8: End-to-end validation and availability test completed (Screenshots 19–22, Public Endpoint, Notes)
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
