# A. Internet speed test


We must install `speedtest-cli`.

> $pip install speedtest-cli

<!-- old links
<img alt="Speedtest" src="http://drive.google.com/uc?export=view&id=18CYbroi_Y2UmD1KaGb3ljC-mz-lEiB1E" width=700 height=250/>
 -->

![speedtest](http://drive.google.com/uc?export=view&id=12CVAA8yW2I2o7jSLaKJuxRIZ6gKue_Lc) 



> $speedtest-cli --share

<!-- <img alt="Speedtest_result" src="http://drive.google.com/uc?export=view&id=1Scp1Jt3YSG38XM0JE58-HmJyHkkiAHv1" width=800 height=230> -->

![Speedtest_result](http://drive.google.com/uc?export=view&id=1Scp1Jt3YSG38XM0JE58-HmJyHkkiAHv1) 

Share the results! 🥇 

<!-- <img alt="share_results" src="http://drive.google.com/uc?export=view&id=1oVr0fJW0fA8jG1skDgwYLHTUiKtwTYHa" width=500 height=350> -->

![share_results](http://drive.google.com/uc?export=view&id=1oVr0fJW0fA8jG1skDgwYLHTUiKtwTYHa) 

# B. Hard drive

Or in our case micro SD card, but it can also be SSD, HDD, flash, the commands are the same.

## B.1.CLI

We will run the following command lines either via terminal or via ssh.

### Server throughput - _write speed_ 

> $ dd if=/dev/zero of=/tmp/test1.img bs=1G count=1 oflag=dsync

### Server latency 

> $ dd if=/dev/zero of=/tmp/test2.img bs=512 count=1000 oflag=dsync

results: 

![write_speed_latency](http://drive.google.com/uc?export=view&id=1wgs7GFQguRvJtePjk0UAYcLGB7qX7ZBW) 

<!-- ![latency](http://drive.google.com/uc?export=view&id=xxx)  -->


## B.2.Disks
We can also use the built in utility that Ubuntu offers. Search for _Disks_ ,  choose your drive (in our case SD card reader), click on the _Settings_ icon, then _Benchmark Partition..._.

Benchmark:

<!--- <img alt="benchmark" src="http://drive.google.com/uc?export=view&id=1e2pOkUEFPQk1v0x4W6vC33Lqt74rPS4G" width=500 height=350> --->

![benchmark](http://drive.google.com/uc?export=view&id=1e2pOkUEFPQk1v0x4W6vC33Lqt74rPS4G) 

Test results:

![test_results](http://drive.google.com/uc?export=view&id=1zyjGVOofdxDTazSONnL9SjW1E-0PNMo8)







