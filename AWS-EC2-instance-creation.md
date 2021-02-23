Creating EC2 instance: https://youtu.be/YdOjNL2DnnU
 
1. Go to AWS Management Console. Under services click on EC2.
2. Click "Launch Instances" click next until you reach selecting security group.
![](file:///C:/Users/STSC/Pictures/Screenshots/Screenshot%20(58).png)
3. In security group create new one with inbound rules having SSH on port 22, HTTP on port 80 from anywhere. 
![](file:///C:/Users/STSC/Pictures/Screenshots/Screenshot%20(59).png)
4. Click Review and launch and then "launch"
5. Click "Download a Key pair" which is of .pen file format and save it safely.
6. Using puttygen, convert .pem file to .ppk file and store it safely as this will be used to login to EC2 instance. 
![](file:///C:/Users/STSC/Pictures/Screenshots/PhotoSite%20Screenshots/AWS/Putty.png)