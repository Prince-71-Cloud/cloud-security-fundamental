# ☁️ Cloud Security & IAM Practice Quiz

A 20-question practice quiz on cloud identity and access management (IAM) across **AWS**, **Azure**, and **Google Cloud**. Each question comes with the correct answer and an explanation of why it is right and why the other options are wrong.

> **Educational use only.** The commands and endpoints in this quiz are for learning and for authorized testing of systems you own or have written permission to assess.

## How to use this quiz

1. Read the question and pick an answer.
2. Click **Show answer** to check yourself and read the explanation.
3. Use the [answer key](#-quick-answer-key) at the end for a quick review.

## 📑 Contents

| Section | Questions |
|---------|-----------|
| [General Cloud Security Concepts](#-general-cloud-security-concepts) | Q1 – Q5 |
| [AWS](#-aws) | Q6 – Q10 |
| [Microsoft Azure / Entra ID](#-microsoft-azure--entra-id) | Q11 – Q15 |
| [Google Cloud Platform (GCP)](#-google-cloud-platform-gcp) | Q16 – Q20 |
| [Quick Answer Key](#-quick-answer-key) | All |

---

## 🔐 General Cloud Security Concepts

### Q1. Least privilege

Which cloud security principle ensures that a user or service account receives only the permissions required to perform its assigned tasks?

- A. Defense in Depth
- B. Least Privilege
- C. Shared Responsibility
- D. Zero Trust Networking
- E. CyberRange Platform (CRP)

<details>
<summary><b>Show answer</b></summary>

**Correct answer: B. Least Privilege**

The principle of least privilege means every user, system, or service account gets only the minimum permissions needed to do its job, and nothing more. This limits the damage from mistakes, stolen credentials, and malicious insiders, because a compromised identity can only do what it was allowed to do.

**Why the others are wrong**

- **Defense in Depth:** layering multiple, independent security controls so one failure doesn't expose everything.
- **Shared Responsibility:** defines which security duties belong to the cloud provider and which to the customer.
- **Zero Trust Networking:** assumes no implicit trust and verifies every request, regardless of network location.
- **CyberRange Platform (CRP):** a training and simulation environment, not a security principle.

</details>

---

### Q2. Purpose of IAM

Which of the following best describes the purpose of an Identity and Access Management (IAM) system?

- A. Managing virtual machine performance
- B. Managing DNS records
- C. Managing identities, authentication, and authorization
- D. Managing application source code

<details>
<summary><b>Show answer</b></summary>

**Correct answer: C. Managing identities, authentication, and authorization**

IAM answers three questions:

1. **Identity:** who or what is this (user, group, service account, role)?
2. **Authentication:** can they prove it (password, MFA, token, certificate)?
3. **Authorization:** what are they allowed to do (policies, roles, permissions)?

**Why the others are wrong:** VM performance is a monitoring and operations concern, DNS records are managed by DNS services, and source code is managed by version control systems.

</details>

---

### Q3. Stolen API token

An attacker obtains a cloud API access token from a compromised workstation. Which security weakness could allow the attacker to continue accessing cloud resources?

- A. Excessive token lifetime and permissions
- B. Disabled DNS resolution
- C. Missing load balancer
- D. Unused virtual networks

<details>
<summary><b>Show answer</b></summary>

**Correct answer: A. Excessive token lifetime and permissions**

A bearer token works for whoever holds it. If the token lives for a long time, the attacker keeps access long after the theft. If the token carries broad permissions, the attacker can do far more than the original task required.

**How to reduce the risk**

- Use short-lived tokens and temporary credentials.
- Scope tokens to the minimum permissions.
- Enforce MFA and conditional access where available.
- Monitor for unusual token use and revoke compromised tokens quickly.

**Why the others are wrong:** DNS resolution, load balancers, and unused virtual networks do not determine whether a stolen token remains valid.

</details>

---

### Q4. Shared Responsibility Model

Which of the following best describes the cloud Shared Responsibility Model?

- A. The cloud provider is responsible for all security configurations.
- B. The customer is responsible for all physical infrastructure security.
- C. Security responsibilities are divided between the cloud provider and the customer.
- D. The customer and provider have identical security responsibilities.

<details>
<summary><b>Show answer</b></summary>

**Correct answer: C. Security responsibilities are divided between the cloud provider and the customer.**

A common way to remember it: the provider is responsible for security **of** the cloud (data centers, hardware, core infrastructure), and the customer is responsible for security **in** the cloud (identities, data, configurations, access policies). The exact split shifts depending on the service model (IaaS, PaaS, SaaS).

**Why the others are wrong:** the provider does not configure your IAM policies or storage permissions for you (A), customers don't secure the provider's physical data centers (B), and the responsibilities are different, not identical (D).

</details>

---

### Q5. Delegated authorization

Which protocol is primarily used for delegated authorization, allowing an application to access resources on behalf of a user?

- A. FTP
- B. OAuth 2.0
- C. SNMP
- D. DHCP

<details>
<summary><b>Show answer</b></summary>

**Correct answer: B. OAuth 2.0**

OAuth 2.0 lets a user grant an application limited access to their resources (for example "let this app read my calendar") without sharing their password. The application receives an access token scoped to what the user approved.

> OAuth 2.0 handles **authorization**. OpenID Connect (OIDC) is built on top of it to handle **authentication**.

**Why the others are wrong:** FTP transfers files, SNMP monitors and manages network devices, and DHCP assigns IP addresses.

</details>

---

## 🟠 AWS

### Q6. Reading an IAM policy

Examine the following AWS IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*"
    }
  ]
}
```

What permissions does this policy provide?

- A. Read-only access to all S3 buckets
- B. Full S3 permissions on all resources covered by the policy
- C. Access only to one specific S3 bucket
- D. Permission to list EC2 instances only

<details>
<summary><b>Show answer</b></summary>

**Correct answer: B. Full S3 permissions on all resources covered by the policy**

- `"Effect": "Allow"` grants access.
- `"Action": "s3:*"` covers every S3 action (read, write, delete, change bucket policies, and so on).
- `"Resource": "*"` applies to all S3 buckets and objects.

Effective access can still be narrowed by other controls such as explicit denies, permission boundaries, service control policies (SCPs), and resource policies. In its own right, though, this policy is overly broad and violates least privilege.

**Why the others are wrong:** the action is `s3:*`, not read-only (A), the resource is `*`, not a single bucket (C), and EC2 actions would use the `ec2:` prefix (D).

</details>

---

### Q7. Who am I? (AWS CLI)

Which AWS CLI command can be used to identify the AWS account ID and IAM identity associated with the currently configured credentials?

- A. `aws iam list-users`
- B. `aws s3 ls`
- C. `aws ec2 describe-instances`
- D. `aws sts get-caller-identity`

<details>
<summary><b>Show answer</b></summary>

**Correct answer: D. `aws sts get-caller-identity`**

```bash
aws sts get-caller-identity
```

It returns the **account ID**, the **ARN** of the calling identity, and the **user ID**. It requires no IAM permissions, so it works with any valid credentials. That makes it a standard first step when you need to confirm what a set of credentials belongs to.

**Why the others are wrong:** the other commands list users, S3 buckets, or EC2 instances, and they need specific permissions that the credentials may not have.

</details>

---

### Q8. Dangerous IAM permission

Which AWS IAM permission is particularly dangerous when granted without appropriate restrictions?

- A. `ec2:DescribeInstances`
- B. `iam:AttachUserPolicy`
- C. `s3:GetBucketLocation`
- D. `cloudwatch:ListMetrics`

<details>
<summary><b>Show answer</b></summary>

**Correct answer: B. `iam:AttachUserPolicy`**

This permission allows attaching a managed policy to a user. An identity holding it can attach a powerful policy such as `AdministratorAccess` to itself, which is a classic **privilege escalation** path. Other IAM permissions in the same risk family include `iam:CreatePolicyVersion`, `iam:PassRole` (with a permissive target), and `iam:PutUserPolicy`.

**Why the others are wrong:** the other three are read-only, metadata-level actions with limited impact.

</details>

---

### Q9. EC2 instance metadata (IMDSv2)

A developer launches an EC2 instance with an IAM role attached. An application running on that instance obtains temporary credentials from the instance metadata service. Which endpoint is commonly associated with IMDSv2?

- A. `http://169.254.169.254/latest/meta-data/`
- B. `http://169.254.169.254/latest/api/token`
- C. `https://169.254.169.254/iam/credentials`
- D. `http://localhost:8080/metadata`

<details>
<summary><b>Show answer</b></summary>

**Correct answer: B. `http://169.254.169.254/latest/api/token`**

IMDSv2 is **session-oriented**. The caller first requests a token with a `PUT` request, then sends that token on later metadata requests:

```bash
# 1. Get a session token
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

# 2. Use the token to read metadata
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/
```

IMDSv1 allowed plain `GET` requests with no token, which made server-side request forgery (SSRF) bugs much easier to turn into credential theft. Requiring IMDSv2 is a recommended hardening step.

**Why the others are wrong:** `/latest/meta-data/` is the metadata tree that IMDSv1 exposes without a token (IMDSv2 requires the token header to read it), and the other two are not valid metadata service endpoints.

</details>

---

### Q10. Risky trust policy

An IAM role has the following trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "*"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

What is the primary security concern?

- A. The role cannot be assumed by any identity.
- B. The trust policy potentially allows principals across AWS accounts to assume the role, subject to other authorization controls.
- C. The role automatically becomes an administrator.
- D. The role can only be assumed by EC2 instances.

<details>
<summary><b>Show answer</b></summary>

**Correct answer: B. The trust policy potentially allows principals across AWS accounts to assume the role, subject to other authorization controls.**

A trust policy defines **who may assume the role**. `"Principal": {"AWS": "*"}` with no conditions means the role trusts any AWS principal, including ones in accounts you don't control. Whether an assumption succeeds also depends on other controls (the caller's own permissions, conditions, SCPs), but the trust boundary itself is effectively open.

**How to fix it**

- Name specific account IDs or role ARNs in `Principal`.
- Add conditions such as `aws:PrincipalOrgID` or `sts:ExternalId`.
- Review roles with Access Analyzer for external access.

**Why the others are wrong:** the role can be assumed (A), a trust policy grants no permissions by itself because permissions come from the role's attached policies (C), and nothing here limits it to EC2 (D).

</details>

---

## 🔵 Microsoft Azure / Entra ID

### Q11. Tenant domain lookup

Identify the domain where the tenant `f2a33211-e46a-4c92-b84d-aff06c2cd13f` is created.

- A. SecureCorp.com
- B. secure-corp.com
- C. SecureCorp.org
- D. secure-corp.org

<details>
<summary><b>Show answer</b></summary>

**Correct answer: D. secure-corp.org**

A tenant ID is a random GUID, so you cannot work out the domain by looking at it. You have to resolve it, which is a common reconnaissance step when assessing a Microsoft 365 / Entra ID environment.

**How to resolve a tenant ID to its domain (in an authorized lab or your own tenant)**

- In the Azure portal, open **Microsoft Entra ID → Overview** and check the primary domain.
- Use the Microsoft Graph API, which can resolve tenant information from a tenant ID with an authenticated token that has the `CrossTenantInformation.ReadBasic.All` permission:

  ```
  GET https://graph.microsoft.com/v1.0/tenantRelationships/findTenantInformationByTenantId(tenantId='<TENANT-ID>')
  ```

  The response includes `defaultDomainName` and `displayName`.

**Why the others are wrong:** the lookup returns `secure-corp.org`; the other options differ in capitalization, hyphenation, or top-level domain (`SecureCorp.com`, `secure-corp.com`, `SecureCorp.org`).

</details>

---

### Q12. Current Azure context

Which Azure CLI command displays the currently authenticated user's subscription and tenant information?

- A. `az account show`
- B. `az identity list`
- C. `az ad user show`
- D. `az role assignment list`

<details>
<summary><b>Show answer</b></summary>

**Correct answer: A. `az account show`**

```bash
az account show
```

It returns the active subscription (name and ID), the tenant ID, and the signed-in user or service principal.

**Why the others are wrong**

- `az identity list` lists managed identities.
- `az ad user show` displays details of a specific Entra ID user.
- `az role assignment list` lists RBAC role assignments.

</details>

---

### Q13. The Owner role

Examine the following Azure RBAC role:

```
Role Name: Owner
Actions: *
NotActions: []
AssignableScopes: ["/"]
```

What is the significance of this role when assigned at the subscription scope?

- A. It provides read-only access to subscription resources.
- B. It provides full management permissions, including the ability to assign Azure RBAC roles.
- C. It only allows virtual machine creation.
- D. It only allows access to billing information.

<details>
<summary><b>Show answer</b></summary>

**Correct answer: B. It provides full management permissions, including the ability to assign Azure RBAC roles.**

`Actions: *` with no `NotActions` grants every management-plane action. The key difference between **Owner** and **Contributor** is that Owner can also manage access by granting roles to other identities. Owner at the subscription scope can therefore control every resource in it and delegate that control.

**Why the others are wrong:** Owner is not read-only (that is the Reader role), and it is not limited to VMs (a built-in role such as Virtual Machine Contributor covers that) or to billing.

</details>

---

### Q14. Microsoft Graph application permission

Which Microsoft Graph permission allows an application to read user profiles across an organization when granted as an application permission with admin consent?

- A. `User.Read`
- B. `User.Read.All`
- C. `Directory.AccessAsUser.All`
- D. `Mail.Send`

<details>
<summary><b>Show answer</b></summary>

**Correct answer: B. `User.Read.All`**

`User.Read.All` allows reading the full profile of every user in the directory. As an **application permission** it works without a signed-in user and requires **admin consent**, which makes it sensitive: a compromised app holding it can enumerate the whole organization.

**Why the others are wrong**

- `User.Read` is a delegated permission that only reads the signed-in user's own profile.
- `Directory.AccessAsUser.All` is a delegated permission that lets an app access the directory as the signed-in user.
- `Mail.Send` allows sending email and has nothing to do with reading profiles.

</details>

---

### Q15. Azure managed identity tokens

An attacker obtains access to a virtual machine that has a system-assigned managed identity. Which endpoint is commonly used by applications to request an access token from the Azure Instance Metadata Service?

- A. `http://169.254.169.254/metadata/identity/oauth2/token`
- B. `https://management.azure.com/identity/token`
- C. `http://localhost:8080/oauth/token`
- D. `https://login.microsoftonline.com/metadata/token`

<details>
<summary><b>Show answer</b></summary>

**Correct answer: A. `http://169.254.169.254/metadata/identity/oauth2/token`**

Applications on the VM request a token from the Instance Metadata Service (IMDS), which is reachable only from inside the VM:

```bash
curl -s -H "Metadata: true" \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/"
```

The returned token carries the permissions of the VM's managed identity, so anyone who gains code execution on the VM can request it. That is why managed identities should be given only the roles they truly need.

**Why the others are wrong:** the other three are not valid IMDS token endpoints.

</details>

---

## 🔴 Google Cloud Platform (GCP)

### Q16. Describe a project

A security researcher knows the Google Cloud project ID `production-app-123`. Which Google Cloud CLI command can be used to retrieve information about the project?

- A. `gcloud projects describe production-app-123`
- B. `gcloud iam project get production-app-123`
- C. `gcloud compute describe production-app-123`
- D. `gcloud storage project list production-app-123`

<details>
<summary><b>Show answer</b></summary>

**Correct answer: A. `gcloud projects describe production-app-123`**

```bash
gcloud projects describe production-app-123
```

It returns the project's number, ID, name, lifecycle state, and creation time (subject to the caller's permissions).

**Why the others are wrong:** the other command forms do not exist in the gcloud CLI.

</details>

---

### Q17. Project IAM policy

Which command can be used to list the IAM policy bindings associated with a Google Cloud project?

- A. `gcloud projects get-iam-policy PROJECT_ID`
- B. `gcloud iam roles list PROJECT_ID`
- C. `gcloud projects list-iam PROJECT_ID`
- D. `gcloud compute iam describe PROJECT_ID`

<details>
<summary><b>Show answer</b></summary>

**Correct answer: A. `gcloud projects get-iam-policy PROJECT_ID`**

```bash
gcloud projects get-iam-policy PROJECT_ID
```

The output lists **bindings**: each maps a role (for example `roles/editor`) to the members (users, groups, service accounts) who hold it. Reviewing it shows who has access to the project and at what level.

**Why the others are wrong:** `gcloud iam roles list` lists role definitions rather than who holds them, and the other two commands are not valid.

</details>

---

### Q18. Service Account Token Creator

Examine the following Google Cloud IAM role. *(The role name was not shown in the original question text. The description matches `roles/iam.serviceAccountTokenCreator`.)*

What is its primary purpose?

- A. Creating Google Cloud projects
- B. Generating access tokens and other supported credentials for service accounts, subject to the role's permissions
- C. Managing Cloud Storage lifecycle policies
- D. Creating Compute Engine disks

<details>
<summary><b>Show answer</b></summary>

**Correct answer: B. Generating access tokens and other supported credentials for service accounts, subject to the role's permissions**

**Service Account Token Creator** (`roles/iam.serviceAccountTokenCreator`) lets a principal generate OAuth 2.0 access tokens, sign JWTs and blobs, and otherwise **impersonate** a service account. It supports legitimate delegated access, where one identity acts as another, but it is also a well-known privilege escalation path. Whoever holds it on a powerful service account effectively holds that account's permissions.

**Why the others are wrong:** creating projects, managing storage lifecycle policies, and creating disks are unrelated to this role.

</details>

---

### Q19. Service Account User

A service account has the following role: `roles/iam.serviceAccountUser`

What is the primary capability associated with this role?

- A. It allows a principal to attach or act as the service account in supported resource workflows through the `iam.serviceAccounts.actAs` permission.
- B. It grants unrestricted access to every service account's access tokens.
- C. It automatically grants Project Owner permissions.
- D. It allows deletion of every service account in the organization.

<details>
<summary><b>Show answer</b></summary>

**Correct answer: A. It allows a principal to attach or act as the service account in supported resource workflows through the `iam.serviceAccounts.actAs` permission.**

With **Service Account User**, a principal can attach a service account to resources such as Compute Engine VMs or Cloud Functions, so the workload runs as that service account.

> **Don't confuse it with Token Creator (Q18).** Service Account User lets you *attach* the service account to a resource; Token Creator lets you *mint tokens* for it directly. If the attached service account is highly privileged, Service Account User can still lead to privilege escalation, because the principal can run code as it.

**Why the others are wrong:** the role does not grant access to every service account's tokens (B), does not grant Owner (C), and does not allow deleting service accounts (D).

</details>

---

### Q20. Compute Engine metadata server

A researcher wants to identify the service account attached to a Compute Engine VM by querying its metadata server. Which endpoint is commonly used?

- A. `http://169.254.169.254/computeMetadata/v1/instance/service-accounts/default/email`
- B. `http://169.254.169.254/latest/iam/credentials`
- C. `https://metadata.google.com/v1/iam`
- D. `http://localhost:8080/service-account`

<details>
<summary><b>Show answer</b></summary>

**Correct answer: A. `http://169.254.169.254/computeMetadata/v1/instance/service-accounts/default/email`**

```bash
curl -s -H "Metadata-Flavor: Google" \
  "http://169.254.169.254/computeMetadata/v1/instance/service-accounts/default/email"
```

The metadata server is only reachable from inside the VM and requires the `Metadata-Flavor: Google` header. Related paths:

- `.../service-accounts/default/aliases`: aliases for the service account
- `.../service-accounts/default/token`: an access token for the service account

**Why the others are wrong:** `/latest/iam/credentials` belongs to AWS, `metadata.google.com/v1/iam` is not a metadata endpoint (the VM-internal hostname is `metadata.google.internal`, which maps to `169.254.169.254`), and `localhost:8080` is not a standard metadata endpoint.

</details>

---

## 🔑 Quick Answer Key

| Q | Topic | Answer |
|---|-------|--------|
| 1 | Least privilege | **B**: Least Privilege |
| 2 | Purpose of IAM | **C**: Identities, authentication, authorization |
| 3 | Stolen token | **A**: Excessive token lifetime and permissions |
| 4 | Shared Responsibility | **C**: Divided between provider and customer |
| 5 | Delegated authorization | **B**: OAuth 2.0 |
| 6 | AWS policy `s3:*` | **B**: Full S3 permissions on all covered resources |
| 7 | AWS identity check | **D**: `aws sts get-caller-identity` |
| 8 | Dangerous AWS permission | **B**: `iam:AttachUserPolicy` |
| 9 | IMDSv2 | **B**: `/latest/api/token` |
| 10 | Trust policy `Principal: *` | **B**: Cross-account principals may assume the role |
| 11 | Tenant domain | **D**: secure-corp.org |
| 12 | Azure context | **A**: `az account show` |
| 13 | Azure Owner role | **B**: Full management incl. assigning roles |
| 14 | Graph app permission | **B**: `User.Read.All` |
| 15 | Azure IMDS token | **A**: `/metadata/identity/oauth2/token` |
| 16 | GCP project info | **A**: `gcloud projects describe` |
| 17 | GCP project IAM policy | **A**: `gcloud projects get-iam-policy` |
| 18 | Token Creator | **B**: Generate tokens for service accounts |
| 19 | Service Account User | **A**: Act as the service account (`actAs`) |
| 20 | GCE metadata | **A**: `.../service-accounts/default/email` |

---

## 🤝 Contributing

Found a mistake or have a better explanation? Open an issue or a pull request.
