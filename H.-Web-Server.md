# Apache 

Can serve [HTML](https://en.wikipedia.org/wiki/HTML#:~:text=Hypertext%20Markup%20Language%20(HTML)%20is,scripting%20languages%20such%20as%20JavaScript.) files over [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) and also over [HTTPS](https://en.wikipedia.org/wiki/HTTPS) protocols. With additional modules such as [PHP](https://en.wikipedia.org/wiki/PHP) it can also server dynamic content.
Apache is one of the most popular web servers available for Raspberry PI, alternatively we can use Nginx web server, but for this exercise we will stick to LAMP framework.

### # But wait?! What is this LAMP?

Funny enough, you've been already using it and we already installed 75% of it.

    L - Linux

    A - Apache

    M - MySQL/MariaDB

    P - Python/PHP/Perl

Citing [Wikipedia](https://en.wikipedia.org/wiki/LAMP_(software_bundle)):

"_LAMP (Linux, Apache, MySQL, PHP/Perl/Python) is a very common example of a **web service stack**, named as an acronym of the names of its original four open-source components: the Linux operating system, the Apache HTTP Server, the MySQL relational database management system (RDBMS), and the PHP programming language. The LAMP components are largely interchangeable and not limited to the original selection. As a solution stack, LAMP is suitable for building dynamic web sites and web applications._"

## A. Installing Apache

Luckily, we already did this [here](https://github.com/BogdanAlinTudorache/RaspberryPiHandbook/wiki/G.-Install-phpMyAdmin). So we can skip this step.

### Proof:

Open a terminal and type: 

    `$ hostname -i`

Now take that ip (192.168.x.x) , in my case 192.168.1.31 and paste it in any browser. 

* What do you see?

* I think we're both going to be greeted with the same page and message: **It works!**

Sure it does, we're smart like that 🚀🔥.

[Apache_proof](http://drive.google.com/uc?export=view&id=19OWzRH4eMxjvYXiDXRT3I1bjvpHR6t-a)




## B. 