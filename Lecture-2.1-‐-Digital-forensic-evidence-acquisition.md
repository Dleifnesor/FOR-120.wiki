# The lifecycle of an investigation

Evidence Identification --> Evidence acquisition --> Evidence Examination --> Evidence Analysis --> Documentation --> Evidence Presentation

The most important step in digital forensics: NO MISTAKES ALLOWED

Looking through a computer (looking through the files) or booting it up will destroy evidence

## Acquisition

No matter the type of data, you should always keep in mind that digital evidence is ephemeral and fragile

Methodology should be focused on a procedure that preserves the integrity of the data during the acquisition process

Things to consider

* Order of volatility
* Imaging methods
* Forensic image file formats
* Capabilities of the imaging tools
* Continuity
* Write blockers
* Image validation
* Most importantly: DOCUMENTATION

### Most volatile media

Arp cache, routing tables, memory kernel, statistics, process table

### Less volatile

Monitoring data, remote logs, disks


## Importance of images

During an investigation, we cannot perform tasks on the original evidence, images must be created in order to examine a copy of the evidence


Due to the importance of metadata, and other forensic info, images of drives must be captured for redundancies sake

imaging a drive will capture a bit by bit copy of the drive, including actual files, data in slack space, swap files, and unallocated spaces.

Always create multiple copies of images!!

and use 2 different tools for image acquisition

***

## Chain of custody

Evidence must be accounted for at all times, this includes cataloging, documenting who had what, when, the date and time of the acquisition, and validation of the data inside the image.

## Validation

Files and images are validated using Hashing which uses an algorithm to make a "fingerprint" of a file, so changing any data of that file (excluding some metadata) will completely change the expected output of the file

## Acquisition methods

### Physical Acquisiton

The physical image (dd) is the entire hard drive, including unused space (spaces with all 0's or 1's) hence a 1tb drives image will be 1tb, this is the most common in digital forensics

### Logical acquisition

uses a logical partition of the hard drive (a pre partitioned section of a hard drive)

This is very useful in case you are interested in only a certain section of info stored in a drive

## Live and static acquisition

if the target machine is powered on and running, the acquisition is called a live acquisition, this captures memory, unencrypted data, passwords, and open network connections

during live captures, it is difficult to avoid contamination, since the tools and commands you will use will change the time and date of the file access, use DLLs or shared libraries

Static acquisition, is when a target machine is powered off, in such cases you could remove the hard drive and commedt it to a hardware write blocker or boot it into a live forensic OS.

the write blocker will prevent the modification of hard drive data.

***

## Local vs remote acquisition

local acquisition is when you have physical access to the investigated system,

Remote acquisition is when a client app or remote access to a computer is employed to access files and images.

