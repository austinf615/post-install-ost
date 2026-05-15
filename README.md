<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Post-Install Configuration</h1>
This project outlines the post-install configuration of the open-source help desk ticketing system osTicket.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)
- osTicket

<h2>Operating Systems Used</h2>

- Windows Server 2025 Datacenter

<h2>Post-Install Configuration Objectives</h2>

- Configured Roles
- Configured Departments
- Configured Teams
- Configured Agents
- Configured Users
- Configured SLA Plans
- Configured Help Topics

<h2>Configuration Steps</h2>

<p>
<img width="1624" height="974" alt="Sign In" src="https://github.com/user-attachments/assets/741d1763-3b92-410d-a8e8-b64467a328ae" />
</p>
<p>

Authenticated into the osTicket Staff Control Panel (Admin login) at "localhost/osTicket/scp/login.php" using administrator credentials.

</p>
<br />

<p>
<img width="1624" height="974" alt="Admin Panel" src="https://github.com/user-attachments/assets/2d7fae22-929d-4d5d-b9ba-b10b5ea32a91" />
</p>
<p>

Confirmed successful access to the Admin Panel. Noted the panel toggle in the top-right corner, which switches between the **Admin Panel** (system configuration) and the **Agent Panel** (ticket management and user operations).

</p>
<br />

## Configured Roles:

---
<p>
<img width="1624" height="976" alt="Adding New Role" src="https://github.com/user-attachments/assets/1bf91a5a-f90c-434a-8278-304af0af6280" />
</p>
<p>

Navigated to **Admin Panel → Agents → Roles → Add New Role** to begin configuring permission-based roles. Roles in osTicket are used to group and control what actions agents are permitted to perform.

</p>
<br />

<p>
<img width="1624" height="976" alt="Super Admin Perms" src="https://github.com/user-attachments/assets/04294e00-985a-47cb-a4b2-e67a713ad16a" />
</p>
<p>

Created a new role titled **Super Admin** and enabled all available permissions across tickets, tasks, and knowledgebase categories to grant unrestricted administrative access.

</p>
<br />

<p>
<img width="1624" height="976" alt="Super Admin Added" src="https://github.com/user-attachments/assets/db78d1a0-bbf1-4568-a3ad-09dcbd2fd221" />
</p>
<p>

Verified the successful creation of the **Super Admin** role, which now appears in the roles list and is available for assignment to agents.

</p>
<br />

## Configured Departments

---

<p>
<img width="1624" height="979" alt="Departments" src="https://github.com/user-attachments/assets/84071c39-0d9b-4034-b0b3-434d0a2ad878" />
</p>
<p>

Navigated to **Admin Panel → Agents → Departments → Add New Department** to configure departments. Departments in osTicket control ticket visibility and routing — separating teams such as Help Desk, SysAdmins, and Networking.

</p>
<br />

<p>
<img width="1624" height="979" alt="SysAdmin Create" src="https://github.com/user-attachments/assets/ce35a5fb-44f3-4527-a1b2-7db6ad2153c1" />
</p>
<p>

Configured the **SysAdmins** department with appropriate settings, designating it as a top-level department responsible for handling elevated system-level support tickets.

</p>
<br />

<p>
<img width="1624" height="979" alt="SysAdmin Verify" src="https://github.com/user-attachments/assets/eed90c63-e22b-460b-aefe-0f0b65e17778" />
</p>
<p>

Verified that the **SysAdmins** department was successfully created and is listed alongside existing departments in the system.

</p>
<br />

## Configure Teams

---

<p>
<img width="1624" height="979" alt="Teams" src="https://github.com/user-attachments/assets/63ecc5d1-2a9f-43c7-b767-36db3bdb1d5f" />
</p>
<p>

Navigated to **Admin Panel → Agents → Teams → Add New Team** to configure a cross-departmental team. Teams allow agents from different departments to collaborate on specific ticket categories.

</p>
<br />

<p>
<img width="1624" height="979" alt="Online Banking Create" src="https://github.com/user-attachments/assets/f14430ae-25bd-402f-a083-809335c42d9f" />
</p>
<p>

Created a new team called **Online Banking**, designed to pull specialized agents from across departments to handle banking-related support escalations.

</p>
<br />

<p>
<img width="1624" height="979" alt="Online Banking Verify" src="https://github.com/user-attachments/assets/82171753-57a3-4bc6-8692-3cae4c10d74f" />
</p>
<p>

Verified the successful creation of the **Online Banking** team, which is now available for agent assignment and ticket routing.

</p>
<br />

## Configure Agents

---

<p>
<img width="1624" height="979" alt="Agents" src="https://github.com/user-attachments/assets/c95569ac-19e7-4843-ae4f-285d4ea6ad3b" />
</p>
<p>

Navigated to **Admin Panel → Agents → Add New Agent** to create worker accounts. Prior to this, ticket creation settings were updated under **Admin Panel → Settings → User Settings**, where the option for unregistered users to submit tickets was unchecked, enforcing registration and login as a requirement.

</p>
<br />

<p>
<img width="1624" height="979" alt="Add Jane 1" src="https://github.com/user-attachments/assets/8b7ceac5-8441-4dc6-acdb-0f45fb45b0f7" />
</p>
<p>

Populated the Account tab for agent **Jane**, entering her name, email address, and username, then set a password via the Set Password option.

</p>
<br />

<p>
<img width="1624" height="979" alt="Add Jane 2" src="https://github.com/user-attachments/assets/c331e322-040d-43a0-bab1-5cf36f0eb9dc" />
</p>
<p>

Configured Jane's Access settings, assigning her to the **SysAdmins** department with the **Super Admin** role, granting her full administrative capabilities within the ticketing system.

</p>
<br />

<p>
<img width="1624" height="979" alt="Add Jane 3" src="https://github.com/user-attachments/assets/d59f4c5c-7e89-49ac-9f1e-d6704614b16d" />
</p>
<p>

Assigned Jane to the **Online Banking** team under the Teams tab, enabling her to receive and manage cross-departmental banking-related escalations.

</p>
<br />

<p>
<img width="1624" height="979" alt="Add John 1" src="https://github.com/user-attachments/assets/f89f9d1e-7f53-41f0-9581-d1a1ad5672cd" />
</p>
<p>

Populated the Account tab for agent **John**, entering his name, email address, and username credentials.

</p>
<br />

<p>
<img width="1624" height="979" alt="Add John 2" src="https://github.com/user-attachments/assets/30726526-18ff-4935-b2e4-52ba4d5972a5" />
</p>
<p>

Configured John's Access settings, assigning him to the **Support** department with **View Only** access — a restricted permission level appropriate for junior or observational roles.

</p>
<br />

<p>
<img width="1624" height="979" alt="Agent Verify" src="https://github.com/user-attachments/assets/9e832b2e-40d8-43cf-8c0d-6f3ef19ff2da" />
</p>
<p>

Confirmed successful creation of both agent accounts. **Jane** and **John** now appear in the Agents list, each configured with their respective department assignments and permission levels.

</p>
<br />

<p>
<img width="1624" height="974" alt="Agent Panel" src="https://github.com/user-attachments/assets/f6bc039f-b2a5-425a-9ea5-36534df4618e" />
</p>
<p>

Switched from the Admin Panel to the **Agent Panel** using the toggle in the top-right corner of the navigation bar. The Agent Panel is used for day-to-day operations such as managing tickets and adding end users.

</p>
<br />

## Configure Users

---

<p>
<img width="1624" height="974" alt="Users" src="https://github.com/user-attachments/assets/43396df4-316f-40ca-96cc-1d641577ca43" />
</p>
<p>

Navigated to **Agent Panel → Users → Add New User** to create customer (end-user) accounts. Users are the individuals who submit support tickets through the end-user portal at "localhost/osTicket".

</p>
<br />

<p>
<img width="1624" height="974" alt="Add Karen" src="https://github.com/user-attachments/assets/1520425f-7ede-44a1-b1f6-27d567ad034f" />
</p>
<p>

Created a new end-user account for **Karen**, entering her name and email address to register her as a customer in the system.

</p>
<br />

<p>
<img width="1624" height="974" alt="User Verify" src="https://github.com/user-attachments/assets/f7d870ae-2aeb-45ba-a820-973f1e6860a4" />
</p>
<p>

Verified that **Karen's** user account was successfully created and is now registered in the system, enabling her to submit and track support tickets.

</p>
<br />

## Configure SLAs

---

<p>
<img width="1624" height="974" alt="SLA" src="https://github.com/user-attachments/assets/949b795f-d038-4201-a64a-3c7d087e9d13" />
</p>
<p>

Navigated to **Admin Panel → Manage → SLA → Add New SLA Plan** to define service level agreements. SLA plans establish the expected response and resolution time frames based on ticket priority and business impact.

</p>
<br />

<p>
<img width="1624" height="974" alt="Add Sev-A" src="https://github.com/user-attachments/assets/c9c63e75-1695-4007-965f-67cae2ecfb2a" />
</p>
<p>

Configured **Sev-A** as the highest-priority SLA plan, with a **1-hour grace period** on a **24/7 schedule** — designed for critical system outages requiring immediate around-the-clock response.

</p>
<br />

<p>
<img width="1624" height="974" alt="Add Sev-B" src="https://github.com/user-attachments/assets/c37d903b-f18c-43cf-a79c-97e899d70761" />
</p>
<p>

Configured **Sev-B** as the intermediate-priority SLA plan, with a **4-hour grace period** on a **24/7 schedule** — appropriate for significant but non-critical issues that still require prompt attention at any hour.

</p>
<br />

<p>
<img width="1624" height="974" alt="Add Sev-C" src="https://github.com/user-attachments/assets/24e92098-54f1-4666-9a06-e6123926d731" />
</p>
<p>

Configured **Sev-C** as the lowest-priority SLA plan, with an **8-hour grace period** on a **Business Hours schedule** — designated for routine, low-impact requests that can be addressed during standard operating hours.

</p>
<br />

<p>
<img width="1624" height="971" alt="SLA Verify" src="https://github.com/user-attachments/assets/ecec273c-2511-4033-8d1f-0630697f4d0e" />
</p>
<p>

Verified the successful creation of all three SLA plans — **Sev-A**, **Sev-B**, and **Sev-C** — each now active and available to be assigned to tickets based on severity and business impact.

</p>
<br />

## Configure Help Topics

---

<p>
<img width="1624" height="971" alt="Help Topics" src="https://github.com/user-attachments/assets/47c51a50-588b-4224-997d-641f923a7dbd" />
</p>
<p>

Navigated to **Admin Panel → Manage → Help Topics → Add New Help Topic** to configure user-facing ticket categories. Help Topics guide end users in classifying their issues when submitting tickets through the portal.

</p>
<br />

<p>
<img width="1624" height="974" alt="Add BCO" src="https://github.com/user-attachments/assets/cef68665-7166-4e8a-babb-903f8e59ecbf" />
</p>
<p>

Created the **Business Critical Outage** help topic nested under the **Report a Problem** parent topic, enabling users to flag system-wide or service-disrupting incidents requiring immediate escalation.

</p>
<br />

<p>
<img width="1624" height="974" alt="Add PCI" src="https://github.com/user-attachments/assets/9f4431cd-5df8-43a8-935d-ce14d4d701bb" />
</p>
<p>

Created the **Personal Computer Issues** help topic under the **Report a Problem** parent topic, providing a category for end users to report workstation hardware or software problems.

</p>
<br />

<p>
<img width="1624" height="974" alt="Add ER" src="https://github.com/user-attachments/assets/86fa8480-7016-4bcb-98ca-f904f93c2883" />
</p>
<p>

Created the **Equipment Request** help topic under the **General Inquiry** parent topic, allowing users to formally request hardware, peripherals, or other IT equipment through the ticketing system.

</p>
<br />

<p>
<img width="1624" height="974" alt="Add PR" src="https://github.com/user-attachments/assets/b2e7cef9-35ef-4628-b43a-1e1a7ca0d62f" />
</p>
<p>

Created the **Password Reset** help topic under the **Report a Problem** parent topic, streamlining the intake process for one of the most common IT support requests.

</p>
<br />

<p>
<img width="1624" height="974" alt="Add Other" src="https://github.com/user-attachments/assets/2a03cf72-c8b0-4695-860d-a0e7469a9803" />
</p>
<p>

Created the **Other** help topic under the **General Inquiry** parent topic to serve as a catch-all category for requests that do not fit any predefined classification.

</p>
<br />

<p>
<img width="1624" height="974" alt="Help Topic Verify" src="https://github.com/user-attachments/assets/c3494a61-f804-463b-a701-376cc9ed48c2" />
</p>
<p>

Confirmed the successful creation of all five help topics — **Business Critical Outage**, **Personal Computer Issues**, **Equipment Request**, **Password Reset**, and **Other** — each now available to end users when submitting tickets through the osTicket portal.

</p>
<br />

## Skills Developed

### Help Desk Ticket Management

Gained hands-on experience working within the osTicket platform by creating, managing, updating, and resolving support tickets throughout the ticket lifecycle.

### Ticket Prioritization and SLA Awareness

Practiced assigning ticket priorities and observing SLA requirements based on issue severity, business impact, and affected users.

### User and Role Administration

Configured and managed user accounts, agent roles, departments, and access permissions within the osTicket environment.

### Department Routing and Escalation

Simulated ticket escalation workflows by routing tickets between departments and assigning issues to appropriate support teams based on responsibility and scope.

### Role-Based Access Control (RBAC)

Observed how department assignments and permissions affect ticket visibility and agent access within the help desk environment.

### Troubleshooting and Issue Resolution

Worked through simulated support scenarios involving software, system access, and user issues while documenting actions and resolutions within tickets.

### IT Service Management (ITSM) Fundamentals

Developed familiarity with core ITSM concepts including ticket categorization, prioritization, escalation procedures, incident handling, and structured support workflows.

### End-User Communication

Practiced maintaining professional communication and documenting support actions clearly throughout the ticket resolution process.

### Technical Documentation

Created organized technical documentation using screenshots and written explanations to document administrative configurations and support workflows within osTicket.
