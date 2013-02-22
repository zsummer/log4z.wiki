# ========

# On Windows:  
=========
Windows7, CPU I3-3550, MEM 8G 1600, Disk 1T 7200  


## 单条日志内容长度26字节, 单条写入文件总长83字节, 3条线程进行模拟频繁打日志.
ovg:   
   log count: 295506 n/s, data bytes: 24690 KB/s, max waiting queue length: 12924(avg 2383~6512), CPU: 14%

## 单条日志内容长度1000字节, 3条线程进行模拟频繁打日志.
ovg:   
   log count: 39351 n/s, data bytes: 30459 KB/s, max waiting queue length: 1783 (avg 353 ~1577), CPU: 12%



# On Linux  
=========
CentOS 6.3 in VMWare 8.0.
## 单条日志内容长度26字节, 单条写入文件总长83字节, 3条线程进行模拟频繁打日志.
ovg:   
   log count: 72185 n/s, data bytes: 5891 KB/s, max waiting queue length: 2900(avg 428~2204), CPU: 8%
## 单条日志内容长度1000字节, 3条线程进行模拟频繁打日志.
ovg:   
   log count: 15088 n/s, data bytes: 11628 KB/s, max waiting queue length: 646 (avg 89~358), CPU: 6%

