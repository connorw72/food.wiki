# Steps to our website development process
1. **AWS (Amazon Web Services)** or **Raspberry Pi**
Raspberry Pi costs a lot, so we are settling for AWS and its EC2 instance to deploy the website. You can use the credit card information to 
buy it for free.
   - Use EC2 services in AWS and build Ubuntu EC2 instance (a form of linux)
   -  Configure SSH in order to run the website on Ubuntu Server: 
   - Connect to server via SSH using the key: ssh -i "teamfood.pem" ubuntu@ec2-18-117-37-233.us-east-2.compute.amazonaws.com
      - When launching the EC2 instance for the Ubuntu Server, I had to download a .pem file and called it teamfood.pem in order to provide a secure connection between user and website when deploying


#### AWS Setup 
#![Screen Shot 2021-12-01 at 11.21.55 PM]()





2. **Set up Virtual environment** and **install pip packages**; one of the key things is the requirements.txt file in repository
   - Run command to make sure python3 is installed on Linux in terminal:
$ python3 --version
     - Must make sure Python 3.9.5 exists

   - Run command to make sure pip is installed: $ pip3 --version


3. **Establish a service file**, a file used to run web applications

4. **Nginx setup** builds a reverse proxy; can allow you to run multiple web servers on deployment services like raspberry pi

5. HTTP is unsecure, HTTPS is secure; unsecure site can be 
Go back to teams: **pull from github**; **check or update the dependencies**; **restart service file** 

