# Security+ GitHub Portfolio Project Templates

This document provides example GitHub portfolio project ideas for students studying **CompTIA Security+**. Each project is designed to help students demonstrate practical cybersecurity understanding, documentation skills, and professional presentation.

Students may copy, adapt, or expand these templates into their own GitHub repositories.

---

## How to Use This Template

Students should:

1. Choose one or more project ideas.
2. Create a new GitHub repository for each project.
3. Add a clear `README.md` file.
4. Use folders to organise evidence, notes, screenshots, diagrams, and templates.
5. Explain what they did, why it matters, and which Security+ skills it demonstrates.
6. Avoid publishing real credentials, personal data, client data, or unsafe offensive content.

A strong portfolio should show:

- Clear communication
- Security awareness
- Practical investigation skills
- Risk-based thinking
- Secure configuration knowledge
- Incident response understanding
- Governance, risk, and compliance awareness

---

# 1. Security+ Study Notes Repository

## Suggested Repository Name

```text
security-plus-study-notes
```

## Purpose

Create structured notes for each Security+ domain. This shows that the student understands the exam content and can explain security concepts clearly.

## Suggested Folder Structure

```text
security-plus-study-notes/
├── 01-general-security-concepts/
├── 02-threats-vulnerabilities-mitigations/
├── 03-security-architecture/
├── 04-security-operations/
├── 05-security-program-management/
└── README.md
```

## Suggested README Template

```markdown
# Security+ Study Notes

## About This Repository

This repository contains my study notes for CompTIA Security+. The aim is to organise key concepts, explain them clearly, and connect theory to practical cybersecurity examples.

## Topics Covered

- General security concepts
- Threats, vulnerabilities, and mitigations
- Security architecture
- Security operations
- Security program management and oversight

## Skills Demonstrated

- Cybersecurity terminology
- Risk-based thinking
- Secure architecture concepts
- Security operations awareness
- Technical writing
```

## Suggested Student Tasks

- Write a summary for each Security+ domain.
- Create flashcards for key terms.
- Add diagrams explaining important concepts.
- Create practice questions and answer explanations.
- Include examples of how each topic applies in real organisations.

---

# 2. Incident Response Playbook

## Suggested Repository Name

```text
incident-response-playbook
```

## Purpose

Create a beginner-friendly incident response guide for common security incidents.

## Suggested Folder Structure

```text
incident-response-playbook/
├── phishing-response.md
├── malware-response.md
├── ransomware-response.md
├── suspicious-login-response.md
├── lost-device-response.md
├── evidence-handling-checklist.md
└── README.md
```

## Suggested README Template

```markdown
# Incident Response Playbook

## About This Repository

This repository contains example incident response playbooks for common cybersecurity incidents. Each playbook follows a simple structure: identification, containment, eradication, recovery, and lessons learned.

## Incident Types Covered

- Phishing email
- Malware infection
- Ransomware alert
- Suspicious login
- Lost or stolen device

## Skills Demonstrated

- Incident response process
- Triage and escalation
- Evidence handling
- Communication during incidents
- Security operations documentation
```

## Example Playbook Structure

```markdown
# Phishing Email Response Playbook

## 1. Incident Description

A user reports a suspicious email containing a link or attachment.

## 2. Initial Indicators

- Unknown sender
- Unexpected attachment
- Urgent language
- Suspicious link
- Request for credentials or payment

## 3. Immediate Actions

- Instruct the user not to click links or open attachments.
- Preserve the email for analysis.
- Report the email to the security or IT team.
- Check whether other users received the same email.

## 4. Containment

- Block the sender or domain if confirmed malicious.
- Remove the email from other mailboxes if possible.
- Reset credentials if the user clicked a link and submitted information.

## 5. Recovery

- Confirm affected accounts are secure.
- Review authentication logs.
- Re-enable access only when safe.

## 6. Lessons Learned

- Improve user awareness.
- Tune email filtering.
- Update reporting procedures.
```

---

# 3. Basic Cyber Risk Assessment Project

## Suggested Repository Name

```text
basic-cyber-risk-assessments
```

## Purpose

Create sample risk assessments for fictional organisations. This helps students demonstrate governance, risk, and compliance understanding.

## Suggested Folder Structure

```text
basic-cyber-risk-assessments/
├── small-business-risk-assessment.md
├── school-risk-assessment.md
├── online-shop-risk-assessment.md
├── healthcare-clinic-risk-assessment.md
└── README.md
```

## Example Risk Assessment Table

```markdown
# Small Business Risk Assessment

| Asset | Threat | Vulnerability | Likelihood | Impact | Risk Rating | Recommended Mitigation |
|---|---|---|---|---|---|---|
| Email accounts | Phishing | No MFA enabled | High | High | Critical | Enable MFA and provide user awareness training |
| Customer database | Data breach | Weak access controls | Medium | High | High | Apply least privilege and enable audit logging |
| Laptops | Device loss | No full-disk encryption | Medium | High | High | Enable BitLocker or equivalent encryption |
| Website | Defacement | Outdated CMS plugins | Medium | Medium | Medium | Patch plugins and review admin access |
```

## Suggested Student Tasks

- Create one risk assessment for a fictional organisation.
- Identify at least five assets.
- Identify threats, vulnerabilities, likelihood, and impact.
- Recommend practical mitigations.
- Explain the difference between risk, threat, vulnerability, and impact.

---

# 4. Security+ Home Lab Documentation

## Suggested Repository Name

```text
security-plus-home-lab
```

## Purpose

Document a safe cybersecurity home lab used for learning Security+ concepts.

## Suggested Folder Structure

```text
security-plus-home-lab/
├── lab-design/
│   └── network-diagram.md
├── setup-guides/
│   ├── windows-vm-setup.md
│   ├── ubuntu-vm-setup.md
│   └── security-tools.md
├── screenshots/
├── lessons-learned/
└── README.md
```

## Suggested README Template

```markdown
# Security+ Home Lab

## About This Repository

This repository documents my Security+ home lab. The lab is used to practise safe security concepts, including system hardening, logging, monitoring, and basic network security.

## Lab Components

- Windows 11 virtual machine
- Ubuntu virtual machine
- Wireshark
- Windows Event Viewer
- UFW firewall
- Optional SIEM or log monitoring tool

## Skills Demonstrated

- Virtualisation
- Network diagrams
- Endpoint security
- Log review
- Secure configuration
- Troubleshooting
```

## Suggested Student Tasks

- Draw a simple lab diagram.
- Document how each virtual machine was created.
- Show screenshots of security settings.
- Explain what each tool is used for.
- Write lessons learned after completing lab activities.

---

# 5. Windows Security Hardening Checklist

## Suggested Repository Name

```text
windows-security-hardening-checklist
```

## Purpose

Create a checklist for securing a Windows endpoint.

## Suggested README Template

```markdown
# Windows Security Hardening Checklist

## About This Repository

This repository contains a beginner-friendly checklist for improving the security of a Windows endpoint.

## Areas Covered

- Account security
- Endpoint protection
- Firewall settings
- Updates and patching
- Encryption
- Logging and auditing
- Local administrator review
```

## Example Checklist

```markdown
# Windows 11 Security Hardening Checklist

## Account Security

- [ ] Remove unnecessary local administrator accounts.
- [ ] Use standard user accounts for daily activity.
- [ ] Configure strong password requirements.
- [ ] Configure account lockout settings.
- [ ] Enable multi-factor authentication where available.

## Endpoint Protection

- [ ] Confirm Microsoft Defender is enabled.
- [ ] Confirm real-time protection is active.
- [ ] Enable tamper protection.
- [ ] Run a full malware scan.
- [ ] Review protection history.

## Firewall

- [ ] Confirm Windows Defender Firewall is enabled.
- [ ] Review inbound rules.
- [ ] Disable unnecessary inbound access.
- [ ] Confirm public network profiles are restrictive.

## Updates

- [ ] Check Windows Update status.
- [ ] Apply missing security updates.
- [ ] Restart the device if required.
- [ ] Confirm update history.

## Encryption

- [ ] Enable BitLocker where supported.
- [ ] Store recovery keys securely.
- [ ] Confirm encryption status.

## Logging

- [ ] Review Windows Security logs.
- [ ] Check failed login attempts.
- [ ] Enable auditing where appropriate.
```

---

# 6. Linux Security Hardening Checklist

## Suggested Repository Name

```text
linux-security-hardening-checklist
```

## Purpose

Create a basic Ubuntu Linux hardening checklist.

## Example Checklist

```markdown
# Linux Security Hardening Checklist

## Updates

- [ ] Run package updates.
- [ ] Remove unnecessary packages.
- [ ] Enable automatic security updates where appropriate.

Example command:

```bash
sudo apt update && sudo apt upgrade
```

## User Accounts

- [ ] Create a named user account.
- [ ] Avoid direct root login.
- [ ] Use `sudo` for administrative tasks.
- [ ] Remove unused accounts.

## Firewall

- [ ] Enable UFW.
- [ ] Allow only required services.
- [ ] Review firewall status.

Example commands:

```bash
sudo ufw enable
sudo ufw status
```

## Network Services

- [ ] Review listening services.
- [ ] Disable unnecessary services.
- [ ] Secure SSH configuration if SSH is enabled.

Example command:

```bash
sudo ss -tulnp
```

## Logs

- [ ] Review authentication logs.
- [ ] Check failed login attempts.
- [ ] Document suspicious activity.
```

## Skills Demonstrated

- Linux administration basics
- Secure configuration
- Firewall management
- Service review
- Log awareness

---

# 7. Phishing Awareness Training Pack

## Suggested Repository Name

```text
phishing-awareness-training
```

## Purpose

Create a security awareness pack for non-technical users.

## Suggested Folder Structure

```text
phishing-awareness-training/
├── phishing-red-flags.md
├── sample-awareness-email.md
├── reporting-process.md
├── quiz.md
├── poster-text.md
└── README.md
```

## Example Content

```markdown
# Phishing Red Flags

Users should be cautious of emails that include:

- Unexpected attachments
- Urgent or threatening language
- Requests for passwords
- Requests for payment or gift cards
- Links that do not match the sender organisation
- Poor spelling or unusual formatting
- Sender addresses that look similar to legitimate organisations

## What Users Should Do

1. Do not click suspicious links.
2. Do not open unexpected attachments.
3. Report the email to IT or security.
4. Delete the email only after it has been reported.
```

## Suggested Student Tasks

- Create a one-page phishing guide.
- Create a short awareness email.
- Create a five-question quiz.
- Create a reporting process for users.
- Explain why phishing remains a major security risk.

---

# 8. Small Business Security Policy Pack

## Suggested Repository Name

```text
small-business-security-policy-pack
```

## Purpose

Create basic security policies for a fictional small business.

## Suggested Folder Structure

```text
small-business-security-policy-pack/
├── acceptable-use-policy.md
├── password-policy.md
├── mfa-policy.md
├── remote-working-policy.md
├── backup-policy.md
├── incident-reporting-policy.md
└── README.md
```

## Example Policy Template

```markdown
# Password Policy

## Purpose

The purpose of this policy is to reduce the risk of unauthorised access to company systems.

## Scope

This policy applies to all employees, contractors, and third parties who access company systems.

## Policy Requirements

- Users must use strong passwords.
- Passwords must not be shared.
- Multi-factor authentication must be used where available.
- Default passwords must be changed before systems are used.
- Passwords must not be written down or stored insecurely.

## Responsibilities

Users are responsible for protecting their credentials. IT is responsible for enforcing password and authentication controls.

## Review

This policy should be reviewed at least annually or following a security incident.
```

## Skills Demonstrated

- Governance
- Policy writing
- Access control awareness
- Risk reduction
- Professional documentation

---

# 9. Beginner Log Analysis Repository

## Suggested Repository Name

```text
beginner-log-analysis
```

## Purpose

Create sample logs and investigation tasks for beginner security analysis.

## Suggested Folder Structure

```text
beginner-log-analysis/
├── logs/
│   ├── windows-login-events.txt
│   ├── apache-access-log.txt
│   └── firewall-log.txt
├── tasks/
│   ├── task-01-failed-logins.md
│   ├── task-02-web-scanning.md
│   └── task-03-firewall-blocks.md
├── solutions/
│   ├── task-01-solution.md
│   ├── task-02-solution.md
│   └── task-03-solution.md
└── README.md
```

## Example Task

```markdown
# Task 01: Failed Login Investigation

## Scenario

A SIEM alert reports multiple failed login attempts against a user account.

## Student Tasks

1. Identify the targeted account.
2. Count the number of failed attempts.
3. Identify the source IP address.
4. Decide whether the activity appears suspicious.
5. Recommend immediate actions.
6. Recommend long-term controls.

## Suggested Controls

- Account lockout policy
- Multi-factor authentication
- User awareness training
- Log monitoring
- Conditional access
```

## Skills Demonstrated

- Log review
- Pattern recognition
- Incident triage
- Security recommendations
- Report writing

---

# 10. Secure Network Design Repository

## Suggested Repository Name

```text
secure-network-designs
```

## Purpose

Create simple diagrams showing secure network designs.

## Suggested Folder Structure

```text
secure-network-designs/
├── small-office-network.md
├── guest-wifi-separation.md
├── dmz-design.md
├── vpn-remote-access.md
├── cloud-web-app-design.md
└── README.md
```

## Example Design Description

```markdown
# Small Office Secure Network

## Scenario

A small business needs a secure office network for staff, guests, and servers.

## Design Summary

The design separates internal users, guest Wi-Fi, and servers using network segmentation. A firewall controls traffic between zones.

## Security Controls

- Firewall between the internet and internal network
- Separate guest Wi-Fi network
- VLANs for staff and servers
- VPN for remote access
- Centralised logging
- MFA for administrative accounts

## Why This Improves Security

Segmentation reduces the likelihood that a compromise in one area will affect the whole network. Firewall rules limit unnecessary communication between systems.
```

## Suggested Student Tasks

- Create a network diagram.
- Label trust zones.
- Identify security controls.
- Explain why each control is used.
- Describe possible risks and mitigations.

---

# 11. Security Control Mapping Project

## Suggested Repository Name

```text
security-plus-control-mapping
```

## Purpose

Map Security+ concepts to real-world security controls.

## Example Table

```markdown
# Security+ Control Mapping

| Security+ Concept | Example Control | Purpose |
|---|---|---|
| Multi-factor authentication | Authenticator app | Reduces account takeover risk |
| Encryption at rest | BitLocker | Protects stored data |
| Encryption in transit | HTTPS/TLS | Protects data moving across networks |
| Least privilege | Standard user accounts | Reduces misuse of administrative access |
| Firewall | Windows Defender Firewall | Controls inbound and outbound traffic |
| Logging | Windows Event Viewer | Supports monitoring and investigation |
| Backup | Cloud or offline backup | Supports recovery after data loss |
| Security awareness | Phishing training | Reduces human risk |
```

## Suggested Student Tasks

- Map at least 20 Security+ concepts to controls.
- Explain each control in plain English.
- Add examples from home labs or fictional businesses.
- Identify whether each control is preventive, detective, or corrective.

---

# 12. Vulnerability Management Workflow

## Suggested Repository Name

```text
vulnerability-management-workflow
```

## Purpose

Create a safe, process-focused vulnerability management workflow.

## Suggested Folder Structure

```text
vulnerability-management-workflow/
├── workflow.md
├── asset-inventory-template.md
├── vulnerability-tracker-template.md
├── remediation-report-template.md
└── README.md
```

## Example Workflow

```markdown
# Vulnerability Management Workflow

## 1. Asset Inventory

Identify systems, applications, users, and services.

## 2. Vulnerability Discovery

Use approved tools and processes to identify missing patches, weak configurations, or known vulnerabilities.

## 3. Risk Rating

Prioritise vulnerabilities based on likelihood, impact, exploitability, and asset criticality.

## 4. Remediation Planning

Agree actions, owners, and deadlines.

## 5. Remediation

Apply patches, change configurations, remove unsupported software, or implement compensating controls.

## 6. Verification

Confirm that the vulnerability has been resolved.

## 7. Reporting

Document findings, actions taken, remaining risks, and lessons learned.
```

## Important Safety Note

This project should focus on identification, prioritisation, remediation, and reporting. It should not include instructions for exploiting real systems.

---

# 13. Security+ Scenario-Based Questions

## Suggested Repository Name

```text
security-plus-scenarios
```

## Purpose

Create realistic mini-scenarios that test Security+ knowledge.

## Example Scenario

```markdown
# Scenario: Suspicious Login

## Background

A user reports receiving an MFA prompt even though they were not trying to log in.

## Questions

1. What might this indicate?
2. What should the user do first?
3. What logs should the security team review?
4. What immediate controls could reduce risk?
5. What long-term recommendations would you make?

## Example Answer

This may indicate that the user's password has been compromised and an attacker is attempting to log in. The user should deny the MFA prompt and report it immediately. The security team should review authentication logs, source IP addresses, device information, and any recent password reset activity. Recommended controls include password reset, MFA review, conditional access, user awareness, and monitoring for further suspicious activity.
```

## Suggested Scenario Topics

- Phishing email
- Malware infection
- Suspicious login
- Lost company phone
- Web server receiving unusual traffic
- Failed backup during ransomware recovery
- User accidentally shares sensitive data
- Firewall blocks repeated connection attempts

---

# 14. Cloud Security Basics Project

## Suggested Repository Name

```text
cloud-security-basics
```

## Purpose

Create beginner-friendly documentation about cloud security concepts.

## Suggested Folder Structure

```text
cloud-security-basics/
├── shared-responsibility-model.md
├── iam-basics.md
├── cloud-mfa.md
├── storage-security.md
├── logging-monitoring.md
├── encryption.md
└── README.md
```

## Suggested Topics

- Shared responsibility model
- Identity and access management
- Multi-factor authentication
- Least privilege
- Storage permissions
- Logging and monitoring
- Backup and recovery
- Encryption at rest
- Encryption in transit

## Skills Demonstrated

- Cloud security awareness
- Access control understanding
- Secure storage configuration
- Monitoring and logging awareness
- Risk-based thinking

---

# 15. Main Cybersecurity Portfolio Landing Page

## Suggested Repository Name

```text
cybersecurity-portfolio
```

## Purpose

Create a main portfolio page that links to all student projects.

## Suggested README Template

```markdown
# Cybersecurity Portfolio

## About Me

I am currently studying CompTIA Security+ and developing practical skills in security operations, risk management, incident response, and secure system configuration.

## Portfolio Projects

| Project | Description | Skills Demonstrated |
|---|---|---|
| Incident Response Playbook | Response guides for common security incidents | Incident response, triage, documentation |
| Windows Security Hardening Checklist | Checklist for securing Windows endpoints | Endpoint security, hardening, auditing |
| Phishing Awareness Training Pack | Awareness materials for users | Security awareness, communication |
| Beginner Log Analysis | Sample logs and investigation tasks | Log analysis, SOC skills, reporting |
| Security Policy Pack | Basic policies for a small business | Governance, risk, compliance |
| Cloud Security Basics | Introductory cloud security notes | IAM, MFA, logging, encryption |

## Skills Demonstrated

- Incident response
- Risk assessment
- Security documentation
- Log analysis
- Endpoint hardening
- Security awareness
- Governance, risk, and compliance
- Cloud security basics
```

---

# Recommended Starter Portfolio

For students new to Security+, the best starter portfolio would include:

1. **Incident Response Playbook**
2. **Windows Security Hardening Checklist**
3. **Phishing Awareness Training Pack**
4. **Beginner Log Analysis Repository**
5. **Security Policy Starter Pack**
6. **Security+ Study Notes Repository**

Together, these projects demonstrate both technical and professional skills. They also help students prepare for interview questions by giving them practical examples to discuss.

---

# Student Submission Checklist

Before sharing a GitHub portfolio, students should check:

- [ ] The repository has a clear name.
- [ ] The `README.md` explains the purpose of the project.
- [ ] Files and folders are organised.
- [ ] Markdown formatting is clean and readable.
- [ ] No real passwords, credentials, personal data, or private company information is included.
- [ ] Screenshots do not reveal sensitive data.
- [ ] The student explains what they learned.
- [ ] The project maps to Security+ skills or topics.
- [ ] The work is professional enough to show an employer or instructor.

---

# Suggested Marking Criteria for Instructors

| Criteria | Excellent | Good | Needs Improvement |
|---|---|---|---|
| Organisation | Clear structure, logical folders, strong README | Mostly clear and readable | Disorganised or incomplete |
| Security Accuracy | Concepts are accurate and well explained | Minor errors only | Several inaccurate explanations |
| Practical Value | Useful, realistic, and applicable | Some practical use | Mostly theoretical or unclear |
| Documentation | Clear, professional, and detailed | Understandable but brief | Limited explanation |
| Security+ Mapping | Strong link to Security+ objectives | Some link to Security+ | Little or no clear link |
| Professionalism | Suitable for portfolio or employer review | Mostly suitable | Needs significant improvement |

---

# Final Guidance for Students

A good cybersecurity GitHub portfolio does not need to be advanced. It needs to be clear, safe, organised, and honest.

Employers and instructors are often looking for evidence that a student can:

- Understand security problems
- Explain risks clearly
- Document technical work
- Follow a process
- Recommend sensible controls
- Communicate professionally

Start small, document well, and improve the portfolio over time.
