### Install Terraform
* Download Terraform 0.11.14: `https://releases.hashicorp.com/terraform/0.11.14/terraform_0.11.14_darwin_amd64.zip`
* Unpack the ZIP
* Copy `terraform` to `/usr/local/bin`
***
### Install AWS CLI
* https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html
* Run `aws --version
* Run `aws configure` (ensure that your `.aws` directory was created and your AWS credentials are stored there)
***
### Create a New Key Pair
* https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#KeyPairs:sort=keyName
* Save your private key PEM to ~/.ssh/

