The rcat utility generates a multi-volume tar archive and uploads each volume to cloud storage via rclone. The entire process is automated, and therefore is perfectly suitable for a cronjob or as part of any scheduled backup routine.

Since each volume is only retained for the duration of the file transfer, it greatly streamlines the process of backing up and restoring large amounts of data (like an entire filesystem) when free hard drive space would otherwise be insufficient.

While there are a couple third-party tools with functionality similar to rcat, they are coded in Python and are much more sophisticated by comparison:

* https://github.com/eborisch/rpipe
* https://github.com/lbakyl/rClone_chunking

I prefer the simplest possible implementation when it comes to backing up important data, particularly since customization might be necessary. Hence, I decided a shell script in combination with the multi-volume feature of tar was best suited for this purpose.

### Repository:

https://bitbucket.org/sorcerykid/rcat

### Dependencies:

Rclone can be downloaded from https://rclone.org/downloads/

### Installation Instructions:

1. Unzip the archive into your home directory.
2. Rename the rcat-master directory to "rcat".
3. Edit the CACHE_PATH setting in "backup.csh" accordingly.
4. Edit the CACHE_PATH setting in "restore.csh" accordingly.

### Source Code License:

The MIT License