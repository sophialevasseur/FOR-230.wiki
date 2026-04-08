# User Assist
* HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist\{guid}\Count
  * where {guid} represents an actual GUID
* Entries are ROT13 encoded!

***
<img width="864" height="230" alt="image" src="https://github.com/user-attachments/assets/2288fcac-c8a4-4927-94af-4b16e1c3d986" />

***

# UserAsist Information: 
* Useful Information
  * file path
  * session id (UEME_CTLSESSION)
  * number of times the program was run
  * last time program was run
* Decoders (Tools)
  * UserAssist program by Didier Stevens
  * UserAssistant by 4Discovery

# App Compat Cache
* Application Compatibility cache (aka Shim Cache)
* HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache 
* Windows 8

***
<img width="769" height="371" alt="image" src="https://github.com/user-attachments/assets/3f955917-dca0-4b52-901c-a42b5a9648ae" />

***
<img width="700" height="239" alt="image" src="https://github.com/user-attachments/assets/9946981f-7e06-4a2a-8fe7-2180f3d5ccab" />

***

# AppCompat in NtUser.dat  (win 7)

***
<img width="848" height="372" alt="image" src="https://github.com/user-attachments/assets/9ade03a7-7d4f-4ff5-af55-6bb3dcc13255" />

***

# AppCompat in NtUser.dat  (win 8)
* For external media, you might see an entry called SIGN.MEDIA

***
<img width="841" height="378" alt="image" src="https://github.com/user-attachments/assets/0f050749-002f-4479-842d-a62919ec2d18" />

***

# Interpreting Timestamps 
* For Appcompatcache
  * Timestamp included = $SI Last Mod Time on file
  * It's not the last time the exe was executed!

# AmCache.hve

* Windows > AppcompaT > Programs

***
<img width="720" height="455" alt="image" src="https://github.com/user-attachments/assets/fb281d7d-61ee-46d3-84c7-f1fd15a0cf5d" />

***

* Stores information related to recently run programs. This includes:
  * Executable full path
  * File timestamps (Last Modified & Created)
  * File SHA1 hash
  * PE Linker Timestamp
  * Some PE header data and File Version information (from Resource section) such as FileVersion, ProductName, CompanyName and Description.

* 10/15 Slides







