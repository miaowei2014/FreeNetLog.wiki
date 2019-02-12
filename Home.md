Welcome to the FreeNetLog wiki!

### Requirement
* **troubleshooting**: Record important logs of network equipment for bug fix.
* **optimization**: Find out potential network issues in advance and improve network performance.
* **value**: Combine network data and machine learning to dig potential value.

### Scenario analysis
pay attention to E3-2 devices.
![scene](https://raw.githubusercontent.com/miaowei2014/FreeNetLog/master/wikipic/scene01.png)
**characteristics**
* more network devices to be recorded and device location is more dispersed.
* C runMost of the equipment to be monitored are LINUX/C network devices.
* information security is more important than real-time and reliability of log data to be recorded.
* concurrent storage of logs may have a greater impact on the log server and have a greater impact.

### Net Architecture * 
![architecture](https://github.com/miaowei2014/FreeNetLog/blob/master/wikipic/arch01.png)
* Syslog is compared to other tools (for example. Nxlog), which occupies less resources, is more suitable for network devices, but its security is insufficient, so it needs to be supplemented with SSL encryption.
* Considering that there may be too many concurrent logs to be recorded at some time, which may lead to log loss, Redis log server is introduced.
* multiple master node for Logstash and elasticsearch service, and make use of Dockers for expansion, upgrade and maintenance.

### Log content
The contents of the logs are divided into system logs, security logs and business logs. 
* System logs focus on system reboot, process anomalies and other related information, signals, stacks, etc. 
Note 1: 黑匣子技术，记录系统软重启前的关键日志，如Core dump信息，已经异常时刻的符号表，消息记录等。
* Security log：record attacked logs，access logs.
* Business logs record necessary network transmission information (can not record privacy-related user information, such as User ID numbers, URLs, user and password etc.).
Note 2: Considering reducing server pressure, minimize the amount of log records.
Note 3: After the log system is stabilized, then expand to other services.

### question
* The number of log devices to be tracked, base this parameters to calculate the capability of log servers.

信息展现和审计
如以上思考没有方向问题，以此再考虑如何展现和审计等功能。


