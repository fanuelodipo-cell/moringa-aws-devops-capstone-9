# Moringa AWS DevOps Capstone Project 4
## Multi-Account, Automated, and Governed Cloud Platform

This project demonstrates Infrastructure as Code (IaC), runtime configuration from AWS Systems Manager Parameter Store, AWS Lambda, AWS Step Functions, and automated deployment through GitHub and AWS CodePipeline.

## Architecture

1. **AWS CDK** defines the infrastructure in TypeScript.
2. **AWS Systems Manager Parameter Store** stores the greeting at `/app/config/greeting`.
3. **AWS Lambda** retrieves the parameter at runtime using the AWS SDK.
4. **AWS IAM** grants the Lambda function least-privilege access using `ssm:GetParameter` for the specific parameter.
5. **AWS Step Functions** runs the workflow, invokes Lambda, retries eligible failures, and handles errors.
6. **GitHub and AWS CodePipeline** automate deployment from the `main` branch.

## Project Structure

- `bin/` — CDK application entry point.
- `lib/` — CDK infrastructure definitions.
- `lambda/` — Lambda function source code.
- `test/` — CDK test files.
- `screenshots/` — AWS deployment and execution evidence.
- `buildspec.yml` — Build and validation instructions.
- `deploy-buildspec.yml` — CDK deployment instructions.

## Configuration

The CDK stack creates this SSM String parameter:

- **Name:** `/app/config/greeting`
- **Value:** `Hello from Capstone 4!`

The Lambda function reads the parameter name from the `PARAMETER_NAME` environment variable and retrieves its value at runtime.

## Step Functions Workflow

The workflow contains these states:

1. `StartWorkflow` — starts the workflow.
2. `ReadGreetingFromSSM` — invokes the Lambda function, with retry and error-handling configuration.
3. `HandleGreetingFailure` — handles a caught failure after retries.

**Execution result:** Succeeded.

### Step Functions execution graph

![Step Functions execution graph](screenshots/execution-graph.png)

### Step Functions execution status

![Step Functions execution status](screenshots/execution-status.png)

### Step Functions event history

![Step Functions execution event history](screenshots/execution-event-history.png)

## Lambda and CloudWatch Logs

The Lambda function successfully retrieved the greeting from AWS Systems Manager Parameter Store.

**Verified log message:**

`Retrieved greeting from SSM: Hello from Capstone 4!`

![Lambda CloudWatch logs](screenshots/lambda-cloudwatch-logs.png)

## CI/CD Deployment Pipeline

The GitHub-connected AWS CodePipeline is named `capstone-4-pipeline`.

- **Source:** GitHub repository, `main` branch.
- **Build:** AWS CodeBuild runs the build, tests, and CDK synthesis.
- **Deploy:** AWS CodeBuild runs the CDK deployment build specification.
- **Latest verified execution:** `46f29586`
- **Execution status:** Succeeded.
- **AWS Region:** `eu-west-2` (Europe/London).

All three pipeline stages completed successfully.

![Successful CodePipeline execution](screenshots/codepipeline-success.png)

## Local Validation

From the repository root, run:

```powershell
npm.cmd install
npm.cmd run build
npm.cmd test
npx.cmd cdk synth
```

## Completion Checklist

- [x] CDK infrastructure defined in TypeScript.
- [x] SSM parameter created.
- [x] Lambda retrieves the SSM parameter at runtime.
- [x] Least-privilege IAM permission defined.
- [x] Step Functions workflow includes retry and catch handling.
- [x] Local build and tests completed successfully.
- [x] CDK synthesis completed successfully.
- [x] GitHub-connected CodePipeline deployment succeeded.
- [x] Step Functions execution succeeded.
- [x] Lambda CloudWatch log verified.
- [x] Required screenshots included.

## Repository

GitHub: https://github.com/fanuelodipo-cell/moringa-aws-devops-capstone-4

