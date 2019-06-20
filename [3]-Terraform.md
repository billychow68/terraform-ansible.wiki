### References
* `https://learn.hashicorp.com/terraform/getting-started/install`

***

### Clone Repo

* Run `git clone git@github.com:billychow68/terraform-ansible.git`

***

### Launch Example 1
* `cd terraform-ansible/example/`
* Run `terraform init`
* Run `terraform apply` and enter `yes` when prompted for a value
* Run `terraform show` to display state info
* Go to [AWS Instance Page](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:)to view your the status of your instance
* Run `ssh -i ~/.ssh/ec2-key-pair ubuntu@<PUBLIC_DNS>`
* Run `cat ip_address.txt`
* Run `terraform destroy` to destroy the resource we just created

### Launch 3 Ubuntu EC2 instances ###
* `cd` into the `terraform` folder
* Run `terraform init` to create `.terraform` directory and install the AWS plugin
* Run `terraform apply` to apply (or execute) the configuration; enter `yes` at prompt
* Run `terraform show` to display state info
* Go to [AWS Instance Page](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:)to view your the status of your instance



