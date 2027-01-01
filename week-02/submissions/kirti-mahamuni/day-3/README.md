# Week 2 - Day 3: IAM Roles and STS

## Name
Kirti Mahamuni

## Topics Practiced
- Trust policy vs permission policy
- STS AssumeRole
- EC2 role and instance profile
- Cross-service role assumption
- Temporary credentials
- Least-privilege S3 access

## What I Built
Attached a least-privilege IAM role (`Week2Day3EC2S3ReadRole`) to an Amazon Linux EC2 instance via an instance profile, enabling the instance to list and read objects from a specific S3 bucket using temporary AWS STS credentials without storing permanent access keys.

## Allowed Test
- Verified `aws configure list` showed no static IAM user credentials configured.
- Verified `aws sts get-caller-identity` returned an `assumed-role/Week2Day3EC2S3ReadRole` session.
- Successfully listed the test S3 bucket (`aws s3 ls`) and read `day3-test.txt` (`aws s3 cp ... -`).

## Denied Test
- Attempted to upload `/tmp/write-test.txt` to the S3 bucket using `aws s3 cp`, which failed with `AccessDenied` on `PutObject` because the inline permission policy (`ReadOneTrainingBucket`) only grants `s3:ListBucket` and `s3:GetObject`.

## What I Learned
- A **Trust Policy** defines **WHO** can assume an IAM role (in this lab, the `ec2.amazonaws.com` service principal via `sts:AssumeRole`).
- A **Permission Policy** defines **WHAT** actions and resources the assumed role session is allowed to access.
- An **Instance Profile** acts as the container that delivers the IAM role's temporary STS credentials automatically to the EC2 instance.

## Where I Got Stuck
No blocker.

## Cleanup
Terminated the test EC2 instance, emptied and deleted the test S3 bucket, and deleted `Week2Day3EC2S3ReadRole` (along with its inline policy and instance profile).

## LinkedIn Post
[LinkedIn Post URL](https://lnkd.in/p/ddAegnbk)
