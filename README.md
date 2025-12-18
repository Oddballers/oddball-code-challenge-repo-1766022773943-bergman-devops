# oddball-code-challenge-repo-1766022773943-bergman-devops

# Coding Challenge

## Problem Description
Hello Josh, this coding challenge is designed for a Devops position and is set at an intermediate level. You will be working with AWS services, Terraform, and container orchestration. Your task is to create a simple infrastructure setup using Terraform that provisions an ECS cluster, an EC2 instance, and an S3 bucket.

## Requirements
1. Create a Terraform script that provisions:
   - An ECS cluster.
   - An EC2 instance.
   - An S3 bucket for storing application logs.
2. Use appropriate tags for resources.
3. Ensure that the EC2 instance can access the S3 bucket.
4. The infrastructure should be deployed in a specified region (e.g., us-east-1).
5. Include a README file with instructions on how to deploy the infrastructure.

## Technical Specifications  
- Use Terraform version 1.0 or higher.
- The code should be written in HCL (HashiCorp Configuration Language).
- Follow AWS best practices for resource naming and tagging.

## Starter Files

### File 1: main.tf
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ec2_instance" "example" {
  ami           = "ami-0c55b159cbfafe1f0" # Example AMI ID (replace with a valid one)
  instance_type = "t2.micro"

  tags = {
    Name = "ExampleInstance"
  }
}

resource "aws_s3_bucket" "logs" {
  bucket = "my-unique-bucket-name-123456"
  
  tags = {
    Name = "LogsBucket"
  }
}

resource "aws_ecs_cluster" "example" {
  name = "ExampleCluster"
}
```

### File 2: variables.tf  
```hcl
variable "region" {
  description = "The AWS region to deploy resources in."
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type."
  default     = "t2.micro"
}

variable "bucket_name" {
  description = "Name of the S3 bucket."
  default     = "my-unique-bucket-name-123456"
}
```

### File 3: outputs.tf
```hcl
output "instance_id" {
  value = aws_ec2_instance.example.id
}

output "s3_bucket_name" {
  value = aws_s3_bucket.logs.bucket
}

output "ecs_cluster_name" {
  value = aws_ecs_cluster.example.name
}
```

## Sample Data (if applicable)
N/A

## Evaluation Criteria
- Correctness of the infrastructure setup.
- Use of best practices in Terraform and AWS.
- Clarity and completeness of the README file.
- Proper use of variables and outputs in Terraform.

## Submission Instructions
Please submit your Terraform files (main.tf, variables.tf, outputs.tf) along with the README file in a zip format. Ensure that your code is well-organized and easy to follow.