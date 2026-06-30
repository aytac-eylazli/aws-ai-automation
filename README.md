# aws-serverless-receipt-processor

## Project Overview

An event-driven serverless automation project built on AWS to automate receipt processing and document extraction.

The application automatically processes uploaded receipt images using Amazon S3, AWS Lambda, and Amazon Textract, stores structured receipt data in Amazon DynamoDB, and sends email notifications through Amazon SES.

---

## AWS Services Used

- AWS Lambda
- Amazon S3
- Amazon Textract
- Amazon DynamoDB
- Amazon SES
- Amazon CloudWatch
- AWS IAM

---

## Features

- Event-driven serverless architecture
- Automatic receipt processing
- OCR-based document data extraction
- Structured data storage in DynamoDB
- Automated email notifications
- CloudWatch monitoring and logging

---

## Architecture

```text
Receipt Upload
      │
      ▼
Amazon S3
      │
S3 Event Notification
      │
      ▼
AWS Lambda
      │
 ┌────┼────────┐
 ▼    ▼        ▼
Textract DynamoDB SES
                 │
              Email
```

---

## Skills Demonstrated

- Serverless Computing
- Event-Driven Architecture
- AWS Lambda
- Amazon S3
- Amazon Textract
- Amazon DynamoDB
- Amazon SES
- Python (boto3)
- IAM
- CloudWatch
