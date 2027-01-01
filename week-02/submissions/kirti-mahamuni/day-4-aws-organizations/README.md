# Week 2 - Day 4: AWS Organizations, SCPs & IAM Identity Center

## Name
Kirti Mahamuni

## Core Concepts Explained

### 1. Organization, Root, Management Account, Member Account & OU
- **AWS Organization:** A central governance service that groups multiple AWS accounts for unified policy management, security controls, and billing.
- **Organization Root:** The top parent container inside the AWS Organizations hierarchy (distinct from the single-account AWS root user).
- **Management Account:** The administrative payer account that manages the organization, OUs, SCPs, Identity Center, and pays the consolidated bill (no workloads should run here).
- **Member Account:** Isolated workload accounts (such as `CloudAdhar-Dev`) that contain application resources and inherit policies from their parent OU.
- **Organizational Unit (OU):** A logical folder of member accounts (such as `Dev-Env`) used to apply shared Service Control Policies across similar environments.

### 2. Why an SCP Is a Guardrail Rather Than a Permission Grant
- A **Service Control Policy (SCP)** defines the **maximum** available permissions for principals in member accounts—it never grants permissions by itself.
- Effective permissions require **Identity Policy / Permission Set `Allow` AND SCP `Allow` AND No `Explicit Deny`**.
- An explicit `Deny` in an SCP always overrides an `Allow` in an identity policy or permission set (though SCPs do not restrict the management account).

### 3. Why IAM Identity Center Is Preferred Over Duplicate IAM Users
- **IAM Identity Center** provides centralized workforce Single Sign-On (SSO) with MFA from one access portal across all AWS accounts.
- Instead of creating duplicate IAM users with long-lived access keys in every account, Identity Center issues short-lived temporary AWS STS sessions (`AWSReservedSSO_...`), reducing credential sprawl and blast radius.

### 4. Difference Between a Permission Set and an SCP
- **Permission Set:** An IAM permission template assigned to Identity Center users/groups for specific AWS accounts; it provisions an IAM role (`AWSReservedSSO_...`) that **grants** permissions.
- **SCP (Service Control Policy):** An organization-level boundary attached to Root, an OU, or a member account that **caps** the maximum actions allowed in that account—even for administrators.

### 5. Before vs. After S3 Bucket Creation Result
- **Before Account Move (`CloudAdhar-Dev` directly under Root):** Running `aws s3api create-bucket` succeeded because `CloudAdhar-Admin` allowed `s3:CreateBucket` and `Dev-Env`'s deny SCP did not apply yet.
- **After Account Move (`CloudAdhar-Dev` moved into `Dev-Env` OU):** Running the exact same `aws s3api create-bucket` command failed with `AccessDenied` due to an explicit deny in a Service Control Policy—even though the user session and permission set remained unchanged.

### 6. Consolidated Billing
- **Consolidated Billing** combines usage charges across the management account and all linked member accounts into one single bill paid by the management account.
- It provides per-account cost visibility in Cost Explorer (`Group by: Linked account`) while pooling eligible volume discounts across the organization.

---

## Architecture Diagrams & Policies Added
- `diagrams/aws-organizations-architecture.drawio` — Editable multi-account architecture comparing a single shared account against an AWS Organization with `Dev-Env` OU, SCP guardrails, Identity Center STS access, and consolidated billing.
- `diagrams/permission-flow.png` — Evaluation flow (`Permission Set Allow + SCP Explicit Deny = Final Result: Deny`).
- `policies/deny-s3-create-bucket-scp.json` — Customer-managed SCP explicitly denying `s3:CreateBucket`.

## Screenshots Added (Sensitive Details Masked)
- `screenshots/organization-tree-masked.png` — Organization hierarchy showing Root, management account, `Dev-Env` OU, and member account.
- `screenshots/sts-identity-masked.png` — `aws sts get-caller-identity` confirming an `AWSReservedSSO_CloudAdhar-Admin` temporary session.
- `screenshots/s3-before-scp.png` — Successful S3 bucket creation and deletion before moving the account into `Dev-Env`.
- `screenshots/scp-access-denied-masked.png` — Explicit SCP `AccessDenied` on `CreateBucket` after moving `CloudAdhar-Dev` into `Dev-Env`.

## Cleanup
- Deleted the pre-SCP test S3 bucket (`aws s3api delete-bucket`) and verified no post-SCP bucket was created.
- Moved `CloudAdhar-Dev` back under Organization `Root` without closing the member account.
- Signed out of the IAM Identity Center access portal and closed the incognito session.

## LinkedIn Post
https://lnkd.in/p/dt9eQsYT
