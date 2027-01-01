
"Before You Start" Answers

1. Why should an application avoid storing access keys? → Static access keys never expire automatically and can be leaked via Git commits, AMIs, or logs, giving attackers permanent access to your AWS account.
2. Who is allowed to assume a role? → Any trusted principal explicitly defined in the role's Trust Policy (Principal + sts:AssumeRole), such as an AWS service (ec2.amazonaws.com), an IAM user/role, a cross-account principal, or a federated OIDC/SSO identity.
3. What is the role allowed to do after it is assumed? → Only the specific API actions and resources allowed by the Permission Policy attached to that role (further bounded by any SCPs or permission boundaries).
4. Why do temporary credentials expire? → Expiration limits the blast radius if a session token is ever exposed, forcing workloads to re-authenticate and refresh short-lived credentials via AWS STS.


"Check Your Understanding" Answers

1. Does an EC2 trust policy grant permission to read an S3 object? → No. A trust policy only defines who (ec2.amazonaws.com) can assume the role; a separate permission policy is required to grant s3:GetObject.
2. What must change if Lambda, rather than EC2, needs to assume the role? → Change the Principal.Service in the Trust Policy from "ec2.amazonaws.com" to "https://amazonaws.com".
3. Why is an instance role safer than storing an IAM user's keys on EC2? → The instance profile automatically fetches and rotates temporary STS credentials (AccessKeyId, SecretAccessKey, SessionToken) via EC2 instance metadata, leaving zero long-lived secrets on disk or in code.
4. What should happen when temporary credentials expire? → The workload (AWS CLI, SDK, or instance metadata service) automatically refreshes and requests a new temporary STS session before the old session token expires.
