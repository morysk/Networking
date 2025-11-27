# Networking Assignment

This project will document how to deploy an Nginx web server on Amazon EC2 and pointing it to a custom domain via AWS Route 53.

## Prerequisites

* Have an AWS account.
* Buy a domain name (morykoulibaly.co.uk)

## STEP 1: Launch an EC2 instance

![launching instance](https://github.com/user-attachments/assets/1f567312-25da-402d-8fb3-1a9c1dd58b3d)

* Go to the AWS console and navigate to launch instance where you can give it a name and choose an AMI (operating system). In my case I chose Ubuntu 24.04
* Here you can also navigate to the instance type which in my case is t2.micro.
* Create a key pair.
* Configure the security group to allow HTTP (port 22) and HTTPS (port 80) access. Also allow SSH (port 22) from your IP.
* Once these settings have been configured, you can launch the instance.

## STEP 2: Connect to instance on your Local Machine

![ssh into server](https://github.com/user-attachments/assets/60cea531-24a2-4e6e-a8b1-18f002882c43)

* ssh into server. Use "chmod 400" to change permissions so that the key is not publicly viewable, only the user has read permissions set.

## STEP 3: Install Nginx 

Install Nginx using these commands:

1. sudo apt update -y
2. sudo apt install nginx -y
3. sudo systemctl enable nginx (this auto starts nginx whenever the system boots)
4. sudo systemctl start nginx   

Once installed you can check it works by visiting the IP address. You should see the default welcome to Nginx Page.

## STEP 4: Creating a Hosted Zone in Route 53 and adding an A record

![hosted zone](https://github.com/user-attachments/assets/58109aa9-58e5-4da3-8fbe-da02adca09e2)

* Navigate to route 53, hosted zones.
* The Domain name will appear, click create hosted zone then create record.
* Add the desired record name, in this case it will be nginx.
* The record type is A (routes traffic to IPv4 addresses).
* The value entered will be your IP address from your created EC2 earlier.

This will connect nginx.morykoulibaly.co.uk to the EC2 instance so that it can be navigated to directly from the search bar.

![nginx](https://github.com/user-attachments/assets/bbe0e3f5-9c03-46b9-8179-ece8038363b8)
  
