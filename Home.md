Welcome to the FreeNetLog wiki!

### Requirements
* **troubleshooting**: Record important logs of network equipment for bug fix.
* **optimization**: Find out potential network issues in advance and improve network performance.
* **value**: Combine network data and machine learning to dig potential value.

### Scenario
pay attention to E3-2 devices.
![scene](https://raw.githubusercontent.com/miaowei2014/FreeNetLog/master/wikipic/scene01.png)
**characteristics**
* more network devices to be recorded and device location is more dispersed.
* C runtime environment, the equipment to be monitored are LINUX/C network devices.
* information security is more important than real-time and reliability of log data to be recorded.
* concurrent storage collision of logs may have a greater impact on the log server, result in the data missing.


### Architecture
![architecture](https://github.com/miaowei2014/FreeNetLog/blob/master/wikipic/arch01.png)
* Syslog tool: compared to other tools (for example. Nxlog), which occupies less resources, is more suitable for network devices, but its security is insufficient, so it needs to be supplemented with SSL encryption.
* Redis buffer service: resolve log collision issues result in log loss, reduce the network traffic impact.
* multiple master elasticsearch nodes, and make use of Dockers for expansion, upgrade and maintenance.

### Log content
The contents of the logs are divided into system logs, security logs and business logs. 
* System logs focus on system reboot, process reset and other related information, signals, stacks, etc. 

Note 1: 黑匣子技术，记录系统软重启前的关键日志，如Core dump信息，异常时刻的符号表，消息栈等。
* Security log：record attacked logs，manager access logs.
* Business logs record necessary network transmission information (avoid recording user private information, such as User ID numbers, URLs, user and password etc.避免侵犯用户隐私).这个日志是为网络优化服务，提高设备组网的合理性！

Note 2: Considering reduce server pressure, minimize the amount of log records.同时具备远程关闭功能，以备突发异常。

Note 3: After the log system is stabilized, then expand to other services.

### 信息展现和审计
如以上思考没有方向性错误，再考虑如何展现和审计报表等功能，以提高数据检索的效率。

### 可维护行考虑
默认情况下，不考虑elk节点升级，但如果我们所选择的节点有突然暴露的网络安全性问题，则需要紧急更新，利用docker技术，提高升级扩展的可靠性，同时利用负载均衡等办法，循序渐进的替换节点，实现服务的连续性。

### 网络安全问题
主要涉及防火墙的设计，以及日志传输加密通道的考虑，以及elk节点安全问题的关注和跟踪，再加上本身安全日志的检查，实现整体安全。

### Question
The number of log devices to be tracked, base this parameters to calculate the capability of each log server node.

