## **What we'll build**

**Your computer**

SSH

**Amazon EC2 – Linux**

Install MySQL client and run SQL commands here

**Amazon RDS – MySQL**

Managed database; stores your tables and records

**AWS VPC – private connectivity**

Not publicly exposed

Our first lab will use **MySQL on RDS and a Linux EC2 instance**. We'll use a single-AZ database for this beginner lab to keep it simple and reduce cost.

## **Complete practical roadmap**

1. Understand the basic RDS concepts and AWS prerequisites.
2. Open the AWS Console and identify the VPC, subnets, and security groups.
3. Create an EC2 Linux instance.
4. Create an RDS MySQL database.
5. Configure security groups so only your EC2 instance can access the database on port `3306`.
6. SSH into EC2 and install the MySQL client.
7. Connect EC2 to RDS using the RDS endpoint.
8. Create a database, table, and sample records.
9. Run `SELECT`, `INSERT`, `UPDATE`, and `DELETE` queries.
10. Test connectivity and troubleshoot common errors.
11. Learn backups, monitoring, Multi-AZ, and Read Replicas.
12. Delete the lab resources safely to avoid ongoing charges.

## **Phase 1 – Understand what we're installing**

First, one important concept:

**You do not install MySQL Server inside RDS.**

AWS installs, manages, patches, and maintains the database engine for you. You only create the RDS database instance and connect to it.

| Component      | Responsibility                           |
| -------------- | ---------------------------------------- |
| EC2            | Runs your application or Linux commands  |
| RDS            | Runs and manages MySQL database          |
| MySQL client   | Allows EC2 to communicate with MySQL     |
| Security Group | Controls which resources can connect     |
| RDS endpoint   | Address used to connect to your database |

For this lab, we'll use:

| Setting           | Value                                         |
| ----------------- | --------------------------------------------- |
| AWS Region        | Same region for both resources                |
| EC2 OS            | Amazon Linux 2023                             |
| EC2 instance      | Free-tier eligible size, if available         |
| Database engine   | MySQL                                         |
| RDS instance      | Free-tier/Sandbox eligible size, if available |
| Database port     | 3306                                          |
| RDS Public access | No                                            |
| Deployment        | Single-AZ for learning                        |

AWS's official tutorial follows this same basic EC2-to-private-RDS approach.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Elastic Compute Cloud+1



## **Phase 2 – Create your EC2 instance**

[Beginners guide to AWS EC2 - DEV Community](https://images.openai.com/static-rsc-4/9GkYLlbWMaEbdt_2XkWp4me0Ko6VmVk_jMuYohTz1zGC4blb0-EVDAh1Ke_FIMHh01VoqbMD0jvn5Fni3JC9GvjEHkJacABTAqXblegKxFmr40ovAxG2iLfhxvqx4zcMBtxWubolcNPijLOetjFUyOWxM5jGnlvxPba64cjuZuI?purpose=inline)

[dev.to](https://dev.to/vivekalhat/beginners-guide-to-aws-ec2-2adk?utm_source=chatgpt.com)

1. Log in to the [AWS Management Console](https://console.aws.amazon.com/?utm_source=chatgpt.com).
2. Search for **EC2**.
3. Click **Launch instances**.
4. Enter the following configuration:

| Setting               | Value                                    |
| --------------------- | ---------------------------------------- |
| Name                  | `rds-lab-ec2`                            |
| AMI                   | Amazon Linux 2023                        |
| Instance type         | `t3.micro` or an eligible small instance |
| Key pair              | Create or select your key pair           |
| VPC                   | Default VPC                              |
| Subnet                | Default public subnet                    |
| Auto-assign public IP | Enable                                   |
| Security Group        | Create new                               |

5\. Configure the EC2 security group.

For inbound rules:

| Type | Port | Source |
| ---- | ---- | ------ |
| SSH  | 22   | My IP  |

Don't allow SSH from everyone (`0.0.0.0/0`) for this lab.

6\. Click **Launch instance**.

Wait until the instance reaches the `Running` state and its status checks pass.

### **Connect to EC2**

Select your instance and click **Connect → EC2 Instance Connect**, if available.

Alternatively, use SSH from your computer:

```
chmod 400 your-key.pem

ssh -i your-key.pem ec2-user@YOUR_EC2_PUBLIC_IP
```

You should see a Linux terminal.

Check your operating system:

```
cat /etc/os-release
```

Check the hostname:

```
hostname
```

Checkpoint 1

Your EC2 instance is running, and you can access its Linux terminal.

## **Phase 3 – Create an Amazon RDS database**

[How to Connect to AWS RDS MySQL Database](https://images.openai.com/static-rsc-4/GD4H8giY4goXqxmjUZXGU8ueqM-tNj7-Y_0nLPvSAPD3nNJJpvZj4v6QJJyfbLsP2wKtpFpPZO8Lv7IcDhEOksvWKiRMHUx7CuNGDkwvbbWij392cEhArvFBUKKsg8tovre0C0IJ00F2OZVB1kfmHo1CamhLVSwxKYurW_I8cD4?purpose=inline)

[devart.com](https://www.devart.com/dbforge/mysql/studio/amazon-rds.html?utm_source=chatgpt.com)

1. Open [Amazon RDS Console](https://console.aws.amazon.com/rds/?utm_source=chatgpt.com).
2. Select the same AWS Region as your EC2 instance.
3. Click **Databases → Create database**.
4. Select **Standard create**.

Now configure the database.

### **A. Database configuration**

| Setting                | Value                             |
| ---------------------- | --------------------------------- |
| Engine type            | MySQL                             |
| Edition                | MySQL Community                   |
| Template               | Free tier or Sandbox, if eligible |
| DB instance identifier | `rds-lab-mysql`                   |
| Master username        | `admin`                           |
| Credentials            | Self-managed                      |

Create a strong password and save it securely. Do not share it or put it in GitHub.

### **B. Instance configuration**

Choose a small instance class eligible for your account's available free or sandbox allowance.

For example, `db.t3.micro` may appear in some account configurations. Choose what the console currently marks as eligible.

### **C. Storage**

For this beginner lab:

- Storage type: General Purpose SSD.
- Allocated storage: Use the smallest permitted amount.
- Storage autoscaling: Disable for the lab if optional.

### **D. Connectivity – VERY IMPORTANT**

[Access AWS RDS without Password - use IAM - DEV Community](https://images.openai.com/static-rsc-4/HOgyNfH_Tj9gKKWJRLsEnuJgHWaIDZ6RyNUdpH85TQpbSNcHo9F4S8KZ2nj2785mAGzOrjpfMqqb7GToLv7NLv70TafePXZRIzIzaqTyIRsoknEb2qdveTZ6APVQ877XirrTist8lNX9B6ywQQEmTxUtn4dX8c20s7s9vArEMU0?purpose=inline)

[dev.to](https://dev.to/ashraf-minhaj/access-aws-rds-without-password-use-iam-1baf?utm_source=chatgpt.com)

Configure:

| Setting            | Value                                                    |
| ------------------ | -------------------------------------------------------- |
| VPC                | Same VPC as EC2                                          |
| DB subnet group    | Appropriate subnet group in that VPC                     |
| Public access      | No                                                       |
| VPC security group | Create new                                               |
| Availability Zone  | Same AZ as EC2 for this cost-conscious lab, if supported |
| Port               | 3306                                                     |

**Why Public access = No?**

Because we want the database to be reachable by your EC2 server privately, not directly from the internet.

### **E. Additional configuration**

- Initial database name: `companydb` (if the field is available).
- Automated backups: Set a short retention period, such as 1 day, if eligible.
- Multi-AZ: Disable for this introductory lab.
- Deletion protection: Disable for this temporary lab, if offered.

Finally, click **Create database**.

Checkpoint 2

Go to RDS → Databases.

Your database should initially show:

`Creating`

Wait until its status becomes:

Available

This can take several minutes.

AWS's creation instructions are here: [Create an Amazon RDS DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html?utm_source=chatgpt.com).

## **Phase 4 – Configure the security groups**

This is one of the most important parts of the practical.

Imagine:

- EC2 is your employee.
- RDS is your secure database room.
- Security groups are the security guards.

We want the RDS security group to allow MySQL traffic only from the EC2 security group.

[Create the Security Group :: Workshop - AWS Core Services](https://images.openai.com/static-rsc-4/Z_CqkWqK_aPyiWl_xvJ3io2Wyufa3gmeo0gDT2V7ac8F3e12VHFm5jqnMWoyHwd4u-aQ8betFZHfk2ORS7VF2AIdsn8KOzNfeGA-9W1nMNFVlCPF_reyQG8MZwXJsePLAaG0T78hNTGJOAFAkLfLq8pH8rqlaj7bXYtk-X51AFo?purpose=inline)

[aws-core-services.ws.kabits.com](https://aws-core-services.ws.kabits.com/two-tier-application-linux/rds/create-security-group/?utm_source=chatgpt.com)

### **Step 1: Find your EC2 security group**

1. Open EC2.
2. Select `rds-lab-ec2`.
3. Open its **Security** tab.
4. Copy the security group ID.

It looks something like:

```
sg-0123456789abcdef0
```

### **Step 2: Find your RDS security group**

1. Open RDS.
2. Select `rds-lab-mysql`.
3. Open **Connectivity & security**.
4. Click the VPC security group.

### **Step 3: Edit inbound rules**

In the RDS security group:

1. Click **Edit inbound rules**.
2. Add this rule:

| Type         | Protocol | Port | Source                     |
| ------------ | -------- | ---- | -------------------------- |
| MySQL/Aurora | TCP      | 3306 | Your EC2 security group ID |

For example:

```
Type:   MYSQL/Aurora
Port:   3306
Source: sg-0123456789abcdef0
```

Replace the example security group ID with your actual EC2 security group ID.

3\. Save the rules.

**Important:** Do not use `0.0.0.0/0` as the source for your RDS inbound rule.

You can also use AWS's automatic EC2-to-RDS connection feature, but learning the manual security group configuration is valuable for DevOps work.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

Amazon Relational Database Service+1



## **Phase 5 – Install the MySQL client on EC2**

Now we move to the Linux terminal.

Remember, we are installing the **client**, not the database server.

Connect to your EC2 instance and run:

For Amazon Linux 2023:

```
sudo dnf update -y
```

Install the MariaDB-compatible MySQL command-line client:

```
sudo dnf install mariadb105 -y
```

Check the installation:

```
mysql --version
```

You should see the MySQL-compatible client version.

If your EC2 uses Amazon Linux 2 instead, the package installation command may be different. Check the OS version first.

## **Phase 6 – Get the RDS endpoint**

Go to:

RDS → Databases → `rds-lab-mysql` → Connectivity & security.

Find the endpoint.

It looks similar to:

```
rds-lab-mysql.abcdefghij.ap-south-1.rds.amazonaws.com
```

Also note the port:

```
3306
```

[Finding your database's host and port on AWS (Amazon Web Services) RDS – Trevor.io Guide](https://images.openai.com/static-rsc-4/46UfTQ9ioeNAv8iMYUkH-0nut_GL1v4kLYbxgoynypwgojtkVAxhlgfI9BahWU4sdu3TE6AaLfDDwNJkc65I8WMlbVHkn1M-w5NohkIQbL_o6TKZtT7_eCvbb7bZfC5fS55iTqj5dZI1GizSnOv800V7WEmj4D7JCrVUU2WS4go?purpose=inline)

[guide.trevor.io](https://guide.trevor.io/hc/en-us/articles/6909563122333-Finding-your-database-s-host-and-port-on-AWS-Amazon-Web-Services-RDS?utm_source=chatgpt.com)

Your endpoint is the database address. It is not your EC2 public IP.

## **Phase 7 – Connect EC2 to RDS**

Back in your EC2 terminal, run:

```
mysql -h YOUR_RDS_ENDPOINT \
-P 3306 \
-u admin \
-p
```

Replace `YOUR_RDS_ENDPOINT` with your actual endpoint.

For example:

```
mysql -h rds-lab-mysql.abcdefghij.ap-south-1.rds.amazonaws.com \
-P 3306 \
-u admin \
-p
```

It will ask:

```
Enter password:
```

Enter the RDS master password you created.

If everything is correct, you should see:

```
Welcome to the MariaDB monitor.

MariaDB [(none)]>
```

Checkpoint 3 – Connected!

Your EC2 instance is now communicating with your RDS database.

## **Phase 8 – Perform actual SQL operations**

Now let's act like database administrators.

### **1. Check the database server**

```
SELECT VERSION();
```

```
SHOW DATABASES;
```

### **2. Create a database**

```
CREATE DATABASE companydb;
```

Select it:

```
USE companydb;
```

### **3. Create a table**

```
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    role VARCHAR(100),
    salary DECIMAL(10,2)
);
```

### **4. Insert records**

```
INSERT INTO employees (name, role, salary)
VALUES
('Sahil', 'DevOps Engineer', 45000),
('Rahul', 'Cloud Engineer', 40000),
('Priya', 'Software Engineer', 42000);
```

### **5. Read records**

```
SELECT * FROM employees;
```

Expected result:

| id | name  | role              | salary |
| -- | ----- | ----------------- | ------ |
| 1  | Sahil | DevOps Engineer   | 45000  |
| 2  | Rahul | Cloud Engineer    | 40000  |
| 3  | Priya | Software Engineer | 42000  |

### **6. Update records**

```
UPDATE employees
SET salary = 50000
WHERE id = 1;
```

### **7. Delete a record**

```
DELETE FROM employees
WHERE id = 3;
```

### **8. Verify again**

```
SELECT * FROM employees;
```

Congratulations! You've created a database, created a table, inserted data, updated it, and deleted data—all using an EC2 instance connected to RDS.

## **Phase 9 – Test connectivity and troubleshoot**

A DevOps engineer should know how to diagnose failures, not just make things work.

### **Test the network connection**

Exit the MySQL client:

```
exit;
```

Install a network testing utility:

```
sudo dnf install nmap-ncat -y
```

Run:

```
nc -zv YOUR_RDS_ENDPOINT 3306
```

A successful connection should report that the port is open.

### **Common errors**

| Error                         | Possible reason              | What to check            |
| ----------------------------- | ---------------------------- | ------------------------ |
| Connection timed out          | Network/security group issue | RDS inbound rule         |
| Access denied                 | Incorrect username/password  | RDS credentials          |
| Unknown MySQL server host     | Incorrect endpoint           | Copy endpoint again      |
| Can't connect to MySQL server | Wrong port or DB unavailable | Port 3306 and RDS status |
| No route to host              | VPC/subnet/routing issue     | Network configuration    |

Do not immediately change the RDS database to public access when a connection fails. Diagnose the private network first.

## **Phase 10 – Explore more RDS features**

Once the basic connection works, try these additional practicals.

**Advanced RDS practical checklist**

0 of 8 completed

0%

Create an automated backup and inspect backup retention

Create a manual DB snapshot

Restore a database from a snapshot

Enable CloudWatch monitoring and inspect database metrics

Explore Multi-AZ deployment and failover

Create a Read Replica and understand read scaling

Explore storage scaling and monitoring

Connect a small application running on EC2 to RDS

## **Phase 11 – Clean up your resources**

Important – Avoid unexpected AWS charges

When you finish:

1. Delete the RDS database.
2. Choose whether to retain or delete a final snapshot. For a disposable lab, you can delete it if you don't need the data.
3. Delete your EC2 instance.
4. Delete unused security groups and other resources you created.
5. Check the AWS Billing console for remaining resources and charges.

Remember that deleting EC2 does not automatically delete RDS. They are separate resources.

## **Official AWS learning references**

These are useful to keep open while doing the practical:

- [AWS – Creating and connecting to a MySQL DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html?trk=ap_card\&utm_source=chatgpt.com)
- [AWS – Connect an EC2 instance to an RDS database](https://docs.aws.amazon.com/us_en/AWSEC2/latest/UserGuide/tutorial-connect-ec2-instance-to-rds-database.html?utm_source=chatgpt.com)
- [AWS – Manually configure EC2-to-RDS security groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/tutorial-ec2-rds-option3.html?utm_source=chatgpt.com)
- [AWS – Build a web server and RDS database application](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/TUT_WebAppWithRDS.html?utm_source=chatgpt.com)

## **Let's start the actual lab together**

We'll do one stage at a time. I'll explain what each AWS setting does, why we're selecting it, and what result you should see before moving to the next step.
