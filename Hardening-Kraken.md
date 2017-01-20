For more detailed security information on Django, see their [security documentation](https://docs.djangoproject.com/en/1.10/topics/security/).

## HTTPS

## Enable Security Headers

![](http://imgur.com/r9HjDZ4.png)

Uncomment lines 30-34 of the /opt/Kraken/Kraken/settings.py. These settings make the application more secure when SSL/TLS is enable. Below are the configuration changes that these settings make:

* Redirect requests on port 80 to 443
* Enable the Secure flag on session tokens
* Issue CSRF tokens
* Enables HTTP Strict Transport Security

## Turn Off Verbose Errors
![](http://imgur.com/r9HjDZ4.png)

Verbose error messages are informative during development or while debugging the app while in the field as a tester, but should be disabled if ran on a production server as a fixed asset. Change the DEBUG variable on line 23 to False in /opt/Kraken/Kraken/settings.py to disable verbose error messages.

