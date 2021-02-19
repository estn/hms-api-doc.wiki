
## BasicInfo数据结构

* **响应示例**

    ```json
    {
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
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | id   |Long|   | ID |
    | code  |String|   | 编码 |
    | codeReverse  |String|   | 编码的反转格式 |
    | archiveId   |Long|   | 编码ID |
    | idCard   |String|   | 身份证 |
    
```
abortion                  -> null
allergicOther             -> 其它
allergicOtherContent      -> 其它内容
allergicPenicillin        -> 青霉素
allergicStreptomycin      -> 链霉素
allergicSulfanilamide     -> 磺胺
allergicWithout           -> 无药物过敏史
archiveCode               -> 档案编号
archiveOperator           -> 建档操作人
archiveStatus             -> 档案状态
archiveTime               -> 建档时间
archiveUploadedFlag       -> 是否自动建档
archivingWay              -> null
auditStatus               -> 审核状态
birthday                  -> 出生日期
blood                     -> 血型
bloodRh                   -> RH
brothersAllergy           -> 慢性阻塞性肺疾病(兄弟姐妹)
brothersCongenital        -> 先天畸形(兄弟姐妹)
brothersCoronary          -> 冠心病(兄弟姐妹)
brothersDiabetes          -> 糖尿病(兄弟姐妹)
brothersHepatitis         -> 肝炎(兄弟姐妹)
brothersHypertension      -> 高血压(兄弟姐妹)
brothersMalignant         -> 恶性肿瘤(兄弟姐妹)
brothersNone              -> 兄弟姐妹患病有无
brothersOther             -> 其它(兄弟姐妹)
brothersOtherContent      -> 其它内容(兄弟姐妹)
brothersSchizophrenia     -> 重性精神疾病(兄弟姐妹)
brothersStroke            -> 脑卒中(兄弟姐妹)
brothersTb                -> 结核病(兄弟姐妹)
childrenAllergy           -> 慢性阻塞性肺疾病(子女)
childrenCongenital        -> 先天畸形(子女)
childrenCoronary          -> 冠心病(子女)
fatherOtherContent        -> 其它内容(父亲)
fatherSchizophrenia       -> 重性精神疾病(父亲)
childrenDiabetes          -> 糖尿病(子女)
childrenHepatitis         -> 肝炎(子女)
childrenHypertension      -> 高血压(子女)
childrenMalignant         -> 恶性肿瘤(子女)
childrenNone              -> 子女患病有无
childrenOther             -> 其它(子女)
childrenOtherContent      -> 其它内容(子女)
childrenSchizophrenia     -> 重性精神疾病(子女)
childrenStroke            -> 脑卒中(子女)
childrenTb                -> 结核病(子女)
customCode                -> 内部编号
disabilityEar             -> 听力残疾
disabilityEyes            -> 视力残疾
disabilityIntellectual    -> 智力残疾
disabilityLimb            -> 肢体残疾
disabilityNo              -> 残疾证号
disabilityOther           -> 其它残疾
disabilityOtherCon        -> 其它残疾内容
disabilitySpeech          -> 言语残疾
disabilitySpirit          -> 精神残疾
disabilityWithout         -> 有无残疾
education                 -> 文化程度
expHistoryChemistry       -> null
expHistoryRay             -> null
expHistoryToxicology      -> null
exposureHistory           -> 暴露史
fatherAllergy             -> 慢性阻塞性肺疾病(父亲)
fatherCongenital          -> 先天畸形(父亲)
fatherCoronary            -> 冠心病(父亲)
fatherDiabetes            -> 糖尿病(父亲)
fatherHepatitis           -> 肝炎(父亲)
fatherHypertension        -> 高血压(父亲)
fatherMalignant           -> 恶性肿瘤(父亲)
fatherNone                -> 父亲患病有无
fatherOther               -> 其它(父亲)
fatherStroke              -> 脑卒中(父亲)
fatherTb                  -> 结核病(父亲)
fertility                 -> null
genetic                   -> 遗传病史有无
geneticDiseasename        -> 遗传病史疾病名称
hazardNameChe             -> 化学物质危害名称
hazardNameDust            -> 粉尘危害名称
hazardNameOth             -> 其它危害名称
hazardNamePhy             -> 物理因素危害名称
hazardNameRad             -> 放射物质危害名称
householdAddress          -> 户籍地址
identityCardNo            -> 身份证号码
insurCardNo               -> INSUR_CARD_NO
linkmanName               -> 联系人姓名
linkmanPhone              -> 联系人电话
liveDrinkingWater         -> 其他饮水
liveExhaust               -> 烟囱
liveFueltype              -> 煤
liveLivestock             -> 禽畜栏室内
liveToilet                -> 露天粪坑
marriage                  -> 婚姻状况
medicalExpenses           -> 医疗费用
medicalExpenses1          -> null
medicalExpenses2          -> null
medicalExpenses3          -> null
medicalExpenses4          -> null
medicalExpenses5          -> null
medicalExpenses6          -> null
medicalExpenses7          -> null
medicalExpenses99         -> null
medicalExpensesContent    -> 其他支付方式内容
menDurationHeight         -> null
menDurationLow            -> null
menstruation              -> null
menstruationCycle         -> null
menstruationEnd           -> null
menstruationStart         -> null
motheOtherContent         -> 其它内容(母亲)
motherAllergy             -> 慢性阻塞性肺疾病(母亲)
motherCongenital          -> 先天畸形(母亲)
motherCoronary            -> 冠心病(母亲)
motherDiabetes            -> 糖尿病(母亲)
motherHepatitis           -> 肝炎(母亲)
motherHypertension        -> 高血压(母亲)
motherMalignant           -> 恶性肿瘤(母亲)
motherNone                -> 母亲患病有无
motherOther               -> 其它(母亲)
motherSchizophrenia       -> 重性精神疾病(母亲)
motherStroke              -> 脑卒中(母亲)
motherTb                  -> 结核病(母亲)
nation                    -> 民族
occDiseaseCon             -> 职业病内容
occHazHistory0            -> 职业病危害因素接触史无
occHazHistory1            -> 职业病危害因素接触史粉尘
occHazHistory2            -> 职业病危害因素接触史放射物质
occHazHistory3            -> 职业病危害因素接触史物理因素
occHazHistory4            -> 职业病危害因素接触史化学物质
occHazHistory5            -> 职业病危害因素接触史其他
occupation                -> 职业
occupationalDisease       -> 职业病
occupationalDiseaseDate   -> 职业病时间
orgComplete               -> 完成机构
orgId                     -> null
orgRelegation             -> 所在机构
origo                     -> 户口所在地
pastApoplexy              -> 脑卒中
pastApoplexyDate          -> 脑卒中时间
pastCopd                  -> 慢性阻塞性肺疾病
pastCopdDate              -> 慢性阻塞性肺疾病时间
pastCoronary              -> 冠心病
pastCoronaryDate          -> 冠心病时间
pastDiabetes              -> 糖尿病
pastDiabetesDate          -> 糖尿病时间
pastHepatitis             -> 肝炎
pastHepatitisDate         -> 肝炎时间
pastHypertension          -> 高血压
pastHypertensionDate      -> 高血压时间
pastMalignant             -> 恶性肿瘤
pastMalignantCon          -> 恶性肿瘤内容
pastMalignantDate         -> 恶性肿瘤时间
pastNone                  -> 无既往史
pastOficiala              -> 其他法定传染病
pastOficialaCon           -> 其他法定传染病内容
pastOficialaDate          -> 其他法定传染病时间
pastOther                 -> 其它
pastOtherContent          -> 其它内容
pastOtherContentDate      -> 其它时间
pastSchizophrenia         -> 严重精神疾病
pastSchizophreniaDate     -> 严重精神疾病时间
pastTb                    -> 结核病
pastTbDate                -> 结核病时间
poisonChemical            -> null
poisonChemicalIspre       -> null
poisonDust                -> null
poisonDustIspre           -> null
poisonOthers              -> null
poisonOthersIspre         -> null
poisonPhysicalIspre       -> null
poisonPhysicalfactor      -> null
poisonRadiogen            -> null
poisonRadiogenIspre       -> null
pregnancy                 -> null
qualifiedFlag             -> 合格标志
remark                    -> 备注
residence                 -> 常住类型
responDoctor              -> null
responsibleDoctor         -> null
sealupFlag                -> null
sickAddress               -> 现住址
sickName                  -> 病人姓名
sickPhone                 -> 本人电话
sickSex                   -> 性别
sickWorkCompany           -> 工作单位
surgery                   -> 手术有无
surgeryName1              -> 手术名称1
surgeryName1Date          -> 手术名称1时间
surgeryName2              -> 手术名称2
surgeryName2Date          -> 手术名称2时间
transfusion               -> 输血
transfusionName1          -> 输血名称1
transfusionName1Date      -> 输血名称1时间
transfusionName2          -> 输血名称2 #50
transfusionName2Date      -> 输血名称2时间
trauma                    -> 外伤有无
traumaName1               -> 外伤名称1
traumaName1Date           -> 外伤名称1时间
traumaName2               -> 外伤名称2
traumaName2Date           -> 外伤名称2时间
workTimeChe               -> 从业时间化学物质
workTimeDust              -> 从业时间粉尘
workTimeOth               -> 从业时间其它
workTimePhy               -> 从业时间物理因素
workTimeRad               -> 从业时间放射物质
zoneCode                  -> 归属管辖区
oldArchiveCode            -> 旧档案编号
pastOtherContentDate1     -> null
pastOtherContentDate2     -> null
pastOtherContent1         -> null
pastOtherContent2         -> null
pastOther1                -> null
pastOther2                -> null
population1               -> 属于计划生育特殊家庭
population2               -> 属于建档立卡贫困人口
population3               -> 属于低保人口
population4               -> 属于五保人口
population5               -> 无
flowStatus                -> 流动情况
```
    
    





