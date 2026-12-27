# Assignment 6 — AI-Assisted Ansible Change Risk Review

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will build an AI-assisted Ansible risk-review workflow using `ansible-playbook --check --diff`, Bash scripting, and Claude Code.

You will review possible server changes before applying them, classify risky tasks, and keep the final apply decision under human control.

---

# Task 1 — Confirm EpicBook Connectivity and Create the Workspace

## Goal

Confirm that your previous EpicBook Ansible project is working before creating the risk-review automation.

### Evidence

#### Screenshot 1 — Output of `ansible web -i inventory.ini -m ping`

<img width="1520" height="551" alt="image" src="https://github.com/user-attachments/assets/83f34ae6-0051-4e28-a7e6-8675a787356b" />

---

#### Screenshot 2 — Output of `ansible-playbook -i inventory.ini site.yml --syntax-check`

<img width="1548" height="212" alt="image" src="https://github.com/user-attachments/assets/fc08036b-80d8-4aa9-ba1a-e5b8abdf1e98" />

---

#### Screenshot 3 — Output of `pwd` and `find . -maxdepth 4 -type d | sort`

<img width="700" height="797" alt="image" src="https://github.com/user-attachments/assets/9126b908-8d02-4004-a723-403a7e5d8a16" />

---

### Notes

Answer the following in your own words:

**1. What proves that Ansible can reach your EpicBook VM?**

A successful Ansible ping response showing "ping": "pong" with unreachable=0 proves that Ansible can connect to the EpicBook VM.
ansible -i inventory.ini web -m ping

---

**2. Why should you confirm playbook syntax before building a risk-review script?**

Confirming playbook syntax ensures that the Ansible playbook is valid and free from YAML or configuration errors. This helps the risk-review script analyze the correct playbook output and avoids misleading risk reports.
ansible-playbook -i inventory.ini site.yml --syntax-check

---

# Task 2 — Create Project Context and Safety Rules in CLAUDE.md

## Goal

Create a `CLAUDE.md` file that tells Claude Code how this project must behave.

### Evidence

#### Screenshot 4 — `CLAUDE.md` open in VS Code or terminal showing the safety rules

<img width="1555" height="861" alt="image" src="https://github.com/user-attachments/assets/bcb8135f-c841-47a5-bdeb-d98a91c2da0e" />

---

### Notes

Answer the following in your own words:

**1. Why should Claude Code have project-specific safety rules?**

Project-specific safety rules help Claude Code understand the project's requirements, security policies, and restrictions. They prevent unsafe actions and reduce the risk of accidental changes to infrastructure.

---

**2. Why should the human run the real Ansible playbook manually?**

A human should run the real Ansible playbook manually to review the proposed changes, confirm they are safe, and maintain control over infrastructure modifications.

---

**3. Which rule prevents Claude Code from applying changes automatically?**

The No Automatic Execution rule prevents Claude Code from applying Ansible playbooks or making infrastructure changes without explicit human approval.

---

# Task 3 — Ask Claude Code to Plan the Risk Review

## Goal

Use Claude Code to produce a read-only plan before writing the Bash script.

### Evidence

#### Screenshot 5 — Claude Code showing the four-category risk-classification plan

<img width="1348" height="610" alt="image" src="https://github.com/user-attachments/assets/9bc0eb49-4b76-4b33-9e59-e2d90d35b01d" />

---

### Notes

Answer the following in your own words:

**1. Which part of this task represents the Gather phase?**

The Bash script represents the Gather phase because it collects Ansible output, system information, and task details to generate a risk assessment report.

---

**2. Which part represents the Analyze phase?**

Claude Code represents the Analyze phase because it reads the collected evidence, identifies potential risks, and explains the possible impact without applying changes.

---

**3. How did you verify Claude Code did not create or edit files?**

I verified that Claude Code did not create or edit files by checking the skill permissions and reviewing the Git status using:
git status --short

---

# Task 4 — Build the Ansible Risk Review Script

## Goal

Create a Bash script that runs an Ansible dry run and classifies risky changes.

### Evidence

#### Screenshot 6 — Top section of `ansible-check-review.sh` showing `full_name`, `playbook_path`, `inventory_path`, and the `checks` array

<img width="1058" height="617" alt="image" src="https://github.com/user-attachments/assets/80b81ffb-510f-4bb7-91de-93efee5c945c" />

---

#### Screenshot 7 — Middle section showing `extract_changed_tasks` and `check_tasks_matching_pattern`

<img width="1186" height="641" alt="image" src="https://github.com/user-attachments/assets/402f7aa8-14d1-4a58-b6b7-a0dc8c36f6c2" />

---

#### Screenshot 8 — Bottom section showing the loop, summary, and exit behavior

<img width="1277" height="728" alt="image" src="https://github.com/user-attachments/assets/610b39cd-bc2d-4dcf-91fc-9568f37528ce" />

---

#### Screenshot 9 — Output of `bash -n ansible-check-review.sh` and `ls -l ansible-check-review.sh`

<img width="1422" height="262" alt="image" src="https://github.com/user-attachments/assets/4a10c0c2-fa5c-4024-8181-c4726f40f580" />

---

### Notes

Answer the following in your own words:

**1. What is stored in the `changed_tasks` array?**

The changed_tasks array stores details of Ansible tasks that are expected to make changes to the managed server, including their task names and results.

---

**2. Which function finds changed tasks from the Ansible output?**

The find_changed_tasks() function identifies tasks marked as changed in the Ansible output.

---

**3. Why does the script use `--check --diff`?**

The --check option runs Ansible in dry-run mode to predict changes without applying them. The --diff option displays the differences that would be made to files, helping identify potential changes before execution.

---

**4. Why does the script use different exit codes for healthy, warning, and failed results?**

Different exit codes make it easier to identify the result of the risk assessment. They help users and automation tools distinguish between a healthy run, a run with potential risks, and a failed execution.

---

# Task 5 — Run the Baseline Dry-Run Review

## Goal

Run the script against your current EpicBook playbook and confirm the baseline risk status.

### Evidence

#### Screenshot 10 — Output of `./ansible-check-review.sh`

<img width="1407" height="252" alt="image" src="https://github.com/user-attachments/assets/29e4f66f-56c7-4740-a1c6-97989de23100" />

---

#### Screenshot 11 — Output of `echo "Captured Exit Code: $script_exit_code"` and `cat reports/ansible-risk-report.txt`

<img width="1366" height="270" alt="image" src="https://github.com/user-attachments/assets/192f1dad-4567-4132-bd45-93f72cadab7a" />

---

### Notes

Answer the following in your own words:

**1. What was the overall status of your baseline run?**

The overall status of my baseline run was Successful. The script completed its checks and generated the risk assessment report without errors.

---

**2. Did any tasks report `changed`?**

No. The baseline run did not report any tasks as changed, indicating that no system modifications were detected.

---

**3. Were any changed tasks flagged as risky?**

No. Since no tasks reported changed, there were no changed tasks flagged as risky.

---

**4. What does the script exit code mean?**

The script exit code indicates whether the execution completed successfully or encountered an error. An exit code of 0 means success, while a non-zero exit code indicates a failure or problem.

---

# Task 6 — Create and Run the Claude Code Skill

## Goal

Turn the Bash script into a reusable Claude Code skill called `/ansible-risk-review`.

### Evidence

#### Screenshot 12 — `SKILL.md` showing the frontmatter, allowed tools, and safety rules

<img width="950" height="817" alt="image" src="https://github.com/user-attachments/assets/b1a42867-f467-41fb-b4a8-bb8e9fe5ed40" />

---

#### Screenshot 13 — Claude Code output after running `/ansible-risk-review`

<img width="957" height="577" alt="image" src="https://github.com/user-attachments/assets/c1c322c0-0e61-4537-9627-e971d8bf7fe9" />

---

### Notes

Answer the following in your own words:

**1. Why does this skill allow `Bash`, `Read`, and `Grep`?**

These tools allow Claude Code to inspect the system, read Ansible playbooks, search configuration files, and collect evidence without modifying anything.

---

**2. Why does this skill not allow file editing?**

File editing is not allowed because the skill is designed only for read-only risk analysis. This prevents accidental changes to important configuration files and infrastructure.

---

**3. What part is handled by Bash?**

Bash executes commands to collect system information, inspect Ansible configuration, check services, and generate a risk report.

---

**4. What part is handled by Claude Code?**

Claude Code analyzes the collected evidence, identifies potential risks, explains possible impacts, and provides recommendations without applying changes.

---

**5. Why is this better than asking Claude Code if the playbook is safe without giving it evidence?**

It is better because Bash provides actual system information and configuration evidence. Claude Code can make a more accurate, evidence-based risk assessment instead of guessing or making assumptions.

---

# Task 7 — Introduce a Controlled Risky Change and Let the Skill Catch It

## Goal

Add a small controlled risky change in your lab playbook and confirm the script and Claude Code catch it before applying.

### Evidence

#### Screenshot 14 — The added risky task inside the role file

<img width="847" height="532" alt="image" src="https://github.com/user-attachments/assets/7e5d88c6-51bc-44a8-88a2-bb5702dd7b0f" />

---

#### Screenshot 15 — Output of `./ansible-check-review.sh`

<img width="1426" height="447" alt="image" src="https://github.com/user-attachments/assets/00c74fb7-5839-4697-8b6d-7094a619dd31" />

---

#### Screenshot 16 — Claude Code `/ansible-risk-review` output showing the risky finding

<img width="713" height="668" alt="image" src="https://github.com/user-attachments/assets/8083f92f-47ed-4384-a251-21d854343ebe" />

---

#### Screenshot 17 — Output of `cat reports/risky-change-report.txt`

<img width="1413" height="406" alt="image" src="https://github.com/user-attachments/assets/a6656744-fcaf-43f6-9e4a-277d04b9425c" />

---

### Notes

Answer the following in your own words:

**1. Which risk category did the added task fall into?**

The added task fell into the Medium Risk category because it involved changing the system configuration and could affect the running application.

---

**2. What evidence proves the task would change something?**

The Ansible task used a configuration-changing module, such as copy, template, or service, which showed that it could modify the VM's state.

---

**3. Did Claude Code apply the playbook?**

No. Claude Code only analyzed the Ansible playbook and generated a risk report. It did not apply the changes.

---

**4. Why is it important that Claude Code only analyzed the risk?**

It is important because human approval is required before making changes to infrastructure. Risk analysis helps identify possible problems and prevents accidental changes or service downtime.

---

**5. Which phase of the Agentic Loop is represented by the Bash report?**

The Bash report represents the Observation and Analysis phase of the Agentic Loop because it collects system information and analyzes potential risks before taking action.

---

# Task 8 — Apply as the Human, Verify, and Write the Change Summary

## Goal

Review the risky-change report, apply the playbook manually as the human operator, and verify the result.

### Evidence

#### Screenshot 18 — Output of the real playbook run showing the final recap with `failed=0`

<img width="1427" height="636" alt="image" src="https://github.com/user-attachments/assets/e9b9b222-0088-4e33-98ba-275f95907740" />

---

#### Screenshot 19 — Output of `ansible web -i inventory.ini -m ping`

<img width="1357" height="367" alt="image" src="https://github.com/user-attachments/assets/dbdff9f0-5466-4de7-b0b3-84da70810d1d" />

---

#### Screenshot 20 — Second `/ansible-risk-review` output after applying the change

<img width="916" height="622" alt="image" src="https://github.com/user-attachments/assets/722e4464-c77d-493f-829b-41ababaaf8b1" />

---

#### Screenshot 21 — Output of `ls -lah reports`

<img width="1436" height="377" alt="image" src="https://github.com/user-attachments/assets/c6a71f58-ccd2-4a1a-8db3-3720bd5467e8" />

---

#### Screenshot 22 — `change-summary.md` showing all required sections and your Full Name

<img width="1391" height="803" alt="image" src="https://github.com/user-attachments/assets/8a1d4d53-0807-470e-892e-35b8b6b0d42e" />

---

### Notes

Answer the following in your own words:

**1. What command did you run to apply the change for real?**

ansible-playbook -i inventory.ini site.yml

---

**2. Who made the final decision to apply the playbook?**

I made the final decision to apply the playbook after reviewing the proposed changes and confirming that they were safe to execute.

---

**3. What evidence proves the VM is still reachable?**

Successful SSH access to the VM and a successful Ansible ping command prove that the VM is still reachable.
ansible -i inventory.ini web -m ping

---

**4. Why should the risk review be run again after applying?**

The risk review should be run again after applying to verify the actual system state, identify unexpected changes, and confirm that the deployment completed safely.

---

**5. What could go wrong if an AI agent applied Ansible changes automatically?**

An AI agent could apply incorrect configurations, modify important files, stop services, expose sensitive information, or cause application downtime. Human review and approval are important before applying infrastructure changes.

---

# LinkedIn Post Required

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/dtB-Tfq5

---

#### Screenshot — Published LinkedIn post

<img width="911" height="910" alt="Screenshot 2026-12-27 141619" src="https://github.com/user-attachments/assets/f43a11bf-39d1-4625-9b4b-339c765b1496" />

---

# Required Files

Confirm that the following files are included in your GitHub repository or assignment folder:

- [✅] `CLAUDE.md`
- [✅] `ansible-check-review.sh`
- [✅] `.claude/skills/ansible-risk-review/SKILL.md`
- [✅] `reports/risky-change-report.txt`
- [✅] `reports/post-apply-report.txt`
- [✅] `change-summary.md`

---

# Submission Instructions

- Add all required screenshots in your submission.
- Full Name must be visible in required screenshots and reports.
- All required notes must be answered clearly.
- Do not expose SSH private keys, passwords, cloud credentials, database credentials, or secret environment variables.
- Add your GitHub repository or folder URL inside this document.
- Submit only your Google Doc link.

---

# Completion Checklist

- [✅] Task 1: EpicBook connectivity confirmed and workspace created
- [✅] Task 2: `CLAUDE.md` created with safety rules
- [✅] Task 3: Claude Code produced a read-only risk-review plan
- [✅] Task 4: `ansible-check-review.sh` created and syntax checked
- [✅] Task 5: Baseline dry-run review completed
- [✅] Task 6: Claude Code `/ansible-risk-review` skill created and tested
- [✅] Task 7: Controlled risky change introduced and detected
- [✅] Task 8: Human applied the change and verified the result
- [✅] Risky-change report saved
- [✅] Post-apply report saved
- [✅] Change summary completed
- [✅] All screenshots added
- [✅] All notes answered
- [✅] LinkedIn post published
- [✅] LinkedIn post URL added
- [✅] No sensitive information exposed
- [✅] Google Doc is accessible

---

## About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra and The CloudAdvisory, focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## Resources

- DMI Official Website: [https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme](https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme)
- University: [https://university.pravinmishra.com?utm_source=github&utm_medium=readme](https://university.pravinmishra.com?utm_source=github&utm_medium=readme)
- Discord Community: [https://discord.pravinmishra.com?utm_source=github&utm_medium=readme](https://discord.pravinmishra.com?utm_source=github&utm_medium=readme)
- Blog: [https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme](https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme)
- YouTube Playlist: [https://www.youtube.com/playlist?list=PLFeSNDtI4Cho](https://www.youtube.com/playlist?list=PLFeSNDtI4Cho)
- Pravin Mishra LinkedIn: [https://www.linkedin.com/in/pravin-mishra-aws-trainer/](https://www.linkedin.com/in/pravin-mishra-aws-trainer/)
- CloudAdvisory LinkedIn: [https://www.linkedin.com/company/thecloudadvisory/](https://www.linkedin.com/company/thecloudadvisory/)

---

*This submission is part of DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
