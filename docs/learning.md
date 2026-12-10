1- I learned that using aws cli is better than using UI, it has more features and less chance of a wrong click
2-AWS Networking Lab

I completed a hands-on AWS lab where I built a small cloud network by hand. I created a VPC with a public and a private subnet, set up route tables so only the public subnet can reach the internet, and added a security group to allow web traffic. I also hosted a static website on S3 and made a custom AMI and launch template to launch repeatable EC2 servers. I confirmed it worked by opening the instance's public IP in my browser.

What I learned: a CIDR is how you write a range of IP addresses, a subnet is a piece of the VPC that uses one of those ranges, and a subnet is public only if its route table points to an internet gateway.

3- So ErpNext has many override files that can used with docker command to lanuch each feature  

4- App is running in a single availability zone. Now working on make sure it working properply then make the whole architecture work.