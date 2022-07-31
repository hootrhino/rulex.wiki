# RULEX-标准库文档
|版本|发布时间|
| --- | --- |
|V0.3.1-61683eccbdc7c87|2022-07-31|
## rulexlib:DataToHttp
命名空间:`rulexlib`
### 简介
该函数将数据推送到HTTP接口
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|UUID|
|2|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|Error信息|
### 示例
```lua
local result, err = rulexlib:DataToHttp("UUID", "HelloWorld")
```
## rulexlib:DataToMqtt
命名空间:`rulexlib`
### 简介
该函数将数据推送到MQTT服务器
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|MQTT地址|
|2|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|Error信息|
### 示例
```lua
local result, err = rulexlib:DataToMqtt("UUID", "HelloWorld")
```
## rulexlib:JQ
命名空间:`rulexlib`
### 简介
使用JQ筛选数据
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|JQ表达式|
|2|String|JSON格式的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|筛选后的数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:JQ("[].name", "{"name":"value"}")
```
## rulexlib:log
命名空间:`rulexlib`
### 简介
打印日志到文本中
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|格式化字符串|
|2|String|日志文本|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|Error信息|
### 示例
```lua
local result, err = rulexlib:log("%s", "HelloWorld")
```
## rulexlib:MB
命名空间:`rulexlib`
### 简介
二进制按位数匹配,'<' 表示小端，'>' 表示大端, 键之间要用空格
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|二进制语法|
|2|String|字节流|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|LuaTable|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:MB(">a:8 b:8", "0000000100000010")
```
## rulexlib:B2BS
命名空间:`rulexlib`
### 简介
将字节转成诸如'0101010101010101'这样的字符串
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|LuaTable|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:B2BS("A")
```
## rulexlib:Bit
命名空间:`rulexlib`
### 简介
提取一个字节的某个位, Pos最大不能大于8
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|string|要处理的字节|
|2|Int|位置|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|LuaTable|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:Bit("A", 1)
```
## rulexlib:B2I64
命名空间:`rulexlib`
### 简介
字节转Int64
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|字节流|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|Int64|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:B2I64("....")
```
## rulexlib:BS2B
命名空间:`rulexlib`
### 简介
将诸如'0101010101010101'这样的字符串转成真实的二进制值
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|LuaTable|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:BS2B("0101010101010101")
```
## rulexlib:HToN
命名空间:`rulexlib`
### 简介
十六进制格式的字符串转成数字
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|十六进制字符串|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|LuaTable|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:HToN("0F")
```
## rulexlib:HsubToN
命名空间:`rulexlib`
### 简介
取某个Hex字符串的子串转换成数字
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|十六进制字符串|
|2|String|起点位置|
|3|String|结束位置|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|LuaTable|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:HsubToN("0a0b0c", 0, 2)
```
## rulexlib:UrlBuildQS
命名空间:`rulexlib`
### 简介
URL请求构建器
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|Table|URL查询参数列表,必须是K-V列表|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|LuaTable|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:UrlBuildQS({name = 'rulex', 'age' = 0})
```
## rulexlib:DataToTdEngine
命名空间:`rulexlib`
### 简介
该函数将数据推送到Tdengine
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|TdEngine目标ID|
|2|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|Error信息|
### 示例
```lua
local err = rulexlib:DataToTdEngine("UUID", "HelloWorld")
```
## rulexlib:DataToMongo
命名空间:`rulexlib`
### 简介
该函数将数据推送到HTTP接口
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|UUID|
|2|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|Error信息|
### 示例
```lua
local err = rulexlib:DataToMongo("UUID", "HelloWorld")
```
## rulexlib:Time
命名空间:`rulexlib`
### 简介
获取时间
### 参数
|位置|类型|描述|
| --- | --- | --- |
|0|-|无参数|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:Time()
```
## rulexlib:TsUnix
命名空间:`rulexlib`
### 简介
获取时间
### 参数
|位置|类型|描述|
| --- | --- | --- |
|0|-|无参数|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:TsUnix()
```
## rulexlib:TsUnixNano
命名空间:`rulexlib`
### 简介
获取时间
### 参数
|位置|类型|描述|
| --- | --- | --- |
|0|-|无参数|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:TsUnixNano()
```
## rulexlib:NtpTime
命名空间:`rulexlib`
### 简介
获取时间
### 参数
|位置|类型|描述|
| --- | --- | --- |
|0|-|无参数|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:NtpTime()
```
## rulexlib:T2J
命名空间:`rulexlib`
### 简介
Lua Table转成JSON
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|Table|LUA Table|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:T2J({k = 'v'})
```
## rulexlib:J2T
命名空间:`rulexlib`
### 简介
JSON转成Lua Table
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|LUA Table|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|Table|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:J2T("{"k" = "v"}")
```
## rulexlib:RUUID
命名空间:`rulexlib`
### 简介
获取当前RULE的UUID
### 参数
|位置|类型|描述|
| --- | --- | --- |
|0|-|无参数|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:RUUID()
```
## rulexlib:RPCENC
命名空间:`rulexlib`
### 简介
RPC编码
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|UUID|
|2|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:RPCENC("UUID", "HelloWorld")
```
## rulexlib:RPCDEC
命名空间:`rulexlib`
### 简介
RPC解码
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|UUID|
|2|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:RPCDEC("UUID", "HelloWorld")
```
## rulexlib:ReadDevice
命名空间:`rulexlib`
### 简介
该函数将数据推送到HTTP接口
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|UUID|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:ReadDevice("UUID", "HelloWorld")
```
## rulexlib:WriteDevice
命名空间:`rulexlib`
### 简介
该函数将数据推送到HTTP接口
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|UUID|
|2|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:WriteDevice("UUID", "HelloWorld")
```
## rulexlib:ReadSource
命名空间:`rulexlib`
### 简介
该函数将数据推送到HTTP接口
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|UUID|
|2|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:ReadSource("UUID", "HelloWorld")
```
## rulexlib:WriteSource
命名空间:`rulexlib`
### 简介
该函数将数据推送到HTTP接口
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|UUID|
|2|String|需要处理的数据|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:WriteSource("UUID", "HelloWorld")
```
## rulexlib:T2Str
命名空间:`rulexlib`
### 简介
 Table 转成 String
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|Table|要转的Table|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|返回数据|
|2|String|Error信息|
### 示例
```lua
local result, err = rulexlib:T2Str({1,2,3})
```
## rulexlib:Throw
命名空间:`rulexlib`
### 简介
抛出异常
### 参数
|位置|类型|描述|
| --- | --- | --- |
|1|String|Error信息|
### 返回
|位置|类型|描述|
| --- | --- | --- |
|1|String|Error信息|
### 示例
```lua
local err = rulexlib:Throw("Stack Overflow")
```
