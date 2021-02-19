## 🐳 用户列表

* **功能说明**     
    - 根据查询条件分页返回用户列表

* **URL：** https://IP:PORT/hms-api-app/v1/user/list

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
                    "createTime":1613719146000,
                    "updateTime":1613719146000,
                    "code":"51011300200101910",
                    "codeReverse":"01910100200311015",
                    "archiveId":261570,
                    "idCard":"510113194109210411",
                    "age":80,
                    "sex":"MALE",
                    "old":true,
                    "hypertension":true,
                    "diabetes":false,
                    "psychosis":false,
                    "disability":true,
                    "orgName":"成都市青白江区大同镇卫生院",
                    "name":"李远能",
                    "nation":"1",
                    "birthday":"1941-09-21",
                    "telephone":"13678089260",
                    "linkmanName":"-",
                    "linkmanPhone":"-",
                    "address":"大同镇界牌村1组",
                    "medicalOperator":"曾思思",
                    "basicInfo":{
                        "id":2,
                        "createTime":1613718393000,
                        "updateTime":1613719146000,
                        "code":"51011300200101910",
                        "codeReverse":"01910100200311015",
                        "archiveId":261570,
                        "idCard":"510113194109210411",
                        "allergicWithout":"1",
                        "archiveCode":"51011300200101910",
                        "archiveOperator":"29226",
                        "archiveStatus":"3",
                        "archiveTime":"2017-06-05",
                        "archivingWay":"2",
                        "birthday":"1941-09-21",
                        "blood":"5",
                        "bloodRh":"3",
                        "brothersNone":"1",
                        "childrenNone":"1",
                        "disabilityWithout":"1",
                        "education":"3",
                        "exposureHistory":"1",
                        "fatherNone":"1",
                        "genetic":"0",
                        "householdAddress":"大同镇界牌村1组",
                        "identityCardNo":"510113194109210411",
                        "linkmanName":"-",
                        "linkmanPhone":"-",
                        "liveDrinkingWater":"1",
                        "liveExhaust":"2",
                        "liveFueltype":"3",
                        "liveLivestock":"0",
                        "liveToilet":"1",
                        "marriage":"20",
                        "medicalExpenses1":"1",
                        "motherNone":"1",
                        "nation":"1",
                        "occupation":"2",
                        "orgComplete":"121",
                        "orgId":"121",
                        "orgRelegation":"121",
                        "origo":"大同镇界牌村1组",
                        "pastHypertension":"1",
                        "pastHypertensionDate":"2019-07-11",
                        "pastOther":"1",
                        "pastOtherContent":"支气管炎",
                        "pastOtherContentDate":"1950-05-04",
                        "qualifiedFlag":"0",
                        "remark":"DWJD52012600000000257539",
                        "residence":"1",
                        "responDoctor":"蒲诗娟",
                        "responsibleDoctor":"29225",
                        "sickAddress":"大同镇界牌村1组",
                        "sickName":"李远能",
                        "sickPhone":"13678089260",
                        "sickSex":"1",
                        "sickWorkCompany":"成桥厂",
                        "surgery":"0",
                        "transfusion":"0",
                        "trauma":"0",
                        "zoneCode":"510113103201",
                        "oldArchiveCode":"新增高"
                    }
                }
            ],
            "total":10,
            "size":1,
            "current":1,
            "pages":10
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Page](_vo_pager)|   | 分页信息 |
    | records   |[User](_vo_user)|   | 用户信息 |
    
