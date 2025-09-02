## Creating Virtual Hard Disks Lab

---

## Overview

The lab consists of four tasks. The objective of the lab is to create virtual hard disks to simulate real hard disks.

## Required Tools

- Disk Management utility in Windows

> **Important:** The VHD that you create in this lab will be used in next labs as well, so remember their path, so you do not repeat these steps again.

---

## Task #1 – Creating an NTFS Virtual Hard Disk (VHD) - Evidence #1

Create a virtual hard disk as follows:

1. The VHD size is **100 MB**
2. Call the volume as follows: **Daniel_Rosenfield_Evidence_1**
<img width="1101" height="513" alt="image" src="https://github.com/user-attachments/assets/3ff0d0d9-684a-41be-a767-2183556af287" />

3. Format the VHD into an **NTFS file system**
4. Add some files to your VHD: images, documents, and PDFs
<img width="1059" height="512" alt="image" src="https://github.com/user-attachments/assets/b9b5e20a-2ecc-4d69-80da-d77abc23f9f0" />

---

## Task #2 – Detaching a VHD

1. Detach the VHD that you have created in task #1
<img width="812" height="553" alt="image" src="https://github.com/user-attachments/assets/4c92d161-8c79-4d8d-b286-e66a78fc988c" />

---

## Task #3 – Creating a Virtual Hard Disk (VHD) with two volumes - Evidence #2

Create a virtual hard disk as follows:

1. The VHD size is **200 MB** and call it **Daniel_Rosenfield_Evidence_2**
2. Initialize the disk and add a new **NTFS volume (100 MB)**. Call the volume as follows: **Daniel_Rosenfield_volume1**
3. Add a second volume with a **FAT32 file system**. Call the volume as follows: **Daniel_Rosenfield_volume2**
4. Add different files to your two volumes: images, documents, and PDFs
<img width="550" height="477" alt="image" src="https://github.com/user-attachments/assets/66936ec5-874c-44bd-ab9c-17059be59a12" />


---

## Task #4 – Attach a VHD

1. Attach the VHD that you have created in task #1
2. **Question:** How many disks are in your system?
<img width="579" height="236" alt="image" src="https://github.com/user-attachments/assets/e4c45a7c-373c-4505-8564-db126fa9c344" />

3. Detach the two VHDs that you have created

---

## Task #5 – Reflect what you have learned in this lab

I dont yet fully understand the purposes of a virtual hard disk, but i can see how in an investigation or IR event, a read only vhd could be used as a safeguard against further spreading of malware/ for chain of custody purposes.