# Serverless Application Deployment on AWS

A serverless contact form application built using AWS Lambda, API Gateway, and DynamoDB.

## Architecture

This application uses a serverless architecture with the following AWS services:
- **AWS Lambda**: Executes backend logic for handling form submissions
- **API Gateway**: Provides REST API endpoints for client interaction
- **DynamoDB**: Stores contact form data

## Prerequisites

- AWS Account with appropriate permissions
- Python 3.9 runtime environment
- Lambda function code prepared for the contact form service

## Deployment Steps

### 1. Create IAM Role for Lambda

The Lambda function needs permissions to write logs and access DynamoDB.

1. Navigate to **IAM Console**
2. Click **Create Role**
3. Select **AWS Service** → **Lambda**
4. Attach the following policies:
   - `AWSLambdaBasicExecutionRole` - Enables CloudWatch log writing
   - `AmazonDynamoDBFullAccess` - Grants full DynamoDB access
5. Name the role appropriately (e.g., `lambda-dynamodb-role`)
6. Click **Create Role**

### 2. Create Lambda Function

1. Navigate to **Lambda Console**
2. Click **Create Function**
3. Configure the function:
   - **Function name**: Choose a descriptive name
   - **Runtime**: Python 3.9
   - **Execution role**: Select the IAM role created in Step 1
4. Click **Create Function**
5. Upload your Lambda function code:
   - The code should handle GET and POST methods
   - Must include logic for storing data to DynamoDB
   - Should return success/error responses appropriately

### 3. Create DynamoDB Table

1. Navigate to **DynamoDB Console**
2. Click **Create Table**
3. Configure the table:
   - **Table name**: `Surajtable` (must match the name in Lambda code)
   - **Partition key**: `email` (Type: String)
4. Keep other settings as default
5. Click **Create Table**

### 4. Create API Gateway

1. Navigate to **API Gateway Console**
2. Click **Create API**
3. Choose **REST API** → **Build**
4. Configure the API:
   - **API endpoint type**: Regional
   - **API name**: Choose a descriptive name
   - **Security policy**: TLS 1.2 (Use `TLS_1_2_2021`)
5. Click **Create API**

#### Create Methods

1. **Create GET Method**:
   - Click **Create Method** → Select **GET**
   - Enable **Lambda Proxy Integration**
   - Select your Lambda function
   - Click **Create Method**

2. **Create POST Method**:
   - Click **Create Method** → Select **POST**
   - Enable **Lambda Proxy Integration**
   - Select your Lambda function
   - Click **Create Method**

#### Enable CORS

1. Select your API resource
2. Click **Actions** → **Enable CORS**
3. Configure CORS settings as needed
4. Click **Enable CORS and replace existing CORS headers**

### 5. Deploy API

1. Click **Deploy API**
2. Create a new stage:
   - **Stage name**: Choose environment (e.g., `dev`, `test`, or `prod`)
3. Click **Deploy**
4. Note the **Invoke URL** provided - this is your API endpoint

## Configuration Summary

| Component | Configuration |
|-----------|--------------|
| Lambda Runtime | Python 3.9 |
| DynamoDB Table | avinashtable |
| Partition Key | email (String) |
| API Type | REST API |
| API Endpoint | Regional |
| Security Policy | TLS_1_2_2021 |
| Methods | GET, POST |
| Integration | Lambda Proxy |

## Testing the Application

1. Use the API Gateway invoke URL
2. Send POST requests to submit form data
3. Send GET requests to retrieve data
4. Verify data storage in DynamoDB console

## Security Considerations

- API Gateway uses TLS 1.2 for secure communication
- Lambda execution role follows least privilege principle (consider refining DynamoDB permissions)
- CORS is enabled for cross-origin requests



