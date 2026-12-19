# Microsoft Entra ID IAM Lab

A hands-on identity and access management (IAM) lab in a free **Microsoft Entra ID** (cloud) tenant. I created a fictional company, set up users and groups by department, gave admin roles using **least privilege**, confirmed MFA was enforced and checked the audit log for evidence.

This builds on my on-premises [Active Directory IAM lab](https://github.com/jahmarleysenior99/iam-lab-active-directory-wazuh) by doing the same ideas in the cloud.

---

## What I built

- Created a free Entra ID tenant (**Senior IAM Lab**) using Microsoft's work-account sign-up.
- Created **6 users** for a made-up company with job titles and departments.
- Created **4 security groups** (one per department) and added the right people.
- Assigned **two admin roles** by job function, and no one got Global Administrator except my own admin account.
- Checked that **security defaults** were enabled, which requires MFA.
- Reviewed the **audit log** to see each action recorded.

## Users and groups

| User | Job title | Department | Group |
|---|---|---|---|
| Alice Hart | HR Manager | HR | GRP-HR |
| Ben Cole | HR Assistant | HR | GRP-HR |
| Chloe Reed | IT Helpdesk | IT | GRP-IT |
| Dan Ford | IT Administrator | IT | GRP-IT |
| Emma Cruz | Finance Analyst | Finance | GRP-Finance |
| Sam Lee | Sales Executive | Sales | GRP-Sales |

All users are fictional.

---

## Walkthrough and evidence

### 1. Tenant
A free Entra ID tenant to work in.

![Tenant overview](entra-tenant-overview.png)

### 2. Users
Six staff accounts with job titles and departments.

![Users list](entra-users-list.png)

### 3. Groups
Access is given to **groups**, not to individuals, so it is easier to manage and audit. Example: GRP-HR with its members.

![GRP-HR members](entra-group-hr-members.png)

### 4. Roles (least privilege)
| User | Role | Why |
|---|---|---|
| Chloe Reed | Helpdesk Administrator | Can reset passwords for non-admin users, nothing more |
| Dan Ford | User Administrator | Can manage users and groups, but is not a full admin |

Nobody else has an admin role, and nobody except my own admin account has Global Administrator.

![Helpdesk Administrator assignment](entra-role-helpdesk-chloe.png)
![User Administrator assignment](entra-role-useradmin.png)

### 5. MFA
I checked the tenant's **security defaults** and they were **enabled**, which makes multi-factor authentication mandatory.

![Security defaults](entra-security-defaults.png)

### 6. Audit log
Entra records every change, so actions can be reviewed. The log shows users added, groups created, members added to groups and members added to roles. It also shows my admin account registering for MFA.

![Audit logs](entra-audit-logs.png)

---

## What I learned

- **Groups over individuals.** Give permissions to a group and move people in and out as their job changes.
- **Least privilege.** Give each admin only the role they need. Helpdesk can reset passwords, but cannot manage everything.
- **Global Administrator is powerful.** It should be kept to a very small number of accounts.
- **Everything is logged.** The audit log is how you prove who changed what, and when.
- **Cloud vs on-premises.** The ideas match my Active Directory lab, but Entra uses roles and a web admin centre instead of OUs and Group Policy.

## Limitations (honest scope)

- A **small learning lab** with fictional users, not a production tenant.
- **Conditional Access** needs a paid licence, so I did not use it. I relied on security defaults.
- Roles were assigned to **individual users**, not groups.
- I did not use **Privileged Identity Management** (just-in-time admin access).
- Some failed **Add service principal** entries appear in the audit log. They look like background activity from Microsoft services, and I did not investigate them.

## Possible next steps

- Add **Conditional Access** with a trial licence (for example, require MFA outside trusted locations).
- Create a **joiner / mover / leaver** process: onboard a user, change their department, then disable them.
- Assign roles to **role-assignable groups** instead of individuals.
- Send Entra sign-in logs to a SIEM such as Wazuh.

## Tools

Microsoft Entra ID (Free) · Microsoft Entra admin center · Security defaults · Audit logs
