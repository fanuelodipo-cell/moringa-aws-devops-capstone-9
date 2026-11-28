# Moringa AWS DevOps Capstone Project 9

## Secure, Automated, Multi-Account Cloud Platform

This project focuses on building a secure and automated AWS cloud platform using identity federation, encryption, monitoring, incident response, and automated deployment.

**AWS Region:** `eu-west-2` (Europe/London)

## Project Objectives

- Configure secure GitHub Actions access to AWS using OpenID Connect (OIDC), without storing long-lived AWS credentials in GitHub.
- Apply IAM least-privilege permissions and a permissions boundary.
- Store deployment artifacts in an S3 bucket protected by encryption and S3 Block Public Access.
- Use AWS security services to detect and respond to security findings.
- Implement automated incident response using EventBridge, Step Functions, Lambda, SNS, and S3 evidence storage.
- Implement governance, compliance monitoring, and application protection controls.

## Repository Structure

- `bin/` — CDK application entry point.
- `lib/` — CDK infrastructure definitions.
- `lambda/` — Lambda function source code.
- `test/` — CDK test files.
- `screenshots/` — Project evidence screenshots.
- `buildspec.yml` — Build and validation instructions.
- `deploy-buildspec.yml` — CDK deployment instructions.

## Secure CI/CD and Identity Federation

The project uses GitHub Actions and AWS IAM OIDC federation.

The IAM role `DevOpsEngineer` is configured to trust the GitHub repository:

`fanuelodipo-cell/moringa-aws-devops-capstone-9`

The trust policy restricts access to the `main` branch and requires the AWS STS audience.

The role has an inline deployment policy for uploading artifacts to the deployment bucket and using the configured AWS KMS key. A permissions boundary is attached to restrict destructive S3 actions.

### Deployment Artifact Storage

**S3 bucket:**

`week9-github-deploy-325657596892-eu-west-2`

The bucket is configured with:

- S3 Block Public Access enabled.
- Default server-side encryption using AWS KMS.
- S3 Bucket Key enabled.

The GitHub Actions deployment workflow and its successful execution will be documented here after verification.

## Automated Incident Response

The incident-response workflow connects:

1. Amazon GuardDuty
2. Amazon EventBridge
3. AWS Step Functions
4. AWS Lambda
5. Amazon SNS
6. Amazon S3 evidence storage

A test execution completed successfully in Step Functions. The workflow processed a finding, published an alert, and stored evidence in S3 using AWS KMS encryption.

**Important:** The recorded test execution reported that the EC2 isolation attempt failed. Successful workflow execution does not, by itself, demonstrate successful instance isolation.

## Existing CDK Application Components

The repository also contains an existing CDK application with:

- AWS Systems Manager Parameter Store.
- AWS Lambda runtime configuration retrieval.
- AWS Step Functions retry and error handling.
- AWS CodePipeline and CodeBuild deployment specifications.

These components and their earlier deployment evidence originated from the previous project iteration. They are retained as existing repository content and are not presented as proof that all Project Capstone 9 requirements have been completed.

## Local Validation

From the repository root, run:

```bash
npm.cmd install
npm.cmd run build
npm.cmd test
npx.cmd cdk synth
```

## Project Evidence

Screenshots and other evidence are maintained in the `screenshots/` directory.

Evidence should demonstrate the actual AWS configuration, successful executions, deployment results, encryption settings, and security controls. Failed or incomplete tests should be identified accurately.

## Repository

GitHub: https://github.com/fanuelodipo-cell/moringa-aws-devops-capstone-9
