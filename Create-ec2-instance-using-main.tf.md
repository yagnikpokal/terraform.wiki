main.tf file for creating the ec2 instance

```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }

  required_version = ">= 1.2.0"
}

provider "aws" {
  region  = "us-west-2"
}

resource "aws_instance" "app_server" {
  ami           = "ami-830c94e3"
  instance_type = "t2.micro"

  tags = {
    Name = "ExampleAppServerInstance"
  }
}

```

<img width="772" alt="image" src="https://github.com/yagnikpokal/terraform/assets/29862439/b3ecd5f2-4ca0-4848-83ef-fe45945ffa45">
