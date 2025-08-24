# oddball-code-challenge-repo-1756043711274

# Coding Challenge

## Problem Description
Hello, [User Name]. You are an expert technical interviewer. We are excited to present you with a coding challenge to evaluate your skills for the DevOps Engineer position at Oddball. This challenge will test your ability to create and manage CI/CD pipelines, utilize infrastructure as code tools, and automate processes effectively.

Your task is to create a simple CI/CD pipeline using GitHub Actions that builds, tests, and deploys a sample application to AWS. This application will use Docker containers and will be deployed to an ECS cluster. Additionally, you will write an Ansible playbook to configure the application environment.

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Builds a Docker image from a provided Dockerfile.
   - Runs unit tests on the application.
   - Deploys the Docker image to an Amazon ECS service.
   
2. **Infrastructure as Code**: Use Terraform to provision the necessary AWS resources, including:
   - An ECS cluster
   - An S3 bucket for storing application artifacts
   - An RDS instance for the application's database

3. **Ansible Playbook**: Create an Ansible playbook to:
   - Install necessary dependencies on the target EC2 instance.
   - Ensure that the application is running and accessible.

4. **Documentation**: Document the process of setting up and running the CI/CD pipeline, including prerequisites, commands to run, and any configurations needed.

## Technical Specifications
- You will be provided with starter code files that include:
  - A sample application codebase.
  - A Dockerfile for building the application.
  - A basic Terraform configuration file.
  - An initial Ansible playbook.
- You need to identify and fix any bugs present in these starter files to ensure everything works as intended.

### Starter Code Files

**1. `Dockerfile`**
```dockerfile
FROM node:14

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

CMD ["npm", "start"]
```

**2. `terraform/main.tf`**
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecs_cluster" "app_cluster" {
  name = "app-cluster"
}

resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-app-bucket-unique-id"
  acl    = "private"
}

resource "aws_db_instance" "app_db" {
  identifier         = "mydb"
  allocated_storage   = 20
  engine            = "mysql"
  instance_class    = "db.t2.micro"
  name              = "mydb"
  username          = "user"
  password          = "password"
  skip_final_snapshot = true
}
```

**3. `ansible/playbook.yml`**
```yaml
---
- hosts: all
  tasks:
    - name: Install Node.js
      apt:
        name: nodejs
        state: present

    - name: Start the application
      command: npm start
      args:
        chdir: /path/to/your/app
```

## Evaluation Criteria
- **Functionality**: Does the CI/CD pipeline work as expected? Are the resources provisioned correctly?
- **Code Quality**: Is the code organized, readable, and follows best practices?
- **Documentation**: Is the setup process well documented and easy to follow?
- **Problem Solving**: How effectively did you identify and fix bugs in the starter files?
- **Security Practices**: Are security considerations taken into account, particularly in the Ansible playbook and Terraform configuration?

## Submission Instructions
1. Fork the provided GitHub repository containing the starter code files.
2. Implement the required features and fix any bugs.
3. Document your setup process in a `README.md` file in the repository.
4. Once completed, submit a pull request to the original repository.

You have 90 minutes to complete this challenge. Good luck!