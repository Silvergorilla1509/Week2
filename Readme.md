EC2
18 Sep 2025

Create Security Group, Create new security, DO NOT USE DEFAULT
Create EC2 Instance
Copy public DNC, make it into a usable link, and paste the link to the chat

Notes:
Key pair connects a user's computers to the AWS EC2 via secure shell (SSH)
make sure to type httl://before any links are made.
example: http://http://ec2-54-249-159-51.ap-northeast-1.compute.amazonaws.com/ If it does work
check, the security group. It was because the Security Group was incorrect

Tags are useful for organizational purpose, as well as tracking resources

Conclave Teardown
1. delete ASG
2. delete Load Balancer Listener
3. delete Target Group
4. delete load balancer
5. delete instances
