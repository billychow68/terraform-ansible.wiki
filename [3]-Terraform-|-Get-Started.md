### References
* `https://learn.hashicorp.com/terraform/getting-started/install`
* `https://blog.gruntwork.io/an-introduction-to-terraform-f17df9c6d180`
  * `https://github.com/gruntwork-io/intro-to-terraform/blob/master/cluster-of-web-servers/main.tf`
***
### Clone Repo
* Run `git clone git@github.com:billychow68/infrastructure-modules.git`
* Run `git clone git@github.com:billychow68/infrastructure-live.git`
***
### Setup Infrastructure Modules (Terraform modules)
* `cd infrastructure-modules/modules/frontend-app`
* Run `terraform init`
* Run `terraform get`
* If you make changes to the modules:
  * Check in code changes:
    * Run `git status`
    * Run `git add <file>`
    * Run `git commit -m <message>`
    * run `git push`
  * Create a new tag:
    * Run `git tag -a "vX.Y.Z" -m "Release..."
    * Run `git push --follow-tag`
    * Confirm tag was created in Github
  * Run `terraform get`
***
### Setup Infrastructure Live (dev, qa, stage, prod)
* Run `cd infrastructure-live/dev/services/frontend-app`
* Edit `main.tf` with the correct tag:
  * `source = "git::git@github.com:billychow68/infrastructure-modules.git//modules//services//frontend-app?ref=v0.0.1"`
* Run `terraform init`
* Run `terraform apply` and enter `yes` when prompted for a value
* Run `terraform show` to display the state of the resources
* Go to [AWS Instance Page](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:) to view the the status of your instance
* Run `cat ip_address.txt` or `terraform output` to get the elastic IPs
* Run `ssh -i ~/.ssh/ec2-key-pair ubuntu@<ELASTIC_IP>` (enter `exit` to return to host)
* Run `curl http://<ELASTIC IP>:8080` to see hello world message
* Run `terraform destroy`
***
### Launch 3 Ubuntu EC2 instances ###
* `cd` into the `terraform` folder
* Run `terraform init` to create `.terraform` directory and install the AWS plugin
* Run `terraform apply` to apply (or execute) the configuration; enter `yes` at prompt
* Run `terraform show` to display state info
* Go to [AWS Instance Page](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Instances:)to view your the status of your instance



