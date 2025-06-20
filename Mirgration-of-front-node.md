### Crontab 
```sh
@reboot sleep 30 && /usr/bin/rclone mount --read-only s3flare: ~/s3flare-directory
00 06 15 * * ~/applications/github-backup/head-backup/github-head-backup.sh
00 06 01 * * ~/applications/github-backup/full-backup/github-full-backup.sh
```

## applications

### github-back
```sh
ubuntu@js2-front:~/applications/github-backup/head-backup$ ll
total 22968
drwxr-xr-x 16 ubuntu ubuntu     4096 Jun 15 06:05 ./
drwxrwxr-x  4 ubuntu ubuntu     4096 Aug  4  2022 ../
drwxrwxr-x 46 ubuntu ubuntu     4096 Jan 15 06:02 01152025-head/
drwxrwxr-x 47 ubuntu ubuntu     4096 Feb 15 06:02 02152025-head/
drwxrwxr-x 26 ubuntu ubuntu     4096 Mar 15 06:02 03152025-head/
drwxrwxr-x 44 ubuntu ubuntu     4096 Mar 28  2024 03282024-head/
drwxrwxr-x 48 ubuntu ubuntu     4096 Apr 15 06:02 04152025-head/
drwxrwxr-x 48 ubuntu ubuntu     4096 May 15 06:02 05152025-head/
drwxrwxr-x 50 ubuntu ubuntu     4096 Jun  1 07:12 06012025-full/
drwxrwxr-x 51 ubuntu ubuntu     4096 Jun 15 06:03 06152025-head/
drwxrwxr-x 45 ubuntu ubuntu     4096 Aug 15  2024 08152024-head/
drwxrwxr-x 45 ubuntu ubuntu     4096 Sep 15  2024 09152024-head/
drwxrwxr-x 46 ubuntu ubuntu     4096 Oct 15  2024 10152024-head/
drwxrwxr-x 46 ubuntu ubuntu     4096 Nov 15  2024 11152024-head/
drwxrwxr-x 46 ubuntu ubuntu     4096 Dec 15  2024 12152024-head/
-rwxrwxr-x  1 ubuntu ubuntu     1241 Jul 29  2022 aws.log*
-rw-rw-r--  1 ubuntu ubuntu 23428098 Jun 15 06:05 github-head-backup.log
-rwxrwxr-x  1 ubuntu ubuntu      906 Mar 28  2024 github-head-backup.sh* <---- transfer this
drwx------  2 ubuntu ubuntu    16384 Aug  3  2022 lost+found/
```

```sh
ubuntu@js2-front:~/applications/github-backup/full-backup$ ll
total 88
drwxrwxr-x  4 ubuntu ubuntu  4096 Jun  1 07:13 ./
drwxrwxr-x  4 ubuntu ubuntu  4096 Aug  4  2022 ../
drwxrwxr-x 48 ubuntu ubuntu  4096 Apr  1 08:33 04012025-full/
-rw-rw-r--  1 ubuntu ubuntu 49769 Jun  1 07:12 github-full-backup.log
-rwxrwxr-x  1 ubuntu ubuntu   694 Aug  4  2022 github-full-backup.sh* <--- transfer this one
drwx------  2 ubuntu ubuntu    16384 Aug  3  2022 lost+found/
```