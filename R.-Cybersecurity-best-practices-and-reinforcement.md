**Disclaimer! Article is work in under "construction". Please bear with me as I gather my thoughts on paper.**

## A. Web server best practices

In the previous chapter we discussed about the perils of the world wide web as discovered on my very own web server, now we will extend that chapter with what are the best practices to stay safe and how to reinforce them.

In the noon of this pandemic and of ever present lockdowns, cybersecurity risks discoveries and attacks have risen, people are staying more indoors and hackers are too, definitely thriving and getting ever more creative in terms of automations, penetration method attacks and code complexity, nobody is safe and at the increasing rate of technology development I do foresee a slowdown in these maleficent/malevolent/ill intentions. 

Just to get an idea oh how bad things are and why cybersecurity is a mission critical and detrimental business I recommend that you read this [report](https://www.varonis.com/blog/cybersecurity-statistics/) on 2020 statistics.

The most shocking one I found was this comment from the FBi: "Since the pandemic began, the FBI reported a 300% increase in reported cybercrimes."

But enough with the chit chat, let's get down to business!

After my extensive research I've reached the conclusion that the bare minimum necessities with the least resource consumption are : a firewall, an antivirus and intrusion prevention software, this is besides strong passwords and user configurations with restricted access (which I had implemented from the beginning).

## C. Firewall 

* What is a firewall?

* [Cisco](https://www.cisco.com/c/en/us/products/security/firewalls/what-is-a-firewall.html): A firewall is a network security device that monitors incoming and outgoing network traffic and decides whether to allow or block specific traffic based on a defined set of security rules. Firewalls have been a first line of defense in network security for over 25 years. 

    They establish a barrier between secured and controlled internal networks that can be trusted and untrusted outside networks, such as the Internet. 

    A firewall can be hardware, software, or both.

I'm not going to go into details as there are tons of articles online regarding what firewalls are and how they can help you, what I am going to mention is the fact that you _can also use firewalls to restrict access only for certain IPs, routes or people,_ and that is exactly what I did.

![firewall_diagram](http://drive.google.com/uc?export=view&id=1Vb6WqvNpOFJWQGKTVzdVkYCQjDLOcyO5) 

[Image source](https://opensource.com/article/18/9/linux-iptables-firewalld)

### Uncomplicated firewall UFW
 
UFW, is a front-end to iptables. Its main goal is to make managing your firewall drop-dead simple and to provide an easy-to-use interface. It’s well-supported and popular in the Linux community—even installed by default in a lot of distros. As such, it’s a great way to get started securing your server.


**a. Installing UFW**

    $ sudo apt-get install ufw

**b. Enable UFW**

    $ sudo ufw enable

**c. Check status**

    $ sudo ufw status

**d. Adding rules**

I only want to add rules that allow traffic from Apache and from my internal ip address.

    $ sudo ufw allow 'Apache'

    $ sudo ufw allow from 192.168.1.21 to any port 22 proto tcp

**e. Verifying your configuration**

```
$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
Apache                     ALLOW       Anywhere                  
Anywhere                   ALLOW       192.168.1.21              
22/tcp                     ALLOW       192.168.1.21              
Apache (v6)                ALLOW       Anywhere (v6)  
```

**Additional resources**

[Quick and dirty from Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server)

[More commands](https://www.linode.com/docs/guides/configure-firewall-with-ufw/)













***

                                                **Congrats, you're done!**

***

## **Conclusion**

We have learned about the bare minimum security reinforcements that you can have on your webserver.
We have also learned about antiviruses, firewalls and intrusion prevention software
Finally, for each subchapter we went over the installation and configuration steps.

If you hit a problem or have feedback (which is highly welcomed) please feel free to get in touch, more details in the footer.