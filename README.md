# AWS Serverless Document Processing Architecture

A reference design for extracting text from receipts and other documents, saving the results and emailing the user.

> **Status: design and implementation guide.** This repository contains the architecture and a [step-by-step guide](docs/textract_integration.md) with sample code. It doesn't include a deployable project, and the email step isn't implemented yet.

## Architecture

![Architecture diagram](Automated%20Receipt%20Processing%20Tool%20Architecture.drawio.png)

1. A user uploads a document to Amazon S3.
2. The upload triggers an AWS Lambda function.
3. The function sends the document to Amazon Textract.
4. Textract returns the text.
5. The function saves the text to Amazon DynamoDB.
6. Amazon SES emails the user.

The guide covers steps 2 to 5.

## Design choices

- **Serverless:** there are no servers to run, and you pay for what you use.
- **Event-driven:** each upload starts its own processing.
- **Least privilege:** the function can only read uploads, call Textract and write results.

## Before using this in production

- Add the SES email step
- Define the infrastructure as code
- Block public access to the bucket
- Add a dead-letter queue and alarms for failed documents
- Use Textract's asynchronous API for multi-page documents
- Set a retention period, because receipts can contain personal data

## Edit the diagram

Open `Automated Receipt Processing Tool Architecture.drawio` in [diagrams.net](https://app.diagrams.net/).

## Author

Mohammed Bakare, AWS Certified Solutions Architect – Associate  
LinkedIn: https://www.linkedin.com/in/mohammed-bakare-94a655288

If this has been useful, you can support my work through [GitHub Sponsors](https://github.com/sponsors/Deeplomatcode).
