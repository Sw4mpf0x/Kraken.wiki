### 1. Go to the Setup page

The setup page is used to add host data to Kraken and then take screenshots using that host data.

![](http://imgur.com/3JqW81j.png) 

### 2. Add Hosts

There are three ways to do this:

#### 2a. Add addresses, address ranges, or Hostnames to scan.

Click 'Add Address' and enter a line or space delimited list of addresses or address ranges with CIDR notation. Kraken will assume addresses without CIDR are /32. To add hostnames, a line delimited list must be entered.

![](http://imgur.com/3aw3HiF.png)

Now that you have added addresses and hostnames, you must scan then so that Kraken can past their information into its database. Select all of the host ranges and click 'Start Scan'. This will perform Nmap scan against all of the addresses and hostnames selected. Hosts that have one or more of these ports open are added to Kraken. Using this method of adding hosts to Kraken allows for Inventory tracking. Progress will be tracked above the 'Start Scan' button.

![](http://imgur.com/Vuc1DIb.png)

#### 2b. Import an Nmap XML.

Browse to and select the Nmap XML you want to import. Kraken will iterate through the XML looking for hosts that are up and hosting one or more known HTTP tcp ports. These are added to the Kraken database for screenshotting.

![](http://imgur.com/tQhVzfb.png)

#### 2c. Add specific URL Paths.

Enter a line delimited list of URL paths that you would like to screenshot. A host record is added for each, if not present. Otherwise, it is added to an existing host.

![](http://imgur.com/tqxQBpP.png)



### 3. Verify data has been added to Kraken.

Visit the 'Web Interfaces' page to confirm that hosts have been added by one or more of the methods above. As you can see, screenshots are not yet taken. We are just making sure the data is present.

![](http://imgur.com/OUShvn5.png)

### 4. Take screenshots.

Once the hosts are added, it is time to screenshot! Click 'Take Screenshots' to begin. Progress is tracked as with the scanning functionality as a percentage. The 'Overwrite Current Screenshots' checkbox lets you retake all screenshots if they have already been taken. All tasks in Kraken are multi-threaded using Celery workers. By default, five Celery workers are standing by at all times. Despite this, it can take a while to screenshot when thousands of interfaces are queued.

![](http://imgur.com/C1pNfII.png)

Once complete, the 'Web Interfaces' page will be full of thumbnails to explore.

![](http://imgur.com/3AfqLth.png)