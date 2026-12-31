# MERN App Deployment on AWS (ECR, ECS Fargate, Terraform, GitHub Actions)

A small MERN login application, containerized with Docker and deployed to AWS with an automated CI/CD pipeline.

This is a learning project. It started from an existing [starter repository](https://github.com/MuzamilKahloon/Unit-Testing), which I ran, studied, updated and deployed to my own AWS account.

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|git push| GH[GitHub Actions]
    GH -->|test, build, push| ECR[Amazon ECR]
    GH -->|redeploy via OIDC| ECS[ECS Fargate]
    ECR --> ECS
    User[Browser] --> NGINX
    subgraph ECS task
        NGINX[nginx + React] --> API[Express API] --> DB[(MongoDB)]
    end
    TF[Terraform] -.creates.-> ECR
    TF -.creates.-> ECS
```

## Tech stack

| Area | Tools |
|---|---|
| Frontend | React, Vite, nginx |
| Backend | Node.js, Express, JWT, bcrypt |
| Database | MongoDB |
| Containers | Docker, Docker Compose |
| Cloud | Amazon ECR, ECS Fargate, IAM, SSM Parameter Store, CloudWatch |
| Automation | Terraform, GitHub Actions |

## Features

- Login with hashed passwords, expiring tokens and rate limiting
- Smoke tests for a correct login and a wrong password
- Images tagged with `latest` and the commit SHA
- Deployment through OIDC, with no AWS keys stored in GitHub
- Secrets kept in SSM Parameter Store

## Project structure

```
backend/             Express API and Dockerfile
frontend/            React app, nginx config and Dockerfile
terraform/           AWS infrastructure
.github/workflows/   CI/CD pipeline
docker-compose.yml   Local environment
```

## Run locally

```bash
cp .env.example .env
docker compose up --build
```

Open http://localhost:8080 and sign in with `admin` / `change-me-123` (local sample values only).

## Deploy to AWS

Requirements: an AWS account, AWS CLI, Terraform, Docker and GitHub CLI. **These resources cost money while they exist.**

1. Create `terraform/terraform.tfvars` (never commit it):

   ```hcl
   admin_password    = "a-strong-password"
   github_sub_prefix = "value from: gh api /repos/OWNER/REPO/actions/oidc/customization/sub"
   my_ip_cidr        = "YOUR_IP/32"
   ```

2. Create the image repositories:

   ```bash
   cd terraform
   terraform init
   terraform apply "-target=aws_ecr_repository.app"
   cd ..
   ```

3. Build and push the first images:

   ```bash
   ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
   REG=$ACCOUNT.dkr.ecr.ap-south-1.amazonaws.com
   aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin $REG
   for s in frontend backend; do
     docker build --platform linux/amd64 -t $REG/mern-$s:latest ./$s
     docker push $REG/mern-$s:latest
   done
   ```

4. Create the rest and connect GitHub:

   ```bash
   terraform -chdir=terraform apply
   gh variable set AWS_ROLE_ARN --body "$(terraform -chdir=terraform output -raw github_role_arn)"
   ```

5. Push to `main`. The pipeline tests, builds, pushes and redeploys.

## Challenges and solutions

| Challenge | Solution |
|---|---|
| Terraform repository not found on Linux Mint Debian Edition | Used the Debian codename `trixie` |
| Docker Compose plugin missing | Installed it separately |
| Website timed out while the task was healthy | Found my public IP was changing and adjusted the security group |
| GitHub Actions could not assume the AWS role | Matched the IAM trust policy to GitHub's exact OIDC subject |

## Limitations and next steps

- MongoDB data is lost when the task is replaced; move to MongoDB Atlas or DocumentDB.
- Add a load balancer with HTTPS for a stable, secure address.
- Upgrade the Docker images to the Node version required in `package.json`.
- Add unit tests and remote Terraform state.

## Cleanup

```bash
terraform -chdir=terraform destroy
gh variable delete AWS_ROLE_ARN
```
