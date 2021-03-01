Follow below steps to push image to docker hub. Give these commands in rubymine ide-PhotoSite project's terminal: https://youtu.be/suCCvnSDsaU

1. Creating and running and pushing image:
  * docker build -t arunasukrutha/photosite:photositeapp1 .

  * docker run arunasukrutha/photosite:photositeapp1

  * docker push arunasukrutha/photosite:photositeapp1
![docker build](https://user-images.githubusercontent.com/38745074/108974349-3be55c80-763a-11eb-9860-0fdcc4fc5c9d.png)
2. Once it gets pushed into dockerhub->tags then Build and run the image using these commands
  * docker-compose build
  * docker-compose run web rails db:create db:migrate
  * docker-compose up
![docker run](https://user-images.githubusercontent.com/38745074/108974351-3c7df300-763a-11eb-92ad-06ed764c6c9c.png)
![docker running server](https://user-images.githubusercontent.com/38745074/108974353-3c7df300-763a-11eb-8840-88f94c520838.png)
3. Open dockerhub in web browser and see PhotoSite repository-> tags tab. Now, you must be able to see photositeapp1 image : https://hub.docker.com/repository/docker/arunasukrutha/photosite/tags?page=1&ordering=last_updated
![dockerhub_tags](https://user-images.githubusercontent.com/38745074/108974359-3daf2000-763a-11eb-83c8-f4b7563b6b2c.png)
4. We can run and open PhotoSite app from docker desktop as well. 

![docker](https://user-images.githubusercontent.com/38745074/108974357-3d168980-763a-11eb-800d-23ee61f4631f.png)
5. Output for docker running is:
![Screenshot (68)](https://user-images.githubusercontent.com/38745074/108974790-a7c7c500-763a-11eb-85a1-958440395d71.png)

![Screenshot (70)](https://user-images.githubusercontent.com/38745074/108974793-a8605b80-763a-11eb-8ede-55866a3ef802.png)

