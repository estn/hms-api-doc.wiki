## :tiger: 重置管理员密码

* **功能说明**     
    - 重置管理员密码
    - 只有具有管理员角色的管理员才可以重置密码

* **URL：** https://IP:PORT/hms-api-app/v1/admin/reset/password

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数** 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | name     |String| Y  |需要重置管理员的名称    |
    | password     |String| Y | 密码(AES加密后的密文)|
    

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":true
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |Boolean|   | 操作成功与否 |
