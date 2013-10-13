Welcome to the log4z wiki!  
# Introduction:    

Log4z is an open source C++ lightweight & cross platform log library. It provides in a C++ application log and trace debug function for 7*24h service program. Can work in 64/32 of debian, redhat, centos, suse, windows and other operating systems.   

log4z是一款开源的轻量级的跨平台日志库 主要针对7*24小时服务器程序的日志输出与跟踪调试, 支持64/32位的debian, redhat, centos, suse, windows等多操作系统.  
  


# feature:
    
1. MIT open source license,very liberal.  
   MIT开源授权 授权的限制非常小. 
2. Lightweight and cross platform.  
   轻量级, 跨linux & windows平台. 
3. Complete priority filter control.  
   完整的日志优先级过滤控制.
4. Multi-logger output,  thread safe.  
   多日志分流 多线程安全.  
5. Display to screen with different color.  
   屏幕日志为彩色输出, 信息简约整洁.  
6. Support configure from file.  
   可通过配置文件全程配置.  
7. Support hot-update configure.  
   支持配置热更新.  

# The  log file  
日志文件的输出可以通过配置文件或者在程序启动时进行灵活的配置[The output log file through a configuration file or when the program starts a flexible configuration]  
### file name format / 文件命名格式:  
LogName_YearMonthDayHourMinute_ProcessID_BlockNumber.log    
日志名_年月日时分_进程ID_文件分块编号.log  
  
***   
E:\GITHUB\LOG4Z\PROJECT\BIN  
│──advanced_test.exe  
│──config.cfg  
│──fast_test.exe  
│──stress_test.exe  
│  
├─AdvacedLog  
│──│───FileConfig_2013100921_003852_000.log  
│──│───FileConfig_2013101313_005920_000.log  
│  
├─log  
│──│──advanced_test_2013100921_003852_000.log  
│──│──advanced_test_2013101313_005920_000.log    
│──│──fast_test_2013100921_003855_000.log  
│──│──fast_test_2013101313_006160_000.log  
│──│──stress_test_2013101313_007196_000.log  
│──│  
│──└─2013_10  
│─────│────Dynamic_2013100921_003852_000.log  
│─────│────Dynamic_2013101313_005920_000.log  
│  
└─Stress  
───│────NetWork_2013101313_007196_000.log  
───│────NetWork_2013101313_007196_001.log  
───│────NetWork_2013101313_007196_002.log  
───│────NetWork_2013101313_007196_003.log  
───│────NetWork_2013101313_007196_004.log  
***  
### fast_test示例程序产生的日志内容[The fast_test sample program generated log content]  


对应的linux下截图[The corresponding Linux screenshot]  
![fast_output.png](https://raw.github.com/zsummer/wiki-pic/master/log4z/fast_output.png)  
  
# How to use log4z  
### 最简使用示例[The simplest example]  
1. 启动log4z日志系统[Start the log4z log system]  
`ILog4zManager::GetInstance()->Start();`  
2. 现在开始已经可以在任意线程内很优雅的使用[Now already can be used in arbitrary thread is elegant]  
以下这些接口将会把日志内容以不同级别(LOGD DEBUG, LOGI INFO ...)录入到主日志文件中:  
`LOGD(" *** " << "hellow wolrd" <<" *** ");`  
`LOGI("loginfo");`  
`LOGW("log warning");`  
`LOGE("log err");`  
`LOGA("log alarm");`  
`LOGF("log fatal");`  
  
3. 结束操作:  不需要做任何销毁操作, 在程序正常退出的情况下(例如 非崩溃 非系统异常断电关机) log4z会安全的自我销毁[The end of operation: don't need to do any destruction in operation, from the normal procedures circumstances (such as non collapse not abnormal power off) log4z safety self destruction.].   
  
### 通过文件配置或者动态创建多个日志记录器[Through configuration files or create multiple dynamic logger]  
* 动态创建日志器的方式获取ID[Gets the ID dynamic create log device]  
`LoggerId idDynamic = ILog4zManager::GetInstance()->CreateLogger("Dynamic");`  
* 通过配置文件获取日志器ID[Gets the log ID through the configuration file]  
`ILog4zManager::GetInstance()->Config("config.cfg");`  
`LoggerId idFromConfig = ILog4zManager::GetInstance()->FindLogger("FileConfig");`  
* 如果动态创建的日志器和配置文件中的日志器重复, 那么靠后的操作将覆盖前面的配置, ID不变[If the log device log is created dynamically and in the configuration file to repeat, so on the operation will cover in front of the configuration, ID invariant].  
* 启动log4z[Start log4z]  
`ILog4zManager::GetInstance()->Start();`  
* 把日志记录到指定ID[The log record to the specified ID]  
`LOG_DEBUG(idFromConfig, "FileConfig DEBUG");`  
`LOG_INFO(idDynamic, "idDynamic INFO");`  
* 结束操作: 自动安全销毁 不需要额外的结束操作[The end of operation: automatic safety destruction does not need additional end].  