## :tiger: 同步管理员

* **功能说明**     
    - 全量同步管理员接口 
    - 一次性返回全部的管理员信息

* **URL：** https://IP:PORT/hms-api-app/v1/sync/admin

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":[
            {
                "id":1,
                "createTime":1611052031000,
                "updateTime":1611052031000,
                "name":"18010558729",
                "password":"8tRg8gMEj/L4uSFgVJzlTg==",
                "nickname":"estn",
                "telephone":"18010558729",
                "role":"ADMIN"
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |List\<[Admin](_vo_admin)\>|   | 管理员信息集合 |
