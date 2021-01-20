## :pomelo: 管理员登录

* **功能说明**     
    - 管理员登录客户端 

* **URL：** https://IP:PORT/hms-api-app/v1/auth/login

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数** 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | name     |String| Y  |管理员名称    |
    | password     |String| Y | 密码(AES加密后的密文)|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "admin":{
                "id":2,
                "name":"18010558730",
                "nickname":"estn1",
                "telephone":"18010558729",
                "role":"STAFF"
            },
            "token":"8d4e8932400942d489f5e49c7643f8a4",
            "expireTime":1618910214409
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | admin   |[Admin](_vo_admin)|   | 管理员信息 |
    | token   |String|   | 访问令牌 |
    | expireTime   |Long|   | 访问令牌过期时间戳 |
    
