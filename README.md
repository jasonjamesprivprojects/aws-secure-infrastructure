# Secure AWS Infrastructure Deployment

## Project Overview
Deployed and verified a secure AWS cloud environment using
AWS CloudFormation, focusing on network isolation, access
control, encryption and security monitoring.

## Technologies Used
- Amazon EC2
- Amazon VPC
- AWS IAM
- Amazon S3
- AWS CloudTrail
- AWS CloudFormation
- Amazon EBS
- YAML

## Infrastructure Configuration
- Deployed an Amazon Linux 2023 EC2 instance.
- Created a custom VPC and private subnet.
- Disabled public IPv4 address assignment.
- Configured a security group with no inbound rules.
- Created a restricted IAM role.
- Enabled EBS storage encryption.
- Configured S3 Block Public Access.

## Security Verification

| Security Control | Result |
|---|---|
| EC2 Instance Health | Passed |
| Private IP Configuration | Verified |
| Inbound Traffic Restrictions | Verified |
| EBS Encryption | Enabled |
| S3 Public Access | Blocked |
| IAM Least Privilege | Verified |
| CloudTrail Event History | Verified |

## IAM Access Control
Applied the principle of least privilege by restricting
the EC2 role to the s3:GetBucketLocation action on a
specific S3 bucket.

## Security Monitoring
Reviewed AWS CloudTrail Event History to verify the
RunInstances API event associated with the infrastructure
deployment.

## Infrastructure as Code
The lab.yaml file contains the CloudFormation template
used to provision the infrastructure.

## Skills Demonstrated
- Cloud infrastructure deployment
- Network security
- Identity and access management
- Data encryption
- Security auditing
- Infrastructure as Code
- Cloud activity monitoring

