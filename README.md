# AWS-EC2-and-S3
Example file creation and converting to zip using aws EC2 instance(amazon linux CLI) , also usage of S3 bucket for image storage
Overview
This document provides a simple summary of two AWS beginner-level projects:

Creating and managing an EC2 instance.
Working with an S3 bucket for file storage, versioning, and secure access.
Task 1: AWS EC2 Instance File Management
Aim
To learn how to launch an EC2 instance, connect to it using SSH, create files and folders, compress them into a zip file, and then extract them back.

Steps
Log in to AWS Management Console and go to EC2.

Launch a new instance using Amazon Linux 2 / Ubuntu AMI.

Choose t2.micro (Free Tier) and create or select a key pair.

Configure the security group to allow SSH (port 22).

Launch and connect to the instance using the command:

ssh -i "devops.pem" ec2-user@<public-ip>
Inside the instance, create a folder and files:

mkdir myproject
cd myproject
echo "File 1 content" > file1.txt
echo "File 2 content" > file2.txt
echo "File 3 content" > file3.txt
Zip the files and then unzip them:

zip myfiles.zip file1.txt file2.txt file3.txt
unzip myfiles.zip
Result
You have successfully created and managed files on an EC2 instance using basic Linux commands.

Task 2: AWS S3 Bucket Management
Aim
To create and manage an S3 bucket, upload files, enable versioning, and generate a pre-signed URL for secure access.

Steps
Open the AWS Management Console → S3.
Click Create Bucket, give it a unique name, and choose a region (e.g., Asia Pacific - Mumbai).
Keep Block Public Access enabled and create the bucket.
Open the bucket and upload some files (e.g.,image1.jpg).
Enable Bucket Versioning under the Properties tab.
Re-upload a file to create a new version.
Generate a Pre-signed URL using AWS CLI:
aws s3 presign s3://devopsproject.1/71405-1920x1080-desktop-1080p-red-dead-redemption-wallpaper-image.jpg
🔗 S3 Bucket Link: View My Bucket

Result
An S3 bucket was successfully created, versioning was enabled, and files can now be securely accessed using a temporary pre-signed URL.

Learnings
Gained practical understanding of AWS EC2 and S3.
Learned basic Linux file operations on a cloud instance.
Understood cloud storage management, version control, and secure file sharing.
Built a foundation for working with more advanced AWS services.
Author
Name: Surya B
Course: MCA – MCET College
