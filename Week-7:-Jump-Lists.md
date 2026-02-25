# Jump Lists: 
* Introduced in Windows 7 Taskbar
* Users can also add/remove items here

***
<img width="485" height="260" alt="image" src="https://github.com/user-attachments/assets/0e739a93-e93a-4455-9e1e-887180240b15" />

***
<img width="186" height="340" alt="image" src="https://github.com/user-attachments/assets/f4b0ae48-e8d6-45f0-91dc-10c9a9e9189f" />

***

* History of items opened or modified by a particular application.
  * Similar to other Most Recently Used (MRU) or Most Frequently Used (MFU) artifacts.
  * Some are based on shortcut (.LNK) files or registry stores (at least not all of them).
* Distinctive features:
  * Lists of MRU or MFU items organized by application.
  * List can retain several hundred items.
  * Items may remain on a list after their target is deleted from the volume.
  * Although items can be deleted from the lists, deletions can be detected.
  * Only a few items shown for any list; list can have hundreds more items than are shown.

***
<img width="914" height="303" alt="image" src="https://github.com/user-attachments/assets/6acb81af-8163-401e-a745-75970cea95cc" />

***

# Jump Lists item types: 
* User tasks and destinations are forms of links.

***
<img width="836" height="459" alt="image" src="https://github.com/user-attachments/assets/62b71f2b-558c-4419-811d-375363d08333" />

***

# Jump List Database Locations:
* C:\Users\[Profile]\AppData\Roaming\Microsoft\Windows\Recent\
  * AutomaticDestinations.[AppID].automaticDestinations-ms
  * CustomDestinations.[AppID].customDestinations-ms

***
<img width="845" height="289" alt="image" src="https://github.com/user-attachments/assets/1fe377ee-d553-44de-a6e3-7e0207f2bd37" />

***

# Jump List AppID:
* AppID is based on the process name or can be specified by the application
  * Different command arguments for the same application may result in different AppIDs
    * Applications can have more than one AppID
* AppIDs are same across systems
  * AppID can be used to identify the application owning a destination file
  * Permits the investigator to selectively investigate destination files

# Some Common AppIDs:

***
<img width="458" height="442" alt="image" src="https://github.com/user-attachments/assets/c5a4ea99-0b15-4e93-968c-7ed92429c337" />

***

# Automatic Destination File:
* List of “destinations”
* Automatically populated by the system
* Format is OLE Structured storage consisting of one or more streams
  * DestList keeps order of display in jump list
  * The rest are link files

***
<img width="633" height="322" alt="image" src="https://github.com/user-attachments/assets/b0233512-91cb-4905-b79a-79383fed4a30" />

***
<img width="224" height="175" alt="image" src="https://github.com/user-attachments/assets/b0977fd6-e1a1-4a99-8250-fbbb528b8be2" />

***

# Custom Destination file:
* Contains one or more streams of LNK file data
  * List of “destinations”
  * Content maintained by the application.
    * Custom categories
    * Tasks specific to the application

***
<img width="723" height="347" alt="image" src="https://github.com/user-attachments/assets/90e54010-65e9-44af-8bee-9ddd01671835" />

***

# Tools to parse Jump lists:
* JumpList Explorer
  * https://ericzimmerman.github.io/#!index.md

* JumpListView
  * https://www.nirsoft.net/utils/jump_lists_view.html

* Jump Lister
  * www.woanware.co.uk/forensics/jumplister.html

* OLE parser (Viewing/extracting files from the container) 
  * SSView from www.mitec.cz
  * Encase’s ‘View File Structure

***
<img width="413" height="333" alt="image" src="https://github.com/user-attachments/assets/81a11510-c028-41ea-b240-e82088453a13" />

***

# Additional Reading:
  1. Forensic Analysis of Windows 7 Jump Lists
    * http://articles.forensicfocus.com/2012/10/30/forensic-analysis-of-windows-7-jump-lists/
  2. A forensic insight into Windows 10 Jump Lists
    * https://cyberforensicator.com/wp-content/uploads/2017/01/1-s2.0-S1742287616300202-main.2-14.pdf
  3. Windows 10 JumpList Forensics (URL)
    * https://web.archive.org/web/20200929174835/https://www.blackbagtech.com/blog/windows-10-jump-list-forensics/
  4. Jump List Analysis
    * https://windowsir.blogspot.com/2011/12/jump-list-analysis.html
  5. Jump List IDs
    * https://github.com/4n6k/Jump_List_AppIDs/blob/master/4n6k_AppID_Master_List.md
