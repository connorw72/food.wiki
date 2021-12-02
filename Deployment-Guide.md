# Website Development Process

## AWS Setup 
__[Link to Deployment Timetable with Screenshots](https://docs.google.com/document/d/1CnUgrEOaBEkarbom8t4-QB-iBG9zsTitnZ6huIYOVTU/edit?usp=sharing)__

1. **AWS (Amazon Web Services)** or **Raspberry Pi**
Raspberry Pi costs a lot, so we are settling for AWS and its EC2 instance to deploy the website. You can use the credit card information to 
buy it for free.
   - Use EC2 services in AWS and build Ubuntu EC2 instance (a form of linux)
      - Log onto aws.amazon.com and create a free account with free tiers using personal information (deployment manager)
      - Then, click the orange button that says "Get Started With Amazon EC2"
      - Choose an Instance Type, called t2 Micro, as it is a Free Tier Eligible service. Then create instance and launch the Ubuntu Server 

   -  Configure SSH in order to run the website on Ubuntu Server: 
   - Connect to server via SSH using the key: ssh -i "teamfood.pem" ubuntu@ec2-18-117-37-233.us-east-2.compute.amazonaws.com
      - When launching the EC2 instance for the Ubuntu Server, I had to download a .pem file and called it teamfood.pem in order to provide a secure connection between user and website when deploying
      - Click connect under the running instance and launch the Linux Server 
      <img width="882" alt="Screen Shot 2021-12-02 at 2 03 02 PM" src="https://user-images.githubusercontent.com/60719508/144511102-3f77abcb-9ee5-4e92-9154-9f9d6545de8e.png">
      <img width="634" alt="Screen Shot 2021-12-02 at 2 19 33 PM" src="https://user-images.githubusercontent.com/60719508/144512484-9cf120f2-28cd-4154-aa74-63197ece4d86.png">


      - Allocate an Elastic IPV4 Address by associating the ip address to it 
      <img width="622" alt="Screen Shot 2021-12-02 at 2 22 44 PM" src="https://user-images.githubusercontent.com/60719508/144512779-4a35104a-1717-4afa-b76c-7bd12eef1b5d.png">




2.  **Install pip packages**; one of the key things is the requirements.txt file in repository
   - Run command to make sure python3 is installed on Linux in terminal:
$ python3 --version
     - Must make sure Python Version 3 exists on the console

     ![Screen Shot 2021-12-02 at 2 03 00 PM](https://user-images.githubusercontent.com/89223703/144510767-529ec603-fe31-4ab0-a536-7fc41d910ebd.png)


   - Run command to make sure pip is installed: 
$ pip3 --version

   - Pip3 was not installed, and I used command : "$ sudo apt install python-pip" but it did not work.
   - As of 12/1/21, the pip3 installed using the code. Had to replace python with python3, the latest version 

   - Next, add team food user: sudo adduser teamfood
   - Update: sudo apt-get update and sudo apt-get upgrade 
   - Install python3 and nginx combined with command: sudo apt-get install python3-pip nginx git
      - Sudo apt install to install packages involving python and for configuring nginx
      

3. **Setup Github Repository Environment** to deploy website on host
   - Check Git version using command: git --version
      - Output: git version 2.24.3
   - Configure the Github name and email address so that everytime we do a commit, it updates the website through the domain
      - Command: git config --global user.name "Tanay Rayavarapu"
git config --global user.email "tanayrayavarapu@domain.com"

   - Clone Github Repo: 
&nbsp;
 cd ~ git clone https://github.com/connorw72/food.git

   - Then, open up repo in files:  
ls -al
cd teamfood

4. **Setup Virtual Environment for Python**
   - Create a seperate directory to store files using command:  mkdir flask-gunicorn
   - Install flask and gunicorn packages 
       - Use command: ~/flask-gunicorn$ pip3 install flask gunicorn
   
![Screen Shot 2021-12-02 at 2 08 46 PM](https://user-images.githubusercontent.com/89223703/144511096-79395488-f9bf-4c70-be67-ba80e1f9d15c.png)
   

4. **Establish a service file**, a file used to run web applications

5. **Nginx setup** builds a reverse proxy; can allow you to run multiple web servers on deployment services like raspberry pi

6. HTTP is unsecure, HTTPS is secure; unsecure site can be 
Go back to teams: **pull from github**; **check or update the dependencies**; **restart service file** 

