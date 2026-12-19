# AWS Security and Team Handoff

This page explains how we handled access and what we need to check before sharing the project.

## Application access

Our application runs in private subnets behind an **internal ALB**. Users can access the password-protected website over HTTPS through CloudFront. CloudFront forwards requests through its private VPC origin to the internal ALB over HTTP, with the ALB security group allowing traffic from the CloudFront service-managed security group. Caching is disabled so authenticated application responses are not shared through the cache.

The public demo passed its health check and rejected anonymous website access with HTTP 401. HTTPS protects the viewer-to-CloudFront connection; the private origin hop is not TLS-encrypted. Keep the demo password private.

We used IAM roles for the EC2 application, Lambda and ECS tasks. The EC2 role's S3 access was tested during the project.

## IAM users

We created three role-based IAM users alongside one existing user. However, creating a user does not mean they can already sign in.

We still need to check each person's access, console sign-in setup and MFA. AWS Team invitations are different from IAM user accounts.

We should not describe the current setup as fully least-privilege without checking all permissions.

## Keep these out of GitHub

- AWS access keys and session tokens
- Passwords and private keys
- Real `.env` files
- Logs or screenshots that show credentials
- Live AWS account IDs, private resource identifiers, internal DNS names and student contact details
- Private S3 files that should not be shared

Use IAM roles where possible instead of saving AWS keys in code.

## Files still needed

Before calling the GitHub repository complete, we need to add and review:

1. Website and router code
2. Docker files and dependencies
3. AWS experiment scripts, results and charts
4. CloudFormation import template
5. Lambda and ECS code
6. Deployment steps that we have tested

We should also test the uploaded files before saying that someone else can deploy the project from scratch.

## AWS costs

Some services can keep charging while they run, including EC2 and NAT. Check the resources and save any needed results before stopping or deleting anything.

Updating GitHub does not change the AWS deployment.
