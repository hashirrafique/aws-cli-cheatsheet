# 🔄 CodePipeline & CodeBuild & CodeDeploy — CI/CD Pipeline

> Automate your build, test, and deploy workflow.

---

## 📋 Table of Contents
- [CodeBuild — Build & Test](#codebuild--build--test)
- [CodeDeploy — Deploy to Servers](#codedeploy--deploy-to-servers)
- [CodePipeline — Full CI/CD](#codepipeline--full-cicd)
- [CodeCommit — Git Repository](#codecommit--git-repository)

---

## CodeBuild — Build & Test

```bash
# Create a CodeBuild project (compiles code, runs tests, creates artifacts)
# --source: where your code is (GitHub, CodeCommit, S3, etc.)
# --environment: what OS and tools to use for building
# buildspec.yml in your repo tells CodeBuild what commands to run
aws codebuild create-project \
  --name <my-build-project> \
  --source '{
    "type": "GITHUB",
    "location": "https://github.com/yourusername/your-repo.git"
  }' \
  --artifacts '{"type": "NO_ARTIFACTS"}' \
  --environment '{
    "type": "LINUX_CONTAINER",
    "image": "aws/codebuild/standard:7.0",
    "computeType": "BUILD_GENERAL1_SMALL"
  }' \
  --service-role arn:aws:iam::<account-id>:role/CodeBuildRole

# Start a build manually (trigger a build run)
aws codebuild start-build --project-name <my-build-project>

# Get the status and logs of a specific build
aws codebuild batch-get-builds \
  --ids <build-id>

# List all builds for a project (most recent first)
aws codebuild list-builds-for-project \
  --project-name <my-build-project>

# Stop a running build
aws codebuild stop-build --id <build-id>

# List all CodeBuild projects
aws codebuild list-projects

# Delete a project
aws codebuild delete-project --name <my-build-project>
```

---

## CodeDeploy — Deploy to Servers

```bash
# Create a CodeDeploy application (a container for your deployment configs)
aws deploy create-application \
  --application-name <my-app> \
  --compute-platform Server

# Create a deployment group (defines which EC2 instances to deploy to)
# --deployment-config-name: CodeDeployDefault.AllAtOnce = deploy to all at once
aws deploy create-deployment-group \
  --application-name <my-app> \
  --deployment-group-name <my-deployment-group> \
  --deployment-config-name CodeDeployDefault.AllAtOnce \
  --ec2-tag-filters Key=Name,Type=KEY_AND_VALUE,Value=MyServer \
  --service-role-arn arn:aws:iam::<account-id>:role/CodeDeployRole

# Deploy application code from S3 to EC2 instances
aws deploy create-deployment \
  --application-name <my-app> \
  --deployment-group-name <my-deployment-group> \
  --s3-location bucket=<my-bucket>,key=my-app.zip,bundleType=zip

# Check the status of a deployment
aws deploy get-deployment --deployment-id <deployment-id>

# List all deployments for an application
aws deploy list-deployments \
  --application-name <my-app> \
  --deployment-group-name <my-deployment-group>

# Stop a deployment that's in progress
aws deploy stop-deployment --deployment-id <deployment-id>
```

---

## CodePipeline — Full CI/CD

```bash
# Create a pipeline from a JSON definition file
# A pipeline connects Source → Build → Deploy stages automatically
aws codepipeline create-pipeline \
  --pipeline file://pipeline.json

# Manually trigger a pipeline run (useful for testing)
aws codepipeline start-pipeline-execution \
  --name <my-pipeline>

# Get the current status of a pipeline and all its stages
aws codepipeline get-pipeline-state \
  --name <my-pipeline>

# List all pipelines
aws codepipeline list-pipelines

# Stop a running pipeline execution
aws codepipeline stop-pipeline-execution \
  --pipeline-name <my-pipeline> \
  --pipeline-execution-id <execution-id>

# Delete a pipeline
aws codepipeline delete-pipeline --name <my-pipeline>
```

---

## CodeCommit — Git Repository

```bash
# Create a Git repository hosted on AWS (private, no GitHub needed)
aws codecommit create-repository \
  --repository-name <my-repo> \
  --repository-description "My AWS CodeCommit repository"

# List all repositories
aws codecommit list-repositories

# Get clone URL for the repository
aws codecommit get-repository \
  --repository-name <my-repo> \
  --query "repositoryMetadata.cloneUrlHttp" \
  --output text

# Clone the repository (uses your AWS credentials for auth)
git clone https://git-codecommit.<region>.amazonaws.com/v1/repos/<my-repo>

# Delete a repository
aws codecommit delete-repository --repository-name <my-repo>
```

---

## 📄 Sample buildspec.yml

```yaml
# buildspec.yml — put this in the root of your repository
# CodeBuild reads this file to know what commands to run
version: 0.2

phases:
  install:
    runtime-versions:
      nodejs: 18
    commands:
      - echo Installing dependencies...
      - npm install
  
  build:
    commands:
      - echo Running tests...
      - npm test
      - echo Building the app...
      - npm run build

artifacts:
  files:
    - '**/*'
  base-directory: dist
```
