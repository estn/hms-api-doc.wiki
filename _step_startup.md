## 🐢 启动检查

* **功能说明**     
    - 体检步骤: 启动检查
    - 启动检查时.会开启新的一轮检查,主要是上传拍照信息
    - 本接口需要调试拍照图片信息

* **URL：** https://IP:PORT/hms-api-app/v1/step/startup

* **Authorization：** Y 

* **请求方式：** POST  /  `HTTPS`

* **请求参数：** 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | code     |string| Y  |    |
    | file     |file|  | 头像|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "id":2,
            "createTime":1611300342000,
            "updateTime":1611302053282,
            "code":"51011300220202588",
            "codeReverse":"88520202200311015",
            "archiveId":1000,
            "idCard":"513922198702101000",
            "physicalDate":"2021-01-22",
            "physicalYear":2021,
            "stepInquiry":true,
            "stepPhysicalIdentify":true,
            "stepHeightWeight":true,
            "stepBlood":true,
            "stepBloodPressure":true,
            "stepUrineTest":true,
            "stepEct":true,
            "stepBUltrasonic":true,
            "finishedBloodTesting":true,
            "latest":true,
            "medicalTime":" ",
            "medicalOperator":" ",
            "asymptomatic":" ",
            "symptomHeadache":" ",
            "symptomDizziness":" ",
            "symptomOther":" ",
            "pulseFrequency":" ",
            "respiratoryRate":" ",
            "bloodPressureLeftU":" ",
            "bloodPressureLeftD":" ",
            "bloodPressureRigthU":" ",
            "bloodPressureRigthD":" ",
            "height":"170",
            "weight":"60",
            "waist":" ",
            "bmi":"58.8",
            "elderlyHealthStatus":" ",
            "elderlySelfCare":" "
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Physical](_vo_physical)|   | 体检信息 |
    
