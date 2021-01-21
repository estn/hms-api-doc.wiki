## 🦖  管理员列表

* **功能说明**     
    - 分页获取管理员列表

* **URL：** https://IP:PORT/hms-api-app/v1/admin/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | current     |String|  | 当前页|
    | size     |String| Y | 条数|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "records":[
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
            ],
            "total":1,
            "size":100,
            "current":1,
            "pages":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Page](_vo_pager)|   | 分页信息 |
    | records   |[Admin](_vo_admin)|   | 管理员信息 |
    
