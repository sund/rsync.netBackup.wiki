# Features for v1.0

* detection of system type/architecture for specific functions/features. (i.e. Mac OS X may need ```caffeinate```
* use only ssh keys; config use of specific keys.
* zip or gzip files or to archive?
* remove old backups? (mysql backup-like system)

## Example Run Logic

_(statement to check) || (if failed) Move to next line if success._

* Test config file exists and readable || Complain and exit.
* test account and network connectivity || Complain and exit.
* Run loop for each local/remote directory pair.
  * check existence and readability of local directory to backup || Complain and next or exit.
  * Check remote folders exist || Log and create if needed.
  * Backup
  * Log successful backup
* email this run's output (FAIL and WIN) if configured.
* Log cleanup and archive (if not using ```logrotated```)

