# 方案
qfetch 可以通过命令行指定 -rs-host 参数 和 -io-host 参数来支持 QOS 私有云存储的系统。支持版本 >= 1.8 

例如：

```
$qfetch -ak <ak> -sk <sk> -bucket if-qos -file test/urls.txt -job test -rs-host http://rs.qos.com -io-host http://iovip.qos.com 
```