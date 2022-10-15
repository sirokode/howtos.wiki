## Terraform

Terraform is VM creation automation tool, also known as Infrastruture as a Code(IaaC or IaC).
In practice these VMs or (EC2) are created within one of the cloud providers( AWS, GCP or Azure). So terraform has concept of providers and you select a provider to use with terraform

## ## Install Terraform
```` shell
sudo curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
sudo apt-get update && sudo apt-get install terraform
````
