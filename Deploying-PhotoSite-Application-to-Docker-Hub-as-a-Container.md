Follow below steps to push image to docker hub. Give these commands in rubymine ide-PhotoSite project's terminal: https://youtu.be/suCCvnSDsaU

1. Creating and running and pushing image:
docker build -t arunasukrutha/photosite:photositeapp1 .
docker run arunasukrutha/photosite:photositeapp1
docker push arunasukrutha/photosite:photositeapp1
![](file:///C:/Users/STSC/Pictures/Screenshots/PhotoSite%20Screenshots/Docker/docker%20build.png)
2. Build and run the image
docker-compose build
docker-compose run web rails db:create db:migrate
docker-compose up
![](file:///C:/Users/STSC/Pictures/Screenshots/PhotoSite%20Screenshots/Docker/docker%20run.png)
![](file:///C:/Users/STSC/Pictures/Screenshots/PhotoSite%20Screenshots/Docker/docker%20running%20server.png)
3. Open dockerhub in web browser and see PhotoSite repository-> tags tab. Now, you must be able to see photositeapp1 image : https://hub.docker.com/repository/docker/arunasukrutha/photosite/tags?page=1&ordering=last_updated
![](file:///C:/Users/STSC/Pictures/Screenshots/PhotoSite%20Screenshots/Docker/dockerhub_tags.png)
4. We can run and open PhotoSite app from docker desktop as well. 
![](file:///C:/Users/STSC/Pictures/Screenshots/PhotoSite%20Screenshots/Docker/docker.png)
