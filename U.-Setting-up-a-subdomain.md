This chapter is not long delayed although it comes after a **huge** break, as all my other chapters, it comes from a need - the need for **education** and difficulty in finding the right resources online.

Funny enough this is also very simple if you know the right steps.

**Prerequisites:**

* ubuntu server

* apache2 webserver

* godaddy account for the dns

## A. What we want to achieve

We want to create a subdomain that points to a subdirectory of our webserver.
We do not want to create a subdomain that points to a different IP, but if we wanted that we would have changed only the DNS settings.

## B. Modifying the apache2 config

1. We will create the subdomain directory first.

Go to `/var/www/html` and create a subdirectory : `mkdir education`

2. a. We will modify the config file: `/etc/apache2/sites-enabled/000-domain.io.conf` 

!! please be very careful when changing the settings. I suggest also creating a backup file

2. b. Backup old file

`cp /etc/apache2/sites-enabled/000-domain.io.conf /etc/apache2/sites-enabled/000-domain_BK.conf`

2. c. Update config by adding the subdomain first `vi /etc/apache2/sites-enabled/000-domain.io.conf` as per below:

```
<VirtualHost *:80>
    ServerName edu.berrynews.org
    DocumentRoot /var/www/html/edu
    <Directory /var/www/html/edu>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride all
        Order allow,deny
        allow from all
        Require all granted
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/error.edu.log
    CustomLog ${APACHE_LOG_DIR}/access.edu.log combined
</VirtualHost>


<VirtualHost *:80>
    ServerName berrynews.org
    DocumentRoot /var/www/html/
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

```
3. Copy the [index.html](https://github.com/BogdanAlinTudorache/RaspberryPiHandbook/blob/main/index.html) file into the `edu/` directory


4. Restart apache2

    `sudo systemctl restart apache2`

Server side config is done. Now moving to GoDaddy config.

## C. Subdomain in GoDaddy

I always have problems navigating into their website and it takes me at least 15 minutes to figure out where I made the changes; so this is me writing everything down.
 

1. Log into GoDaddy 
   In the top right corner, click on the dropdown arrow and choose "My Products"

![Screenshot2022_04_12_175356](https://user-images.githubusercontent.com/49557352/163003582-e5d90553-81b7-485e-889f-2455b5e2fd1d.jpg)



2. Manage DNS
    In your product page, click on the 3 dots for the product you want to add the subdomain

![image](https://user-images.githubusercontent.com/49557352/163003086-1f3bdd7d-4b66-40db-8a71-f4d99a8c93fc.png)


3. Add the subdomain

    Click on ADD;
``` Type: CNAME
    Name: edu (_exact name as subdirectory config_)
    Value: berrynews.org (_exact name of your domain_)

```

![image](https://user-images.githubusercontent.com/49557352/163004124-d58e60d8-acb8-49b0-8b6d-01c8ccf6cfcc.png)

Now all that's left is to wait, they say at most 48H to fully replicate (believe them!)


 ***

                                                **Congrats, you're done!**

***

## **Conclusion**

We have learned how to set up a subdomain that is pointing to the same IP as the original domain's IP.

We have also learned that this must be done in apache as well as in your DNS provider's page, and we must restart apache, always!

If you hit a problem or have feedback (which is highly welcomed) please feel free to get in touch, more details in the footer.




