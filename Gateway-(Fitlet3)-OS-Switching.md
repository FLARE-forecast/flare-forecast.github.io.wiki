### Fitlet3 BIOS Boot info:   
- The USB SD card reader is called [USB Hard Disk] in BIOS->Boot->Fixed Boot Order Priorities   

### To switch SD cards:   
1. Remove previous SD card and insert new one   
2. Navigate to BIOS -> BOOT -> UEFI USB Hard Disk Drive BBS Priorities -> Boot Option #1    
3. If Boot Option #1 is set to disable, then change it to Ubuntu.   
4. Save and Exit, Fitlet3 should boot from this new SD card.  