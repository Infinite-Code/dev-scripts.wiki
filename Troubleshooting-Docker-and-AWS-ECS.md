Troubleshooting
---------------
 * Read this guide http://docs.aws.amazon.com/AmazonECS/latest/developerguide/troubleshooting.html
 * Login to ECS for troubleshooting
 * To find IP address, go to:
   * AWS ECS Dashboard > Clusters > (click on the relevant Cluster) > ECS Instance > (select the relevant Container Instance) > Public IP

```
ssh -i ~/.ssh/SSH_KEY_FOR_ECS_INSTANCE.pem ec2-user@IP_ADDRESS_TO_ECS_INSTANCE
```

Common Problems
---------------
If you got the following message but the service didn't get updated, read the following: https://github.com/aws/amazon-ecs-cli/issues/93
```
WARN[0000] Skipping unsupported YAML option for service...  option name=build service name=appserver
WARN[0000] Skipping unsupported YAML option for service...  option name=build service name=webserver
WARN[0000] Skipping unsupported YAML option for service...  option name=depends_on service name=webserver
INFO[0003] Using ECS task definition                     TaskDefinition=ecscompose-docker:9
INFO[0004] Updated the ECS service with a new task definition. Old containers will be stopped automatically, and replaced with new ones  desiredCount=1 serviceName=ecscompose-service-docker taskDefinition=ecscompose-docker:9
INFO[0005] Describe ECS Service status                   desiredCount=1 runningCount=1 serviceName=ecscompose-service-docker
INFO[0036] Describe ECS Service status                   desiredCount=1 runningCount=1 serviceName=ecscompose-service-docker
...
```