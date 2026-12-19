# AWS Infrastructure

This page explains what we set up on AWS for our CS489 project.

## Main services

| Service | What we used it for |
|---|---|
| VPC | Our own network, with two public and two private subnets |
| Internet Gateway + NAT | Network access where needed |
| EC2 | Runs the Docker application on a private `m7i-flex.large` instance |
| CloudFront | Public HTTPS website access using a private VPC origin, with caching disabled |
| ALB | Internal load balancer for the application |
| Auto Scaling Group | Manages application instances; configured with minimum 1 and maximum 2 |
| S3 | Private project storage with encryption and versioning |
| IAM | Roles and permissions for AWS services |
| CloudWatch | Logs, monitoring dashboard and alarm |
| Lambda | S3 auditing function |
| ECR + ECS | Container image and a one-off Fargate evaluation task |
| CloudFormation | Imported 22 existing AWS resources into one stack |

## Main AWS resources

Our deployment is in `eu-north-1` (Stockholm).

| Resource | Project configuration |
|---|---|
| VPC | Private project network |
| EC2 | Private application instance |
| ASG | Application Auto Scaling Group |
| Launch template | Application instance configuration |
| Internal ALB | Private application load balancer |
| S3 bucket | Private, encrypted project storage |
| EC2 IAM role | Application permissions |
| CloudFormation stack | Imported core infrastructure |
| CloudFront | Public HTTPS distribution with a private VPC origin |

Account IDs, internal DNS names and live resource identifiers are kept in private team documentation instead of this repository.

## What we checked

We configured the private network, Docker application, internal ALB, ASG, S3 access, CloudWatch, Lambda and ECS task.

The CloudFormation import finished with `IMPORT_COMPLETE`. The drift check reported `IN_SYNC` at that point, before CloudFront was added.

CloudFront was added later. We verified the HTTPS endpoint, HTTP 200 from `/health`, and HTTP 401 for anonymous website access. The existing ALB security group also received an inbound rule from CloudFront's VPC origin security group. The imported core stack has not been checked for drift again after this change.

## What we should not claim

- The ALB remains internal. Public access is through CloudFront, not direct access to the ALB or EC2.
- Configuring an ASG does not automatically prove that scaling under load worked. We need the load-test evidence for that.
- CloudFormation **imported** existing resources. We did not prove that this template can create everything from zero.
- These notes describe our recorded setup and the latest CloudFront deployment checks; they are not a continuous health check.
