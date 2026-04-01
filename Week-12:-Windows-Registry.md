# Windows Registry
* Windows registry is a hierarchical database for the configuration information of the operating system and most of programs. 
* It contains a huge amount of information which have potential evidential value in Forensic analysis. 
* Most cases will include registry analysis!
* Beside configuration information, the windows registry aims to make the system more friendly to the user. By remembering which programs and documents the user has recently opened and what programs he usually use to speed up the starting of these programs.
* For the most part, users don’t interact directly with the Registry. Any interaction is usually through an installation routine or program, such as a Microsoft Installer file.
* Central repository (database) for system and program settings
* Some important details stored here
  * User details
    * Name, Password hash, SID, Groups, rights, etc.
  * Machine details
    * Name, Domain/Workgroup, SID, etc.
  * Hardware Information
    * Devices plugged into the system
    * Device driver information, settings (Wifi settings,  network settings, etc.)
* Software 
  * OS Details
  * Program configurations, settings
  * COM Classes
  * MRU (Most Recently used) Lists
  * Mapped drive configurations
  * Security settings (Local/Group policy)
  * Programs to launch at startup
  * Service information

# Forensic Value - Examples
* Information that can be extracted from the registry includes:
  * Usernames and passwords for applications, emails, and websites.
  * A history of visited websites, each with its date and time.
  * Internet queries, such as searches performed on search engines.
  * Recently opened files, such as images and documents. 
  * Programs installed on the computer.

# The registry structure
* Consists of several hives (Regedit shows us a combined view of all currently loaded hives)
  * Hive is a group of keys, subkeys and values

***
<img width="759" height="333" alt="image" src="https://github.com/user-attachments/assets/fb0c407b-5d5b-429e-a502-3ff8038704ce" />

***

# registry editor
* Registry editor (windows search
  * Each hive key has a sub key
  * Right-click to create a new key

***
<img width="243" height="211" alt="image" src="https://github.com/user-attachments/assets/7bacf1a9-0562-4014-a4e0-7d0c5f26f21c" />

***
<img width="693" height="363" alt="image" src="https://github.com/user-attachments/assets/1942cd02-f7b3-48d7-816c-8a18bf4d8f66" />

***

# Mapping hives to file system


***
<img width="814" height="289" alt="image" src="https://github.com/user-attachments/assets/5b098b98-0deb-4dc8-b46f-9973549eec1e" />

***
<img width="524" height="270" alt="image" src="https://github.com/user-attachments/assets/9d561f1d-5ebb-48b3-9244-b20b6ef6101e" />

***
<img width="543" height="365" alt="image" src="https://github.com/user-attachments/assets/02c39627-dedd-4b1d-815c-e96adb036d7a" />

***

# HIVES seen in Regedit

***
<img width="482" height="291" alt="image" src="https://github.com/user-attachments/assets/fb66c482-b9af-4b3b-8172-31d620ba0b4c" />

***
<img width="623" height="333" alt="image" src="https://github.com/user-attachments/assets/244990ca-a85e-47d4-abdb-ab038b9038db" />

***

* HKEY_USERS
  * The HKEY_USERS (HKU) hive keeps track of all users that have logged into the system. 
  * Each time a new user logs into the computer, a user profile hive is created, which will contain all of the information about that user’s settings, environment, network connections, and some of their user actions like running programs. 
  * If a user has been created but has not logged into the system yet, there will be no user profile hive available for them.

* HKEY_CURRENT_USER
  * The HKEY_CURRENT_USER (HKCU) hive is specific to each user and is a subkey of HKU. 
  * This hive contains the files NTUSER.DAT and its respective log file, which are stored under the user profile in the Windows file system. 
  * NTUSER.DAT is located at **ROOT\USERS\%USERNAME%\NTUSER.DAT**
    * This hive stores information for the user who is currently logged in and all of the information associated with the user profile.

* HKEY_LOCAL_MACHINE
  * The HKEY_LOCAL_MACHINE (HKLM) hive contains the bulk of the information for the Windows Registry, across all users. 
  * This includes the supporting files SAM, SECURITY, SOFTWARE, and SYSTEM. 
  * Each of these files also have a .log file and .sav files for backup and logging purposes

* HKEY_CURRENT_CONFIG
  * The HKEY_CURRENT_CONFIG (HKCC) hive is responsible for information pertaining to the hardware profile used by the computer at startup. 
  * This hive includes the supporting files System, System.alt, and System.log.

* HKEY_CLASSES_ROOT
  * The HKEY_CLASSES_ROOT (HKCR) hive is a subkey of the HKLM\SOFTWARE file. 
  * HKCR contains information pertaining to programs to ensure that the correct program opens when a file is opened in Windows Explorer. 
  * The key within the HKCU hive overrides the information located in the HKCR hive.

# Hive Locations
* On NT and above, all hives  except HKEY_CURRENT_USER are stored at %SystemRoot%\System32\Config
  * HKEY_CURRENT_USER stored in user’s profile folder
* For windows 98, registry hives are User.dat and System.dat (and classes.dat in Win ME)
* Currently loaded hives can be seen at
  * HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\hivelist

***
<img width="887" height="254" alt="image" src="https://github.com/user-attachments/assets/f1020604-c234-4585-be2e-e81c5405cef7" />

***

# Registry Hive Hex View

***
<img width="919" height="419" alt="image" src="https://github.com/user-attachments/assets/5b50f02c-da8b-43cf-9c87-a885360d9299" />

***

# Registry Hives: 
* Illustration: Hives mounted and viewed using Encase 6

***
<img width="457" height="349" alt="image" src="https://github.com/user-attachments/assets/dd7d912b-4471-4e90-8c0b-f6adbf5284e5" />

***
<img width="344" height="350" alt="image" src="https://github.com/user-attachments/assets/eea8ae60-5eb4-4a23-922c-9a3a68337c32" />

***

# Last Modified Date on Keys
* Regedit does not display these!
* These only exist for Keys (folders)

***
<img width="846" height="453" alt="image" src="https://github.com/user-attachments/assets/e2216d41-0eaf-4950-a0fe-fd93dfe5a296" />

***

# Registry Structure
* To access a specific value, the user needs to know the path to this value. 
  * Example 1:to find the application to open a specific extension: use HKEY_CLASSES_ROOT or HKCR	

***
<img width="895" height="349" alt="image" src="https://github.com/user-attachments/assets/cda5a5d9-3081-4a76-8c02-897e648efc16" />

***

* HKEY_LOCAL_MACHINE: Configuration information for different software

***
<img width="698" height="398" alt="image" src="https://github.com/user-attachments/assets/e76694cc-8665-4aa3-959c-a47e93ac7068" />

***

* Example 2: HKEY_LOCAL_MACHINE: User Information

***
<img width="901" height="419" alt="image" src="https://github.com/user-attachments/assets/0d38917c-26f0-403d-848a-479f2f936943" />

***

# User Information
* Security Identifier (SID)
  * A SID consists of two major components
    * S-1-5-21-xxxxxxx-xxxxxx-xxxxxx-yyyyy
  * Each computer and each domain within a network will have a unique domain identifier

***
<img width="634" height="114" alt="image" src="https://github.com/user-attachments/assets/f4a64f5f-8fc5-4590-bff6-1bff316b8920" />

***

# Get User ID

***
<img width="849" height="331" alt="image" src="https://github.com/user-attachments/assets/d1680ad0-94a1-4136-9340-1fd116164c22" />

***

# SID <--> Profile
* Association can be found here
  * HKLM\Software\Microsoft\Windows NT\CurrentVersion\ProfileList
* Show all users in the system including Service users profiles.

***
<img width="1267" height="260" alt="image" src="https://github.com/user-attachments/assets/6da84124-19b8-4465-9c69-d3d835eb9720" />

***

# ‘net user’ command

***
<img width="844" height="462" alt="image" src="https://github.com/user-attachments/assets/58052e73-a670-44f2-8b51-34b22667995f" />

***

# SAM hive stores user info

***
<img width="844" height="429" alt="image" src="https://github.com/user-attachments/assets/2b08cc8f-7e21-4d4d-b114-7ed2b6b68061" />

***

# Users on windows 8
* New
  * Microsoft (MS) account
* SAM
  * Same Location
  * Account info in F & V values
  * More information

***
<img width="401" height="482" alt="image" src="https://github.com/user-attachments/assets/84866e95-a0e9-4726-a3dc-b4f2730bb519" />

***

# SAM User Information

***
<img width="888" height="465" alt="image" src="https://github.com/user-attachments/assets/66deed8e-108a-45eb-9d21-280ecfa9d97a" />

***

# Cached Logon Info
* Authentication information for Single-Sign-On (SSO)

***
<img width="827" height="347" alt="image" src="https://github.com/user-attachments/assets/3053f34d-bd3c-4433-ae22-173c8a647c0e" />

***

# F value – Normal vs MS account
* Offset – Description 
  * 08 – Last logon date
  * 24 – Last password change
  * 40 – Last failed logon
* Windows 8+ MS accounts don’t populate logon and failed logon dates!

***
<img width="476" height="238" alt="image" src="https://github.com/user-attachments/assets/b3e34574-a25d-48bf-acfb-ef9a152aa509" />

***
<img width="477" height="204" alt="image" src="https://github.com/user-attachments/assets/ebc14c2e-0b4d-4b9c-a92f-f96aa66aa87d" />

***

# How dates get populated?

***
<img width="902" height="423" alt="image" src="https://github.com/user-attachments/assets/773dad46-3c20-4962-8e9c-d80bde863061" />

***

# Output of ‘net user’

***
<img width="877" height="430" alt="image" src="https://github.com/user-attachments/assets/91dad5f7-08ec-4679-bab2-0811871e1629" />

***

# To analyze SAM

***
<img width="635" height="124" alt="image" src="https://github.com/user-attachments/assets/3321502c-5815-40fc-89fa-2a8f64682291" />

***

# fINISHED ON SLIDE 32/44
