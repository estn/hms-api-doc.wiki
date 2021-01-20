#   REST接口协议


### [1. 文档说明]()

本文档适用于客户端(Android/IOS)接入系统，在接入前请联系系统管理员申请APPID和KEY方便调用接口

本接口采用Restful风格提供，支持的协议只能是**HTTPS**。调用方法包括POST、GET、DELETE、PUT

接口返回类型为**JSON**
### [2. Authorization说明]()

Authorization为Y表示该接口需要在登录的情况下才能调用。在调用此类接口时需要在请求参数中增加token参数。该token参数值为登录接口返回的值	

### [3. 返回说明](_response)

返回实例包括成功和失败

### [4. 接口列表](interface_list)

### [5. java-sdk](https://gitlab.com/estn_zuo/java-sdk )

Java SDK接口调用示例