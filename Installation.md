### 1. Clone Git Repo.

Note: Don't clone into /opt, this will break the install.

          # git clone https://github.com/Sw4mpf0x/Kraken.git

### 2. Make setup.sh executable and run it.

         # cd Kraken
         # chmod 755 setup.sh
         # ./setup.sh

### 3. Files will be shuffled. Django and dependancies will be installed.

Kraken will be installed at /opt/Kraken and ran in a Python virtual environment. Apache is used as the web server. Nmap is used for scanning. Both will be installed if they aren't already.

### 4. Select a TCP port to host Kraken on. Default is 8000.

During the setup, you will be prompted to enter a TCP port to host Kraken on. Default is port 8000.

![](http://imgur.com/jHQVzOk.png)

### 5. Log in

Open a web browser, enter the appropriate host and port, and log into Kraken with: 

       username: admin
       password: 2wsxXSW@

![](http://imgur.com/sudkvBU.png)

### 6. You are presented with the home screen.

The home screen has quick-start steps and detailed instructions on how to continue.

![](http://imgur.com/2RQrDKR.png)