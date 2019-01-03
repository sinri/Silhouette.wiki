Monitor the Log of Aliyun SLB, with given Aliyun Configuration.
If in certain period, from certain IP called certain request URI too many times, an alert would be reported.
By default, the alert would be written to log file.
If Dingtalk Robot is given, the alert would be sent through it as well.

## Sample Properties File Content

```properties
task.type=FloodAttackWarnTask
task.name=TEST-HackFloodSensorSample
aliyun.ak.id=***
aliyun.ak.secret=***
aliyun.sls.endpoint=***.log.aliyuncs.com
aliyun.sls.project=***
aliyun.sls.logstore=***
option.alert.dingtalk-robot=https://oapi.dingtalk.com/robot/send?access_token=***
option.sum-by-client-ip=NO
option.where-host=
option.where-uri=
option.period-in-second=60
option.frequency-limit=10
option.frequency-limit-by-client-ip=200
```

### Special Property Description

* option.where-host: Hosts, split by comma, or any space; empty or omit would neglect this limit 
* option.where-uri: Request URI, split by comma, or any space; empty or omit would neglect this limit 
* option.period-in-second: search in recent seconds
* option.frequency-limit: safe request count standard, if beyond, alert
* option.sum-by-client-ip: (Since 1.2) YES or NO (default). Determine if group by client ip.
* option.frequency-limit-by-client-ip: (Since 1.2) Standard for total requests counted by client ip, when `option.sum-by-client-ip` is YES.

#### Historic Note
* option.need-uri: (1.1 Only) YES or NO. Default was YES in 1.0, as of 1.1, default became NO. If YES, request uri is also be grouped.