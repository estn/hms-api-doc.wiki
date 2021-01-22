## 🐳 更新体检信息

* **功能说明**     
    - 更新某个用户体检信息
    - 接口不会改变体检步骤的状态,只会更新数据
    - 参数、字段参考Physical数据结构即可, 但是"id"参数必填

* **URL：** https://IP:PORT/hms-api-app/v1/physical/update

* **Authorization：** Y

* **请求方式：** POST  /  `HTTPS`

* **请求参数** 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | id     |Long| Y |体检表主键ID    |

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
            "codeId":1000,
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
    | data   |[Page](_vo_pager)|   | 分页信息 |
    | records   |[Physical](_vo_physical)|   | 体检信息 |
    
