## 🐢 中医体质辨识

* **功能说明**     
    - 体检步骤:中医体质辨识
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
    
