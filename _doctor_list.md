## 🐳 医生列表

* **功能说明**     
    - 查询全部的医生信息

* **URL：** https://IP:PORT/hms-api-app/v1/doctor/list

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数** 无
   

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":[
            {
                "doctorId":29134,
                "name":"刘玉娥"
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | doctorId   |long|   | 医生ID |
    | name   |string|   | 医生姓名 |
    
