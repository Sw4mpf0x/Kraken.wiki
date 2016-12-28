![](http://imgur.com/7yjz9t0.png)

During installation, shell script named Kraken.sh is copied to /usr/bin. I refer to this as the _Kraken utility_ going forward. The Kraken utility is used to perform several administrative tasks:

- Start, stop, and restart Kraken services
- Add new users
- Backup and restore Kraken data
- Update Kraken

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

![](http://imgur.com/aGuN9dt.png)

![](http://imgur.com/AuTF7x6.png)

****

## Update

![](http://imgur.com/372K6gJ.png)