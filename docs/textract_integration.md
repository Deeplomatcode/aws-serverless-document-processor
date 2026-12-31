# Add Amazon Textract to the document processor

This guide sets up a Lambda function that reads each uploaded document with Amazon Textract and saves the text to DynamoDB. It doesn't cover the SES email step.

Replace `your-document-bucket`, `REGION` and `ACCOUNT_ID` throughout.

## Before you start

Create these in the same region:

- An S3 bucket for uploads, with public access blocked
- A DynamoDB table named `ExtractedTextResults`, with a string partition key named `document_id`

## 1. Set up permissions

Create an IAM role for Lambda. Attach the AWS managed policy `AWSLambdaBasicExecutionRole` for logging, then add this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "textract:DetectDocumentText",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-document-bucket/*"
    },
    {
      "Effect": "Allow",
      "Action": "dynamodb:PutItem",
      "Resource": "arn:aws:dynamodb:REGION:ACCOUNT_ID:table/ExtractedTextResults"
    }
  ]
}
```

## 2. Create the Lambda function

Create a Python function named `document-processor` with this role. Set the timeout to 30 seconds.

```python
from datetime import datetime, timezone
from urllib.parse import unquote_plus

import boto3

textract = boto3.client("textract")
table = boto3.resource("dynamodb").Table("ExtractedTextResults")


def lambda_handler(event, context):
    for record in event["Records"]:
        bucket = record["s3"]["bucket"]["name"]
        # S3 encodes file names in events, so "my receipt.png" arrives as "my+receipt.png".
        key = unquote_plus(record["s3"]["object"]["key"])

        response = textract.detect_document_text(
            Document={"S3Object": {"Bucket": bucket, "Name": key}}
        )
        lines = [b["Text"] for b in response["Blocks"] if b["BlockType"] == "LINE"]

        table.put_item(
            Item={
                "document_id": key,
                "extracted_text": "\n".join(lines),
                "processing_date": datetime.now(timezone.utc).isoformat(),
            }
        )
        print(f"Processed {key}: {len(lines)} lines")
```

Errors aren't caught, so Lambda records the failure and retries it. Uploading a file with the same name replaces the earlier result.

## 3. Connect S3 to Lambda

Allow the bucket to run the function:

```bash
aws lambda add-permission \
  --function-name document-processor \
  --statement-id s3-invoke \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::your-document-bucket \
  --source-account ACCOUNT_ID
```

Save this as `notification.json`:

```json
{
  "LambdaFunctionConfigurations": [
    {
      "LambdaFunctionArn": "arn:aws:lambda:REGION:ACCOUNT_ID:function:document-processor",
      "Events": ["s3:ObjectCreated:*"]
    }
  ]
}
```

Then apply it. This replaces any notifications already set on the bucket.

```bash
aws s3api put-bucket-notification-configuration \
  --bucket your-document-bucket \
  --notification-configuration file://notification.json
```

## 4. Test it

1. Upload a clear PNG or JPEG receipt to the bucket.
2. Check the function's CloudWatch logs for a `Processed` message.
3. Check that the text is in the `ExtractedTextResults` table.

## Troubleshooting

| Problem | What to check |
|---|---|
| No text returned | The image is clear and the file is a supported type |
| Access denied | The role has all three permissions above, with your own names filled in |
| Function times out | Increase the timeout |
| Multi-page PDF or TIFF fails | Use Textract's asynchronous API instead |

## Further reading

- [Amazon Textract Developer Guide](https://docs.aws.amazon.com/textract/latest/dg/what-is.html)
- [Using Lambda with Amazon S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)
