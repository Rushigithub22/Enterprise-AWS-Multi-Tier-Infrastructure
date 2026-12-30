# AWS Database – Amazon RDS MySQL

## 1. Overview

This document explains the database architecture implemented in the Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment project.

Amazon Relational Database Service (RDS) provides a managed relational database environment.

The project uses Amazon RDS for MySQL, deployed within private database subnets. The database is not publicly accessible and permits application connectivity through a dedicated Security Group.

The application database is named `enterprise_db`.

## 2. Database Architecture

```mermaid
flowchart TB
    subgraph VPC["enterprise-project-vpc"]
        subgraph PrivateA["Private Subnet A – ap-south-1a"]
            AppA[Application EC2 A]
            RDS[(Amazon RDS MySQL)]
        end

        subgraph PrivateB["Private Subnet B – ap-south-1b"]
            AppB[Application EC2 B]
        end

        AppA -->|TCP 3306| RDS
        AppB -->|TCP 3306| RDS
    end

    AppSG[Application Security Group]
    RDSSG[RDS Security Group]

    AppSG --> RDSSG
    RDSSG -->|Allows MySQL 3306 from App SG| RDS
```

## 3. Amazon RDS Configuration

| Setting | Value |
|---|---|
| DB identifier | enterprise-project-mysql |
| Database engine | MySQL |
| Instance class | db.t3.micro |
| Allocated storage | 20 GiB |
| Storage type | gp3 |
| Deployment | Single-AZ |
| Public accessibility | No |
| Encryption | Enabled |
| Backup retention | 1 day |
| Deletion protection | Enabled |
| Database name | enterprise_db |

The database runs inside the project's VPC and is configured for private connectivity.

## 4. DB Subnet Group

**Name:** `enterprise-project-db-subnet`

The DB subnet group identifies the VPC subnets available to the RDS database.

The project uses private subnets in two Availability Zones.

| Subnet | Availability Zone | CIDR |
|---|---|---|
| enterprise-private-a | ap-south-1a | 10.20.11.0/24 |
| enterprise-private-b | ap-south-1b | 10.20.12.0/24 |

The subnet group supports private database networking. The actual database deployment in this project is Single-AZ.

## 5. RDS Security Group

**Name:** `enterprise-rds-sg`

The RDS Security Group controls inbound database connections.

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 3306 | Application Security Group |

MySQL uses TCP port 3306.

The database does not allow unrestricted public internet access.

Application instances must use the permitted network path and Security Group to connect.

## 6. Database Connectivity Architecture

The application instances communicate with RDS using its endpoint.

Connection flow:

1. The application instance initiates a MySQL connection.
2. The connection uses the RDS endpoint.
3. The request reaches the RDS Security Group.
4. The Security Group checks the source Security Group and port.
5. If permitted, the database connection is established.

The database endpoint should be retrieved from the RDS console rather than hardcoded into public documentation.

## 7. Database Creation

The application database is named:

```sql
CREATE DATABASE enterprise_db;
```

To select the database:

```sql
USE enterprise_db;
```

## 8. Employees Table

The project creates an `employees` table to validate database operations.

```sql
CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(100)
);
```

### Insert Sample Data

```sql
INSERT INTO employees (name, department)
VALUES ('Yash', 'Cloud Engineering');
```

### Retrieve Data

```sql
SELECT * FROM employees;
```

The query verifies that the table can store and return records.

## 9. Database Validation

The following checks help validate the database configuration:

1. Confirm the RDS instance status is Available.
2. Confirm Public accessibility is disabled.
3. Verify the DB subnet group uses private subnets.
4. Verify the RDS Security Group permits TCP 3306 from the Application Security Group.
5. Connect from an authorized application instance.
6. Create the `enterprise_db` database.
7. Create the `employees` table.
8. Insert a sample record.
9. Run a SELECT query and verify the returned data.

## 10. SQL Validation Commands

```sql
SHOW DATABASES;

USE enterprise_db;

SHOW TABLES;

SELECT * FROM employees;
```

These commands validate database existence, table creation, and record retrieval.

## 11. Database Security

The project uses the following database security controls:

- RDS is not publicly accessible.
- Database resources use private networking.
- MySQL access is restricted through the RDS Security Group.
- Storage encryption is enabled.
- Deletion protection is enabled.
- Automated backups are configured with a one-day retention period.

Database credentials must never be committed to GitHub.

Use a secrets-management service such as AWS Secrets Manager for production application credentials.

## 12. Database Validation Checklist

- [ ] RDS instance exists.
- [ ] RDS status is Available.
- [ ] MySQL engine is configured.
- [ ] Instance class is correct.
- [ ] Storage allocation is correct.
- [ ] DB subnet group uses the intended private subnets.
- [ ] Public accessibility is disabled.
- [ ] Storage encryption is enabled.
- [ ] RDS Security Group permits TCP 3306 from the Application Security Group.
- [ ] Application instance can connect to RDS.
- [ ] `enterprise_db` database exists.
- [ ] `employees` table exists.
- [ ] Sample record was inserted.
- [ ] SELECT query returns the expected record.

## 13. Possible Production Improvements

The following are potential improvements, not claims about the current implementation:

- Enable Multi-AZ deployment for higher database availability.
- Increase backup retention according to recovery requirements.
- Configure automated snapshots and recovery testing.
- Use AWS Secrets Manager for credentials.
- Enable database monitoring and performance insights where appropriate.
- Configure read replicas for read-heavy workloads.
- Review database logs and CloudWatch metrics.

---

**Project:** Enterprise AWS Cloud Infrastructure and Multi-Tier Application Deployment  
**AWS Region:** ap-south-1  
**Database:** enterprise-project-mysql  
**Database Name:** enterprise_db  
**Documentation Status:** In Progress