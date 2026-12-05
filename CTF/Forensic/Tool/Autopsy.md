# AUTOPSY DFIR ANALYSIS — PERSONAL STUDY NOTES
 
---
 
A technical writeup synthesizing what I learned after diving deep into Autopsy's internals: breaking down the directory tree, tracing the provenance of forensic artifacts, interpreting data viewers, and establishing a 6-step investigative workflow.
 
| Purpose of Notes | Analysis Platform | Core Focus |
|---|---|---|
| Personal reference guide for DFIR Labs & CTF challenges | Autopsy 4.x (GUI built on The Sleuth Kit - TSK) | Understanding each section & Forensic Artifact provenance |
 
---
 
## Introduction: My Previous Struggles Using Autopsy
 
Even after spending some time using Autopsy, looking at my workflow honestly, my approach was still heavily reliant on "manual guesswork and blind browsing." Whenever I had a disk image (.E01, .dd, .raw), I would throw it into Autopsy, wait for processing to finish, and click sequentially through the left-hand tree hoping something suspicious would magically jump out. After stepping back to systematize my knowledge, I realized this habit left me with three major blind spots:
 
* **Getting overwhelmed by the sea of system files:** A standard Windows disk image contains hundreds of thousands of files. Without knowing which areas hold baseline OS files versus where user activity traces live, it is far too easy to waste time wading through harmless DLLs and configuration files.
* **Seeing results without understanding Artifact Provenance:** When an entry popped up under Run Programs or Recent Documents, I only knew how to read the filename on screen — I had no idea Autopsy pulled that record from Prefetch, the Windows Registry, or .lnk shortcut files. Not knowing where the artifact came from meant I couldn't verify its integrity or spot evidence tampering.
* **Missing deeply hidden artifacts:** Skimming surface-level folders like Desktop or Downloads makes it way too easy to fall into traps when a suspect renames file extensions, backdates timestamps (Timestomping), deletes files, or hides data inside Unallocated Space.
 
> **THE CORE MINDSET SHIFT I GAINED FROM STUDYING AUTOPSY**
>
> At its core, Autopsy does NOT generate data on its own. It is simply a graphical user interface (GUI) layered on top of The Sleuth Kit (TSK) command-line engine, paired with automated parsers (Ingest Modules) that read Windows/Linux system artifacts on my behalf (such as $MFT, Registry Hives, Prefetch, Event Logs, and browser SQLite databases) and organize them into readable tables.
>
> Therefore, to use Autopsy like a real digital forensics practitioner, every time I look at any section on screen, I need to answer two fundamental questions: (1) What type of behavior or evidence is this section displaying? and (2) Which underlying system file did Autopsy extract this data from?
 
---
 
## 1. Under the Hood & Selecting the Right Ingest Modules
 
Everything that appears in the left-hand tree is actually determined right at the Add Data Source and Ingest Modules configuration stage when creating a case. Understanding this stage lets me control the output intentionally instead of blindly checking every box.
 
### 1.1. Four Types of Input Data Sources (Data Source Types)
 
| Data Source Type | Common Formats | Underlying Nature & When I Use It |
|---|---|---|
| **Disk Image or VM File** | .E01 (EnCase), .dd / .raw / .img, .aff, .vmdk, .vhd | The gold standard for full disk image forensics. It preserves the physical layout of the drive, including partition tables (MBR/GPT), individual partitions, deleted files, and Unallocated Space. |
| **Local Disk** | Physical hard drive or USB drive connected directly | Only used when examining live external hardware directly (and strictly through a hardware Write Blocker to avoid altering original MACB timestamps). |
| **Logical Files** | Folders or standalone extracted files | Used when a lab, CTF challenge, or incident collection only provides pre-extracted folders (e.g., the Users directory or a Logs folder). Contains logical files only — no physical partitions or Unallocated Space. |
| **Unallocated Space Image** | Raw data dump containing only unallocated sectors | Used specifically when dealing with raw disk dumps missing a partition table where I need to run File Carving (PhotoRec) or raw string searches. |
 
### 1.2. Ingest Modules Map: Which Module Feeds Which Tree Node?
 
When loading a disk image, Autopsy presents a list of roughly 15-20 ingest modules. Enabling all of them slows processing down dramatically, while skipping critical ones leaves the Results tree completely empty. I put together this reference table to map out what each core module actually does:
 
| Ingest Module Name | What It Does Under the Hood | Where Results Appear in the Left Tree |
|---|---|---|
| **Recent Activity** | The BACKBONE module. Automatically parses Registry hives, Prefetch, LNK files, Jump Lists, Recycle Bin, and browser SQLite databases. | Populates almost every category under Results > Extracted Content (Web History, Run Programs, USB Devices, Installed Programs, etc.). |
| **Hash Lookup** | Computes MD5/SHA-256 hashes for every file and compares them against NSRL (known-good OS files) or custom Malware/IOC hash sets. | Tags baseline OS files as Known to filter out noise, and flags matching malicious files under Results > Hash Set Hits. |
| **File Type Identification** | Inspects the leading bytes of each file (Magic Bytes / File Header) to determine its true binary format rather than trusting the filename extension. | Populates Views > File Types > By MIME Type and serves as the prerequisite for extension mismatch detection. |
| **Extension Mismatch Detector** | Compares a file's extension (e.g., .jpg) against its true internal binary MIME type (e.g., an executable .exe). | Flags suspicious masqueraded files under Results > Extracted Content > Extension Mismatch Detected. |
| **Embedded File Extractor** | Automatically unpacks archives (.zip, .rar, .7z, .tar) and extracts embedded objects inside Office documents (.docx, .xlsx). | Creates child nodes directly beneath the parent archive or Office document inside Data Sources so I can inspect their contents. |
| **Exif Parser** | Extracts EXIF metadata embedded inside image files (JPEG, TIFF, HEIC) and media files. | Pushes GPS coordinates, camera/phone models, editing software, and original capture timestamps to Results > Extracted Content > EXIF Metadata. |
| **Keyword Search** | Indexes all text across the drive (via Apache Solr) to enable fast searches for keywords, emails, URLs, IPs, or Regular Expressions (Regex). | Populates matching hits under Results > Keyword Hits. |
| **Email Parser** | Scans and parses local email archives (.pst, .ost for Outlook; .mbox for Thunderbird; .eml). | Extracts sent/received emails and attachments into Results > Extracted Content > Email Messages. |
| **PhotoRec Carver** | Scans sector-by-sector through Unallocated Space to recover deleted files whose directory metadata entries are gone. | Creates a virtual $CarvedFiles folder inside Data Sources containing recovered files. |
| **Plaso / Volatility** | Invokes external engines to build a Super Timeline or analyze RAM memory dumps (if .mem/.dmp files are present in the data source). | Feeds events into the Timeline viewer or extracts processes and artifacts from memory dumps. |
 
---
 
## 2. Dissecting the Left Directory Tree (The Tree Viewer)
 
This used to be my biggest blind spot. Autopsy's left-hand pane is always organized into four top-level branches: Data Sources, Views, Results, and Tags. Once I understand the internal structure of each branch, I know immediately where to click to find the exact evidence I need.
 
### 2.1. Data Sources Branch: Physical Drive Layout & NTFS System Metafiles
 
This branch preserves the raw partition layout and true directory hierarchy of the disk. Beyond familiar folders like Users, Program Files, or Windows, the real forensic goldmines live in the hidden system structures below:
 
* **Volumes (vol1, vol2...):** Displays the partition table (MBR or GPT). On a standard Windows drive, there is typically a small boot partition (System Reserved, ~100MB–500MB), the primary NTFS partition holding the OS and user data, and Unallocated Space regions.
* **NTFS System Metafiles (prefixed with $):** Located right at the root of an NTFS partition. I used to ignore them because of their cryptic $ names, but they are actually the filesystem's "black box" recording every file event:
 
| NTFS Metafile | What It Actually Is | How I Use It During an Investigation |
|---|---|---|
| **$MFT (Master File Table)** | The central database tracking every file and directory on the volume (name, size, MACB timestamps, cluster runs, and even file content itself if the file is smaller than ~700 bytes). | Traces deleted file records (marked Unallocated), recovers small resident text/flag files stored directly inside the MFT, and exposes Timestomping. |
| **$LogFile & $UsnJrnl ($J)** | The two NTFS transaction journals (logging every file creation, modification, rename, and deletion chronologically). | Invaluable when an attacker deletes files and empties the Recycle Bin — these logs still record the historical filenames and exact deletion times. |
| **$Recycle.Bin** | Windows Recycle Bin, split into subfolders named after each user account's Security Identifier (SID, e.g., S-1-5-21-...). | Every deleted file generates a pair: $Ixxxxxx (storing the original file path + deletion timestamp) and $Rxxxxxx (storing the actual file content). |
| **System Volume Information** | Directory storing Windows System Restore Points and Volume Shadow Copies (VSC). | Holds historical snapshots of the system — allowing me to pull older versions of Registry hives or files that were later overwritten. |
| **pagefile.sys / hiberfil.sys** | Windows virtual memory swap file on disk and hibernation state file. | Frequently retains remnants of data that once resided in RAM: plaintext passwords, recently executed commands, or unsaved chat fragments. |
 
**Icon Legend:** Special visual indicators in Data Sources I need to keep in mind:
 
* **File icon with a red X:** A deleted file whose $MFT entry has not yet been overwritten. Right-clicking and choosing Extract File(s) recovers it immediately.
* **$CarvedFiles virtual folder:** Holds unnamed files carved by PhotoRec from Unallocated Space using file header/footer signatures.
* **$OrphanFiles virtual folder:** "Orphaned" files — their $MFT record is still intact, but their parent directory was deleted so the filesystem no longer knows where to attach them in the folder tree.
 
### 2.2. Views Branch: Automated Categorization Perspectives
 
Instead of manually drilling down into nested subfolders to hunt for files, the Views branch automatically groups all files on the drive across three perspectives:
 
* **File Types > By Extension:** Pre-sorts files into Images, Videos, Audio, Documents (Office, PDF, Text, HTML), Executables (.exe, .dll, .bat, .ps1), and Compressed archives (.zip, .rar). Ideal for quickly skimming all images or executable binaries on the machine.
* **File Types > By MIME Type:** Categorizes files based on their true internal binary signature. Extremely effective for catching files whose extensions were stripped or spoofed.
* **Deleted Files:** Divided into File System (standard deleted files retaining their original names and paths) and All (combining File System deletions with files carved from Unallocated Space). This is one of my earliest stops when investigating evidence destruction.
* **File Size:** Buckets large files (50MB–200MB, 200MB–1GB, >1GB). Helps quickly spot massive staged archives prepped for data exfiltration, hidden VM images, or memory dumps.
 
### 2.3. Results > Extracted Content: Decoding All 17 Behavioral Artifact Categories
 
This is the single most valuable area that I previously only glanced over. In reality, each category under Extracted Content represents a distinct piece of user or attacker activity. I compiled all 17 categories into the reference table below so I know exactly what each one holds and where it comes from:
 
| Extracted Content Category | What Information It Contains | Where Autopsy Pulls It From (Artifact Source) | Practical Value in My Investigations |
|---|---|---|---|
| **Operating System Information** | OS edition, build number, architecture (x64/x86), install date, computer name (Hostname), and system timezone. | Registry Hives: SOFTWARE\Microsoft\Windows NT\CurrentVersion and SYSTEM\ControlSet001\Control\TimeZoneInformation. | The very first item I check to lock in the machine's true timezone (e.g., UTC+7 vs. UTC+0) so I don't misread the entire case timeline. |
| **Operating System User Account** | List of local user accounts, SIDs, full names, login counts, last login timestamps, and account lock/enable status. | Registry Hives: SAM\Domains\Account\Users and SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList. | Reveals rogue accounts created by an attacker for persistence and identifies which specific user was active during the incident. |
| **Installed Programs** | List of installed software, version numbers, publishers, and installation dates. | Registry Hive: SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall (and WOW6432Node). | Quickly checks whether remote access tools (AnyDesk, TeamViewer, UltraViewer), network scanners, or suspicious utilities were installed. |
| **Run Programs** | Evidence of programs that ACTUALLY EXECUTED on the host (including portable tools that require no installation or malware run once and deleted). | Windows Prefetch (C:\Windows\Prefetch\*.pf), Registry UserAssist, ShimCache (AppCompatCache), Amcache.hve, and BAM/DAM. | SMOKING-GUN EVIDENCE: Proves a suspicious binary (e.g., mimikatz.exe, payload.exe) was actually executed, how many times it ran, and its last execution time. |
| **Recent Documents** | Documents, images, and media files recently opened by the user along with their full file paths. | Shortcut files (.lnk) in AppData\Roaming\Microsoft\Windows\Recent, Jump Lists, and Registry RecentDocs. | Even if a confidential file lived on a now-unplugged USB drive or was wiped from disk, its .lnk file still preserves the filename, size, volume serial, and open timestamp. |
| **Shell Bags** | History of folders the user clicked open via Windows Explorer (including network shares, USB folders, and deleted directories). | Per-user Registry Hives: UsrClass.dat and NTUSER.DAT (BagMRU and Bags keys). | Reconstructs the exact folder traversal path an intruder took while browsing the victim's machine for sensitive data. |
| **USB Device Attached** | Detailed records of every USB flash drive or external hard drive ever plugged into the machine: Vendor, Product name, unique Serial Number, first & last connection times. | Registry Hive: SYSTEM\CurrentControlSet\Enum\USBSTOR, Enum\USB, and MountedDevices. | Crucial for investigating insider data theft via USB or tracing malware infection vectors from external media. |
| **Recycle Bin** | Files currently sitting in the Recycle Bin along with their original paths prior to deletion and exact deletion timestamps. | C:\$Recycle.Bin\<SID>\ (correlating metadata $I files with content $R files). | Recovers intact deleted files and pinpoints the exact user account (SID) responsible for deleting them. |
| **Web History & Web Search** | Browsing history, page titles, visit counts, visit timestamps, and search engine queries. | Browser SQLite databases: History (Chrome/Edge) and places.sqlite (Firefox). | Reconstructs online behavior: what the user searched for, whether they visited phishing pages, or where they downloaded attack tools. |
| **Web Downloads** | Every file downloaded via web browsers: source URL, local save path, file size, and download completion state. | downloads and downloads_url_chains tables inside the browser's History SQLite database. | Traces Initial Access: pinpoints the exact URL used to download a malicious payload or suspicious archive. |
| **Web Bookmarks, Cookies & Cache** | Saved bookmarks, website session cookies, and cached web resources (images, scripts, HTML). | Browser SQLite Bookmarks, Cookies, and Cache directories. | Checks which webmail or cloud accounts were accessed and recovers static images or web pages preserved in cache. |
| **Web Form Autofill & Address** | Data previously typed into web forms (usernames, emails, physical addresses, phone numbers). | Browser SQLite Web Data (autofill table). | Helps uncover real identities, aliases, or secondary accounts used by the suspect. |
| **Extension Mismatch Detected** | Files whose filename extension does not match their true internal binary signature. | Cross-check between filename extension and Magic Bytes (from the File Type Identification module). | Quickly catches Masquerading techniques: e.g., an executable (.exe) or archive (.zip) disguised as a .pdf, .jpg, or .dll. |
| **EXIF Metadata** | Technical metadata embedded in photos: GPS coordinates (latitude/longitude), camera/phone make & model, editing software (Photoshop, etc.), and original capture timestamp. | EXIF headers inside JPEG, TIFF, and HEIC image files. | Determines the physical geolocation where a photo was taken (classic OSINT / Forensics task) and checks for image tampering. |
| **Metadata (Document Metadata)** | Author name, Last Modified By, company name, creating software, and document creation/print timestamps. | Internal XML/Properties metadata inside Word, Excel, PowerPoint, and PDF files. | Traces the original author of a document or exposes inconsistencies in document creation timestamps. |
| **Encryption Detected** | Files or volumes that are encrypted or password-protected. | Detects characteristic headers (BitLocker, VeraCrypt, GPG, encrypted ZIP/RAR flags) or high byte randomness (Entropy). | Identifies hidden encrypted containers or signs of files encrypted by Ransomware. |
| **Accounts & Communication** | Messaging app accounts, social media profiles, call logs, contacts, and SMS/chat messages. | Local application databases on desktop or extracted mobile device images. | Maps communication links and relationships between subjects in an investigation. |
 
### 2.4. The Four Remaining Supporting Branches: Hash Set Hits, Keyword Hits, Interesting Items & Tags
 
* **Hash Set Hits:** Lists files matching imported hash sets. In real investigations, analysts load two sets: the NSRL set to filter out tens of thousands of known-good Windows files to reduce noise, and a custom IOC hash set to immediately flag known malware.
* **Keyword Hits:** Aggregates keyword search matches. Beyond literal strings, Autopsy includes built-in Regex presets to sweep the entire disk for credit card numbers, IP addresses, emails, and URLs.
* **Interesting Items:** Collects files matching custom rule definitions — for instance, automatically grouping all script files (.ps1, .vbs, .bat), files containing "password", "secret", or "flag" in their name, or binaries inside Temp folders.
* **Tags:** Whenever I find a high-value file or artifact row, I right-click and select Add File Tag / Add Result Tag (e.g., Malicious, Exfiltration, Evidence). All tagged items consolidate here for clean final reporting.
 
---
 
## 3. Reading the Two Right-Hand Panes & Toolbar Analysis Tools
 
Clicking any node in the left tree populates the two panes on the right. Previously, I skipped too many columns and viewer tabs here, missing critical forensic clues.
 
### 3.1. Top-Right Pane (Result Viewer): Decoding the Four MACB Timestamps
 
The Result Viewer offers three view modes at the top: Table (detailed rows), Thumbnail (rapid visual grid — great for scanning thousands of images), and Summary. In Table view, I always pay close attention to the four timestamps known as MACB:
 
| Symbol | Full Name | Meaning on NTFS Volumes | Anomalies I Need to Watch For |
|---|---|---|---|
| **M - Modified** | Modified Time (Content modification) | Updates when the internal content of the file is modified or overwritten. | If Modified is EARLIER than Created, the file was likely copied from elsewhere (preserving its original Modified time while Created reflects when it landed on this volume). |
| **A - Accessed** | Accessed Time (Last access) | Updates when a file is opened/read (note: since Windows 7, Windows disables automatic Accessed updates by default for performance). | If thousands of files share the exact same Accessed timestamp down to the second, an antivirus scan or full-disk enumeration script likely ran at that time. |
| **C - Created** | Created Time (Volume creation) | Updates when a file is newly created or copied onto the current partition. | A strange .exe inside C:\Windows\System32 with a brand-new Created timestamp while surrounding system files date back to OS installation is a clear intrusion indicator. |
| **B - MFT Changed** | MFT Entry Modified (Metadata change) | Updates whenever the file's $MFT record changes (renaming, permission edits, moving folders, attribute changes). | CRITICAL INSIGHT: Standard timestomping tools modify M, A, and C in $STANDARD_INFORMATION, but CANNOT alter MFT Changed (B) or the $FILE_NAME attribute! |
 
> **TRICK FOR CATCHING TIMESTOMPING (TIMESTAMP FORGERY) IN AUTOPSY**
>
> Attackers routinely use tools like timestomp to backdate malware creation timestamps by several years to fool investigators. However, on NTFS, every file stores TWO sets of MACB timestamps: one in the $STANDARD_INFORMATION attribute (what Windows Explorer displays) and another in the $FILE_NAME attribute (which only the Windows kernel can update).
>
> Whenever I suspect a file's dates were altered, I click the file and open the File Metadata tab in the bottom-right pane: if the $STANDARD_INFORMATION timestamps (e.g., year 2019) conflict sharply with the $FILE_NAME or MFT Changed timestamps (e.g., year 2026), I have caught timestamp forgery red-handed!
 
### 3.2. Bottom-Right Pane (Content Viewer): Inspecting Every Byte Under the Hood
 
This pane lets me verify the raw substance of any selected item. Instead of sticking exclusively to the Application tab, I need to use all available tabs flexibly:
 
* **Hex:** Displays raw binary bytes in hexadecimal alongside an ASCII column. Essential for verifying file signatures (Magic Bytes — such as 4D 5A / MZ for Windows executables, 50 4B 03 04 / PK for ZIP/DOCX, %PDF for PDFs) and checking file trailers for appended hidden data (File Appending / Steganography).
* **Text / Strings:** Automatically extracts human-readable strings (ASCII, UTF-8, UTF-16LE) embedded inside binary files or Unallocated Space. Super convenient for spotting hardcoded paths, C2 IP addresses, PowerShell commands, or flags hidden inside binaries.
* **Application / Media:** Visual previewer. A huge plus is that Autopsy includes a built-in SQLite database viewer (automatically listing tables and rows inside .db/.sqlite files without requiring export to external tools).
* **File Metadata:** Complete technical dossier of the file: full path, logical Size vs. Allocated Size on disk, MD5/SHA-256 hashes, MFT Entry / Inode number, physical sector/cluster runs, and the full comparative table of NTFS timestamp sets.
* **Indexed Text:** Displays all text extracted from the file for full-text search indexing.
* **Results & Annotations:** Lists all extracted artifacts linked to the selected file, along with any tags and analyst notes I have attached.
 
### 3.3. Three Advanced Analysis Tools on the Top Toolbar
 
* **Timeline:** Plots every timestamped event on the drive (file MACB, web history, Registry events, EXIF, etc.) onto an interactive timeline. Offers three views: Counts (bar chart showing activity volume by year/month/day/hour — instantly revealing abnormal spikes), Details (clustered event groups), and List (granular event rows within a selected time window).
* **Keyword Search (Top-right corner):** Supports Exact Match, Substring, and Regular Expression queries — ideal for hunting long Base64 blobs, crypto wallet addresses, or flag formats.
* **Communications:** Visualizes communication networks (who called, emailed, or messaged whom and how frequently) as an interactive graph — especially powerful for mobile device images or email archives.
 
---
 
## 4. My 6-Step Practical Workflow for Analyzing a Disk Image
 
To permanently break my habit of clicking around aimlessly, from now on whenever I take on a new disk image (whether a class lab, a CTF challenge, or a real incident case), I will follow this exact 6-step sequence:
 
| Step | Core Objective | Concrete Actions in Autopsy |
|---|---|---|
| **Step 1: Verify Integrity & Load Image** | Ensure the disk image is uncorrupted and run the right ingest modules. | Compute the SHA-256/MD5 hash of the image file before opening. Create Case → Add Data Source → Select Disk Image → Enable core Ingest Modules (Recent Activity, Hash Lookup, File Type ID, Extension Mismatch, Embedded File Extractor, Exif, Keyword Search, Email Parser). |
| **Step 2: Profile the System Context** | Understand the host baseline: OS version, timezone, and user accounts. | Open Results > Extracted Content: check Operating System Information (lock in the true timezone), Operating System User Account (inspect users and rogue accounts), and Installed Programs (check for unusual software). |
| **Step 3: Narrow Down the "Golden Window"** | Pinpoint when the incident occurred instead of blindly searching the whole drive. | Open Timeline → Counts mode → Scan the bar chart by day/hour to spot abnormal activity spikes. Cross-reference Web History and Recent Documents to establish user activity timestamps. |
| **Step 4: Trace Intrusion & Execution** | Answer: Where did the suspicious file come from, and did any malicious binary execute? | Inspect Web Downloads (download URLs), Email Messages (attachments), USB Device Attached (external drives), Run Programs (Prefetch/UserAssist execution proof), and Extension Mismatch Detected (masqueraded files). |
| **Step 5: Hunt Anti-Forensics & Recover Data** | Uncover what the subject tried to delete, hide, or alter. | Check Views > Deleted Files (recently deleted files), Results > Recycle Bin ($I/$R pairs), Shell Bags (deleted folders previously browsed), and run Keyword Search / Regex across the drive and Unallocated Space. |
| **Step 6: Deep-Verify, Tag & Consolidate** | Validate findings with specialized tools and lock in the event chain. | Right-click key files → Extract File(s) to inspect deeper with HxD, CyberChef, DB Browser, or Zimmerman Tools. Tag all verified artifacts → Click Generate Report (HTML/Excel) to document findings. |
 
---
 
## 5. Autopsy's Limitations & When to Export Files to External Tools
 
Autopsy excels at big-picture triage and visualization, but it is not a silver bullet. In deeper forensic scenarios, I should use Autopsy to locate the target files and then Extract File(s) out to specialized tools:
 
| Scenario Encountered | Autopsy's Limitation | External Tool I Pair With It |
|---|---|---|
| **Deep-diving Windows Registry Hives** | Autopsy only parses common keys (USB, Uninstall, UserAssist), easily missing deeper configuration or subtle persistence keys. | Extract NTUSER.DAT, SYSTEM, SOFTWARE, and SAM from Autopsy → Open in Registry Explorer (Eric Zimmerman) or RegRipper. |
| **Granular $MFT & $UsnJrnl Timeline Analysis** | Autopsy shows basic MACB times but struggles to filter millions of NTFS journal records ($J) under complex conditions. | Extract $MFT and $UsnJrnl:$J → Parse with MFTECmd (Zimmerman Tools) or The Sleuth Kit CLI tools (fls, icat, mactime). |
| **Analyzing Windows Event Logs (.evtx)** | Autopsy lacks deep parsers for logon events (Event ID 4624/4625), process creation (4688), or PowerShell logs (4104). | Extract C:\Windows\System32\winevt\Logs → Inspect with Event Log Explorer, EvtxECmd, Chainsaw, or Hayabusa. |
| **Deobfuscating Payloads & Steganography** | Autopsy only shows raw Hex/Strings; it cannot decode multi-layer obfuscation (Base64, XOR, AES) or extract steganographic payloads. | Extract suspicious files → Decode in CyberChef, edit/carve raw bytes in HxD, or use zsteg / steghide / binwalk / Audacity for stego challenges. |
| **RAM Memory Forensics** | Autopsy's built-in support for memory dumps (.mem, .raw) is very limited compared to dedicated frameworks. | Switch to Volatility 3 (CLI) or Volatility Workbench to extract hidden processes, network sockets, DLL injections, and dump process memory. |
 
---
 
> **KEY TAKEAWAY TO REMEMBER EVERY TIME I OPEN AUTOPSY**
>
> Never open a disk image and click blindly from top to bottom again. Always follow the structured flow: read the system's "biography" in Results > Extracted Content (OS, Users, Run Programs, Recent Documents, Web Downloads, USB) → open Timeline to isolate the anomalous time window → return to Data Sources and the File Metadata tab to verify raw bytes and timestamps at the root.
>
> Sticking to this rhythm across a few labs and CTF challenges will noticeably level up my disk forensics workflow.
 
