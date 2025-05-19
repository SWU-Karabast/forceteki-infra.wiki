This is a list of links to various important resources throughout our AWS subscription.

### Backend Service
- [Cluster](https://us-east-1.console.aws.amazon.com/ecs/v2/clusters/karabast-cluster/services/karabast-service/health?region=us-east-1#)
- [CloudFormation Stack](https://us-east-1.console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/stackinfo?filteringText=&filteringStatus=active&viewNested=true&stackId=arn%3Aaws%3Acloudformation%3Aus-east-1%3A182399701650%3Astack%2FForcetekiInfraStack%2F49af9c50-fb91-11ef-a230-12440b058b15)
- [Secrets Manager](https://us-east-1.console.aws.amazon.com/secretsmanager/secret?name=karabast-secrets&region=us-east-1)

### Frontend
- [Amplify Service](https://us-east-1.console.aws.amazon.com/amplify/apps/d1evalct238xbm/overview?region=us-east-1)

### Storage
- [S3 Bucket](https://us-east-1.console.aws.amazon.com/s3/buckets/karabast-data?region=us-east-1&tab=objects&bucketType=general)
  - `/cards`: card images
  - `/data`: card data json files
  - `/game`: various icons and in-game UI elements
  - `/ui`: front-page UI elements such as banners
- [DynamoDB](https://us-east-1.console.aws.amazon.com/dynamodbv2/home?region=us-east-1#table?name=KarabastGlobalTable)

### Logging
See **TBD** for more details on how to do log searches.

- [AWS CloudWatch](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:logs-insights)
  - [Prebuilt Dashboards / Queries](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#dashboards/dashboard/karabast-logs)
  - Saved Queries - TBD

### Identity Management and Login
- [IAM Identity Center](https://us-east-1.console.aws.amazon.com/singlesignon/home?region=us-east-1#/instances/72236a446b95077c/dashboard)