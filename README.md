# Task 3: Infrastructure as Code (IaC) with Terraform

## Objective:
Provision a local Docker container using Terraform on an Ubuntu EC2 instance.

## Tools Used:
- Terraform 
- Docker 
- EC2 Ubuntu 24.04

## Steps Performed:

1. **Setup Environment**
   - Launched EC2 Ubuntu 24.04
   - Installed Docker and Terraform

2. **Terraform Configuration**
   - Used Docker provider
   - Created `main.tf` with the following resources:
     - docker_image for nginx
     - docker_container with port mapping 8080:80

3. **Execution**
   - terraform init
   - terraform plan
   - terraform apply -auto-approve
   - Verified container running on port 8080
   - terraform state list` to check resources
   - terraform destroy` to clean up

## Output Verification:

- Checked running container:
docker ps

Accessed Nginx:
http://localhost:8080
## Outcome
This project demonstrates:
- Terraform initialization and execution
- Container provisioning using Infrastructure as Code (IaC)
- Resource state tracking and cleanup
