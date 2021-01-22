## 🦖  体检列表

* **功能说明**     
    - 根据查询条件分页返回血液检测列表
    - 如果code不为空 则查询某个用户的体检信息
    - 并且只返回一个用户当前最近的一次体检信息

* **URL：** https://IP:PORT/hms-api-app/v1/physical/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | code     |String|  |编码    |
    | startTime     |String| Y | 查询开始时间|
    | endTime     |String| Y | 查询结束时间|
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
                    "createTime":1611233859000,
                    "updateTime":1611233859000,
                    "code":"1000",
                    "codeReverse":"0001",
                    "codeId":1000,
                    "idCard":"513922198702101000",
                    "testingDate":"2021-01-21",
                    "testingYear":2021,
                    "finished":false,
                    "bloodCountBarcode":"13",
                    "bloodCountResult":"",
                    "bloodCountFinished":false,
                    "bloodChemistryBarcode":"-",
                    "bloodChemistryResult":"",
                    "bloodChemistryFinished":true,
                    "bloodSugarBarcode":"-",
                    "bloodSugarResult":"",
                    "bloodSugarFinished":true
                }
            ],
            "total":3,
            "size":1,
            "current":1,
            "pages":3
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Page](_vo_pager)|   | 分页信息 |
    | records   |[Physical](_vo_physical)|   | 体检信息 |
    
