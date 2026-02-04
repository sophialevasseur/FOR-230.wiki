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


# Forensic Significance
* Changes based on how many files the application accesses
* Prefetch file contains
> File path for files/folders accessed during first 10 sec of application run

> Number of times application was run

> Last time application was run

> Media information for volumes accessed

    > Volume serial number

    > Volume creation date

* Layout.ini & NTOSBOOT-B00DFAAD.pf
> File Paths from all over the hard drive recorded during boot time and then periodically (for disk optimization purposes)

# Prefetch for Investigators
* The existence of a prefetch file indicates that the application named by the prefetch file was definitely run

* Creation date of prefetch file can indicate when application was first run

* The embedded date and modification date of a prefetch file can indicate when the named application was last run
> On windows 8, date & time for ‘last 8 runs’ is recorded.

* Prefetch file is not deleted even after program is uninstalled or deleted

* **Malicious Binary**: Confirms malicious .exe was run, you can find related DLLs and keylog output files.

* **Anti-Forensics Detection**: Evidence of wiping tools (CCleaner, BleachBit, SDelete) being executed

* **Data Exfiltration**: USB-related tools, cloud sync apps, FTP clients, archive tools (7zip, WinRAR)

* **Unauthorized Software**: Hacking tools, password crackers, keyloggers, remote access tools

* **Insider Threat**: Evidence of data copying, browsers accessing sensitive files

* Timeline Reconstruction: Last 8 execution times help build activity timeline

* Lateral Movement: PsExec, WMIC, PowerShell execution across network

* Persistence Mechanisms: Scheduled tasks, registry editors, startup modifications

# Disabling Prefetch
* HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters

  * EnablePrefetcher
    > 0 = Disabled

    > 1 = Application launch prefetching enabled

    > 2 = Boot prefetching enabled

    > 3 = Application launch and boot enabled

  * 3 by default, 0 for disabling


# Commands using prefetch: 
* This command will ccreate a csv file that you can then open in Timeline Explorer and easily look through your prefetch files 
* cd to path of Eric Zimmerman tools
> cd C:\Users\champuser\Downloads\ez_tools\net9

* Command to run
> `.\PECmd.exe -d C:\Windows\Prefetch --csv C:\Users\champuser\Desktop --csvf pts.csv`
***

<img width="1113" height="110" alt="image" src="https://github.com/user-attachments/assets/ea6332de-7ee1-470f-a07b-5fef990e3469" />

***
<img width="598" height="195" alt="image" src="https://github.com/user-attachments/assets/d1f6f06f-42c4-4eb6-b8d9-8df292b4839f" />

***
<img width="1118" height="345" alt="image" src="https://github.com/user-attachments/assets/02bb471a-f5cc-4efe-91d8-92eb8d1de994" />

***



# Resources for Prefetch 
* Information / Additional Reading
  * Prefetch info
    > http://www.forensicswiki.org/wiki/Prefetch
  * Prefetch file format
    > http://www.forensicswiki.org/wiki/Windows_Prefetch_File_Format

  * Superfetch
    > http://www.forensicswiki.org/wiki/Windows_SuperFetch_Format
    > http://blog.rewolf.pl/blog/?p=214
    > https://www.techcrises.com/windows-10/superfetch/
  * Superfetch Dumper script
    > https://code.google.com/p/rewolf-superfetch-dumper/downloads/list
  * Windows 10 (MAM decoder)
    > https://gist.github.com/dfirfpi/113ff71274a97b489dfd


* Difference between file deletion and wiping
* Wiping -> Rewrites over data so you can not recover
* Delteing -> Is recoverable



