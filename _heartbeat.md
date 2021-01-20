## :tiger: 心跳检查接口

* **功能说明**     
    - 用于客户端和服务端检查心跳

* **URL：** https://IP:PORT/hms-api-app/v1/heartbeat/ping

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":"pong"
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |String|   |  |
    
