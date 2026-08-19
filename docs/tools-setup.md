# Bug Report Tool Setup

This guide explains how to set up the bug report tool used by the customer support chatbot.

## 1. Create the DynamoDB Table

Create a DynamoDB table named `BugReports`.

Use:

- **Partition key:** `ticketId`
- **Key type:** String

The table stores the bug reports created by the chatbot.

## 2. Deploy the Bug Report Lambda

The `create_bug_report` Lambda receives the bug details and creates a ticket in DynamoDB.

The Lambda accepts the following parameters:

| Parameter | Required | Description |
|---|---|---|
| `description` | Yes | Description of the reported bug |
| `stepsToReproduce` | No | Steps needed to reproduce the issue |
| `environment` | No | Browser, operating system, device, or other environment details |

The Lambda generates a unique `ticketId`, stores the report in DynamoDB, and returns the ticket ID and `OPEN` status.

## 3. Configure Lambda Permissions

The Lambda execution role must have permission to write to the `BugReports` DynamoDB table.

Required permission:

```json
{
  "Effect": "Allow",
  "Action": [
    "dynamodb:PutItem"
  ],
  "Resource": "arn:aws:dynamodb:<region>:<account-id>:table/BugReports"
}
```

## 4. Create the AgentCore Gateway

Create an Amazon Bedrock AgentCore Gateway with IAM inbound authentication.

Add the create_bug_report Lambda as a target.

Configure the target with the following tool schema:
```json


{
  "name": "create_bug_report",
  "description": "Creates a bug report ticket for a customer-reported issue.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "description": {
        "type": "string",
        "description": "Description of the bug."
      },
      "stepsToReproduce": {
        "type": "string",
        "description": "Steps required to reproduce the bug."
      },
      "environment": {
        "type": "string",
        "description": "Customer browser, operating system, device, or app version."
      }
    },
    "required": [
      "description"
    ]
  }
}
```

Allow the Gateway execution role to invoke the Lambda.

## 5. Create the AgentCore Harness

Create an AgentCore Harness and add the Gateway as a tool.

Use the following system prompt:

```
You are a customer support bug-report assistant for an online shop.


When a customer reports a bug:
1. Collect a clear description of the problem.
2. Collect the steps needed to reproduce the issue.
3. Collect the customer's environment, such as browser, operating system, device, or app version.
4. If required information is missing, ask concise follow-up questions.
5. Once enough information is available, use the create_bug_report tool.
6. After the tool succeeds, tell the customer that the bug report was created and provide the ticket ID.
7. Never claim that a ticket was created if the tool reports an error.
```

Be concise, professional, and helpful.

Test the Harness with a complete bug report:

```The checkout page crashes when I click the Pay button. I add an item to the cart, go to checkout, and click Pay. I am using Chrome on Windows 11.```

**Verify that a ticket is created in DynamoDB.**

## 6. Connect the Harness to the Bedrock Flow

Because the project originally uses Bedrock Agents Classic, a bridge Lambda is used to invoke the AgentCore Harness from the Bedrock Flow.

Configure the Bedrock Flow so that the BUG_REPORT condition routes to the bridge Lambda.

The resulting flow is:

```json
Bedrock Flow -> Classifier -> BUG_REPORT -> Bridge Lambda -> AgentCore Harness
    
-> AgentCore Gateway -> create_bug_report Lambda -> BugReports DynamoDB
```

The bridge Lambda passes the customer's message to the Harness, which handles any required follow-up questions and invokes the create_bug_report tool when sufficient information has been collected.

## 7. Verify the Tool

Test the complete flow with:

```The checkout page crashes when I click the Pay button.```

The Harness should request missing information if necessary.

After receiving the required details, it should invoke create_bug_report and return a confirmation containing the generated ticketId.

Finally, verify that the ticket appears in the BugReports DynamoDB table.