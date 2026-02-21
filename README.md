# ☁️ AWS Cert Masterclass

![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--02--21-blue)
![Certifications](https://img.shields.io/badge/Certifications%20Covered-6-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

> **Mission:** Give every engineer — regardless of budget — a single repo that teaches real-world AWS **and** passes AWS certification exams. No fluff, no 400-page PDFs, just dense, scannable, exam-weighted notes written by production engineers.

---

## 🎯 Who This Is For

| Persona | Start Here | Goal |
|---------|-----------|------|
| **Cloud Beginner** | Chapter 1 → CLF-C02 Exam Prep | Cloud Practitioner in 2 weeks |
| **Developer** | Chapter 2, 3, 4, 10 → DVA-C02 Exam Prep | Developer Associate in 4 weeks |
| **SysOps / Platform Engineer** | Chapter 1-7 → SOA-C02 Exam Prep | SysOps Associate in 4 weeks |
| **Solutions Architect** | All Chapters → SAA-C03 Exam Prep | SA Associate in 6 weeks |
| **Senior DevOps Engineer** | All Chapters + GOTCHAS → DOP-C02 Exam Prep | DevOps Professional in 8 weeks |
| **Staff / Principal Architect** | All Chapters + GOTCHAS → SAP-C02 Exam Prep | SA Professional in 10 weeks |

---

## 📚 Recommended Study Paths

### Path 1: Cloud Practitioner (CLF-C02)
```
Chapter 1 → Chapter 12 → Chapter 2 (EC2 basics) → Chapter 3 (S3 basics)
→ Chapter 5 (VPC basics) → EXAM-PREP/clf-c02-practitioner.md
```

### Path 2: Solutions Architect Associate (SAA-C03)
```
Chapter 1 → Chapter 2 → Chapter 3 → Chapter 4 → Chapter 5 → Chapter 6
→ Chapter 10 → Chapter 12 → GOTCHAS → EXAM-PREP/saa-c03-solutions-architect.md
```

### Path 3: Developer Associate (DVA-C02)
```
Chapter 1 → Chapter 2 (Lambda focus) → Chapter 3 (S3) → Chapter 4 (DynamoDB focus)
→ Chapter 8 (CI/CD) → Chapter 10 → Chapter 7 (X-Ray) → EXAM-PREP/dva-c02-developer.md
```

### Path 4: SysOps Administrator Associate (SOA-C02)
```
Chapter 1 → Chapter 2 → Chapter 3 → Chapter 5 → Chapter 7 (deep)
→ Chapter 6 → Chapter 11 → Chapter 12 → EXAM-PREP/soa-c02-sysops.md
```

### Path 5: DevOps Engineer Professional (DOP-C02)
```
All Chapters in order → GOTCHAS → SHORTCUTS → EXAM-PREP/dop-c02-devops-pro.md
```

### Path 6: Solutions Architect Professional (SAP-C02)
```
All Chapters in order → GOTCHAS → SHORTCUTS → EXAM-PREP/sap-c02-architect-pro.md
```

---

## 🗂 Repository Structure

```
aws-cert-masterclass/
├── README.md
├── CHAPTER-1/   cloud-fundamentals-and-iam.md
├── CHAPTER-2/   compute-ec2-lambda-ecs.md
├── CHAPTER-3/   storage-s3-ebs-efs-glacier.md
├── CHAPTER-4/   databases-rds-dynamodb-aurora.md
├── CHAPTER-5/   networking-vpc-route53-cloudfront.md
├── CHAPTER-6/   security-kms-secrets-waf-shield.md
├── CHAPTER-7/   monitoring-cloudwatch-xray-cloudtrail.md
├── CHAPTER-8/   devops-cicd-codepipeline-codebuild.md
├── CHAPTER-9/   containers-eks-ecs-fargate.md
├── CHAPTER-10/  messaging-sqs-sns-eventbridge-kinesis.md
├── CHAPTER-11/  infrastructure-as-code-cloudformation-cdk-terraform.md
├── CHAPTER-12/  cost-optimization-and-well-architected.md
├── EXAM-PREP/
│   ├── clf-c02-practitioner.md
│   ├── saa-c03-solutions-architect.md
│   ├── dva-c02-developer.md
│   ├── soa-c02-sysops.md
│   ├── dop-c02-devops-pro.md
│   └── sap-c02-architect-pro.md
├── SHORTCUTS/   aws-cli-cheatsheet.md
├── GOTCHAS/     exam-traps-and-tricks.md
└── DAILY-UPDATES/ YYYY-MM-DD.md
```

---

## 📖 How Each Chapter Is Structured

Every `.md` file follows this exact order:

1. **TL;DR Block** — 3-5 bullets. What you MUST know.
2. **What It Is** — ELI5 → production reality.
3. **How It Works** — architecture diagram (ASCII/table).
4. **Key Configurations** — every important setting, limit, value.
5. **AWS CLI Commands** — copy-paste ready with real examples.
6. **Exam Power Tips** — bullet list of highest-frequency exam topics.
7. **Real-World Patterns** — how this is actually used in production.
8. **⚠️ Gotchas & Traps** — common wrong answers + why they're wrong.
9. **⚡ Speed Reference** — one-liner facts, limits, numbers to memorize.
10. **Links** — official AWS docs, whitepapers, GitHub repos.

---

## 📅 How to Use DAILY-UPDATES

- Every day, a new file is added: `DAILY-UPDATES/YYYY-MM-DD.md`
- Each update includes: **AWS Service Change**, **Exam Impact**, **Architecture Pattern of the Day**, **CLI Tip**, **Cost Tip**, and a **Community Resource**
- Star/watch this repo to get notified of daily updates
- Before your exam: read the last 7-14 daily updates for the most current info

---

## 🎟 Book Your Exam

| Certification | Code | Link |
|--------------|------|------|
| Cloud Practitioner | CLF-C02 | [Schedule Exam](https://aws.amazon.com/certification/certified-cloud-practitioner/) |
| Solutions Architect Associate | SAA-C03 | [Schedule Exam](https://aws.amazon.com/certification/certified-solutions-architect-associate/) |
| Developer Associate | DVA-C02 | [Schedule Exam](https://aws.amazon.com/certification/certified-developer-associate/) |
| SysOps Administrator Associate | SOA-C02 | [Schedule Exam](https://aws.amazon.com/certification/certified-sysops-admin-associate/) |
| DevOps Engineer Professional | DOP-C02 | [Schedule Exam](https://aws.amazon.com/certification/certified-devops-engineer-professional/) |
| Solutions Architect Professional | SAP-C02 | [Schedule Exam](https://aws.amazon.com/certification/certified-solutions-architect-professional/) |

> **Pro Tip:** All exams can be taken at Pearson VUE test centers or online. Online proctoring lets you take the exam from home — just make sure your desk is clear and your webcam works.

---

## 🤝 Contributing

1. Fork this repo
2. Create a branch: `feature/chapter-X-update`
3. Follow the **10-section structure** in every `.md` file
4. Keep paragraphs under 3 lines — use bullets
5. Every number must be exact (cite AWS docs)
6. Every comparison needs a markdown table
7. Mark exam traps with 🪤
8. Submit a PR with a clear description of what you added/fixed

---

## ⚖️ License

MIT License — use it, share it, pass your exam, get promoted.

---

## ⭐ Star This Repo

If this helps you pass even one AWS exam, star the repo and share it with your team. Engineers who can't afford $400 courses deserve the same knowledge.

---

*Built with ☕ and production scars by engineers who've been on-call at 3 AM debugging AWS.*
