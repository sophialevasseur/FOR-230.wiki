# Thumbnail caches
  * Feature implemented in Windows to cache thumbnail images of files for Windows Explorer view.

  * These images are stored in a centralized Thumbnail Cache file.

  * The Thumbnails are created for different types of files, including PNG, JPEG, BMP, GIF, DOCX, PDF, TIFF, AVI, PPTX,  HTML, and MP4.

  * Windows allows for different sized thumbnail images to be stored for each file. In Windows 7, there are a maximum of 4 sizes, 32x32, 96x96, 256x256 and 1024x1024 pixels. 

  * In Windows 10, the smallest size is 16 pixels and the largest 2560 pixels.

  * For each size a cache file exists, e.g., a cache file for thumbnail images of size 256x256 is stored as thumbcache_256.db

  * Each thumbnail and its header are stored as a sub-record in the cache file. 

  * The sub-records stored in these files can be navigated using the thumbcache_idx.db file stored in the same directory. 

  * The index file has records of each, containing pointers to the locations of the associated sub-records.

# XP – Thumbs.db
  * Hidden file containing thumbnails
  * Created automatically in any folder when an image or multimedia (audio, video) file is present

  * Once generated – never deleted!
  * Thumbnails never cleared/cleaned
    * Thumbs from deleted files are here

  * Thumbs.db
    * Contains filename and last modification date of source file

# Thumbnail Cache Databases (Windows 2008/Vista/7/8/10)
* \Users\<USER>\AppData\Local\Microsoft\Windows\Explorer\
  * Image caches
    * thumbcache_***.db

  * Icon caches (Win 8+)
    * iconcache_***.db

  * Tile caches (Win 8+)
    * TileCache***.dat

***
<img width="451" height="277" alt="{7C7FF3A4-3E00-42BE-AE0A-77E746315722}" src="https://github.com/user-attachments/assets/80ecbc6e-de74-44d1-aa9a-b2fc926ad687" />

***

# Vista/7 thumbnail cache
* Thumbs.db
  * Not created in folders
  * Except in network folders! (different format from xp thumbs.db)

* thumbcache_ files
  * Little forensic relevance – because windows cleans up (removes) thumbnails for images that are deleted
  * Original file name or path is not available
  * Only a computed hash is available
    * Can be matched up with hash available in Windows search database to find corresponding file

# Return of Thumbs.db in Win 8: We saw this in Windows 11 too!
* XP behavior
  * Dropped into folder whenever folder is browsed/open
  * Forensic importance – Old thumbnails never cleared out!

***
<img width="505" height="266" alt="{CFF1A37A-D24C-4C81-860E-FB9801EB7A1A}" src="https://github.com/user-attachments/assets/47d30342-68ce-4a08-be4e-a193bba4c181" />

***

# Disabling thumbs.db in 8

***
<img width="405" height="376" alt="{125D44A7-4C57-48BC-80B0-0DA273C1B8B0}" src="https://github.com/user-attachments/assets/61f01b2e-3aef-4a96-a7e2-a365b08ce7b9" />

***

# File format of Thumbs.db
* Format is same as Windows 7 dropped Thumbs.db
  * OLE file (Header – D0 CF 11 E0)
  * JPG images embedded as streams named 256_xxxxxxxxxx

***
<img width="589" height="265" alt="{0FD5B962-178C-4EE7-B5EC-39A848061B36}" src="https://github.com/user-attachments/assets/904d11d3-dc51-4254-b1c9-610bf0947189" />

***

# Forensic Value: 
* Proves that a specific file was stored on a Windows systems 
  * Even if the file was deleted, its thumbnail remains in the cached file

* Analysis of the ThumbCache file yields information such as the metadata of the original file, its cache ID, header checksum, data offset, data type, and data size. 

* The metadata can give investigators critical information like when the file was created, its location on the file system, when it was last accessed, when it was last modified and much more

# Fixing the Windows.edb Search Database

***
<img width="527" height="524" alt="{B0010648-9FDE-4C7F-905E-D940410D5F9B}" src="https://github.com/user-attachments/assets/3cf55d12-ead6-4212-8d3b-5735d9d60487" />

***

# Tools for extracting thumbnail data...
* vinetto (XP)
  * http://vinetto.sourceforge.net/

* Thumbcache Viewer (Vista+)
  * https://thumbcacheviewer.github.io/

* Thumbnail database viewer (vista+)
  * http://www.itsamples.com/thumbnail-database-viewer.html

* No specific tool for Windows 8
  * Use SSView to extract streams from OLE file


