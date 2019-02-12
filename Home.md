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
* Security log recording devices are attacked, access configuration records.
* Business logs record necessary network transmission information (can not record privacy-related user information, such as User ID numbers, URLs, etc.).
Note 1: Considering reducing server pressure, minimize the amount of log records.
Note 2:After the log structure is improved and stabilized, then value-added services will be expanded.

### question
* The number of log devices to be tracked, the log range to be recorded in order to calculate the capability of log servers.



