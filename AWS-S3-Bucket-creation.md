AWS S3 Bucket creation :  https://youtu.be/YdOjNL2DnnU
1. In AWS Management console, got to S3 under storage services.
2. Click on "Create bucket" and give a unique bucket name.
![Screenshot (90)](https://user-images.githubusercontent.com/38745074/109535770-c8947e00-7a71-11eb-9c88-878f441ece4f.png)
3. Deselect "Block all public access" and click on create bucket.
![Screenshot (60)](https://user-images.githubusercontent.com/38745074/108972936-abf2e300-7638-11eb-804a-a30db190cdae.png)
4. Click on "Upload"->"Add files" and select images on system to be uploaded.
![Screenshot (61)](https://user-images.githubusercontent.com/38745074/108972940-ad241000-7638-11eb-9f84-a6d4035eef19.png)
5. Go to each object and under object actions click on "Make public"
![Screenshot (62)](https://user-images.githubusercontent.com/38745074/108972943-ae553d00-7638-11eb-8fc1-89696e5ff960.png)
6. Go to bucket permissions tab and click on edit for Bucket policy.
![Screenshot (63)](https://user-images.githubusercontent.com/38745074/108972946-aeedd380-7638-11eb-8504-27bf2af30984.png)
7. Click on policy generator and then choose "S3 bucket policy", * for principal ,get object,put object, give bucket arn (append /*) and then click on "Add Statement and "Generate Policy".
![Screenshot (64)](https://user-images.githubusercontent.com/38745074/108972948-af866a00-7638-11eb-84ba-561c3e624d17.png)

![Screenshot (65)](https://user-images.githubusercontent.com/38745074/108972950-b01f0080-7638-11eb-94ea-62e8224993d3.png)
8. Copy json policy generated and paste in bucket policy page and save changes.
![Screenshot (66)](https://user-images.githubusercontent.com/38745074/108972953-b0b79700-7638-11eb-9db2-e3459c2b9541.png)

![Screenshot (91)_LI](https://user-images.githubusercontent.com/38745074/109536421-8e77ac00-7a72-11eb-9de4-8f18453d2450.jpg)