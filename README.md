# Secure MySQL Database Design and Implementation

**Module:** Database Security  
**Course:** Higher National Diploma in Network Engineering  
**Institution:** National Institute of Business Management (NIBM)  
**Batch:** HNDNE25.2F/CO  
**Project Type:** Group Coursework  

## 1. Project Overview

This project focuses on designing, implementing, securing, and auditing a MySQL database infrastructure for a simulated financial services company.

The database environment is designed to manage sensitive organizational information, including customer records, employee details, financial transactions, authentication data, audit logs, and backup records.

The project demonstrates practical database security concepts, access management, threat mitigation, replication, high availability, and security auditing.

## 2. Project Objectives

- Design a structured and secure MySQL database.
- Apply the CIA Triad (Confidentiality, Integrity, and Availability).
- Implement MySQL authentication and security hardening.
- Configure DAC, RBAC, and simulate MAC.
- Identify and mitigate SQL Injection vulnerabilities.
- Implement MySQL Primary-Replica Replication.
- Configure HAProxy for database load balancing.
- Conduct an independent database security audit.
- Review security controls against ISO/IEC 27001.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| MySQL Server | Database management |
| Linux / RHEL | Database server environment |
| HAProxy | Load balancing and database routing |
| FirewallD | Network access control |
| MySQL Replication | Data synchronization |
| ISO/IEC 27001 | Security and compliance reference |

## 4. Project Implementation

The project is divided into six main implementation areas based on the module learning outcomes.

| Section | Implementation Area |
|---|---|
| ILO 1 | Secure Database Design and CIA Triad Mapping |
| ILO 2 | Authentication and Access Security |
| ILO 3 | DAC, RBAC, and MAC Implementation |
| ILO 4 | SQL Injection Identification and Mitigation |
| ILO 5 | High Availability and Read Scalability |
| ILO 6 | Independent Security Audit and Compliance Review |

## 5. System Architecture

The implemented architecture consists of:

- **Client Users:** Access the database infrastructure.
- **HAProxy:** Distributes database connections between backend servers.
- **Primary MySQL Server:** Handles database write operations and binary logging.
- **Replica MySQL Server:** Receives replicated data and supports read operations.
- **Administrative Users:** Manage database configurations and privileges.

The architecture uses MySQL replication and HAProxy to demonstrate database availability and read scalability.

## 6. Security Implementations

The following security concepts are covered:

- MySQL authentication plugins.
- Password security and account restrictions.
- Least Privilege Principle.
- Database access control and role management.
- Primary keys, foreign keys, and data constraints.
- SQL Injection vulnerability demonstration.
- Restricted database privileges.
- Firewall configuration.
- Database replication security.
- Security audit and risk identification.

## 7. Security Audit

An independent security review was conducted to identify potential weaknesses in the implemented database environment.

The audit covers:

- User privileges and authentication.
- Password security policies.
- Firewall and network exposure.
- Database replication security.
- HAProxy configuration.
- SELinux configuration.
- Backup and logging considerations.
- Database access control.

**Compliance Reference:** ISO/IEC 27001

## 8. Learning Outcomes

Through this project, practical experience was gained in:

- Secure database architecture and design.
- MySQL administration and authentication.
- Database access control mechanisms.
- SQL Injection analysis and mitigation.
- Database replication and load balancing.
- Security auditing and compliance assessment.

## 9. Project Information

**Institution:** National Institute of Business Management (NIBM)  
**School:** School of Computing and Engineering  
**Module:** Database Security  
**Batch:** HNDNE25.2F/CO  
**Submission Date:** 21 May 2026  

## 10. Disclaimer

This project was developed for academic and educational purposes as part of the Database Security coursework. All practical implementations and security demonstrations were conducted within a controlled laboratory environment.
