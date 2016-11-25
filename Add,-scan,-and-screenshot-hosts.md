### 1. Go to the Setup page

The setup page is used to add host data to Kraken and then take screenshots using that host data.

![](http://imgur.com/3JqW81j.png) 

### 2. Add Hosts

There are three ways to do this:

#### 2a. Add addresses, address ranges, or Hostnames to scan.

Click 'Add Address' and enter a line or space delimited list of addresses or address ranges with CIDR notation. Kraken will assume addresses without CIDR are /32. To add hostnames, a line delimited list must be entered.

![](http://imgur.com/3aw3HiF.png)

No that you have added addresses and hostnames, you must scan then so that Kraken can past their information into its database. Select all of the host ranges and click 'Scan'. This will perform Nmap scans against all of the addresses and hostnames selected using the following switches:

       nmap -sV -oX, /opt/Kraken/tmp/nmap.xml -p80,280,443,591,593,981,1311,2031,2480,3181,4444,4445,4567,4711,4712,5104,5280,7000,7001,7002,8000,8008,8011,8012,8013,8014,8042,8069,8080,8081,8243,8280,8281,8443,8531,8887,8888,9080,9443,11371,12443,16080,18091,18092

#### 2b. Import an Nmap XML.

#### 2c. Add specific URL Paths.

### 3. Take screenshots.