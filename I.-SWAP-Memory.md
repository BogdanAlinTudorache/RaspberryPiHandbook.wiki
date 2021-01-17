Swap is a space on a disk that is used when the amount of physical RAM memory is full. When a Linux system runs out of RAM, inactive pages are moved from the RAM to the swap space.

Swap space can take the form of either a dedicated swap partition or a swap file. In most cases, when running Linux on a virtual machine, a swap partition is not present, so the only option is to create a swap file.

# A.How to add a Swap file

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

    $ sudo free -h 

Results:

![Neofetch](http://drive.google.com/uc?export=view&id=1__sb4fAbfHN4bhr1MDJigamWZrXRS7Zi) 




***

                                                **Congrats, you're done!**

***
 

