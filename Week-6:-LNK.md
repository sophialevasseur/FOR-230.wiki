# LNK Files: 
* You can find link files under the following directory: 
> C:\Users\username\AppData\Roaming\Microsoft\Windows\Recent

* Make sure that you have hidden items checked

***
<img width="1047" height="543" alt="image" src="https://github.com/user-attachments/assets/beb344f4-3233-4773-bd63-dd0b98b639bc" />

***

# Shortcut files in Windows XP and Windows 7
<img width="1059" height="474" alt="image" src="https://github.com/user-attachments/assets/47464ac6-1469-4a5a-8a2c-8d0852bb0405" />

# Eric Zimmerman tools LECmd.exe tools commands
* Download Eric Zimmerman LECmd tool
> https://ericzimmerman.github.io/#!index.md 

***

<img width="711" height="141" alt="image" src="https://github.com/user-attachments/assets/d6caddfc-274b-4958-a6f0-00e8b473559b" />

***

* Command to analyze a lnk file
* cd to LECmd file
> `cd C:\Users\champuser\Downloads\LECmd`

* The file wont be in the recents unless you open it!
* Command to run
> `LECmd.exe -f C:\Users\champuser\AppData\Roaming\Microsoft\Windows\Recent\File_name`

* Command to create a csv file:
`LECmd.exe -d C:\(specify path to link files) --csv directory C:(Location you want the csv) --csvf (csv_file_name)`

***
<img width="681" height="87" alt="image" src="https://github.com/user-attachments/assets/9f6c76f5-2a7b-4395-be18-00abe3a45053" />

***

# Common LNK locations: 
<img width="994" height="577" alt="image" src="https://github.com/user-attachments/assets/ff485aa6-0379-433e-b81e-ee607af8f14a" />


# Turn off automatic LNK file generation
<img width="448" height="492" alt="image" src="https://github.com/user-attachments/assets/6e96ffd0-ea2d-4b16-918a-0566668c89d9" />

# Turn off automatic LNK file generation
<img width="717" height="494" alt="image" src="https://github.com/user-attachments/assets/334a493d-08ee-43c0-b8ca-83bc1a196d83" />

# Investigating File Shortcuts
* File Signature – 4C 00 00 00
* LNK file provides information 
  * About target file
    * Location (Full path where file is located)
    * File name
    * Size of target file
    * Target Timestamps (Created, Accessed, Modified)
    * File attributes (Read Only, System, Hidden, ..)
  * About Media
    * Storage Media type (Fixed disk, CD, Removable media, network share)
    * Volume serial number
    * Machine MAC address
    * Birth & current volumeid
  * Machine’s Computer (NETBIOS) name

# Forensic significance
<img width="958" height="621" alt="image" src="https://github.com/user-attachments/assets/a640410a-dcdd-4d49-83b0-3fb6cbfd97c4" />

***
<img width="895" height="705" alt="image" src="https://github.com/user-attachments/assets/8f00db0e-6c1b-4e45-b479-a88d39617d39" />

# lp – LNK parser output
<img width="1012" height="446" alt="image" src="https://github.com/user-attachments/assets/6022114b-ef39-4f77-8ad4-539ea6cd312b" />

# Forensics with LNK files
* Can we search for LNK files in unallocated space?
* What does the LNK file’s created date (not the internal stored target date) signify?
* Some LNK files update saved info about their target’s timestamps
  * What does this LNK file’s modified date signify?

# Resources on LNK files
* Information / Additional Reading
  * Format specification by Microsoft – MS-SHLLINK
    * http://msdn.microsoft.com/en-us/library/dd871305.aspx
  * Paper by Harry Parsonage – Meaning of LIFE (Link files in Forensics Examinations)
    * http://computerforensics.parsonage.co.uk/downloads/TheMeaningofLIFE.pdf
* Parsers
  * LNKanalyzer (Mark Woan)
    * http://www.woanware.co.uk/forensics/lnkanalyser.html
  * Link Parser
    * http://www.4discovery.com/our-tools/
  * Every commercial forensic tool has built-in parsers for LNK files
    * Encase, FTK, Xways, ProDiscover
  * Several open source perl/python scripts also available


# HW HELP
* How to analyze all the files at once:
* Open the E01 with FTK Imager
* open as an image file 
* Go to the root file: you will have all the necessary files there
* Export all the files to a new folder called LNK_Files
* On cmd rather than the LECmd folder cd back and navigate to the new LNK_file folder you just made with all the files

* Run the command (Use the -d to see all files)
> `LECmd.exe -d C:\(specify path to link files) --csv directory C:(Location you want the csv) --csvf (csv_file_name)`
> `dir /a` to see all hidden files (if neccesary)

* cREATE A NEW FOLDER FOr the output files of the LNK csv folder
* Open the csv file using Timeline Explorer
* Find answers to hw in there!

## Hints (I can't remember the exact context for these)
* network shared --> the ones with none
* You can search the MAC address in the keyword search
> download MSPaint in the Microsoft store so you can view the image file (can't view without this when using the Proxmox VMs)