# Chapter 1 — Cloud Fundamentals & IAM

---

## TL;DR

- AWS = on-demand infrastructure with pay-as-you-go pricing (OpEx, not CapEx)
- Shared Responsibility Model: AWS secures **the cloud**, you secure **in the cloud**
- IAM = who can do what to which resources — **no cost, global service**
- Policy evaluation: explicit Deny **always** beats explicit Allow
- Never use the root account for daily operations — enable MFA everywhere

---

## What It Is

**Cloud computing** is renting someone else's computers, storage, and network — and only paying for what you use, like electricity. In production reality, it means you provision a fleet of EC2 instances at 2 AM to handle a traffic spike, and tear them down by dawn — paying only for those 6 hours.

**IAM (Identity and Access Management)** is AWS's bouncer — it decides who gets in, what they can touch, and logs every action. It's a **global service** (not region-specific) and costs absolutely nothing.

---

## How It Works

### Cloud Deployment Models

| Model | What It Means | Example |
|-------|---------------|---------|
| **Public Cloud** | All resources on AWS | Startup with no data center |
| **Private Cloud** | On-prem with cloud features | AWS Outposts, VMware Cloud |
| **Hybrid Cloud** | Mix of on-prem + AWS | Bank with legacy mainframe + AWS for new apps |
| **Multi-Cloud** | Multiple cloud providers | AWS + GCP for redundancy |

### AWS Global Infrastructure

```
┌─────────────────────────────────────────────────────┐
│                   AWS Global                        │
│                                                     │
│  ┌─── Region (us-east-1) ────────────────────┐      │
│  │                                            │      │
│  │  ┌─ AZ-a ─┐  ┌─ AZ-b ─┐  ┌─ AZ-c ─┐     │      │
│  │  │ DC  DC │  │ DC  DC │  │ DC  DC │     │      │
│  │  └────────┘  └────────┘  └────────┘     │      │
│  └────────────────────────────────────────────┘      │
│                                                     │
│  Edge Locations (500+) → CloudFront, Route 53       │
│  Local Zones → ultra-low latency in select cities   │
│  Wavelength Zones → 5G edge computing               │
│  Outposts → AWS hardware in your data center        │
└─────────────────────────────────────────────────────┘
```

- **Regions** = geographic areas (33+ regions globally)
- **Availability Zones (AZs)** = 2-6 isolated data centers per region, connected with low-latency links
- **Edge Locations** = CDN endpoints for CloudFront and Route 53 (500+)
- **Local Zones** = extend a Region closer to end users in specific cities

### 6 Advantages of Cloud Computing (Memorize These)

1. **Trade CapEx for OpEx** — pay only for what you consume
2. **Benefit from massive economies of scale** — AWS buys hardware cheaper than you
3. **Stop guessing capacity** — scale up/down automatically
4. **Increase speed and agility** — provision in minutes, not months
5. **Stop spending money on data centers** — focus on code, not cables
6. **Go global in minutes** — deploy to any region with a few clicks

### CapEx vs OpEx

| | CapEx (On-Premises) | OpEx (Cloud) |
|---|---|---|
| **Cost Model** | Upfront hardware purchase | Pay-as-you-go |
| **Depreciation** | Depreciates over 3-5 years | No depreciation |
| **Scaling** | Buy more hardware (weeks/months) | Click a button (minutes) |
| **Risk** | Over-provision or under-provision | Scale to exact demand |
| **Tax Treatment** | Capital expenditure | Operating expenditure |

### Shared Responsibility Model

| Layer | AWS Responsibility | Your Responsibility |
|-------|-------------------|---------------------|
| **Physical** | Data centers, hardware, cooling | — |
| **Network** | Global network, AZ connectivity | Security Groups, NACLs, VPC config |
| **Hypervisor** | Virtualization layer | — |
| **OS** | Managed services (Lambda, RDS) | EC2 OS patching, updates |
| **Application** | — | Your code, libraries, config |
| **Data** | — | Encryption, access control, backups |
| **Identity** | IAM service availability | IAM policies, MFA, password policies |

> 🪤 **TRAP:** "Who is responsible for patching the OS on an RDS instance?"
> **Answer: AWS.** RDS is a managed service — AWS patches the OS. On EC2, **you** patch it.

---

## IAM — Identity and Access Management

### IAM Components

```
┌─────────────────────────────────────────────┐
│                 AWS Account                  │
│                                              │
│  Root User (don't use this!)                │
│    │                                         │
│    ├── IAM Users ──┐                        │
│    │               ├── IAM Group (Devs)     │
│    │               ├── IAM Group (Admins)   │
│    │               └── IAM Group (ReadOnly) │
│    │                                         │
│    ├── IAM Roles ── assumed by:              │
│    │    ├── EC2 instances                    │
│    │    ├── Lambda functions                 │
│    │    ├── Other AWS accounts               │
│    │    └── Federated users (SAML/OIDC)     │
│    │                                         │
│    └── IAM Policies ── JSON documents        │
│         ├── Identity-based (attached to     │
│         │   users/groups/roles)              │
│         ├── Resource-based (attached to     │
│         │   S3 buckets, SQS queues, etc.)   │
│         ├── Permission Boundaries            │
│         ├── SCPs (Organizations)             │
│         └── Session Policies                 │
└─────────────────────────────────────────────┘
```

### Users, Groups, Roles — When to Use Each

| Component | What It Is | When to Use |
|-----------|-----------|-------------|
| **User** | A person or application with long-term credentials | Individual human access (prefer SSO for orgs) |
| **Group** | Collection of users | Apply same permissions to a team (Devs, Admins) |
| **Role** | Temporary credentials assumed by entities | EC2 instances, Lambda, cross-account, federation |
| **Policy** | JSON document defining permissions | Always — everything needs a policy |

> **Best Practices:**
> - Users should belong to groups — never attach policies directly to users
> - Use Roles for EC2/Lambda — **never** put access keys on instances
> - One IAM User per physical person — never share credentials

### IAM Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3Read",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ],
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.0/24"
        }
      }
    }
  ]
}
```

### Policy Evaluation Logic

```
                    ┌──────────────┐
                    │  Request     │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │ Explicit     │──── YES ──→ ❌ DENIED
                    │ Deny?        │
                    └──────┬───────┘
                           │ NO
                    ┌──────▼───────┐
                    │ SCP Allow?   │──── NO ──→ ❌ DENIED
                    │ (if in Org)  │
                    └──────┬───────┘
                           │ YES
                    ┌──────▼───────┐
                    │ Permission   │──── Exceeds ──→ ❌ DENIED
                    │ Boundary?    │       boundary
                    └──────┬───────┘
                           │ Within
                    ┌──────▼───────┐
                    │ Identity or  │──── YES ──→ ✅ ALLOWED
                    │ Resource     │
                    │ Policy Allow?│
                    └──────┬───────┘
                           │ NO
                           ▼
                      ❌ DENIED
                   (implicit deny)
```

> 🪤 **TRAP:** "An IAM policy has an Allow and a Deny for the same action. What happens?"
> **Answer: DENIED.** Explicit Deny **always** wins over Allow. No exceptions.

### Policy Types Comparison

| Policy Type | Attached To | Use Case |
|-------------|------------|----------|
| **Identity-based** | Users, Groups, Roles | Most common — define what an identity can do |
| **Resource-based** | S3 buckets, SQS, KMS, etc. | Cross-account access, no role assumption needed |
| **Permission Boundary** | Users, Roles | Set maximum permissions (delegated admin) |
| **SCP** | AWS Organization OUs/Accounts | Guardrails — restrict entire accounts |
| **Session Policy** | STS sessions | Further limit role assumptions |
| **ACL** | S3, VPC | Legacy — avoid for new setups |

### STS (Security Token Service)

- **AssumeRole** = get temporary credentials for a role
- **AssumeRoleWithSAML** = federated login via SAML 2.0 (Active Directory)
- **AssumeRoleWithWebIdentity** = federated login via OIDC (Google, Facebook) — **use Cognito instead**
- **GetSessionToken** = MFA-protected API calls
- **GetCallerIdentity** = "who am I?" — returns account, user, ARN

```
┌───────────────┐    AssumeRole     ┌──────────┐
│ Account A     │ ──────────────→   │ Account B │
│ (User/Role)   │                   │ (Role)    │
│               │ ←────────────── │           │
│               │  Temp Credentials │           │
└───────────────┘                   └──────────┘
```

### AWS Organizations

```
┌─ Management Account (root) ─────────────────────┐
│                                                   │
│  ┌─ OU: Production ──────────────────┐           │
│  │  ├── Account: Prod-App (SCP: deny │           │
│  │  │   EC2 in non-approved regions) │           │
│  │  └── Account: Prod-Data           │           │
│  └───────────────────────────────────┘           │
│                                                   │
│  ┌─ OU: Development ────────────────┐            │
│  │  ├── Account: Dev-Team-A          │            │
│  │  └── Account: Dev-Team-B          │            │
│  └───────────────────────────────────┘            │
│                                                   │
│  Features:                                        │
│  • Consolidated Billing (volume discounts)        │
│  • SCPs for guardrails                            │
│  • Tag Policies, Backup Policies                  │
│  • CloudTrail for all accounts                    │
└───────────────────────────────────────────────────┘
```

- **SCPs don't grant permissions** — they define the maximum boundary
- SCPs don't affect the management account — only member accounts
- SCPs affect all users and roles in the account, **including root**

### Identity Federation

| Method | Use Case | Token |
|--------|---------|-------|
| **SAML 2.0** | Corporate AD / Okta → AWS Console | STS AssumeRoleWithSAML |
| **OIDC** | Mobile apps → AWS (Google/Facebook login) | STS AssumeRoleWithWebIdentity |
| **Cognito** | Web/mobile apps — preferred over raw OIDC | Cognito tokens → IAM Role |
| **SSO (IAM Identity Center)** | Multi-account access for employees | Centralized portal |
| **Custom Identity Broker** | Legacy apps with custom auth | STS GetFederationToken |

> 🪤 **TRAP:** "A mobile app needs to access S3 after user login with Google."
> **Wrong:** Create IAM users for each mobile user.
> **Right:** Use **Cognito Identity Pools** to exchange Google tokens for temporary AWS credentials.

### IAM Security Tools

| Tool | What It Does |
|------|-------------|
| **IAM Credentials Report** | Account-level: list all users + credential status (MFA, keys, etc.) |
| **IAM Access Advisor** | User-level: shows services accessed + last access time |
| **IAM Access Analyzer** | Finds resources shared with external entities (S3, IAM, KMS, etc.) |
| **IAM Policy Simulator** | Test policies without deploying — see what's allowed/denied |

---

## Key Configurations

### IAM Password Policy Settings

| Setting | Recommended Value |
|---------|------------------|
| Minimum length | 14 characters |
| Require uppercase | ✅ |
| Require lowercase | ✅ |
| Require numbers | ✅ |
| Require symbols | ✅ |
| Password expiration | 90 days |
| Prevent password reuse | Last 24 passwords |
| Allow users to change | ✅ |

### IAM Limits

| Limit | Value |
|-------|-------|
| IAM Users per account | 5,000 |
| IAM Groups per account | 300 |
| IAM Roles per account | 1,000 (soft limit) |
| Managed policies per user | 10 |
| Managed policies per group | 10 |
| Managed policies per role | 10 |
| Inline policy size | 2,048 characters (user), 10,240 (role/group) |
| Managed policy size | 6,144 characters |
| Groups per user | 10 |
| Access keys per user | 2 |
| MFA devices per user | 8 |
| SAML providers per account | 100 |

---

## AWS CLI Commands

```bash
# Create a user
aws iam create-user --user-name developer1

# Attach a managed policy to a user
aws iam attach-user-policy \
  --user-name developer1 \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create a group and add user
aws iam create-group --group-name Developers
aws iam add-user-to-group --user-name developer1 --group-name Developers

# Create a role (trust policy in JSON file)
aws iam create-role \
  --role-name EC2-S3-Access \
  --assume-role-policy-document file://trust-policy.json

# Assume a role and get temporary credentials
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/CrossAccountRole \
  --role-session-name my-session

# Check who you are
aws sts get-caller-identity

# Generate Credentials Report
aws iam generate-credential-report
aws iam get-credential-report --output text --query Content | base64 --decode

# List access keys for a user
aws iam list-access-keys --user-name developer1

# Enable MFA for a user
aws iam enable-mfa-device \
  --user-name developer1 \
  --serial-number arn:aws:iam::123456789012:mfa/developer1 \
  --authentication-code1 123456 \
  --authentication-code2 789012

# Simulate policy
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:user/developer1 \
  --action-names s3:GetObject

# List policies attached to a role
aws iam list-attached-role-policies --role-name EC2-S3-Access

# Organization commands
aws organizations list-accounts
aws organizations describe-organization
aws organizations list-policies --filter SERVICE_CONTROL_POLICY
```

---

## Exam Power Tips

- **IAM is global** — not region-specific, shows up in every exam
- **Root account** — only use for: changing account settings, closing account, enabling MFA on root, restoring IAM permissions, changing support plan
- **IAM Roles > Access Keys** — never hardcode credentials, always use roles for EC2/Lambda
- **Policy evaluation** — Explicit Deny → SCP check → Permission Boundary → Allow = Final result
- **SCPs affect all principals in the account** — including root of member accounts (not management account)
- **Resource-based policies enable cross-account access** — the caller doesn't need to assume a role
- **Cognito User Pools = Authentication** (who are you?), **Cognito Identity Pools = Authorization** (what can you access?)
- **IAM Identity Center (SSO)** is the recommended way to manage multi-account human access
- **Permission Boundaries** — used for delegated administration (let a dev create roles but not escalate)

---

## Real-World Patterns

### Pattern 1: Least Privilege with Permission Boundaries
```
Admin sets boundary: "Devs can create roles, but only with permissions they already have"
→ Prevents privilege escalation
→ Devs are productive, security team sleeps at night
```

### Pattern 2: Cross-Account Access with Roles
```
Account A (Dev) needs to read from S3 in Account B (Prod)
1. Account B creates role with trust policy allowing Account A
2. Account A user assumes the role via STS
3. Gets temp credentials → reads S3 → credentials expire
→ No long-term credentials crossing account boundaries
```

### Pattern 3: CI/CD Pipeline with OIDC Federation
```
GitHub Actions → AssumeRoleWithWebIdentity → AWS Role
→ No access keys stored in GitHub
→ Short-lived credentials, auto-rotate
→ This is the modern standard for CI/CD → AWS access
```

### Pattern 4: Break-Glass Access
```
Emergency access role with very broad permissions
→ Requires MFA + approval via STS GetSessionToken
→ CloudTrail logs every action
→ Used when normal access is insufficient during incidents
```

---

## ⚠️ Gotchas & Traps

🪤 **TRAP:** "You need to give an EC2 instance access to S3."
- ❌ Create an IAM user and put access keys in the instance
- ✅ Create an IAM Role and attach it to the EC2 instance via Instance Profile

🪤 **TRAP:** "An IAM user can't access a resource even though there's an Allow policy."
- Check for: explicit Deny, SCP restriction, Permission Boundary, resource-based policy deny, or missing Resource-based policy for cross-account

🪤 **TRAP:** "SCPs grant permissions like IAM policies."
- ❌ Wrong. SCPs only **restrict** — they define maximum permissions, never grant them

🪤 **TRAP:** "The management account is affected by SCPs."
- ❌ Wrong. SCPs do NOT affect the management/master account

🪤 **TRAP:** "You should use ACLs for S3 cross-account access."
- ❌ ACLs are legacy. Use **bucket policies** with cross-account principals

🪤 **TRAP:** "AssumeRoleWithWebIdentity is recommended for mobile apps."
- ❌ Use **Cognito Identity Pools** instead — AWS recommends this over raw STS for mobile/web

---

## ⚡ Speed Reference

| Fact | Value |
|------|-------|
| IAM is... | Global (not regional) |
| Max IAM users per account | 5,000 |
| Max IAM groups per account | 300 |
| Max policies per user/group/role | 10 managed |
| Managed policy max size | 6,144 characters |
| Access keys per user | 2 |
| MFA devices per user | 8 |
| STS temp credentials duration | 15 min – 36 hours (role dependent) |
| Root account best practice | MFA + never use for daily ops |
| Policy evaluation | Deny > SCP > Boundary > Allow > Implicit Deny |
| AWS Regions | 33+ globally |
| Availability Zones per Region | Minimum 2, usually 3 |
| Edge Locations | 500+ |
| Shared Responsibility: EC2 OS patching | **Customer** |
| Shared Responsibility: RDS OS patching | **AWS** |
| Shared Responsibility: Encryption | **Customer** (decision + config) |

---

## Links

- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/)
- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Policy Evaluation Logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [AWS Organizations Documentation](https://docs.aws.amazon.com/organizations/latest/userguide/)
- [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [STS API Reference](https://docs.aws.amazon.com/STS/latest/APIReference/)
- [Well-Architected Whitepaper — Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/)
