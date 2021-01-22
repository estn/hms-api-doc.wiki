
## Physical数据结构
由于本数据结构返回字段太多,所以响应示例就未全列举出来全部字段

* **响应示例**

    ```json
    {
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
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | id   |Long|   | ID |
    | code  |String|   | 编码 |
    | codeReverse  |String|   | 编码的反转格式 |
    | codeId   |Long|   | 编码ID |
    | idCard   |String|   | 身份证 |
    | testingDate   |String|   | 提交检测日期 |
    | finished   |Boolean|   |  是否检测结束 |
    | bloodCountBarcode   |String|   | 血常规条形码 |
    | bloodCountResult   |String|   | 血常规结果 |
    | bloodCountFinished   |Boolean|   | 是否检查结束 |
    | bloodChemistryBarcode   |String|   | 血生化条形码 |
    | bloodChemistryResult   |String|   | 血生化结果 |
    | bloodChemistryFinished   |Boolean|   | 是否检查结束 |
    | bloodSugarBarcode   |String|   | 血糖条形码 |
    | bloodSugarResult   |String|   | 血糖结果 |
    | bloodSugarFinished   |Boolean|   | 是否检查结束 |
    
    





