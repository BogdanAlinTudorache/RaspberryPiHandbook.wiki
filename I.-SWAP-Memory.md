Swap is a space on a disk that is used when the amount of physical RAM memory is full. When a Linux system runs out of RAM, inactive pages are moved from the RAM to the swap space.

Swap space can take the form of either a dedicated swap partition or a swap file. In most cases, when running Linux on a virtual machine, a swap partition is not present, so the only option is to create a swap file.

# A.Add a Swap file

1. Create a file that will be used for swap:

    `$ sudo fallocate -l 2G /swapfile`

2. Only root user can be able to write and read the swap file. So we must set the permissions as such:

    `$ sudo chmod 600 /swapfile`

3. Use the mkswap utility to set up the file as Linux swap area:

    `$ sudo mkswap /swapfile`

    To make the change permanent open the /etc/fstab file and append the following line:

    `$ vi /etc/fstab`

> /swapfile swap swap defaults 0 0

4. Reboot for changes to take into effect

    `$ sudo reboot`

5. Check that the swap is active after logging in

    `$ sudo free -h`

Results:

![Swap_on_free_h](http://drive.google.com/uc?export=view&id=1__sb4fAbfHN4bhr1MDJigamWZrXRS7Zi) 




***

                                                **Congrats, you're done!**

***
 

# B.Adjust swappiness value

Swappiness is a Linux kernel property that defines how often the system will use the swap space. Swappiness can have a value between 0 and 100.

A _low_ value will make the kernel to try to avoid swapping whenever possible, while a _higher_ value will make the kernel to use the swap space more aggressively.

The **default** swappiness value is **60**. 

1. You can check the current swappiness value by typing the following command:

    `$ cat /proc/sys/vm/swappiness`

2. While for Linux systems that is acceptable, if we want to turn our raspberry pi into a _Web Server_ we need to set a lower value.

    `$ sysctl vm.swappiness=10`

3. To make this parameter persistent across reboots append the following line to the end of the _/etc/sysctl.conf_ file : vm.swappiness=10


![Swapiness](https://doc-0o-9g-docs.googleusercontent.com/docs/securesc/pkgpkck5lr6udlh1j8mva7tj5m3lr9lu/si6cnm007nm4i6jagn2cojh4nktj1ai7/1674816450000/10779032512206132577/10779032512206132577/1f-79V8YT-7wXliMxEwJluBZWBKw27uqw?e=view&ax=AB85Z1BGTp4r5iOX3EqhAcJ0Yql-HIjit9f9KhnG0JoqF3tscDjl3HWWQBrXbQmeSWinHBw1KbPU12GCrsoaDMSPOM3qktYRL7kxgec98CJH5sIQ0s-JTMXy4vTqrw7spluQfqP9eIurNpQx62n9PIBprD5KD636zqqNEgcMjgTOlSUv_ZbvAEgTQdTb5FhFz1IoBTDl2c6VYMfYBB-Y6VdY4jPOXW9orNteLPXQ6rcduINjGUtypLMaasxd_Gc-dGcXmAexDbPxtatrbh6Lrzz_UGIM59uMLIrk0dbzNmbyR55kGA2adGGedYYOtMUGiH94kAslyVv0Slt_R8-ilC0PQhxkO7N4GUUFt_SGN1k--qf8RQ4WMWn-oaoVcgNtZSEoQUKPXzrEp_qtwa-NDZnkS16AzaZ3g4QIOHG1EduJvleMMg8HGGmsoD30-46XfXcrzm6rvlrJFpjjQVKy3od2sC4syovaWmwmPNaUAeTQKNmU2K8kXLYsh99dNM4Wa0COvwYhb70wQmua7Y0TQHyhRZpxkPMclm0V9cxBSnDAZRjvMEgysWpsKsUNRMQAmU93ux8KywuhNN-cSWN-fB8vZnDWKxk5IXJjK6ARGMEw3Q-VpRYk_ihUW9feFZmMwzZIyrokxWKdNW99hq4QxnS04OBa6lnynMfpr8C405BgQZgu50P6oetMe-El2dKBUPL6AtFMMgkbos6N_6nhIv8k0ckdBwUTZ2MpXd0PDlm3tALg2Qk0XKqwkOVZf0KsYlRoUFZkIb1EuyVodXIXQYgouF1R2vfbsyaA9JRvk-XB2vmLQ5IHaE0xvNXeJfVNvt3dKIpD4bDW4_npFBg0co2DZ85exOfTureGc1_9O88JbIAiWHmmITiAOSVkoUX3oLI&uuid=c3af1580-55ae-4247-af50-511165039227&authuser=0&nonce=at57vihktrmdu&user=10779032512206132577&hash=b852r5vb9tutsn59eiaip4mr6kg2ppk8) 

4. Reboot for changes to take into effect

    `$ sudo reboot`

# C. Remove Swap file

1. First we have to deactivate the swap by typing:

    `$ sudo swapoff -v /swapfile`

2. Remove the swap entry `/swapfile swap swap defaults 0 0` from the `/etc/fstab` file.

3. Last but not least, delete the actual swap file with the **rm** command:

    `$ sudo rm -rf /swapfile`


## **Conclusion**
We have learned how to create a swap file and activate and configure swap space on your Linux system.

If you hit a problem or have feedback (which is highly welcomed) please feel free to get in touch, more details in the footer.

