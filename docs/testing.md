# Automated Testing and Bedrock Evaluations


This guide explains how to test the Bedrock Flow programmatically and evaluate its responses using Amazon Bedrock Evaluations.


Bedrock Evaluations cannot run a Bedrock Flow application directly. Instead, the Flow is invoked programmatically, its responses are stored in a JSONL dataset, and the dataset is provided to Bedrock Evaluations using the Bring Your Own Inference (BYOI) approach.


## 1. Write Test Prompts


Create a set of test prompts covering each branch of the Flow.


### Create the Test File


Copy the template:


```bash
cp flow-tests-template.json flow-tests.json
```

Open flow-tests.json and set the Flow Input node name:
```json


{
  "flowInputNode": {
    "nodeName": "FlowInputNode"
  },
  "tests": [
    {
      "id": "t1_bug_report",
      "prompt": "The checkout page crashes when I click the Pay button.",
      "expected": "The request should be classified as a bug report and the system should create a ticket after collecting any required information."
    },
    {
      "id": "t2_platform_question",
      "prompt": "How can I track my order after it has been shipped?",
      "expected": "The request should be classified as a platform question and answered using the available FAQ."
    },
    {
      "id": "t3_other",
      "prompt": "I want to discuss a business partnership with your company.",
      "expected": "The request should be classified as an other request and the customer should be redirected to human support."
    }
  ]
}
```

Each test contains:

Field	Description
id	Unique identifier used to identify the test in the output and logs.
prompt	Customer message sent to the Bedrock Flow.
expected	Description of the expected response. This is used as the reference response by the LLM-as-a-judge evaluator.

The expected value does not need to exactly match the final response. It should describe the intended behavior.

## 2. Create a Flow Alias

The Flow must have an alias before it can be invoked programmatically.

**Steps**
* Open the Bedrock Flow in the AWS console.
* Save the Flow and make sure it is prepared.
* Open Aliases in the Flow editor.
* Click Create alias.
* Enter an alias name, for example:
v1

* Select Prepare and create a new version and associate it to this alias.
* Click Create alias.
* Copy the generated Alias ID.

I also need the Flow ID.

The Flow ID can be found on the Flow overview page or in the Flow URL.

Keep both values available:
```
Flow ID: <my-flow-id>
Alias ID: <my-flow-alias-id>
```

## 3. Set Up the Python Environment

The automated testing script is:

```generate-eval-dataset.py```

It uses boto3 to invoke the Bedrock Flow.

Create and activate a Python virtual environment:

```python3 -m venv venv```

Activate it:

```source venv/bin/activate```

Install the required dependencies:

```pip install -r requirements.txt```

Verify that boto3 is installed:

```python -c "import boto3; print(boto3.__version__)"```

The command should print the installed boto3 version without errors.

## 4. Run the Automated Test Script

Run:

```
python generate-eval-dataset.py \
  --tests-json flow-tests.json \
  --flow-id <my-flow-id> \
  --flow-alias-id <my-flow-alias-id> \
  --region us-east-1
  ```

Replace:

<my-flow-id> with the Flow ID.
<my-flow-alias-id> with the Flow Alias ID.

The script:

* Reads the test prompts from flow-tests.json.
* Invokes the Bedrock Flow once for each test.
* Captures the Flow response.
* Stores the original prompt, reference response, and actual Flow response.
* Writes the results to a JSONL file.

The trace output also shows which Flow nodes were executed, which is useful for verifying that requests are routed to the correct branch.

The generated JSONL records have the following structure:
```json

{
  "prompt": "Your app crashes every time I try to upload a file...",
  "referenceResponse": "Acknowledges the issue and asks for steps to reproduce...",
  "modelResponses": [
    {
      "response": "I'm sorry to hear about the crash. Could you tell me...",
      "modelIdentifier": "my-flow-app"
    }
  ]
}
```


## 5. Create Testing Resources

Before running Bedrock Evaluations, create the S3 bucket and IAM role required by the evaluation.

These resources are defined in:

```cloudformation-testing.yaml```

Deploy the testing stack:

```
aws cloudformation deploy \
  --template-file cloudformation-testing.yaml \
  --stack-name bug-report-testing-stack \
  --capabilities CAPABILITY_NAMED_IAM \
  --region us-east-1
  ```

After deployment, retrieve the stack outputs:

``` aws cloudformation describe-stacks \
  --stack-name bug-report-testing-stack \
  --query 'Stacks[0].Outputs' \
  --output table \
  --region us-east-1
  ```

The outputs include:

```
EvalDatasetBucketName
BedrockEvalRoleArn
```

Saved these values for the next steps.

## 6. Upload the Evaluation Dataset

Upload the generated JSONL file to the S3 bucket:

```
aws s3 cp output_eval_dataset.jsonl \
  s3://<my-bucket-name>/output_eval_dataset.jsonl \
  --region us-east-1
  ```

Replace <my-bucket-name> with the value of EvalDatasetBucketName.

The resulting S3 URI is:

s3://<my-bucket-name>/output_eval_dataset.jsonl

Keep this URI for the evaluation job.

## 7. Run the Bedrock Evaluation

Create a Bedrock Evaluation using the uploaded JSONL dataset.

The project uses Bring Your Own Inference (BYOI) because the Flow responses have already been generated and stored in the JSONL file.

Bedrock Evaluations therefore does not invoke the Flow itself. Instead, it evaluates the responses contained in the dataset.

Use the following resources when configuring the evaluation:

* Evaluation dataset: output_eval_dataset.jsonl
* S3 location: the bucket created by cloudformation-testing.yaml
* IAM role: BedrockEvalRoleArn
* Evaluation method: LLM-as-a-judge
* Reference responses: the referenceResponse values in the JSONL dataset

The evaluator compares the actual Flow responses against the reference responses and determines how well the responses satisfy the expected behavior.

## 8. Monitor the Evaluation

Open the Amazon Bedrock console and navigate to:

```Amazon Bedrock → Evaluations```

Find the evaluation job and wait until its status becomes:

```Completed```

## 9. Review the Results

Open the completed evaluation job.

Review:

* Overall evaluation score
* Individual test results
* Actual Flow responses
* Reference responses
* Per-record evaluation scores

The results show how well the Flow responses matched the intended behavior described in the reference responses.

![img.png](img.png)