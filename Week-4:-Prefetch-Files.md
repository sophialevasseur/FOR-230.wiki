# Microsoft Word
-> DLL1
-> DLL2
-> File1
-> Direectory1

* Will save all these into a prefetch file


# Prefetch & Superfetch 
* Location – C:\Windows\Prefetch
  > File for every executable 

* Files having extension .PF
* Usually one file per application or program
* Used by windows to optimize boot and program startup
* Superfetch databases
  > Ag***.db

    > Looks useful, Scope for further research

* Different paths, or different profiles
* Download Putty


***

<img width="700" height="465" alt="image" src="https://github.com/user-attachments/assets/1ada8612-4ae0-4c23-8bcd-ccee56218a93" />

***

# File Signature
* We always look at the file details for a prefetch file

* XP 		
> 11 00 00 00 followed by ascii SCCA

* Vista/7	
> 17 00 00 00 followed by ascii SCCA

* 8/8.1	        
> 1A 00 00 00 followed by ascii SCCA

* 10/11		
> MAM (ascii) followed by 04 (hex)

***

<img width="838" height="451" alt="image" src="https://github.com/user-attachments/assets/758eaae6-525a-432e-bf7a-6899cd84d21b" />

***

* Command to run and view the prefetch files for the Notepad file

***

<img width="1121" height="575" alt="image" src="https://github.com/user-attachments/assets/56528e07-fb10-4ce7-8a03-1bd06249c9a1" />

***


# 
* Prefetch file contains
> File path for files/folders accessed during first 10 sec of application run

> Number of times application was run

> Last time application was run

> Media information for volumes accessed

    > Volume serial number

    > Volume creation date

* Layout.ini & NTOSBOOT-B00DFAAD.pf
> File Paths from all over the hard drive recorded during boot time and then periodically (for disk optimization purposes)

# 
* The existence of a prefetch file indicates that the application named by the prefetch file was definitely run

Creation date of prefetch file can indicate when application was first run

The embedded date and modification date of a prefetch file can indicate when the named application was last run
On windows 8, date & time for ‘last 8 runs’ is recorded.

Prefetch file is not deleted even after program is uninstalled or deleted










