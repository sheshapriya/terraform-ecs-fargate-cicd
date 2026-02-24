# Terraform ECS Fargate CI/CD Deployment using GitHub Actions (OIDC)

## 📌 Project Overview
This project implements an end-to-end CI/CD pipeline for deploying a containerized web application to AWS ECS Fargate behind an Application Load Balancer (ALB) using Terraform for Infrastructure as Code and GitHub Actions with OIDC for secure deployments.

It enables automated build, push, and rolling updates of container images without storing AWS credentials in GitHub.

---

## 🧨 Problem Statement
Manual deployment of containerized applications to cloud infrastructure is time-consuming and error-prone.

Using static AWS credentials in CI/CD pipelines introduces security risks such as credential leakage and unauthorized access.

---

## 🛠️ Solution Implemented
Designed and deployed an automated CI/CD pipeline that:

- Provisions AWS infrastructure using Terraform
- Builds Docker images on code commit
- Pushes images securely to Amazon ECR
- Registers new ECS task definitions automatically
- Updates ECS Fargate service with rolling deployments
- Uses GitHub OIDC for secure, temporary AWS access
- Stores Terraform state remotely in S3 with DynamoDB locking

---

## 🧰 AWS Services Used
- Amazon ECS (Fargate)
- Application Load Balancer (ALB)
- Amazon ECR
- Amazon VPC
- AWS IAM (OIDC Role)
- Amazon S3 (Terraform Backend)
- Amazon DynamoDB (State Locking)
- Amazon CloudWatch Logs

---

## 🔄 Automation Workflow
GitHub Code Commit  
↓  
GitHub Actions Workflow  
↓  
Docker Image Build  
↓  
Push to Amazon ECR  
↓  
Register ECS Task Definition  
↓  
Update ECS Service  
↓  
Rolling Deployment via ALB  

---

## 🏗️ System Architecture

![Architecture Diagram](architecture.png)

---

## 📈 Key Outcomes
- Eliminated manual deployment process  
- Implemented secure CI/CD using OIDC (no static AWS keys)  
- Enabled automated container rollouts  
- Ensured infrastructure consistency using Terraform  
- Implemented remote Terraform state management  

---