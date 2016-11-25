### 1. Go to the Setup page

The setup page is used to add host data to Kraken and then take screenshots using that host data.

![](http://imgur.com/3JqW81j.png) 

### 2. Add Hosts

There are three ways to do this:

#### 2a. Add addresses, address ranges, or Hostnames to scan.

Click 'Add Address' and enter a line or space delimited list of addresses or address ranges with CIDR notation. Kraken will assume addresses without CIDR are /32. To add hostnames, a line delimited list must be entered.

![](http://imgur.com/3aw3HiF.png)

No that you have added addresses and hostnames, you must scan then so that Kraken can past their information into its database. Select all of the host ranges and click 'Scan'. This will perform Nmap scan against all of the addresses and hostnames selected. Hosts that have one or more of these ports open are added to Kraken. Using this method of adding hosts to Kraken allows for Inventory tracking. 

![](http://imgur.com/PrnNVE3.png)

#### 2b. Import an Nmap XML.



#### 2c. Add specific URL Paths.

### 3. Verify data has been added to Kraken.

### 4. Take screenshots.