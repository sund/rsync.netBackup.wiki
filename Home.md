# Welcome to the rsync.netBackup wiki!

## Vision

A simple script with a config file that can backup:
* multiple local directories to multiple remote directories (assume same account).
* logging.
* email reporting fail or success.

### Types of backups
* Simple copy :: folder to folder: always push changes, if a file is deleted it is not deleted on the destination.
* Simple mirror :: If a file is deleted on source, it is deleted on destination.
* Compressed Archive to a remote folder
  * Compressed archive to a remote folder with time-stamped, rotated archives
* [auto-mysql-backup-style](http://sourceforge.net/projects/automysqlbackup/) with rotated, compressed files for:
  + daily
  + latest
  + monthly
  + weekly

## Resources

[rsync.net Mac Sync Page](http://www.rsync.net/resources/howto/mac_rsync.html)  
[ServerFault](http://serverfault.com/questions/345665/how-to-parse-and-convert-ini-file-into-bash-array-variables)