# Why Terraform?

I made the decision to use terraform to create the resources for this project because I want to learn about different cloud providers and I would want to deploy my code to different cloud providers one day.

## Tools researched:

### CloudFormation

CloudFormation is a great tool because it allows us to consistently recreate the same AWS resources on different accounts/regions/project, etc. However, this tool only works with `yml` or `JSON`. Maintaining `yml` or `JSON` is not ideal because they are very difficult to read and understand. 

### Cloud Development Kit(CDK)

Seems like a great tool to use if we want to create infrastructure in AWS. This allows developers to create the infrastructure in the language that they are already familiar with. Besides, it can enjoy the powerful constructs of popular programming languages like data structures and algorithms. 

However, this is just a wrapper to CloudFormation. This means we are always locked to AWS and if we decided to move to different cloud providers, we have to re-invest the time to create a different code base for infrastructure. 

### Terraform

Terraform uses HCL language. It is a new language and many developers will have to learn it. Learning a new language and working on different languages at the same time is not ideal. But Terraform allows us to create different resources in different cloud providers with the same code. 

## Update
I discovered that terraform stores secrets as plain text in state files. This is a security issue, because of this I created RDS using cloud formation
