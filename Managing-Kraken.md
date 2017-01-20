![](http://imgur.com/7yjz9t0.png)

During installation, shell script named Kraken.sh is copied to /usr/bin. I refer to this as the _Kraken utility_ going forward. The Kraken utility is used to perform several administrative tasks:

- Start, stop, and restart Kraken services
- Add new users
- Backup and restore Kraken data
- Update Kraken
- Change the number of Celery workers

****

## Start, Stop, Restart

![](http://imgur.com/5D0zIyp.png)

There are 3 services that Kraken uses: Apache, Celeryd, and RabbitMQ. You can start, stop, or restart all of these with a single command using the Kraken utility.

****

## Adding Users

![](http://imgur.com/efsxg3f.png)

Add an admin user to Kraken with the Kraken utility. This is useful if you find yourself without a user to log into Kraken with for one reason or another. User management can also be performed at Django administration page if you already have a user account:

     http://localhost:8000/admin/

![](http://imgur.com/EVrvmE4.png)

****

## Backup and Restore

Backing up and restoring Kraken data is simple with the Kraken utility. Backup functionality drops a KrakenBackup.zip to the current working directory. It contains all of the screens taken and the Kraken SQLite3 file.

![](http://imgur.com/aGuN9dt.png)

To restore, provide the absolute path to the backup zip file created above. The zip file will be extracted to /tmp then the screenshots and database file will be moved to their respective locations in /opt/Kraken. 

![](http://imgur.com/AuTF7x6.png)

****

## Update

Update performs the following:

1. Backup Kraken
2. Git clone the latest Kraken repo to /tmp
3. Recursively delete /opt/Kraken
4. Move /tmp/Kraken/Kraken to /opt/
5. Restore Kraken data
6. Delete all files created in /tmp/ and the Kraken backup file
7. Restart Kraken

![](http://imgur.com/372K6gJ.png)

## Change the number of Celery workers

![](http://imgur.com/Qcs556H.png)

Concurrency, or the number of concurrent Celery workers, is currently set to 5 on line 24 of /etc/default/celeryd. Change this to the desired number of Celery workers. Best practice is to limit the number to two workers per processor core. In my Debian VM, I allot two cores, which means 4 workers, plus a worker to track progress on intensive tasks. Once finished, restart Kraken.