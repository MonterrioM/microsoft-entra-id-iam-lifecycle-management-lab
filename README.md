# Microsoft Entra ID IAM Lifecycle Management Lab

## Hands-On Joiner, Mover, and Leaver (JML) Identity Administration

---

# Project Overview

This project demonstrates the complete Joiner, Mover, and Leaver (JML) identity lifecycle using Microsoft Entra ID. The lab simulates how an Identity and Access Management (IAM) Administrator provisions, manages, and securely offboards an employee while following Zero Trust and least privilege principles.

The project includes user provisioning, Microsoft 365 licensing, security group management, Microsoft Authenticator enrollment, Temporary Access Pass (TAP), audit log validation, employee department transfers, and secure offboarding.

---

# Technologies Used

- Microsoft Entra ID
- Microsoft 365 Admin Center
- Microsoft Authenticator
- Temporary Access Pass (TAP)
- Microsoft 365 E5
- Microsoft Entra Audit Logs
- RBAC (Role-Based Access Control)
- Security Groups

---

# Skills Demonstrated

- Identity Lifecycle Management (JML)
- User Provisioning
- Microsoft 365 License Management
- RBAC
- MFA Administration
- Temporary Access Pass (TAP)
- Microsoft Authenticator Enrollment
- Security Group Administration
- Identity Governance
- Least Privilege
- Zero Trust
- Session Revocation
- Secure Offboarding
- Audit Log Validation

---

# Business Scenario

Maze Tech hired a new employee named **John Carter**.

As the Identity Administrator, I was responsible for provisioning the employee, assigning licenses and department access, configuring MFA, managing a departmental transfer, securely offboarding the account, and validating each administrative action using Microsoft Entra Audit Logs.

---

# Phase 1 — Joiner

## Objective

Provision a new employee and prepare the identity for secure access.

---

### ✅ Created User Account

**001_Create_User.png**

![Create User](001_Create_User.png)

Created a new employee identity in Microsoft Entra ID with the appropriate user profile information. This establishes the employee's digital identity and prepares the account for access provisioning.

---

### ✅ Assigned Microsoft 365 License

**002_Assign_Licenses.png**

![Assign License](002_Assign_Licenses.png)

Assigned a Microsoft 365 E5 license to the new employee, enabling access to enterprise services such as Outlook, Teams, OneDrive, and other Microsoft 365 applications.

---

### ✅ Added User to Sales Group

**003_Added_To_Sales_Group.png**

![Added To Sales Group](003_Added_To_Sales_Group.png)

Added the employee to the Sales security group to grant department-specific permissions through Role-Based Access Control (RBAC) instead of assigning permissions directly to the user.

---

### ✅ Enabled Temporary Access Pass (TAP)

**004_Enabled_MFA.png**

![Enabled MFA](004_Enabled_MFA.png)

Generated a Temporary Access Pass (TAP) to allow the employee to securely complete their first sign-in and register a strong authentication method.

---

### ✅ Employee First Login Using Temporary Access Pass

**005_Employee_MFA_Login.png**

![Employee MFA Login](005_Employee_MFA_Login.png)

Verified the employee successfully authenticated using the Temporary Access Pass during the initial onboarding process.

---

### ✅ Registered Microsoft Authenticator

**006_Authenticator_Register.png**

![Authenticator Register](006_Authenticator_Register.png)

Completed Microsoft Authenticator enrollment to enable Multi-Factor Authentication (MFA), strengthening account security and supporting Zero Trust authentication.

---

### ✅ Validated Joiner Audit Logs

**007_Audit_Log_Joiner.png**

![Joiner Audit Logs](007_Audit_Log_Joiner.png)

Reviewed Microsoft Entra Audit Logs to verify that user creation, license assignment, group membership, and MFA registration were successfully completed.

---

# Phase 2 — Mover

### ✅ Removed User From Sales Group

**008_Remove_From_Sales_Group.png**

![Remove From Sales Group](008_Remove_From_Sales_Group.png)

Removed the employee from the Sales security group to eliminate unnecessary permissions before changing departments, following the principle of least privilege.

---

### ✅ Added User To Human Resources Group

**009_Added_To_HR_Group.png**

![Added To HR Group](009_Added_To_HR_Group.png)

Added the employee to the Human Resources security group, automatically granting the permissions required for the new department.

---

### ✅ Updated User Attributes

**0010_Updated_User_Attributes.png**

![Updated User Attributes](0010_Updated_User_Attributes.png)

Updated the employee's department, job title, and organizational information to accurately reflect the internal role change.

---

### ✅ Validated Mover Audit Logs

**0011_Mover_Audit_Logs.png**

![Mover Audit Logs](0011_Mover_Audit_Logs.png)

Verified that the department transfer, attribute updates, and group membership changes were successfully recorded in Microsoft Entra Audit Logs.

---

# Phase 3 — Leaver

### ✅ Blocked User Sign-In

**0012_Block_Sign_In.png**

![Block Sign In](0012_Block_Sign_In.png)

Disabled the employee account to immediately prevent future authentication attempts and reduce the risk of unauthorized access.

---

### ✅ Revoked All Active Sessions

**0013_Revoke_Sessions.png**

![Revoke Sessions](0013_Revoke_Sessions.png)

Revoked all active user sessions to force sign-out across all devices and invalidate any existing authentication tokens.

---

### ✅ Removed Microsoft 365 License

**0014_Removed_License.png**

![Removed License](0014_Removed_License.png)

Removed the Microsoft 365 license to reclaim organizational resources and ensure the former employee no longer had access to Microsoft cloud services.

---

### ✅ Removed User From Human Resources Group

**0015_Removed_From_HR_Group.png**

![Removed From HR Group](0015_Removed_From_HR_Group.png)

Removed the employee from the Human Resources security group to eliminate all department-based permissions during the offboarding process.

---

### ✅ Validated Leaver Audit Logs

**0016_Leaver_Audit_Logs.png**

![Leaver Audit Logs](0016_Leaver_Audit_Logs.png)

Reviewed Microsoft Entra Audit Logs to verify that account disablement, session revocation, license removal, and group removal actions were successfully completed.

---

### ✅ Verified Account Disabled

**0017_Account_Disabled_Verification.png**

![Account Disabled Verification](0017_Account_Disabled_Verification.png)

Attempted to sign in using the employee account after offboarding and confirmed that access was denied, validating the effectiveness of the identity deprovisioning process.
