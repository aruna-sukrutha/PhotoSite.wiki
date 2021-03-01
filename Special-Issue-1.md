What happens when an instance stops running?

Answer and Solution: 
When an instance stops, there is a loss of data where we have to create instances again. To prevent re-setup, We can create the image and can be viewed under AMI. Next We can use the AWS Command Line Interface (AWS CLI) to run a VM Import/Export job. Then, a copy of server is created as an Amazon Machine Image (AMI) and uploaded to an Amazon Simple Storage Service (Amazon S3) bucket. You can launch the AMI as an EC2 instance.Before importing a VM, we need to prepare your AWS environment by creating a service account with appropriate permissions, and must prepare our locally hosted VM so that it will be accessible once it is imported into AWS.Install the AWS CLI on an on-premises client and configure it with the AWS credentials generated for the VM import user. Create a new S3 bucket in the same AWS Region of EC2 instance and create an IAM role with trust-policy.json. Replace disk-image-file-bucket with your S3 bucket name. Then Upload the image to the S3 bucket. Now run the AWS CLI command import-image. Finally the image will be imported as an AMI, then we should launch the instance from an AMI with choosing instance type and configuring it.

![Screenshot (39)](https://user-images.githubusercontent.com/38745074/108976177-1e18f700-763c-11eb-9d5d-81088bfda5a6.png)
![Screenshot (40)](https://user-images.githubusercontent.com/38745074/108976184-1eb18d80-763c-11eb-975a-b7daaf7d50e9.png)
![Screenshot (44)](https://user-images.githubusercontent.com/38745074/108976187-1eb18d80-763c-11eb-898a-f7b287edcb6a.png)
![Screenshot (45)](https://user-images.githubusercontent.com/38745074/108976191-1f4a2400-763c-11eb-863c-2781abd280b7.png)
![Screenshot (47)](https://user-images.githubusercontent.com/38745074/108976194-1fe2ba80-763c-11eb-81d0-2ab8ce9d9182.png)
