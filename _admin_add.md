## :tiger: 新增管理员

* **功能说明**     
    - 新增管理员

* **URL：** https://IP:PORT/hms-api-app/v1/admin/add

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数** 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | name     |String| Y  |管理员名称    |
    | password     |String| Y | 密码(AES加密后的密文)|
    | nickname     |String| Y | 昵称|
    | telephone     |String| Y | 电话|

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
