# How to install GIT
https://cloudaffaire.com/how-to-install-git-in-aws-ec2-instance/ 

# How to install Java 11
https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/amazon-linux-install.html

# Increase disk volume on EC2 instance
https://aws.amazon.com/premiumsupport/knowledge-center/ebs-volume-size-increase/ — after increasing the volume size in the console, this works

Main trick was
```
> sudo growpart /dev/xvda 1
```
NOT
```
>  sudo growpart /dev/xvda1 1
```
My filesystem was XFS.




# Allow EC2 instance access to S3 buckets
https://aws.amazon.com/premiumsupport/knowledge-center/ec2-instance-access-s3-bucket/ 