# AWS-Serverless-Voting-System
This project deploys a secure, serverless web application that enables VIT students to vote on campus clubs, events, and initiatives in real time. Built entirely on AWS. It replaces manual voting with a scalable, transparent, and cost-effective digital solution.

Features

Real-time voting with one vote per student

Instant email confirmations via AWS SES

Serverless architecture: S3, Lambda, API Gateway, DynamoDB

# Workflow

Student logs in → selects event → submits vote

Lambda validates vote → updates DynamoDB → triggers SES

API Gateway routes requests; S3 hosts frontend


# Tech Stack

Frontend: HTML, JS

Backend: AWS Lambda (Node.js)

Database: DynamoDB

Notifications: SES

Hosting & API: S3, API Gateway


# Benefits

Fully serverless and scalable

Transparent and secure voting

Low maintenance, high availability
