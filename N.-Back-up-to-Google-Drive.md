## A. Necessity or mandatory?

* You might ask why do we need a back-up?

* Well the answer is pretty simple, we are running everything from a SD card which can very easily break or get corrupted so you will lose everything you've configured or have worked on.

The second answer: it's the safe thing to do, everybody backs-up because nobody wants to start from scratch.

* You might ask: why Google Drive?

* Well, they paid me for it.. I'm kidding, of course they did not pay me to advertise the well known cloud storage system. I chose Drive because it was handy, it's definitely safer than backing up to a physical drive, I've spent a lot of man hours working on the raspberry on different projects and it's simply the smart and sensible thing to do. Even though I have more than the 15Gb free storage from Google, this is another reason why to choose their solution. 

When restoring you also have the option to choose: Amazon S3, Google Cloud Storage, OpenStack Swift, Rackspace Cloud Files, Network Server or even a Local Folder. So, there are many options to chose from, but I'm going to talk only about one.

## B. Link to your Google Drive account

This is as simple as logging in, no really, i'm not kidding, we have to log into our Google account.

    1. Open _Settings_

    2. Go to _Online Accounts_

![online_account](http://drive.google.com/uc?export=view&id=12oftGRMRXwJtYvZ3T-KRFOYWm1hnzKN2)

    3. Select _Google_

![online_account_mail](http://drive.google.com/uc?export=view&id=193_AM5RkX7tXxsmrI0ihS_m83ugfA4iN)


    4. Fill in your username your password, approve through the email app/or phone if you have it activated
    
    5. See email address (_it works!_)

    6. Configuration (click on your email)

![online_account_settings](http://drive.google.com/uc?export=view&id=1R2Z5mmSYrKVJQax2IHwcGleDmU2SBP0y)


## C. Install PyDrive

    $ pip install PyDrive

Check out the [project](https://pypi.org/project/PyDrive/).


## D. Configure and schedule Backup Tool

    1. Search for "Backups"
![backups](http://drive.google.com/uc?export=view&id=1_UH31W49JvNb9nbxAt89r5QHNLtLN9pW)

    2. From the Menu go to "Folders to save"

      _Home_ is default, but if you want different, please feel free to do so by removing (-) and adding (+)

![backup_folders_to_save](http://drive.google.com/uc?export=view&id=1IrIxckaOy_AspknQSfDKool_HsOCNnF2)

    3. Storage. Choose "Google Drive".

![backup_storage_location](http://drive.google.com/uc?export=view&id=1jQG5YUkHdx7s2yURhiiJzcp0833-vnQC)


    4. Scheduling. I chose "Day" and "At least a year".

![backup_scheduling](http://drive.google.com/uc?export=view&id=1H6TmxUxAzqyAreohkn7NHgx70r-SdbLQ)


***

                                                **Congrats, you're done!**

***

## **Conclusion**

We have learned why backing up is important.

We have also learned how to backup our Raspberry Pi to Google Drive in daily automatic jobs.

If you hit a problem or have feedback (which is highly welcomed) please feel free to get in touch, more details in the footer.

