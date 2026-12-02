# Assignment 7 — AI-Assisted AWS Security and Cost Audit

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will build a read-only Bash script that audits the AWS resources you deployed earlier this week — your S3 static site, EC2 instance(s), security groups, RDS database, and EBS volumes — for common security and cost misconfigurations.

You will then connect that script to Claude Code as a reusable `/aws-audit` skill that explains what it found and recommends a fix, without ever making the fix itself.

Finally, you will find a real misconfiguration in your own account, apply the fix yourself, and prove it worked with a second audit run.

---

# Task 1 — Confirm Your AWS Resources and Set Up Your Workspace

## Goal

Confirm your AWS CLI is authenticated and can see the S3 bucket, EC2 instance(s), and RDS instance you built earlier this week, then create a workspace folder for this assignment.

### Evidence

#### Screenshot 1 — Output of `aws s3 ls`, the EC2 instance table, and the RDS instance table (blur the Account ID if visible)

<img width="828" height="352" alt="Screenshot 2026-12-02 115122" src="https://github.com/user-attachments/assets/25509384-a88d-48ea-9e88-96d95717bb24" />

---

#### Screenshot 2 — Output of `pwd` and `find . -maxdepth 4 -type d | sort`

<img width="556" height="125" alt="Screenshot 2026-12-02 115130" src="https://github.com/user-attachments/assets/5245b60b-1566-4ede-9a16-f16f1270bbc5" />

---

### Notes You Must Write (Very Important)

**1. Which resources from this week's earlier assignments did you see in the listings?**

I was able to identify the AWS resources created in my earlier assignments, including the S3 bucket, EC2 instances used for the Web and Application tiers, and Amazon RDS MySQL database. I also checked for the RDS Read Replica. These resources were associated with my AWS deployment in the Mumbai region (ap-south-1).

**2. Why must you confirm your resources exist before writing an audit script against them?**

Confirming that resources exist before writing an audit script is important because it ensures that the script works with the correct AWS resources. It helps avoid errors caused by incorrect resource IDs, missing resources, or wrong AWS regions. It also ensures that the audit collects accurate information about the actual infrastructure instead of making assumptions. This makes troubleshooting easier and improves the reliability of the audit results.

---

# Task 2 — Define Safety Rules in CLAUDE.md

## Goal

Create a `CLAUDE.md` in your workspace that tells Claude the audit script is read-only, that it must never run a command that creates, modifies, or deletes an AWS resource, and that any remediation must be recommended, never executed automatically.

### Evidence

#### Screenshot 3 — `CLAUDE.md` open in VS Code showing all four sections

<img width="1235" height="668" alt="Screenshot 2026-12-02 115409" src="https://github.com/user-attachments/assets/f2daa250-e164-431e-aaa2-64c3677490c2" />

---

### Notes You Must Write (Very Important)

**1. Why should Claude never be given permission to run `revoke-security-group-ingress` itself, even if the fix is obviously correct?**

Claude should never execute revoke-security-group-ingress because it directly modifies AWS Security Group rules and can unintentionally block legitimate network traffic or disrupt application connectivity. Even if the fix appears correct, a human must review and approve the change before execution. This ensures infrastructure remains safe and prevents accidental service disruptions.

**2. Which rule prevents Claude from claiming a finding that the report does not support?**

The evidence-based reporting rule prevents Claude from making unsupported claims. Claude must report only findings backed by actual AWS audit results and available evidence. If information is missing or uncertain, it must clearly mention that instead of making assumptions.

---

# Task 3 — Plan the Audit with Claude Code

## Goal

Ask Claude Code to propose a read-only audit plan covering five checks — S3 public-access settings, security groups open to the whole internet on SSH and MySQL ports, RDS public accessibility, and EBS volume encryption — without creating or editing any file yet.

### Evidence

#### Screenshot 4 — Claude Code showing the five-check plan

<img width="1142" height="593" alt="Screenshot 2026-12-02 115835" src="https://github.com/user-attachments/assets/99871493-ce96-4d72-b0e1-3b377b48279d" />

---

### Notes You Must Write (Very Important)

**1. Which part of this task represents the Gather phase?**

The Gather phase is the process of collecting information about existing AWS resources using read-only AWS CLI commands. In this task, it includes gathering S3 bucket public-access settings, Security Group rules for SSH and MySQL ports, RDS public accessibility, and EBS volume encryption status. This information is collected before analyzing security risks or recommending fixes.

**2. Did every proposed command start with `describe-`, `get-`, or `list-`? Why does that matter?**

Yes, the proposed commands should use read-only AWS CLI operations such as describe-, get-, or list-. This matters because these commands retrieve information without changing AWS resources. They help ensure the audit is safe and does not accidentally create, modify, or delete infrastructure.

---

# Task 4 — Build the AWS Audit Script

## Goal

Write a Bash script that runs the five checks from Task 3 using only read-only AWS CLI calls, writes a PASS/WARN/FAIL report to a file, and exits with a different code depending on the overall result.

Make it executable and confirm it has no syntax errors.

### Evidence

#### Screenshot 5 — Top section of `aws-audit.sh` showing the variables and the checks array

<img width="478" height="369" alt="Screenshot 2026-12-02 120110" src="https://github.com/user-attachments/assets/3647d44f-d7b6-474c-b3ff-f835aeaae555" />

---

#### Screenshot 6 — One check function (for example `check_ssh_open_to_world`) showing the AWS CLI call and conditional

<img width="1664" height="716" alt="Screenshot 2026-12-02 120129" src="https://github.com/user-attachments/assets/c62136f2-4842-47ad-bba9-deca9f41032a" />

---

#### Screenshot 7 — Output of `bash -n scripts/aws-audit.sh` and `ls -l scripts/aws-audit.sh`

<img width="820" height="377" alt="Screenshot 2026-12-02 120155" src="https://github.com/user-attachments/assets/77c6840a-26e5-4e08-b017-6360aa186abd" />

---

### Notes You Must Write (Very Important)

**1. What is stored in the checks array, and how does the loop use it?**

The CHECKS array stores the names of the five AWS audit functions: S3 public access, SSH access, MySQL access, RDS public accessibility, and EBS volume encryption. The for loop iterates through the array and calls each function one by one. This helps organize the audit and ensures that all five security checks are performed systematically.

**2. Why does every AWS CLI call in this script use `--query` and `--output text` instead of parsing raw JSON?**

The --query option filters the AWS response and extracts only the required information, while --output text displays the results in a simple, readable format. This reduces unnecessary data, makes the output easier to understand, and helps identify security issues quickly.

**3. Why does the script use different exit codes for HEALTHY, WARN, and FAIL?**

HEALTHY: No security issues were detected.
WARN: A potential security risk or misconfiguration was found and needs attention.
FAIL: The audit check could not complete because of an error, such as missing permissions or connectivity problems.

---

# Task 5 — Run the Baseline Audit

## Goal

Run the script against your live AWS account and capture the current state before making any changes.

### Evidence

#### Screenshot 8 — Output of `./scripts/aws-audit.sh` showing your Full Name and all five checks

<img width="1012" height="534" alt="Screenshot 2026-12-02 120647" src="https://github.com/user-attachments/assets/30c84b4d-e5f2-43d2-85f4-526f8115de44" />

---

#### Screenshot 9 — Output showing the captured exit code and final summary

<img width="847" height="655" alt="Screenshot 2026-12-02 120703" src="https://github.com/user-attachments/assets/5a7d1f02-4383-4f9a-9d40-e458f017c869" />

---

### Notes You Must Write (Very Important)

**1. What is the overall status of your baseline audit?**

The overall status of my baseline AWS audit is HEALTHY. All five checks were executed successfully, and the AWS account baseline configuration was reviewed.

**2. Did any check return FAIL or WARN? If so, which one, and what evidence did it show?**

No checks returned FAIL or WARN. All five checks passed successfully, indicating that the required AWS configurations met the audit conditions.

**3. If every check passed, what does that tell you about the security posture of your account so far?**

If every check passed, it indicates that my AWS account has a good initial security baseline. The required security configurations are in place, and no major issues were detected by the audit script. However, regular monitoring and security reviews are still necessary to maintain a secure AWS environment.

---

# Task 6 — Build and Run the /aws-audit Skill

## Goal

Turn the script into a Claude Code skill named `/aws-audit` that runs the script, reads the report, and explains every finding along with its estimated cost or security risk — with tool access restricted so it can never modify your AWS account.

### Evidence

#### Screenshot 10 — `SKILL.md` showing the frontmatter, tool restrictions, and safety rules

<img width="1154" height="641" alt="Screenshot 2026-12-02 121030" src="https://github.com/user-attachments/assets/235b7dd8-a00b-484b-bcd4-d0a99f3ac674" />

---

#### Screenshot 11 — `/aws-audit` output showing findings, cost/risk impact, and a recommended remediation command (or a clean report if your baseline passed everything)

<img width="1297" height="714" alt="Screenshot 2026-12-02 121044" src="https://github.com/user-attachments/assets/9a9ac134-1fc5-420b-a6ce-1dcef5e657f9" />

---

### Notes You Must Write (Very Important)

**1. Why does this skill have Bash, Read, and Grep, but not Write?**

The skill has Bash, Read, and Grep permissions because it only needs to execute the AWS audit script and inspect existing files and reports. Write permission is not included to prevent accidental changes to files or AWS configurations. This follows the principle of least privilege and keeps the skill read-only.

**2. What part is performed by Bash, and what part is performed by Claude?**

Bash executes the aws-audit.sh script and runs the AWS CLI commands to collect account information and check the five baseline security conditions. Claude reads the output, interprets the findings, explains security risks and estimated costs, and recommends remediation commands without executing them.

**3. Why is estimating cost/risk impact something the AI adds on top of a plain PASS/FAIL script?**

A plain PASS/FAIL script only identifies whether a check succeeded or failed. AI adds useful context by explaining why a finding matters, what security risks it creates, and what potential AWS costs may be involved. It also provides recommended remediation steps, helping users understand the results and make better decisions.

---

# Task 7 — Fix a Real Finding and Re-Verify

## Goal

Pick one real finding from your baseline report (or deliberately open a security group rule if your baseline was fully clean), apply the fix yourself in a separate terminal — scoped to your own IP address, not the whole internet — then rerun the script to prove the finding is resolved.

### Evidence

#### Screenshot 12 — Output of the `revoke-security-group-ingress` and `authorize-security-group-ingress` commands you ran yourself

<img width="1501" height="503" alt="Screenshot 2026-12-02 121352" src="https://github.com/user-attachments/assets/0bad9216-c5ec-49f5-af3c-c383687a0ef4" />

---

#### Screenshot 13 — Rerun of `./scripts/aws-audit.sh` showing the finding is now PASS

<img width="765" height="771" alt="Screenshot 2026-12-02 121422" src="https://github.com/user-attachments/assets/0228dd67-8fae-4d64-84dd-4e419e2e3a7a" />

---

### Notes You Must Write (Very Important)

**1. Which exact finding did you fix, and what command did you run?**

I fixed the SSH security group finding where port 22 was open to the entire internet (0.0.0.0/0). I revoked the unrestricted SSH rule and added a new inbound rule that allows SSH access only from my public IP address using /32.

**2. Why did you scope the new rule to your own IP address instead of leaving it open to `0.0.0.0/0`?**

I restricted SSH access to my own public IP address to reduce unauthorized access and improve security. Leaving port 22 open to 0.0.0.0/0 would allow connection attempts from anywhere on the internet. Using /32 follows the principle of least privilege.

**3. Did Claude execute the remediation command, or did you? Why does that matter?**

I executed the remediation commands myself in a separate terminal. Claude only analyzed the audit findings and recommended the commands. This matters because the skill is designed to be read-only, preventing AI from making unauthorized changes to my AWS account and ensuring that I remain in control of infrastructure modifications.

**4. Which phase of the Agentic Loop does the Bash script represent? Which phase does Claude's explanation represent? Which phase is you running the fix?**

Observe: The Bash script collects AWS information and checks the security configuration.
Reason: Claude analyzes the audit output, explains the findings, and recommends solutions.
Act: I manually execute the remediation commands to fix the security issue.
Verify: I rerun the audit script to confirm that the finding is resolved.

---

# LinkedIn Post (Required)

## Goal

Create a LinkedIn post including:

- What you built: a read-only AWS audit script and a Claude Code `/aws-audit` skill
- One real finding you caught and fixed in your own account
- What the workflow demonstrated: evidence gathering, AI-assisted cost/risk analysis, human-approved remediation, and reverification
- Screenshot of the finding before the fix
- Screenshot of the same check passing after the fix
- Write 4–6 lines in your own words

Suggested tags:

`#DMIByPravinMishra #AWS #AgenticAI #ClaudeCode #DevOps`

### Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/euRcTBVr

---

#### Screenshot of Published LinkedIn Post

<img width="1865" height="742" alt="Screenshot 2026-12-02 122304" src="https://github.com/user-attachments/assets/607b65a1-c4be-45fc-b6a2-71e6ec3e4ec5" />

---

# Submission Instructions

Complete all tasks in sequence.

Your submission must include:

- All 13 required task screenshots
- Answers to every **Notes You Must Write** question
- `CLAUDE.md`
- `scripts/aws-audit.sh`
- `.claude/skills/aws-audit/SKILL.md`
- `reports/aws-audit-report.txt` baseline report and the reverified report from Task 7
- GitHub folder or repository URL containing the assignment files
- Your Full Name visible in the required outputs
- LinkedIn post URL
- Screenshot of the published LinkedIn post

Submit only a Google Doc link.

Add the GitHub URL inside the Google Doc.

Follow the Assignment Submission Guidelines.

---

# Completion Checklist

- [✅] Task 1: AWS resources confirmed and workspace created (Screenshots 1–2)
- [✅] Task 2: `CLAUDE.md` created with project context and safety rules (Screenshot 3)
- [✅] Task 3: Claude produced a read-only five-check audit plan before any script existed (Screenshot 4)
- [✅] Task 4: `aws-audit.sh` built, executable, and passes `bash -n` (Screenshots 5–7)
- [✅] Task 5: Baseline audit captured and saved with Full Name visible (Screenshots 8–9)
- [✅] Task 6: `/aws-audit` skill loads and runs successfully with no Write permission (Screenshots 10–11)
- [✅] Task 7: A real finding was fixed by you and reverified as PASS (Screenshots 12–13)
- [✅] Skill never executed a remediation command
- [✅] New security group rule is scoped to your own IP, not `0.0.0.0/0`
- [✅] All 13 required task screenshots are included
- [✅] All "Notes You Must Write" questions are answered in your own words
- [✅] No AWS credentials or unblurred account IDs exposed
- [✅] LinkedIn post published and URL submitted
- [✅] GitHub URL included in the Google Doc
- [✅] Google Doc is accessible
- [✅] Link tested in incognito mode

---

# Final Submission

Submit only your Google Doc link.

### Question

Based on the instructions and tasks above, submit your completed document with all required explanations, screenshots, reports, script file, skill file, and GitHub URL.

https://docs.google.com/document/u/0/create?utm_source=chatgpt.com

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
