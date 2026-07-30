# Enterprise IAM Lab

## Overview

This repository documents my hands-on Identity and Access Management (IAM) lab built in Microsoft Azure.

The goal of this project is to gain practical experience with enterprise identity administration by building and managing an Active Directory environment from scratch.

## Technologies Used

- Microsoft Azure
- Windows Server 2022
- Active Directory Domain Services (AD DS)
- DNS
- Role-Based Access Control (RBAC)
- Windows Administration

## Lab Objectives

- Deploy a Windows Server Domain Controller
- Create an Active Directory Forest
- Configure Organizational Units (OUs)
- Create Security Groups
- Manage User Accounts
- Implement RBAC
- Simulate Joiner, Mover, and Leaver (JML) workflows
- Automate administrative tasks with PowerShell (coming soon)

---

# Lab Progress

## Phase 1 - Azure Deployment

- Created Azure Virtual Machine
- Installed Windows Server 2022
- Configured networking
- Connected using Remote Desktop

## Phase 2 - Active Directory

- Installed Active Directory Domain Services
- Promoted server to Domain Controller
- Created the `andersontech.local` forest

## Phase 3 - Organizational Units

Created departmental Organizational Units:

- HR
- IT
- Finance
- Engineering
- Sales
- Marketing
- Cybersecurity
- Executives

## Phase 4 - RBAC

Created Global Security Groups including:

- Finance_Users
- IT_Users
- HR_Users
- Engineering_Users
- Sales_Users
- Marketing_Users
- Cybersecurity_Users
- Executives

## Phase 5 - Identity Lifecycle

### Joiner

Created user:

Emily Carter

Assigned:

- Initial password
- Finance security group

### Mover

Transferred Emily from Finance to IT by:

- Removing Finance_Users
- Adding IT_Users

### Leaver

- Disabled account
- Moved user to Disabled Users OU

---

## Skills Demonstrated

- Active Directory Administration
- User Provisioning
- Account Lifecycle Management
- RBAC
- Identity Administration
- Windows Server Administration
- Azure Infrastructure
