### Install Terraform
* Download Terraform 0.11.14: `https://releases.hashicorp.com/terraform/0.11.14/terraform_0.11.14_darwin_amd64.zip`
* Unpack the ZIP
* Copy `terraform` to `/usr/local/bin`

***

### Install AWS CLI
* https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html
* Run `aws configure` to create your `.aws` directory (stores your AWS access key and secret)
* Run `aws --version`

***

### Clone repo

* Run `git clone git@github.com:billychow68/terraform-ansible.git`

***

### Launch Example 1
* `cd terraform-ansible/example/`
* Run `terraform init`
* Run `terraform apply` and `yes` when prompted

### Launch 3 Ubuntu EC2 instances ###
* `cd` into the `terraform` folder
* Run `terraform init` to create `.terraform` directory and install the AWS plugin
* Run `terraform apply` to apply (or execute) the configuration; enter `yes` at prompt
* Run `terraform show` to display state info
* Go to [AWS Instance Page](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:)to view your the status of your instance



