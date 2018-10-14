*How to deploy aws ec2 instances*
# AWS - Deploy EC2 Instance #
In this tutorial we will learn how to deploy a new instance on AWS EC2.
### Steps
1. Create [AWS account](https://portal.aws.amazon.com/billing/signup#/start)
2. After you created the account go to the [AWS Console](https://console.aws.amazon.com/)
3. Click on **Services** and then on **EC2**

![img1](https://i.imgur.com/MxtC0OI.png)

4. Click on **Launch instance**

![img2](https://i.imgur.com/44gPpMX.png)

5. Choose an Amazon Machine Image (**AMI**)

* For this tutorial we are going to choose **Ubuntu Server 16.04 LTS (HVM), SSD Volume Type**
* After you found your distro press **Select**

![img3](https://i.imgur.com/MURCv1X.png)

6. Choose an Instance Type
* For this tutorial we are going to use **t2.micro** instance
* Press **Next: Configure Instance Details**

![img4](https://i.imgur.com/p7bmZUi.png)

7. Configure Instance Details
* Press **Next: Add Storage**

![img5](https://i.imgur.com/EE77LXY.png)

8. Add Storage
* Type **/dev/sda1** size (default **8GB**)
* Press **Next: Add Tags**

![img6](https://i.imgur.com/5FtIkBf.png)

9. Add Tags
* Add tags to our instance to assign a name
* Press **Next: Configure Security Group**

![img7](https://i.imgur.com/miwZOoy.png)

10. Configure Security Group
* Open necessary ports
* Press ** Review and Launch**

![img8](https://i.imgur.com/5SGpC5Q.png)

11. Review Instance Launch
* If everything is okay then press **Launch**

![img9](https://i.imgur.com/5AkOdWS.png)

12. Launch
* Create a new key pair
* Press **Launch Instances**

![img10](https://i.imgur.com/qSmwx55.png)

13. Done

![img11](http://i2.wp.com/www.blog.labouardy.com/wp-content/uploads/2017/08/ec2-review.png?resize=768%2C301)
![img11](https://i.imgur.com/6yTCyvH.png)
***
Sources:
[Labouardy](http://www.blog.labouardy.com/deploying-go-app-to-aws-ec2/)