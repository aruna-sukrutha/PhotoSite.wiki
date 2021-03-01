Creating EC2 instance: https://youtu.be/YdOjNL2DnnU
 
1. Go to AWS Management Console. Under services click on EC2.
2. Click "Launch Instances" click next until you reach selecting security group. 
![Screenshot (58)](https://user-images.githubusercontent.com/38745074/108972358-135c6300-7638-11eb-9fd4-e4448e595511.png)
Select "Amazon Linux 2 AMI" which is of free tier and choose instance type as t2.micro which is again free tier.
![Screenshot (86)](https://user-images.githubusercontent.com/38745074/109534992-d7c6fc00-7a70-11eb-9cf4-e1da835b60d6.png)
![Screenshot (87)](https://user-images.githubusercontent.com/38745074/109534993-d8f82900-7a70-11eb-8d2b-0398bfb0edef.png)
3. In security group create new one with inbound rules having SSH on port 22, HTTP on port 80 from anywhere. 
![Screenshot (59)](https://user-images.githubusercontent.com/38745074/108972367-148d9000-7638-11eb-84eb-e7d387d474af.png)
4. Click Review and launch and then "launch"
5. Click "Download a Key pair" which is of .pem file format and save it safely.
![Screenshot (88)](https://user-images.githubusercontent.com/38745074/109535330-4b690900-7a71-11eb-8103-1ed5bff3d83c.png)
6. Using puttygen, convert .pem file to .ppk file and store it safely as this will be used to login to EC2 instance. 
![Screenshot (89)](https://user-images.githubusercontent.com/38745074/109535495-7eab9800-7a71-11eb-906f-1b680697f391.png)
