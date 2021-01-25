## 🐑 更新血液检测

* **功能说明**     
    - 更新血液检检测

* **URL：** https://IP:PORT/hms-api-app/v1/blood_testing/update

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数** 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | id     |Long| Y  |    |
    | bloodCountBarcode     |String|  | 血常规条形码|
    | bloodChemistryBarcode     |String| | 血生化条形码|
    | bloodSugarBarcode     |String| | 血糖条形码|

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
            "archiveId":1000,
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
    | data   |[Blood](_vo_blood)|   | 血液检查 |
    
