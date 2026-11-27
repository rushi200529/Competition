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

+-------------+------------+-----------+------+--------+------------+
| customer_id | first_name | last_name | age  | gender | product    |
+-------------+------------+-----------+------+--------+------------+
|         101 | Aarav      | Sharma    |   20 | Male   | NOTE BOOK  |
|         102 | Kabir      | Singh     |   22 | Male   | PEN        |
+-------------+------------+-----------+------+--------+------------+

