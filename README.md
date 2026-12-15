# AWS Security Lab and Audit Tool

This lab builds an isolated EC2 instance and uses a read-only Python tool to check two resources from the deployment.

## Project 2 — Secure AWS Infrastructure Deployment

CloudFormation creates a VPC with a private subnet, an EC2 instance with an encrypted root volume, and an IAM instance role. The instance has no public IP or inbound rules. Its role can look up the location of one private, encrypted S3 bucket. The CloudShell user running the audit is a separate identity from the EC2 role.

### Deploy

Use an AWS account confirmed to be on the **Free Plan**. Select **Canada (Central)** and open the standard AWS CloudShell environment. Upload the ZIP using **Actions → Upload file**, then run:

```bash
unzip -o aws-security-projects.zip
cd aws-security-projects
```

Run the following block in CloudShell. It detects the root-device name from the same Amazon Linux image the template uses. A stack can take several minutes.

```bash
bash <<'DEPLOY'
set -euo pipefail
region=ca-central-1
stack=security-portfolio-lab
ami=$(aws ssm get-parameter --region "$region" \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query 'Parameter.Value' --output text)
root_device=$(aws ec2 describe-images --region "$region" --image-ids "$ami" \
  --query 'Images[0].RootDeviceName' --output text)
case "$root_device" in
  /dev/*) ;;
  *) echo "Unexpected AMI root device: $root_device" >&2; exit 1 ;;
esac
aws cloudformation deploy --region "$region" --stack-name "$stack" \
  --template-file lab.yaml --capabilities CAPABILITY_IAM \
  --parameter-overrides RootDeviceName="$root_device" --no-fail-on-empty-changeset
DEPLOY
```

If deployment fails, open **CloudFormation → security-portfolio-lab → Events** and read the first resource-specific failure. If the account requires a Paid Plan for a service, keep the Free Plan and use the offline demo to validate the audit logic while diagnosing the restriction. An offline demo does not verify an AWS deployment.

### Verify

1. In **CloudFormation → Outputs**, note the instance ID, bucket name, and policy ARN.
2. In **EC2 → Instances**, confirm the instance is running, has no public IPv4 address, and its security group has no inbound rules. In **EC2 → Volumes**, confirm the root volume shows encryption enabled.
3. In **CloudTrail → Event history**, filter by event name `RunInstances` and confirm the event matches your lab instance. Event history can take several minutes to populate.
4. Verify MFA separately on your own AWS sign-in. The stack does not change your login security settings.

## Project 3 — AWS Cloud Security Audit Tool

The tool checks one bucket's four bucket-level Block Public Access settings and whether AWS classifies its bucket policy as public. It also reads the current default version of one managed IAM policy and flags an Allow statement with a wildcard action and all resources. The IAM check is a rule for review, not an evaluation of effective permissions. The S3 checks cover the bucket settings and policy, not every possible access path.

Run the offline demo. The example intentionally includes both passing results and findings.

```bash
python3 aws_security_audit.py --demo
```

After deployment, run the live audit. The commands get the bucket and policy from the stack outputs.

```bash
bash <<'AUDIT'
set -euo pipefail
region=ca-central-1
stack=security-portfolio-lab
if ! python3 -c 'import boto3' 2>/dev/null; then
  python3 -m pip install --user boto3
fi
bucket=$(aws cloudformation describe-stacks --region "$region" --stack-name "$stack" \
  --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue | [0]" --output text)
policy_arn=$(aws cloudformation describe-stacks --region "$region" --stack-name "$stack" \
  --query "Stacks[0].Outputs[?OutputKey=='PolicyArn'].OutputValue | [0]" --output text)
python3 aws_security_audit.py --region "$region" --bucket "$bucket" \
  --policy-arn "$policy_arn" | tee live-audit.txt
AUDIT
```

Record what you personally verified, including any checks you ran only in demo mode. Add sanitized screenshots and the live audit report only after your run. Remove account IDs, ARNs, credentials, and other private details before uploading to GitHub.

## Cleanup

After saving evidence, keep the S3 bucket empty and delete the **security-portfolio-lab** stack from CloudFormation. This is permanent and deletes the disposable lab resources. Confirm the stack reaches `DELETE_COMPLETE`.

## AWS references

- [AWS Free account plans](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)
- [AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html)
- [CloudFormation IAM capabilities](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/control-access-with-iam.html)
- [CloudTrail event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)
