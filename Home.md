# Welcome to the rsync.netBackup wiki!

## Vision

A simple script with a config file that can backup:
* multiple local directories to multiple remote directories (assume same account).
* logging.
* email reporting fail or success.

### Types of backups
* Simple copy :: 1:1 mirror; folder to folder: always push changes, if a file is deleted it is not deleted on the destination. See [Rsync Help](http://www.rsync.net/resources/howto/unix.html) about .zfs snapshots. You may not need to use any of the other methods.
* Simple mirror :: If a file is deleted on source, it is deleted on destination.
* Compressed Archive (optionally use encryption) to a remote folder :: A source folder is compressed and copied to the destination with a time stamp. IE: foldername-2:30_12-2-2015.tgz
* Compressed archive (optionally use encryption) to a remote folder with time-stamped, rotated archives :: IE: foldername-2:30_12-2-2015.tgz, foldername-2:30_12-1-2015.tgz
* [auto-mysql-backup-style](http://sourceforge.net/projects/automysqlbackup/) with rotated, compressed files for:
  + daily
  + latest
  + monthly
  + weekly

## Resources

[rsync.net Mac Sync Page](http://www.rsync.net/resources/howto/mac_rsync.html)  
[ServerFault](http://serverfault.com/questions/345665/how-to-parse-and-convert-ini-file-into-bash-array-variables)