# A. Internet speed test


We must install `speedtest-cli`.

> $pip install speedtest-cli

<!-- old links
<img alt="Speedtest" src="http://drive.google.com/uc?export=view&id=18CYbroi_Y2UmD1KaGb3ljC-mz-lEiB1E" width=700 height=250/>
 -->

![speedtest](http://drive.google.com/uc?export=view&id=18CYbroi_Y2UmD1KaGb3ljC-mz-lEiB1E) 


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


## B.2. Storage Drive
We can also use the built in utility that Ubuntu offers. Search for _Disks_ ,  choose your drive (in our case SD card reader), click on the _Settings_ icon, then _Benchmark Partition..._.

Benchmark:

<!--- <img alt="benchmark" src="http://drive.google.com/uc?export=view&id=1e2pOkUEFPQk1v0x4W6vC33Lqt74rPS4G" width=500 height=350> --->

![benchmark](http://drive.google.com/uc?export=view&id=1e2pOkUEFPQk1v0x4W6vC33Lqt74rPS4G) 

Test results:

![test_results](http://drive.google.com/uc?export=view&id=1zyjGVOofdxDTazSONnL9SjW1E-0PNMo8)


# C. CPU

This can be done in two ways, either by benchmark or by stress test.

We will be using 7-Zip which is a file compression tool that can do extreme levels of compression on files and store them in a reduced size 7z archive format. 7-Zip comes with a built-in option to run LZMA compression benchmarks for measuring CPU performance.

Installing 7-Zip:

> $ sudo apt install p7zip-full

To run a single thread benchmark test:

> $ 7z b -mmt1

Results: 

![single_thread_cpu_benchmark](http://drive.google.com/uc?export=view&id=16ssb5shBftzoei-_Gv76-c6l25R-FV_u)


Multi-threaded benchmarking can be run by using the following command:

> $ 7z b

Results:

![multi_thread_cpu_benchmark](http://drive.google.com/uc?export=view&id=1cve6LRLehernSW4FEYheovc8JZTbajww)


These results are in million instructions per second (MIPS). And you can compare them with the results of other CPU models on the [7-Zip](https://www.7-cpu.com/) official page.




