Understood. We'll restart the practical documentation from the beginning and keep everything in **simple, professional English**.

No confusing alternatives, no unnecessary theory, and no jumping between steps. Every phase will have the exact AWS console navigation, commands, expected results, and verification.

# **Amazon RDS – Complete Practical Lab (Beginner to Hands-on)**



Beginner friendly

AWS Mumbai – ap-south-1



## **1. Practical objective**

We will create a MySQL database using Amazon RDS and connect it to an Amazon EC2 Linux server.

[Cloud Architecture Uncovered:  A Blueprint for Modern IT Solutions](https://images.openai.com/static-rsc-4/QEEM9jxrf_hITjZDjfZCNhASXnhhFGiLcY4JYJnL-paYeVjoY5bot-XItzrUDnDhaAa9FXLtaR_Wn8_z50A6qYuj34XyAn7IW1tQwF6S6cjvrXrX6NFF_hzCobM36Pvh4Top4OGoehXBFE_m2JGqEC82uwfnjGZ8YqfQdAi9BQE?purpose=inline)

[cloudchipr.com](https://cloudchipr.com/blog/cloud-architecture-uncovered-a-blueprint-for-modern-it-solutions?utm_source=chatgpt.com)

At the end, you will know how to:

- Create an EC2 instance.
- Create an Amazon RDS MySQL database.
- Configure VPC and security groups.
- Install a MySQL-compatible client.
- Connect EC2 to RDS.
- Create databases and tables.
- Insert, update, delete and retrieve records.
- Test database connectivity.
- Understand backups, snapshots and monitoring.
- Clean up AWS resources.

## **2. Requirements**

| Requirement          | Configuration             |
| -------------------- | ------------------------- |
| AWS account          | Existing                  |
| AWS Region           | Mumbai (`ap-south-1`)     |
| EC2 operating system | Amazon Linux 2023         |
| Database engine      | MySQL 8.4                 |
| EC2 database client  | MariaDB-compatible client |
| Database port        | 3306                      |
| Database access      | Private                   |
| Deployment           | Single-AZ                 |

## **3. Complete practical steps**

### **Phase 1 – AWS and EC2 setup**

EC2 instance already created

| Step | Task                              |
| ---- | --------------------------------- |
| 1    | Login to AWS Management Console   |
| 2    | Select Mumbai region              |
| 3    | Open EC2 Dashboard                |
| 4    | Launch Amazon Linux 2023 instance |
| 5    | Create SSH security group         |
| 6    | Connect to EC2 using SSH          |
| 7    | Update Linux packages             |
| 8    | Install MySQL-compatible client   |
| 9    | Verify client installation        |

Commands:

```
sudo dnf update -y
```

Install the client:

```
sudo dnf --disablerepo='mysql*' install mariadb105 -y
```

Verify:

```
mysql --version
```

### **Phase 2 – Create Amazon RDS**

[How to Connect to AWS RDS MySQL Database](https://images.openai.com/static-rsc-4/GD4H8giY4goXqxmjUZXGU8ueqM-tNj7-Y_0nLPvSAPD3nNJJpvZj4v6QJJyfbLsP2wKtpFpPZO8Lv7IcDhEOksvWKiRMHUx7CuNGDkwvbbWij392cEhArvFBUKKsg8tovre0C0IJ00F2OZVB1kfmHo1CamhLVSwxKYurW_I8cD4?purpose=inline)

[devart.com](https://www.devart.com/dbforge/mysql/studio/amazon-rds.html?utm_source=chatgpt.com)

| Step | Task                              |
| ---- | --------------------------------- |
| 1    | Open Amazon RDS Console           |
| 2    | Click Create database             |
| 3    | Select Standard create            |
| 4    | Select MySQL engine               |
| 5    | Select eligible database template |
| 6    | Enter database identifier         |
| 7    | Configure master username         |
| 8    | Create a strong password          |
| 9    | Select DB instance class          |
| 10   | Configure database storage        |
| 11   | Select the same VPC as EC2        |
| 12   | Disable Public access             |
| 13   | Configure database port 3306      |
| 14   | Create database                   |
| 15   | Wait for Available status         |

Example database configuration:

```
DB Identifier: rds-lab-mysql
Engine: MySQL
Username: admin
Port: 3306
Public Access: No
Region: ap-south-1
```

### **Phase 3 – Configure security groups**

[Empower Your Web Presence: A Step-by-Step Guide to Setting up WordPress on Amazon EC2 with RDS MySQL | by SheWrites | Medium](https://images.openai.com/static-rsc-4/WR9nEaRujX3hbXgVHQxTuPt03EEcfqEG7oEgoas-OtUqk7xVw19LaFwTHAT0ADMDrxRU_aJ31J75loJKJRHpBFL7pnjD8DVjT8B1xFusF4FFGCltQGQurs38B0LIpHmiOwS5BxEc0sVJGkPXbCqdRlwSdPEIwaGh46SBOejeL5o?purpose=inline)

[medium.com](https://medium.com/%40sumathyofficial/empower-your-web-presence-a-step-by-step-guide-to-setting-up-wordpress-on-amazon-ec2-with-rds-18d93c13282a?utm_source=chatgpt.com)

| Step | Task                                |
| ---- | ----------------------------------- |
| 1    | Open EC2 Security Groups            |
| 2    | Find EC2 security group             |
| 3    | Open RDS security group             |
| 4    | Edit inbound rules                  |
| 5    | Add MySQL/Aurora rule               |
| 6    | Set port to 3306                    |
| 7    | Set source to EC2 security group ID |
| 8    | Save rules                          |

Required rule:

```
Type: MySQL/Aurora
Protocol: TCP
Port: 3306
Source: EC2 Security Group
```

Do not expose RDS to the entire internet.

### **Phase 4 – Connect EC2 to RDS**

| Step | Task                             |
| ---- | -------------------------------- |
| 1    | Open RDS database details        |
| 2    | Copy RDS endpoint                |
| 3    | Open EC2 terminal                |
| 4    | Execute MySQL connection command |
| 5    | Enter master password            |
| 6    | Verify successful connection     |

Command:

```
mysql -h YOUR_RDS_ENDPOINT -P 3306 -u admin -p
```

Replace `YOUR_RDS_ENDPOINT` with your actual endpoint.

Expected result:

```
Welcome to the MariaDB monitor.
```

### **Phase 5 – Perform SQL operations**

**1. Check database version**

```
SELECT VERSION();
```

**2. Create database**

```
CREATE DATABASE companydb;
```

**3. Select database**

```
USE companydb;
```

**4. Create table**

```
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    role VARCHAR(100),
    salary DECIMAL(10,2)
);
```

**5. Insert records**

```
INSERT INTO employees (name, role, salary)
VALUES
('Sahil', 'DevOps Engineer', 45000),
('Rahul', 'Cloud Engineer', 40000),
('Priya', 'Software Engineer', 42000);
```

**6. Display records**

```
SELECT * FROM employees;
```

**7. Update records**

```
UPDATE employees
SET salary = 50000
WHERE id = 1;
```

**8. Delete records**

```
DELETE FROM employees
WHERE id = 3;
```

**9. Verify changes**

```
SELECT * FROM employees;
```

### **Phase 6 – Test database connectivity**

Install network testing utility:

```
sudo dnf install nmap-ncat -y
```

Test port 3306:

```
nc -zv YOUR_RDS_ENDPOINT 3306
```

Expected result:

```
Connection to YOUR_RDS_ENDPOINT 3306 port [tcp/mysql] succeeded!
```

### **Phase 7 – Learn additional RDS features**

| Feature           | Practical activity             |
| ----------------- | ------------------------------ |
| Automated backups | Configure backup retention     |
| Snapshots         | Create manual snapshot         |
| Restore           | Restore database from snapshot |
| CloudWatch        | Monitor database metrics       |
| Multi-AZ          | Explore high availability      |
| Read Replica      | Explore read scaling           |
| Storage           | Understand storage scaling     |
| Monitoring        | Check CPU and connections      |

### **Phase 8 – Cleanup**

1. Delete the RDS database.
2. Remove the final snapshot if you don't need it.
3. Terminate the EC2 instance.
4. Delete unused security groups.
5. Check AWS Billing for remaining resources.

Remember: EC2 and RDS are billed independently. Check current pricing and free-tier eligibility before creating resources.

## **4. Your practical progress tracker**

**Lab progress**

# **40%**

AWS region verification

EC2 Linux connection

MySQL client installation

RDS database creation

Security group configuration

EC2-to-RDS connection

SQL database operations

Connectivity testing

Backup and monitoring

AWS resource cleanup

Your checklist is a learning tracker. We will confirm each stage using your terminal output or AWS console screenshots.

## **5. How we will proceed**

We will follow this exact format for every practical:

1. Objective – What we are doing.
2. AWS Console steps – Where to click.
3. Commands – Exact commands to execute.
4. Explanation – What each command does.
5. Expected output – What success looks like.
6. Verification – How to confirm it worked.

**Our current position:** Your EC2 instance is running. The MySQL client installation is still pending because of the repository error.

We will resume from that point, verify the installation, and then create RDS. We will not repeat completed work unnecessarily.
