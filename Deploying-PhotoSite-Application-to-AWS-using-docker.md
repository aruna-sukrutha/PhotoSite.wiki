Running PhotoSite Ruby on Rails Application on AWS: https://youtu.be/YdOjNL2DnnU
1. Firstly login to your EC2 instance using putty. Here, you will use .ppk file you have generated from steps 5,6 in: https://github.com/arunampalli/PhotoSite/wiki/AWS-EC2-instance-creation
2. Open putty and go to 'Session', then give your instance's IPV4 public IP address in Host name, Port is 22, connection type is SSH. Next go to 'Data' under 'Connection' and give username as 'ec2-user'.
3. Then expand SSH->click on Auth and click on browse for private key for authentication and navigate to .ppk file location and choose it and click on open.
![Putty](https://user-images.githubusercontent.com/38745074/108973841-af3a9e80-7639-11eb-87a7-87a9466c6d88.png)
4.Once login is successful give below commands in ec2 instance commandLine:

sudo yum update -y

sudo yum install docker -y

sudo service docker start

sudo docker run -it -p 80:3000 arunasukrutha/photosite:photositeapp1

![running on ec2](https://user-images.githubusercontent.com/38745074/108973902-c5485f00-7639-11eb-99c0-8a9884ed34ef.png)

5. Then open browser and paste IPV4 public address then you must able to see 'PhotoSite' Users List.
![Screenshot (75)](https://user-images.githubusercontent.com/38745074/108974030-e315c400-7639-11eb-8d82-be51c7e6bffe.png)
![Screenshot (79)](https://user-images.githubusercontent.com/38745074/108974031-e3ae5a80-7639-11eb-896a-b5b07fce160d.png)
