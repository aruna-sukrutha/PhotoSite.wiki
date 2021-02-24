**Section 1: Intro and Purpose**

PhotoSite project is a MVC (Model-View-Controller design pattern) based photos-sharing website using Ruby on Rails with SQLite3 database. The objective of this project is to get hands on experience in creating a photo-site application in Ruby on Rails, creating and using a Docker Container, deploying Ruby on Rails system into Docker Container and deploying Docker Container to an AWS EC2 instance and store images in S3 bucket.

• Creating PhotoSite Ruby on Rails Application.
• Create and use Docker container, deploy Ruby on Rails system into this Docker Container. 
• Deploy the Docker Container to an AWS EC2 instance.
• Use images stored on AWS S3 bucket in the rails application.

We start the project with creating of three models - User, Photo, Comment. Then migration files setup to create tables in database and to load data to database. Then, we will create a Controller to get the data from the database. Creating controllers will create views. In that, create html.erb file that implement two URLs.

Following URLs are created:

/user/index - displays a list of all users in the database

/photo/index/id – return a web page displaying all of the photos belonging to that user.

https://github.com/arunampalli/PhotoSite/wiki/Section-1:

URL to YouTube Video (that features going over how you created your EC2 configured instance): 
https://github.com/arunampalli/PhotoSite/wiki/Deploying-PhotoSite-Application-to-AWS-using-docker

https://youtu.be/YdOjNL2DnnU

URL showing launch of EC2 instance: https://github.com/arunampalli/PhotoSite/wiki/AWS-EC2-instance-launching

Creating a Docker Image locally: https://github.com/arunampalli/PhotoSite/wiki/Deploying-PhotoSite-Application-to-Docker-Hub-as-a-Container 
Youtube link for docker container creation : https://youtu.be/suCCvnSDsaU


**SECTION 2** : **Demonstration of Application working**  

Successfully deployed via Docker & runs
URL showing Deploying photosite as a docker container: https://github.com/arunampalli/PhotoSite/wiki/Deploying-PhotoSite-Application-to-Docker-Hub-as-a-Container

Screenshots of Photosite Application : https://github.com/arunampalli/PhotoSite/wiki/PhotoSite-Application-Screenshots-from-AWS-EC2

Showing the usage inside the Amazon AWS console: https://github.com/arunampalli/PhotoSite/wiki/Usage-inside-the-Amazon-AWS-console-and-Discussing-EC2-Versus-Elastic-BeanStalk

**SECTION 3** :
Project is working successfully

**SECTION 4:** **YouTube URL** - 
This Youtube video covers all the below points : https://youtu.be/gJIRsIpsCn8

shows setup of EC2 instance with Ruby on Rails using docker.
shows setup of EC2 instance with PhotoSite files on S3 bucket.
shows AWS console where we deploy EC2 instance URL to AWS console where deploy EC2 instance
Browser bringing up PhotoSite's  2 urls now deployed on AWS and working : 

**SECTION 5** : **Special ISSUE 1**
URL showing solution: https://github.com/arunampalli/PhotoSite/wiki/Special-Issue-1

**SECTION 6** : **Special ISSUE 2**
URL showing solution: https://github.com/arunampalli/PhotoSite/wiki/Special-Issue-2


_**THANK YOU**_