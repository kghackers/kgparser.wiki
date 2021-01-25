# How to install GIT
https://cloudaffaire.com/how-to-install-git-in-aws-ec2-instance/ 

# How to install Java 11
https://docs.aws.amazon.com/corretto/latest/corretto-11-ug/amazon-linux-install.html

# How to install Maven
https://acloudxpert.com/install-maven-on-amazon-linux-rhel/

Also see https://docs.aws.amazon.com/neptune/latest/userguide/iam-auth-connect-prerq.html, but after 2nd sed the installation won't work.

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

# How to install MySQL on EC2 instance
https://techviewleo.com/how-to-install-mysql-8-on-amazon-linux-2/

To set a trivial password, you have to update the appropriate global variables, see https://stackoverflow.com/a/43094873/8534088

```
SHOW VARIABLES LIKE 'validate_password%';
```

Need to change to values like this:
```
mysql> SHOW VARIABLES LIKE 'validate_password%';
+--------------------------------------+-------+
| Variable_name                        | Value |
+--------------------------------------+-------+
| validate_password.check_user_name    | OFF   |
| validate_password.dictionary_file    |       |
| validate_password.length             | 0     |
| validate_password.mixed_case_count   | 0     |
| validate_password.number_count       | 0     |
| validate_password.policy             | LOW   |
| validate_password.special_char_count | 0     |
+--------------------------------------+-------+
7 rows in set (0.01 sec)
```