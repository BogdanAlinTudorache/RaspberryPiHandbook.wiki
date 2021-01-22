This chapter will be a short one, but highly important because it saves us a lot of time⏳, not having to always insert your password when SSH-ing to your Raspberry Pi🥧.

* But is it secure?
* Yes, it's a [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) encryption.


* How are you going to do this?

* Simple, we will generate an public key, that our raspberry will know and will use to authenticate our connection. The authentication key must be appended to remove hosts `~/.ssh/authorized_key` file.

We have to keep in mind that we will `ssh` from local-host (in this case my Macbook) to remote-host (Raspberry Pi 4).

1. Generate a public key on local-host

I already have a public key, I checked this by moving to `.ssh` directory and running `ls -la`.
The .ssh file is located in your user directory : `/home/username/.ssh`.


![ssh_folder](http://drive.google.com/uc?export=view&id=1g8bMx0Z420MHlejUDtqdHy4HF1sXxMt5)


