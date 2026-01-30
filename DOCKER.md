# Docker Instructions for Simple Node.js Application

This document provides instructions for building and running the containerized Node.js application.

## Application Overview

- **Application Type:** Simple Node.js HTTP Server
- **Port:** 3000
- **Response:** Returns "Hello World!" to all HTTP requests
- **Dependencies:** None (uses Node.js built-in modules only)

## Prerequisites

- Docker installed on your system
- Docker daemon running

## Building the Docker Image

To build the Docker image, run the following command from the repository root:

```bash
docker build -t simple-nodejs-app:latest .
```

This will:
- Use Amazon Linux 2023 as the base image
- Install Node.js 18
- Create a non-root user (appuser) for security
- Copy the application files
- Expose port 3000

## Running the Container

### Basic Run Command

```bash
docker run -d -p 3000:3000 --name simple-nodejs-app simple-nodejs-app:latest
```

### Run with Logs Visible

```bash
docker run -p 3000:3000 --name simple-nodejs-app simple-nodejs-app:latest
```

### Run on a Different Host Port

If port 3000 is already in use on your host, you can map to a different port:

```bash
docker run -d -p 8080:3000 --name simple-nodejs-app simple-nodejs-app:latest
```

This maps host port 8080 to container port 3000.

## Testing the Application

Once the container is running, test the application:

### Using curl

```bash
curl http://localhost:3000
```

Expected response:
```
Hello World!
```

### Using a Web Browser

Open your browser and navigate to:
```
http://localhost:3000
```

## Container Management

### View Running Containers

```bash
docker ps
```

### View Container Logs

```bash
docker logs simple-nodejs-app
```

### Stop the Container

```bash
docker stop simple-nodejs-app
```

### Start the Container Again

```bash
docker start simple-nodejs-app
```

### Remove the Container

```bash
docker rm simple-nodejs-app
```

### Remove the Image

```bash
docker rmi simple-nodejs-app:latest
```

## Dockerfile Details

The Dockerfile includes the following optimizations:

- **Base Image:** Amazon Linux 2023 for security and compatibility
- **Node.js Version:** 18.x (LTS)
- **Security:** Runs as non-root user (appuser)
- **Network:** Listens on 0.0.0.0 to accept connections from outside the container
- **Minimal Layers:** Optimized for smaller image size

## Troubleshooting

### Port Already in Use

If you see an error like `bind: address already in use`, either:
1. Stop the process using port 3000
2. Use a different host port: `docker run -d -p 8080:3000 ...`

### Container Exits Immediately

Check the logs:
```bash
docker logs simple-nodejs-app
```

### Cannot Connect to Application

Ensure:
1. The container is running: `docker ps`
2. Port mapping is correct
3. No firewall blocking the connection

## Deployment to AWS ECS

CloudFormation and Terraform templates have been generated for deploying this containerized application to AWS Elastic Container Service (ECS).

### CloudFormation Deployment

The CloudFormation templates are located in the `cloudformation-templates/` directory.

#### Prerequisites

1. Push your Docker image to Amazon ECR:

```bash
# Authenticate Docker to your ECR registry
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com

# Tag your image
docker tag simple-nodejs-app:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/atx-container-repo:latest

# Push the image
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/atx-container-repo:latest
```

2. Have an existing VPC with private subnets (and public subnets if you want public access)
3. Have route table IDs for your private subnets

#### Deploy the Stack

Update the `cloudformation-templates/parameters.json` file with your specific values, then deploy:

```bash
cd cloudformation-templates

# Validate the template
aws cloudformation validate-template \
  --template-body file://simple-nodejs-app-ecs-infrastructure.json

# Deploy the stack
aws cloudformation create-stack \
  --stack-name simple-nodejs-app-ecs \
  --template-body file://simple-nodejs-app-ecs-infrastructure.json \
  --parameters file://parameters.json \
  --capabilities CAPABILITY_NAMED_IAM \
  --region us-east-1

# Monitor deployment
aws cloudformation describe-stacks \
  --stack-name simple-nodejs-app-ecs \
  --region us-east-1
```

#### Key Parameters to Configure

- **ImageUri**: Your ECR repository URI (e.g., `123456789012.dkr.ecr.us-east-1.amazonaws.com/atx-container-repo`)
- **ImageTag**: The image tag to deploy (e.g., `latest` or `aws_transform_c2b05`)
- **VpcId**: Your VPC ID
- **PrivateSubnetIds**: Comma-separated list of private subnet IDs
- **PublicSubnetIds**: Comma-separated list of public subnet IDs (if using public ALB)
- **RouteTableIds**: Comma-separated list of route table IDs for private subnets
- **TaskCpu**: Recommended value: `256` (0.25 vCPU)
- **TaskMemory**: Recommended value: `512` (512 MB)
- **ContainerPort**: `3000` (default for this application)
- **CreateALB**: Set to `true` if you want a load balancer
- **EnableALBPublicAccess**: Set to `true` for internet-facing ALB (requires CreateALB = true)

### Terraform Deployment

The Terraform configuration files are located in the `terraform/` directory.

#### Deploy with Terraform

```bash
cd terraform

# Copy and customize the variables file
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with your specific values

# Initialize Terraform
terraform init

# Review the planned changes
terraform plan

# Apply the configuration
terraform apply
```

For detailed instructions, refer to:
- `cloudformation-templates/README.md` for CloudFormation deployment
- `terraform/README.md` for Terraform deployment

## Additional Notes

- The application has no external dependencies, making it lightweight and fast to build
- No environment variables are required
- No database or external service connections
- The application responds to all HTTP methods (GET, POST, PUT, DELETE, etc.)
