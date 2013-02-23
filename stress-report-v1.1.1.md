# ========

# On Windows:  
=========
Windows7, CPU I3-3550, MEM 8G 1600, Disk 1T 7200  


## 单条日志内容长度100字节, , 3条线程进行模拟频繁打日志.
ovg:   
   log count: 112956 n/s, data bytes: 17539 KB/s, waiting queue: 2200, CPU: 6%

## 单条日志内容长度1024字节, 3条线程进行模拟频繁打日志.
ovg:   
   log count: 26853 n/s, data bytes: 28400 KB/s, waiting queue: 931, CPU: 8%



# On virtual machine Linux  
=========
CentOS 6.3 in VMWare 8.0.
## 单条日志内容长度26字节, 单条写入文件总长83字节, 3条线程进行模拟频繁打日志.
ovg:   
   log count: 72185 n/s, data bytes: 5891 KB/s, max waiting queue length: 2900(avg 428~2204), CPU: 8%
## 单条日志内容长度1000字节, 3条线程进行模拟频繁打日志.
ovg:   
   log count: 15088 n/s, data bytes: 11628 KB/s, max waiting queue length: 646 (avg 89~358), CPU: 6%
