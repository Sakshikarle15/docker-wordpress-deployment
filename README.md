# __Wordpresss Deployment Using Docker on EC2__

## Introduction
This project shows how to deploy WordPress using Docker on an AWS EC2 instance, using separate containers for WordPress and MySQL to create a simple and efficient containerized setup

![wel](./img/image.jpeg)
## Prerequisites
* AWS EC2 instance (Amazon Linux)
* Security Group allows port 22 (SSH) and port 80 (HTTP)
* Docker installed on EC2
  
### Step 1: Create EC2 Instance
* Launch an EC2 instance

![wel](./img/instanc.png)
* Instance Name: docker
* Connect to the instance using 
  SSH

![wel](./img/ssh.png)
* Switch to Root User
  
      sudo -i
### Step 3: Install Docker
         yum install docker -y

### Step 4: Run MYSQL Database Container

    docker run -d --name mydb  -e MYSQL_ROOT_PASSWORD=root -e 
    MYSQL_DATABASE=wordpressdb mysql
![wel](./img/run%20mysql.png)
 * To Verify Running Containers
  
          docker ps
 ### Step 5: Access MYSQL Container

        docker exec -it <Container ID> /bin/bash
![wel](./img/exec.png)           

* Login to MySQL:
  
        mysql -u root -p  
* Check databases and exit MySQL and Container: 
   
        show databases;
![wel](./img/mysql.png)        
### Step 6: Run Wordpress Container

    docker run -d -p 80:80 --name wordpressapp -e WORDPRESS_DB_HOST=mydb -e WORDPRESS_DB_USER=root -e WORDPRESS_DB_PASSWORD=root
    WORDPRESS_DB_NAME=wordpressdb --link mydb:myql wordpress

![wel](./img/run%20wordpressdb.png)    

* Verify Containers
  
      docker ps
You should see:
* mydb (MYSQL container)
* wordpress (Wordpress container)  
    
![wel](./img/ps.png) 
### Step 7: Access Wordpress Application

* Open browser and enter public IP:

![wel](./img/op1.png)
![wel](./img/op2.png)
![wel](./img/op3.png)
![wel](./img/op4.png)
![wel](./img/wordpress.png)
### Step 8: Final Database Verification (After Wordpress Setup)
* Go inside MYSQL container Login to MySQL
* Show Databases and select wordpress Database
  
      show databases;
      use wordpressdb;
      show tables;
![wel](./img/tables.png)   

(This confirms Wordpress is Successfully connected to MySQL)

## Conclusion:

This setup deploys WordPress using Docker containers on AWS EC2 with a MySQL backend.
It is lightweight, fast, and ideal for learning Docker-based application deployment.