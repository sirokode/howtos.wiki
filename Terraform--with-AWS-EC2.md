Provision EC2

Follow these steps:
* Create a AWS IAM user, noting the credentials
* Install AWS cli tool on the terraform controller VM
* Author a terraform (or tf) file
* Run the necessary fmt, init, plan,apply, ( and optionally destroy) commands as needed

## Install AWS cli tool
```` shell
apt-get update
apt install python3-pip
apt install awscli
pip install boto
````

## Create tf file
For usage, check the [Terraform Registry](https://registry.terraform.io/browse/modules)  for resources or modules to use

Create a tf file, e.g. do create EC2 , creata a .tf file , provide the instructions for the task needed, eg
```` shell
provider "aws" {
 
 access_key = "***"
  secret_key = "****"
  region = "us-east-1"
}

resource "aws_instance" "test" {
  ami           = "ami-0c4f7023847b90238"
  instance_type = "t2.micro"
}
````
## Provider config from environmental variables 
You can set the AWS provider configs as environmental variables with the OS as follows(e.g. Linux)

```` shell
export AWS_ACCESS_KEY_ID="an-access-key"
export AWS_SECRET_ACCESS_KEY="a-secret-key"
export AWS_REGION="us-east-1"
terraform plan
````
In this case, in tf file the provider section is empty, ie
```` shell
provider "aws" {}
````
In addition to environmental variables, terraform provides  multiple other ways to config the AWS provider, including
* Shared credentials files
* Shared configuration files
* Container credentials
* Instance profile credentials and region

For more, see  [here](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) 

## Multiple EC2s
```` shell
provider "aws" {}

resource "aws_instance" "aws-multi-instance" {
  count         = 3
  ami           = "ami-0c4f7023847b90238"
  instance_type = "t2.micro"

  tags = {
   Name = "demoinstnce-${count.index}"
  }
}
````
## Multiple EC2s with code
```` shell
provider "aws" {}
 
resource "aws_instance" "test-instances" {
  ami  = "ami-0c4f7023847b90238"
  count = "4"
  instance_type = "t2.micro"
  key_name = "exajample-ubuntu22keyPair"
 
  user_data = <<-EOF
                #! /bin/bash
               sudo apt-get update
                sudo git clone https://github.com/sirokode/classdemos
                sudo chmod -R 775 classdemos
                sudo classdemos/user.sh
        EOF

  tags = {
    Name = "test${count.index + 1}"
    training = "sirokode"
  }
}
````
