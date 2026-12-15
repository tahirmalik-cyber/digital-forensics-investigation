# Digital Forensics Investigation

## Background

I completed this individual project as part of my Digital Forensics module at Coventry University in November 2026.

The project involved examining a USB forensic image containing two embedded forensic images, identifying relevant evidence and documenting my findings.

## Tools used

- FTK Imager
- Autopsy
- Hashcat
- John the Ripper
- Kali Linux
- Registry Viewer
- PowerShell
- PhotoRec
- 7-Zip

## Investigation process

### Evidence handling

I worked with controlled and working copies of the forensic image to preserve the original evidence.

I used FTK Imager to verify the MD5 and SHA-1 hashes of the working image. I also used PowerShell to compare the SHA-256 hashes of the controlled and working image files.

Both embedded forensic images passed their MD5 verification checks.

### Evidence examination

I used Autopsy and FTK Imager to examine:

- File and folder structures
- Documents and email communications
- File metadata and timestamps
- Unallocated space
- Password-protected files
- Windows Registry artefacts

### Password recovery

Some documents were password protected. I used Hashcat and John the Ripper to recover passwords within the authorised scope of the investigation.

I checked the recovered passwords by opening the relevant documents.

### Registry and timeline analysis

I examined Windows Registry artefacts, recent document entries, shortcuts and file timestamps to investigate activity within the evidence images.

I also considered differences in time zones when interpreting timestamps.

### File analysis

I examined file signatures and compared file extensions with their actual content.

I also carried out static analysis of a Java program to understand its functionality without executing it.

## Results

- Verified the integrity of the working forensic image.
- Identified relevant documents and communications.
- Recovered passwords for protected documents.
- Examined Windows Registry and filesystem artefacts.
- Identified files with mismatched extensions and content.
- Produced a forensic report with supporting case notes.

The investigation did not establish that malicious software had been executed.

## Challenges and limitations

Not everything could be recovered or verified during the investigation.

The file carving process was interrupted, some encrypted material remained inaccessible, and Registry Viewer closed unexpectedly during examination.

I documented these limitations in my report rather than making assumptions about the evidence.

## What I learned

This project helped me understand the importance of preserving digital evidence, verifying findings and maintaining accurate investigation records.

I also learned that forensic tools can produce incomplete results and that findings should be checked before drawing conclusions.

## Reference

NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response.

## Note

This repository contains a summary of my academic project. The original evidence, recovered passwords, confidential information and assessed report are not included.
