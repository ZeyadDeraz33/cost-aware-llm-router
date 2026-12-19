# Cost-Aware LLM Router — AWS Cloud Project

This is our CS489 Cloud Computing project. We built a router that chooses between a small and a large language model based on the question. Our goal is to get better answers without always using the slower model.

We first tested two routing approaches, then deployed the application and tested the router overhead on AWS.

**Live demo:** [Open the LLM Router website](https://d2ye3gj26oevfd.cloudfront.net). Access requires the demo credentials shared privately by the team.

## 1. The problem

Using the small model for every question is fast, but it can give more wrong answers. Using the large model improves accuracy, but it takes longer.

We want the router to choose the model that makes more sense for each question.

## 2. Our approaches

**Baseline:** TF-IDF + Logistic Regression. It learns when the large model is likely to help.

**Proposed approach:** A cost-aware router. It looks at the expected accuracy improvement and the extra time needed by the large model. For multiple-choice questions, it uses results from the validation data. For other questions, it uses simple question features and prediction models.

The main decision is:

```text
expected_gain - lambda * max(large_latency - small_latency, 0) > 0
```

We used `lambda = 0.14`, selected using the validation set.

Our models are **Qwen2.5-0.5B-Instruct** and **Qwen2.5-3B-Instruct**, served using llama.cpp.

## 3. AWS architecture

```mermaid
flowchart TD
    User[User] -->|HTTPS| CF[Amazon CloudFront]
    CF -->|Private VPC origin — HTTP| ALB[Internal Application Load Balancer]
    ALB --> ASG[Auto Scaling Group]
    ASG --> EC2[EC2 Docker application]
    EC2 --> Website[Website and API]
    Website --> Baseline[Baseline router]
    Website --> Proposed[Proposed router]
    Baseline --> Small[Qwen 0.5B]
    Baseline --> Large[Qwen 3B]
    Proposed --> Small
    Proposed --> Large
    EC2 --> S3[(Private S3 bucket)]
    EC2 --> CW[CloudWatch]
    S3 --> Lambda[Lambda auditor]
    ECR[ECR] --> ECS[ECS Fargate test]
```

We used:
- **VPC:** Two public subnets and two private subnets, with the needed routing and security groups.
- **EC2:** A private `m7i-flex.large` instance running the Docker application.
- **CloudFront:** Public HTTPS access through a private VPC origin. Website authentication is still enabled, and caching is disabled for dynamic requests.
- **ALB + ASG:** An internal load balancer and Auto Scaling Group.
- **S3:** Private storage with encryption and versioning.
- **IAM:** Roles for the EC2 application and other AWS services.
- **CloudWatch:** Logs, dashboard and alarm.
- **Lambda:** S3 auditing.
- **ECR + ECS:** Container image and a Fargate evaluation task.
- **CloudFormation:** Imported 22 existing resources into a stack.

CloudFront provides the public HTTPS link while the load balancer and EC2 instances remain private. The deployment check returned HTTP 200 for `/health` and HTTP 401 for anonymous website access. The private origin connection uses HTTP.

## 4. Experiment results

We used 1,500 questions: 900 for training, 300 for validation and 300 for testing.

| Approach | Accuracy | Correct / 300 | Recorded inference latency | Large model usage |
|---|---:|---:|---:|---:|
| Always Small | 46.00% | 138 | 0.469 s | 0% |
| Always Large | 84.00% | 252 | 1.377 s | 100% |
| Baseline | 50.67% | 152 | 0.489 s | 10.67% |
| **Proposed** | **78.67%** | **236** | **0.823 s** | **77%** |

The proposed approach improved accuracy by **28 percentage points** compared with the baseline. That means **84 more correct answers** out of 300.

It was slower than the baseline, but about **40.2% faster than Always Large** in the recorded inference results.

### What we measured on AWS

We measured the time taken by each router to make its decision:

| Router | AWS router overhead |
|---|---:|
| Baseline | 0.675 ms |
| Proposed | 2.481 ms |

**Important:** The accuracy and inference latency table uses results recorded in our earlier dataset. We replayed those results during the AWS evaluation. We did **not** run a fresh 300-question end-to-end model benchmark on AWS. The router overhead numbers were measured on AWS.

We use latency as a way to represent computational cost. It is **not** the actual AWS price per question.

## 5. What is in this repository?

Right now, this GitHub repository contains the project overview and AWS documentation. The application code, Docker files, experiments, models and AWS templates are being prepared for upload.

- [AWS infrastructure](docs/AWS_INFRASTRUCTURE.md)
- [Experiments and results](docs/AWS_EVALUATION.md)
- [Security and team handoff](docs/SECURITY_AND_HANDOFF.md)

The CloudFormation stack imported resources that were already running. This does not mean we tested creating the whole AWS environment from zero.

## 6. Notes

Keep AWS keys, passwords, private keys and other secrets out of GitHub. Check permissions before sharing datasets or project files.

The AWS services may still cost money while running, especially EC2 and NAT. We should check the resources before leaving them running.
