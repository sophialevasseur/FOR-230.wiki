# System Information
* CurrentControlSet
  * This is volatile key, a virtual key which is actually mapped to one of the many controls sets (ControlSet001, ControlSet002, …)
  * Active control set can be found out here
    * HKEY_LOCAL_MACHINE\SYSTEM\Select  –  Current

***
<img width="630" height="289" alt="image" src="https://github.com/user-attachments/assets/a945ca70-990d-4baf-be59-d0506091801a" />

***

* Stores information like OS details, Service Packs, computer name, etc..
* Computer Name
  * HKLM\SYSTEM\CurrentControlSet\Control\ComputerName
* Last Shut down time (XP & 7)
  * HKLM\SYSTEM\CurrentControlSet\Control\Windows – ShutdownTime

# Time Zone Information: 
* HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation
  * TimeZoneKeyName
  * DaylightBias
  * Bias
  * ActiveTimeBias

# Services
* HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\services
* Startup Type Codes (Start DWORD)
  * 00 – Boot 
  * 01 – System
  * 02 – Automatic
  * 03 – Manual
  * 04 – Disabled

# Logon Programs
* HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
* HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\RunOnce
* HKCU\Software\Microsoft\Windows\CurrentVersion\Run
* HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce

MRU lISTS
* Run dialog (Windows key + R)
  * HKLM & HKCU (CROSSED OUT)
    * \Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU
* Typed URLs and paths
  * HKLM\Software\Microsoft\Internet Explorer\TypedURLs (CROSSED OUT)
  * HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\TypedPaths
* Common dialogs
  * HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\ComDlg32\OpenSaveMRU
* Many more..

# Run MRU
***
<img width="779" height="462" alt="image" src="https://github.com/user-attachments/assets/2992ade7-7f96-446f-ab00-1f3dfd6d61b0" />

***

# Office Recent Docs [MRU]
* HKCU\Software\Microsoft\Office\[officeversion]\[app]\*

***
<img width="843" height="328" alt="image" src="https://github.com/user-attachments/assets/fade5ba2-a4c8-4f3a-8c9d-0879e93423b8" />

***

# Firewall Policy (Windows)
* On an XP system

***
<img width="802" height="328" alt="image" src="https://github.com/user-attachments/assets/5ae86718-f04a-41e9-99cf-38764cb39f56" />

***

# Windows Firewall Policy (Windows 7)

***
<img width="705" height="471" alt="image" src="https://github.com/user-attachments/assets/5a37c6f3-6575-496b-ae5d-584959fe7319" />

***

# Installed Printers
* HKCU\Software\Microsoft\Windows NT\CurrentVersion\PrinterPorts
* HKLM\SYSTEM\CurrentControlSet\Control\Print
* HKCU\Printers\Settings

***
<img width="601" height="264" alt="image" src="https://github.com/user-attachments/assets/139e1593-4615-45bb-9e1b-6e90b85f8678" />

***

# Update Last Accessed time on NTFS
* On XP, NTFS records last accessed time every time a file is accessed (opened for reading/writing).
* On vista and windows 7, this setting is off by default.
* Setting stored in registry
  * HKLM\System\CurrentControlSet\Control\FileSystem - NtfsDisableLastAccessUpdate
  * Values can be:
    * 0x80000000: User Managed, the “Last Access” updates are enabled,
    * 0x80000001: User Managed, the “Last Access” updates are disabled,
    * 0x80000002: System Managed, the “Last Access” updates are enabled,
    * 0x80000003: System Managed, the “Last Access” updates are disabled.

# Useful Tools for Analyzing Registry
* Encase 
  * Registry mount [View File Structure]
  * Case Initializer script (v6)
* Regripper
  * https://github.com/keydet89/RegRipper2.8
* Autoruns (Microsoft Sysinternals)
* Accessdata Registry viewer
  * http://accessdata.com/product-download/digital-forensics/registry-viewer-1-8-0-5
* FRED
  * https://www.pinguin.lu/fred
* RegView
  * http://www.gaijin.at/en/getitpage.php?id=regview


