AWS S3 Bucket creation : : https:  youtu.be YdOjNL2DnnU
1. In AWS Management console, got to S3 under storage services.
2. Click on "Create bucket".
3. Deselect "Block all public access" and click on create bucket.
![](file:///C:/Users/STSC/Pictures/Screenshots/Screenshot%20(60).png)
4. Click on "Add files" and select images on system to be uploaded.
![](file:///C:/Users/STSC/Pictures/Screenshots/Screenshot%20(61).png)
5. Go to each object and under object actions click on "Make public"
![](file:///C:/Users/STSC/Pictures/Screenshots/Screenshot%20(62).png)
6. Go to bucket permissions tab and click on edit for Bucket policy.
![](file:///C:/Users/STSC/Pictures/Screenshots/Screenshot%20(63).png)
7. Click on policy generator and then choose "S3 bucket policy", * for principal ,get object,put object, give bucket arn (append /*) and then click on "Add Statement and "Generate Policy".
![](file:///C:/Users/STSC/Pictures/Screenshots/Screenshot%20(64).png)
![](file:///C:/Users/STSC/Pictures/Screenshots/Screenshot%20(65).png)
8. Copy json policy generated and paste in bucket policy page and save changes.
![](file:///C:/Users/STSC/Pictures/Screenshots/Screenshot%20(66).png)