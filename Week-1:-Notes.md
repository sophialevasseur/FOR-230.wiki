* Why do we need to know the differences between the Windows versions?
- Each one of them arranges their data differently and operates

Computers and users can be aadded or removed from a domain

* Domains devices
- domain controller
-- Active directory
-- Target for threat actors
- Member Savers
- Client Computers

Windows Domain


User Accounts
* Assigned a Security Identifyer when account is created

***

<img width="726" height="249" alt="image" src="https://github.com/user-attachments/assets/be400e5a-0706-46d8-9e5e-4e0f348d9038" />

***

* When writing a report, distinguish between a user and the user account 

Security Identifyer
S- SID
1- revision level (sid version specification)
5- Identifyer Authority Value
21-140789816-1097400475-1238779560- Domain or Local computer identifyer
115912 - Relative ID

Well known SIDs to Remember: 

***

<img width="455" height="109" alt="image" src="https://github.com/user-attachments/assets/f3c90b6f-a804-4eeb-8c2f-67ffb9b91221" />

***

* Search Services in Windows start and you will see "Log On As" 

Finding SIDs
* `whoami /user`
* `wmic useraccount get name,sid`
* if you know the username: `wmic useraccount where name="USER" get sid`
* If you want the admin sid: `wmic useraccount where name="administrator" get sid`

Account Types - Domain
* Local account type is stored on the computer located in the SAM
* it is part of the registry
* Open Registry Editor to see it
* Everything is stored on the SAM

Domain accounts can be
- User accounts 
- Computer accounts
- Service Account

* Located in computer management --> local users and groups

Groups
* a collection of accounts of which various capabilities can be assigned


Permissions
* Assigned to files or other objects that users may need to access
* determines who is able to access particular resources

***


<img width="464" height="131" alt="image" src="https://github.com/user-attachments/assets/9e5fd602-b081-4e43-94d9-3de698ee4adc" />



***

Share Permissions
* Govern who has access to shared resources over a networl
- Remote access

Share vs. File Permissions

Share:
***

<img width="885" height="185" alt="image" src="https://github.com/user-attachments/assets/6156af29-ca6c-4c27-a376-00ef589d20b9" />

***

File permissions: 

***
<img width="695" height="158" alt="image" src="https://github.com/user-attachments/assets/55cf86d6-1012-4551-9788-201f540b0d75" />

***

Local Accounts within a Domain
* Exist even when computers come together to form a domain
* dcS contain domain accounts and onlu domain accounts
* Know whether or not a domain account created something or a user account

User Profile
* On local C Disk under Users
* Since the release of Windows 2000 
