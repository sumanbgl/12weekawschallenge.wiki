Week8 - Serverless Hands-on Workshop

[Week 8 - Serverless Workshop](https://azubiafrica-my.sharepoint.com/:v:/g/personal/paula_wakabi_azubiafrica_org/ETLNIOr63HNKhXJI5eqbX6sBMSCMZ8TXhRbs-BXx-uKWLA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1FbWFpbCIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=g0RHXB)

In Week8 - Serverless Hands-on workshop built a simple Tasks application by following the steps detailed in [Getting Started with Serverless workshop guide](https://catalog.us-east-1.prod.workshops.aws/workshops/841ce16b-9d86-48ac-a3f6-6a1b29f95d2b/en-US). The architecture of this application is shown in the below diagram. This application allows users to create tasks, add images to them. 

![Application Architecture](https://static.us-east-1.prod.workshops.aws/public/84d8b6d9-f1c0-485c-bb44-495508be19db/static/img/architecture.svg)

### AWS Services used
* Lambda
* API Gateway
* DynamoDB
* S3
* Amplify
* Rekogition

### Source Code reference : `git clone https://github.com/aws-samples/serverless-tasks-webapp`

### Build a serverless backend
* The backend consists of the node based code to expose the REST API to accept the request to create a task in DynamoDB Tasks table.
* Lambda function code to create the task is located in sam/src/handlers/createTask/app.js
* SAM code for the `createTasks` function
```
# GetTasks Lambda Function
GetTasksFunction:
  Type: AWS::Serverless::Function
  Properties:
    CodeUri: src/handlers/getTasks
    Handler: app.handler
    Runtime: nodejs14.x
    Policies:
      - DynamoDBCrudPolicy:
          TableName: !Ref TasksTable
    Environment:
      Variables:
        TASKS_TABLE: !Ref TasksTable
    Events:
      GetTasksFunctionApi:
        Type: Api
        Properties:
          RestApiId: !Ref TasksApi
          Path: /tasks
          Method: GET
          Auth:
            Authorizer: MyLambdaTokenAuthorizer
```
* SAM code for Tasks table.
```
  # Create DynamoDB table
  TasksTable:
    Type: AWS::DynamoDB::Table
    Properties:
      AttributeDefinitions:
        - AttributeName: "user"
          AttributeType: "S"
        - AttributeName: "id"
          AttributeType: "S"
      KeySchema:
        - AttributeName: "user"
          KeyType: "HASH"
        - AttributeName: "id"
          KeyType: "RANGE"
      BillingMode: PAY_PER_REQUEST
```
### Configure a Lambda Authorizer
* Code to configure Lambda Authorizer is located in sam/src/auth/app.js
### Deploy the Lambda and DynamoDB table
* Use the sam command `sam build` and `sam deploy --guided`
### Build and deploy the web application
* Edited /webapp/src/main.js to point to the API Gateway url provided in the output of `sam deploy --guided`.
* Web application is hosted using AWS Amplify
* Initialize amplify using `amplify init`
* Commands used to build the web application: `npm install` and `npm run build`
* Enabled amplify hosting using `amplify add hosting`. Selected **Hosting with Amplify Console** and **Manual deployment method**.
* Deployed the web app using `amplify publish`
### Test the application
* Below is the output of the running web application
![Screenshot 2023-12-04 at 1 09 02 AM](https://github.com/sumanbgl/12weekawschallenge/assets/20374470/90e2bb0e-0f6e-4a91-ac57-ba4809f72eb9)
* Below actions happened during the task creation

***
* A POST request is sent to the /tasks API Gateway endpoint.
* The request is authenticated by the Lambda authorizer, using the Authentication: Bearer <token> HTTP header.
* The request body is forwarded to the CreateTaskFunction Lambda function.
* The task data is stored in the DynamoDB table.
 * An HTTP 200 (success) response is returned to the web application.
 * The web application refreshes the list of tasks by performing a GET request to the /tasks endpoint.
 * Again, the request is authenticated by the Lambda authorizer, and the request is forwarded to the GetTasksFunction Lambda function.
 * The GetTasksFunction Lambda function retrieves the list of tasks for the authenticated user from the DynamoDB table.

### Configure Amazon Rekognition Integration
* Code to configure and integrate with Recognition is present in `sam/src/handlers/detectLabels/app.js`
* SAM Code to create this resource.
```
# DetectLables Lambda Function
  DetectLabelsFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/handlers/detectLabels
      Environment:
        Variables:
          TASKS_TABLE: !Ref TasksTable
      Events:
        ObjectCreatedEvent:
          Type: S3
          Properties:
            Bucket: !Ref UploadsBucket
            Events: s3:ObjectCreated:*
      Handler: app.handler
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref TasksTable
        - RekognitionDetectOnlyPolicy: {}
        - Version: 2012-10-17
          Statement:
            - Effect: Allow
              Action: s3:GetObject*
              Resource: !Sub "arn:aws:s3:::uploads-${AWS::StackName}-${AWS::Region}-${AWS::AccountId}*"
      Runtime: nodejs14.x

```
* Deployed the changes using `sam build` and `sam deploy`

### Terminate Resources
* Empty the s3 bucket using `python empty_versioned_bucket.py`
* Clear serverless resources and amplify using `sam delete` and `amplify delete`

### Learnings
* How to create a Lamdba function
* Using SAM template to define serverless resources and commands to build and deploy them.
* Using AMplify to host web application.
* Using Recognition to detect labels in images.

