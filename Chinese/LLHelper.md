## 服务器简单log和实用工具
### 概述
文件名: LLHelper.dll</br> 
配置文件: config/helper.json

## 功能
记录玩家聊天、IP、指令历史到*liteloader.log*</br>
点地执行指令</br>
在不启用教育版的情况下启用`/ability`指令</br>
若干指令

## 命令列表

**注意:控制台输入中文可能会乱码，建议游戏内输入，请注意玩家名大小写**

将玩家传送到指定服务器:`/transfer <player> <IP> [端口]`</br>
例如: `/transfer @a 114514.rhymc.com 19132`

黑名单列表:`/ban list`  
将玩家加入黑名单:`/ban ban <玩家名/IP> [时间(秒数)]`

将玩家移除黑名单:`/ban unban <玩家名/IP>`  
例如:`/ban ban Steve 10` 将Steve封禁10s  
`/ban ban Steve` 将Steve永久封禁  
`/ban banip 114.5.1.4` 禁止IP为114.5.1.4的玩家加入  

强制踢出一个玩家:`/skick`  

**输入/skick 字符串，可以踢出所有以此字符串为前缀的玩家**  

例如:`/skick s` 会踢出Steve和s_b  
`/skick ""` 会踢出所有玩家  

## 配置文件

```
{
"force_enable_expplay":false, //是否开启实验性模式
"FAKE_SEED":114514, //设置界面中显示的假种子，只能使用整数
"CMDMAP":{}, //使用物品触发命令
"Timers":[], //计时器
"logItems":[], //当玩家使用指定ID的物品将会被输出到控制台
"banItems":[], //禁止玩家使用物品
"force_enable_ability":false, //是否在未启用教育版的情况下启用/ability命令
"MAX_CHAT_LEN": 20, //最大聊天信息长度
"LOG_CHAT": true, //是否记录聊天信息到log
"LOG_CMD": true, //是否记录命令历史到log
}
```

### CMDMAP的格式:

`CMDMAP:{string,string}`

```
{
"0":"me 空手点地",
"2":"me 土块点地"
}
```

### logitems以及banitems的格式:

```
"logitem":[7, 2, 3]
```