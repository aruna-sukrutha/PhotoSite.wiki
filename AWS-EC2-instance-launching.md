Creating EC2 instance: https://youtu.be/YdOjNL2DnnU
 
1. Go to AWS Management Console. Under services click on EC2.
2. Click "Launch Instances" click next until you reach selecting security group.
![Screenshot (58)](https://user-images.githubusercontent.com/38745074/108972358-135c6300-7638-11eb-9fd4-e4448e595511.png)
3. In security group create new one with inbound rules having SSH on port 22, HTTP on port 80 from anywhere. 
![Screenshot (59)](https://user-images.githubusercontent.com/38745074/108972367-148d9000-7638-11eb-84eb-e7d387d474af.png)
4. Click Review and launch and then "launch"
5. Click "Download a Key pair" which is of .pem file format and save it safely.
6. Using puttygen, convert .pem file to .ppk file and store it safely as this will be used to login to EC2 instance. 
![Putty](https://user-images.githubusercontent.com/38745074/108972498-3be45d00-7638-11eb-9508-245cac86a708.png)
