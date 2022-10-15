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
