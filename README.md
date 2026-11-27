# Competition
GYANNIDHI – CLOUD COMPETITION 2026

Task 1 
Web application deploy with amazon RDS 

TASK A server installation 
step 1 
create Custom VPC with CIDR 10.0.0.0/16
Step 2 
create public subnet with CIDR 10.0.1.0/24
Step 3 
create two private subnets in different AZ 10.0.2.0/24 and 10.0.3.0/24 
Step 4
Create IGW and configure the public route table with default route of the IGW
Step 5
launch instance

#### VPC RESOURCE MAP
<img width="940" height="265" alt="image" src="https://github.com/user-attachments/assets/7f65f8fa-8d0a-4287-bc1d-f9f1ff61e14b" />
<img width="940" height="275" alt="image" src="https://github.com/user-attachments/assets/6ba28e7f-eb00-4564-83b3-db37ef16bffc" />


Step 6 
install sever
$sudo apt update 
$sudo apt upgrade
$sudo apt install nginx -y

Step7 start and verify service status 
$sudo systemctl start nginx
$sudo systemctl status nginx 
$sudo systemctl enable nginx

Step 8 
customized html page 

$ vim /var/www/html/index.nginx-debian.html

step 9 
open browser and open url 
http://15.206.88.31/

## Conclusion 
Display nginx welcome page with candidate name 

<img width="803" height="709" alt="image" src="https://github.com/user-attachments/assets/58b87745-99a1-400b-9727-0914f7278d6c" />


<img width="940" height="229" alt="image" src="https://github.com/user-attachments/assets/3346e276-d1ba-4293-832c-b8a6c52a9e1a" />


B:- 
Step1 create an Amazon MySQl Databse using private db subnet group 

Amazon console >> RDS >> Databases >> create database 

with full configuration 
>> select MySQL>> Full Configuration >> DB instance identifier >> master username >> password >>

launch 

step 2 
connect instance with endpoint 
mysql -h companyrds.cdoa0giy6vqd.ap-south-1.rds.amazonaws.com -P 3306 -u admin -p 

Step 3 create database 

CREATE DATABASE company_db;
****************************
USE DATABASE company_db;
***************************

Step 4 :- create customer table 

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    age INT,
    gender VARCHAR(10),
    product VARCHAR(100)    
);

Step 5 :- insert and retrieve record 

INSERT INTO customers VALUES
(101, 'Aarav', 'Sharma', 20, 'Male', 'NOTE BOOK '),
(102, 'Kabir', 'Singh', 22, 'Male', 'PEN');

SELECT * FROM customers;

##Conclusion 

<img width="940" height="546" alt="image" src="https://github.com/user-attachments/assets/71628d87-e982-46f4-9763-54f5f3f79f48" />
<img width="940" height="760" alt="image" src="https://github.com/user-attachments/assets/989b1348-9696-41c8-a038-9cff02a0740a" />
<img width="448" height="215" alt="image" src="https://github.com/user-attachments/assets/59668f3e-65b6-45b2-99ff-b9a7ccc9b368" />
<img width="940" height="373" alt="image" src="https://github.com/user-attachments/assets/e38b3d9f-2058-4047-84c9-98b5bb5878ff" />

#InfrastructureDaigram

<img width="1895" height="1200" alt="Untitled" src="https://github.com/user-attachments/assets/2642c464-1c47-446c-907c-1f5eb4e988f1" />



