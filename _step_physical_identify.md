## 🦖 中医体质辨识

* **功能说明**     
    - 工作站:中医体质辨识
    - 由于参数比较多, 所有参数请参考体检数据结构[Physical](_vo_physical)

* **URL：** https://IP:PORT/hms-api-app/v1/step/physical_identify

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数：** 参考[Physical](_vo_physical)

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "id":2,
            "createTime":1611234543000,
            "updateTime":1611234543000,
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
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Physical](_vo_physical)|   | 体检信息 |
    
