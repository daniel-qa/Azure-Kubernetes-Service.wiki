https://www.atcnet.com.hk/eduInfoContent_221.html

## tracert ( or traceroute )
* 基于UDP协议的路由探测。
* 安裝 : apt-get install traceroute  
* tracert是路由跟踪命令，用於確定 IP 數據包訪問目標所採取的路徑。在使用Tracert命令之前，我們先來簡單地介紹一下它的語法。其中最簡單也是最常用的命令格式為：

一、基本用法
Tracert 目標設備的ip地址或者網址：

例1、檢測ip地址經過幾個躍點
```
tracert 192.168.1.228
```
> 回傳
```
在上限 30 個躍點上追蹤 192.168.1.228 的路由

  1    <1 ms     3 ms    <1 ms  192.168.0.254
  2     4 ms    <1 ms    <1 ms  192.168.1.228

追蹤完成。
```

* traceroute 預設會對每個網路設備測試 3 次, 要改變測試次數, 用 -q 參數加上測試次數, 例如:
```
$ traceroute -q 1 google.com
```
返回的結果裡面, 每個網路設備只有一次測試時間:

## route
* 查看當前路由表
使用route print命令看一個0.0.0.0的網絡目標分別映射你的外內網的網關。
```
route print
```

