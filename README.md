# backend-AWS-serverless-assignment
 Student Task Management System - Serverless Infrastructure   Deploys Lambda, DynamoDB, and API Gateway for a cloud-native task management API

# Student Task Management System

A cloud-native, serverless task management API built with Python and AWS services.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [AWS Services Used](#aws-services-used)
- [API Documentation](#api-documentation)
- [Design Decisions](#design-decisions)
- [Deployment Steps](#deployment-steps)
- [Local Development](#local-development)
- [Security & IAM](#security--iam)
- [Scalability Analysis](#scalability-analysis)
- [Challenges & Learnings](#challenges--learnings)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT                                          │
│                    (Web App / Mobile / Postman)                              │
└─────────────────────────────────────┬───────────────────────────────────────┘
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         API GATEWAY (REST API)                               │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ POST /task  │  │ GET /tasks  │  │ GET /task/id │  │ PUT/DELETE       │  │
│  │             │  │             │  │              │  │ /task/id         │  │
│  └─────────────┘  └─────────────┘  └──────────────┘  └──────────────────┘  │
│                         │          CORS Enabled                             │
└─────────────────────────┼───────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                       AWS LAMBDA (Python 3.11)                               │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │  lambda_handler() - Request Router                                    │   │
│  │    ├── create_task()      - POST /task                               │   │
│  │    ├── get_all_tasks()    - GET /tasks                               │   │
│  │    ├── get_task_by_id()   - GET /task/{id}                           │   │
│  │    ├── update_task()      - PUT /task/{id}                           │   │
│  │    └── delete_task()      - DELETE /task/{id}                        │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                         │                                                    │
│  Features: UUID generation, Input validation, Error handling                 │
└─────────────────────────┼───────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DYNAMODB (NoSQL)                                     │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │  Table: StudentTasks                                                  │   │
│  │  Partition Key: task_id (UUID)                                        │   │
│  │  Billing: On-Demand (Pay-per-request)                                 │   │
│  │                                                                        │   │
│  │  Attributes: task_id, title, description, status, created_at          │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## AWS Services Used

| Service | Purpose | Configuration |
|---------|---------|---------------|
| **AWS Lambda** | Serverless compute for API logic | Python 3.11, 256MB memory, 30s timeout |
| **API Gateway** | RESTful API endpoint management | Regional endpoint with CORS enabled |
| **DynamoDB** | NoSQL database for task storage | On-demand billing, single-table design |
| **IAM** | Access control and security | Least-privilege policies for Lambda |
| **CloudWatch** | Logging and monitoring | Auto-enabled via Lambda |

---

## API Documentation

### Base URL
```
https://{api-id}.execute-api.{region}.amazonaws.com/{stage}
```

### Endpoints

#### 1. Create Task
```http
POST /task
Content-Type: application/json

{
  "title": "Learn AWS Lambda",
  "description": "Build serverless APIs",
  "status": "Pending"
}
```

**Response (201 Created):**
```json
{
  "message": "Task created successfully",
  "task": {
    "task_id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Learn AWS Lambda",
    "description": "Build serverless APIs",
    "status": "Pending",
    "created_at": "2026-01-20T12:00:00.000Z"
  }
}
```

#### 2. Get All Tasks
```http
GET /tasks
GET /tasks?status=Pending
GET /tasks?limit=10
```

**Response (200 OK):**
```json
{
  "count": 2,
  "tasks": [
    {
      "task_id": "...",
      "title": "Task 1",
      "description": "...",
      "status": "Pending",
      "created_at": "..."
    }
  ]
}
```

#### 3. Get Task by ID
```http
GET /task/{id}
```

**Response (200 OK):**
```json
{
  "task": {
    "task_id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Learn AWS Lambda",
    "description": "Build serverless APIs",
    "status": "Pending",
    "created_at": "2026-01-20T12:00:00.000Z"
  }
}
```

#### 4. Update Task
```http
PUT /task/{id}
Content-Type: application/json

{
  "status": "In Progress",
  "description": "Updated description"
}
```

**Response (200 OK):**
```json
{
  "message": "Task updated successfully",
  "task": { ... }
}
```

#### 5. Delete Task
```http
DELETE /task/{id}
```

**Response (200 OK):**
```json
{
  "message": "Task deleted successfully",
  "deleted_task_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

### Error Responses

| Status Code | Description |
|-------------|-------------|
| 400 | Bad Request - Invalid input or validation error |
| 404 | Not Found - Task or route doesn't exist |
| 409 | Conflict - Duplicate task title |
| 500 | Internal Server Error |

---

## Design Decisions

### 1. Why DynamoDB over RDS?

| Factor | DynamoDB | RDS |
|--------|----------|-----|
| **Scalability** | Auto-scales instantly | Manual scaling required |
| **Cost Model** | Pay-per-request (serverless) | Hourly instance charges |
| **Latency** | Single-digit ms | Higher latency |
| **Maintenance** | Zero maintenance | Patching, backups needed |
| **Schema** | Flexible (NoSQL) | Rigid (SQL) |

**Decision:** DynamoDB was chosen because:
- **Serverless alignment**: Fits naturally with Lambda's serverless model
- **Cost efficiency**: No idle costs; pay only for actual operations
- **Simple access patterns**: Tasks are accessed primarily by ID (key-value pattern)
- **Auto-scaling**: Handles traffic spikes without configuration

### 2. Single Lambda vs Multiple Functions

**Chosen Approach:** Single Lambda with internal routing

**Reasons:**
- Simpler deployment and management
- Shared code and utilities
- Easier local testing
- Reduced cold start overhead across endpoints

### 3. UUID for Task IDs

**Benefits:**
- Globally unique without coordination
- No auto-increment issues in distributed systems
- Secure (non-guessable)
- Works well as DynamoDB partition key

### 4. Input Validation Strategy

**Implemented at multiple levels:**
- Request body JSON parsing
- Required field validation
- Type checking
- Length constraints
- Enum validation for status field

---

## Deployment Steps

### Prerequisites
- AWS CLI installed and configured
- Python 3.11+
- AWS account with appropriate permissions

### Option 1: CloudFormation Deployment (Recommended)

```bash
# 1. Package Lambda code
cd student-task-management
zip -r lambda-package.zip lambda_function.py

# 2. Upload to S3 (create bucket first)
aws s3 mb s3://your-deployment-bucket
aws s3 cp lambda-package.zip s3://your-deployment-bucket/

# 3. Deploy CloudFormation stack
aws cloudformation create-stack \
  --stack-name student-task-management \
  --template-body file://cloudformation-template.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameters ParameterKey=Environment,ParameterValue=dev

# 4. Wait for deployment
aws cloudformation wait stack-create-complete \
  --stack-name student-task-management

# 5. Get API endpoint
aws cloudformation describe-stacks \
  --stack-name student-task-management \
  --query 'Stacks[0].Outputs[?OutputKey==`ApiEndpoint`].OutputValue' \
  --output text
```

### Option 2: Manual Deployment

```bash
# 1. Create DynamoDB table
aws dynamodb create-table \
  --table-name StudentTasks \
  --attribute-definitions AttributeName=task_id,AttributeType=S \
  --key-schema AttributeName=task_id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

# 2. Create IAM role (save ARN)
# See IAM section below

# 3. Create Lambda function
zip lambda-package.zip lambda_function.py
aws lambda create-function \
  --function-name StudentTasksHandler \
  --runtime python3.11 \
  --handler lambda_function.lambda_handler \
  --role arn:aws:iam::ACCOUNT_ID:role/StudentTasksLambdaRole \
  --zip-file fileb://lambda-package.zip

# 4. Create API Gateway and configure endpoints
# (Use AWS Console for easier setup)
```

### Updating Lambda Code

```bash
# After making changes
zip lambda-package.zip lambda_function.py

aws lambda update-function-code \
  --function-name StudentTasksHandler \
  --zip-file fileb://lambda-package.zip
```

---

## Local Development

### Setup Local Environment

```bash
# 1. Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt
pip install boto3

# 3. Run DynamoDB Local (Docker)
docker run -p 8000:8000 amazon/dynamodb-local

# 4. Create local table
aws dynamodb create-table \
  --table-name StudentTasks \
  --attribute-definitions AttributeName=task_id,AttributeType=S \
  --key-schema AttributeName=task_id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --endpoint-url http://localhost:8000
```

### Run Tests

```bash
python test_local.py
```

---

## Security & IAM

### IAM Policy (Least Privilege Principle)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
        "dynamodb:Scan"
      ],
      "Resource": "arn:aws:dynamodb:*:*:table/StudentTasks*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

### How IAM Policies Protect Lambda

1. **Resource Restriction**: Lambda can ONLY access the StudentTasks DynamoDB table
2. **Action Limitation**: Only specific CRUD operations are allowed (no admin operations)
3. **No Network Access**: Lambda doesn't have VPC access by default
4. **Execution Role**: Lambda assumes a role only when invoked
5. **API Gateway**: Acts as a gateway, validating requests before reaching Lambda

### API Security Considerations

- **Input Validation**: All inputs are validated and sanitized
- **CORS Configuration**: Configured for controlled cross-origin access
- **Error Handling**: Sensitive information never exposed in error messages
- **UUID**: Non-sequential IDs prevent enumeration attacks

### Future Security Improvements (Production)

- Add API Key authentication
- Implement JWT/OAuth 2.0
- Enable AWS WAF for rate limiting
- Add request throttling at API Gateway

---

## Scalability Analysis

### How This System Handles 10,000 Users

#### Lambda Auto-Scaling
- **Concurrent executions**: Up to 1,000 by default (can request increase)
- **Scaling speed**: New instances spin up in milliseconds
- **No pre-provisioning**: Scales from 0 to 1000s automatically

#### DynamoDB Scaling
- **On-demand mode**: Automatically handles traffic spikes
- **No capacity planning**: Scales read/write capacity automatically
- **Partition key design**: UUID ensures even distribution

#### API Gateway
- **10,000 RPS** default limit per region
- **Auto-scales** to handle traffic
- **Caching available** for repeated requests

### Cold Start Mitigation

| Strategy | Implementation |
|----------|----------------|
| **Minimal dependencies** | Only boto3 (pre-installed in Lambda) |
| **Python 3.11** | Faster startup than older versions |
| **Provisioned Concurrency** | Keep N instances warm (optional) |
| **Code size** | Keep deployment package small |

**Typical cold start**: 200-500ms
**Warm execution**: 5-50ms

### Cost Optimization

1. **On-demand DynamoDB**: No charges for idle time
2. **Lambda pricing**: Pay only for execution time
3. **API Gateway**: Pay per request ($3.50/million)
4. **No EC2 instances**: Zero server maintenance costs

**Estimated monthly cost for 10,000 users (moderate usage):**
- Lambda: ~$5-10
- DynamoDB: ~$5-15
- API Gateway: ~$10-20
- **Total: ~$20-45/month**

---

## Challenges & Learnings

### Challenge 1: DynamoDB Data Types
**Problem:** DynamoDB returns Decimal types instead of integers
**Solution:** Implemented custom JSON encoder (`DecimalEncoder`) for proper serialization

### Challenge 2: UUID Validation
**Problem:** Invalid UUIDs could cause database errors
**Solution:** Created `validate_uuid()` helper function for all ID inputs

### Challenge 3: CORS Configuration
**Problem:** Frontend couldn't access API due to CORS restrictions
**Solution:** Added comprehensive CORS headers and OPTIONS handlers

### Challenge 4: Error Handling Consistency
**Problem:** Different error formats across endpoints
**Solution:** Created standardized `create_response()` function

### Key Learnings

1. **Serverless simplifies operations** but requires different design patterns
2. **Input validation is critical** for security and reliability
3. **DynamoDB's flexibility** comes with responsibility for data consistency
4. **CloudFormation** enables reproducible deployments
5. **Lambda cold starts** are manageable with proper optimization

---

## Project Structure

```
student-task-management/
├── lambda_function.py       # Main Lambda handler + all API logic
├── requirements.txt         # Python dependencies
├── test_local.py           # Local testing script
├── cloudformation-template.yaml  # Infrastructure as Code
└── README.md               # This documentation
```

---

## Author

[Your Name]
[Your Email]
[Date: January 2026]

---

## License

This project is submitted as part of a technical assessment.
