#  Secure Azure Storage & Encryption Strategy

This project demonstrates how to design and implement a **secure Azure storage solution** using encryption, private networking, snapshot backups, and access control to protect data at rest and in transit.

---

##  Project Overview

This implementation focuses on:

- Secure Azure Storage Account configuration
- Server-side encryption for managed disks
- Snapshot-based backup and recovery
- Role-Based Access Control (RBAC)
- Network-level and access-level security

It reflects real-world **cloud security best practices** for data protection in Azure.

---

##  1. Create and Configure Azure Storage Account

- Navigated to **Storage Accounts → Create**
- Configured:
  - Resource Group: `rg`
  - Storage Account Name: `mystorageaccount06`
  - Region: UK South
  - Redundancy: LRS
- Enabled **Secure transfer required**
- Disabled **Public access**
- Configured **Networking** to allow access only from selected Virtual Networks
- Set **Encryption** to use Microsoft-managed keys
- Completed deployment using **Review + Create**

---

##  2. Attach Encrypted Data Disk to Virtual Machine

- Navigated to the virtual machine `vm`
- Opened **Disks** from the left menu
- Created and attached a new managed disk:
  - Disk name: `disk`
  - Disk type: Standard
  - Size: 50 GiB
  - Server-side encryption: Enabled
- Applied changes successfully

---

##  3. Implement Snapshot Backups for Data Recovery

- Navigated to **Disks**
- Selected the attached data disk
- Created a snapshot:
  - Snapshot type: Full or Incremental
  - Selected resource group and region
- Snapshot stored securely for recovery purposes

---

##  4. Secure Data Using Encryption & Access Control

###  Encryption Policy
- Verified encryption settings in the storage account
- Ensured data-at-rest encryption is enforced

###  Access Control (RBAC)
- Opened **Access Control (IAM)**
- Added role assignments
- Assigned appropriate roles to:
  - Users
  - Groups
  - Managed identities
- Applied least-privilege access principle

---

##  Project Screenshots

- Storage account configuration  
- Disk encryption settings  
- Snapshot creation  
- RBAC role assignments  

---

##  Skills Gained

- Azure Storage security configuration
- Server-side encryption for managed disks
- Snapshot-based backup strategy
- Role-Based Access Control (RBAC)
- Secure network access to storage services

---

##  Status

 Completed — **Secure Azure Storage Strategy Implemented**
