
## Physical数据结构
由于本数据结构返回字段太多,所以响应示例就未全列举出来全部字段

* **响应示例**

    ```json
    {
        "id":2,
        "createTime":1611300342000,
        "updateTime":1611300342000,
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
        "height":" ",
        "weight":" ",
        "waist":" ",
        "bmi":" ",
        "elderlyHealthStatus":" ",
        "elderlySelfCare":" "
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
    | physicalDate   |String|   | 体检日期 |
    | physicalYear   |Integer|   |  体检年份 |
    | stepInquiry   |String|   | 体检步骤:问诊 |
    | stepPhysicalIdentify   |String|   | 体检步骤:中医体质辨识|
    | stepHeightWeight   |Boolean|   | 体检步骤:身高体重 |
    | stepBlood   |String|   | 体检步骤:血液化验 |
    | stepBloodPressure   |String|   | 体检步骤:血压 |
    | stepUrineTest   |Boolean|   | 体检步骤:尿检 |
    | stepEct   |String|   | 体检步骤:心电图 |
    | stepBUltrasonic   |String|   | 体检步骤:B超 |
    | finishedBloodTesting   |Boolean|   | 是否完成血液化验 |
    | latest   |Boolean|   | 是否为用户最新体检信息 |

```
medicalNo                 -> 编号
medicalTime               -> 体检日期
medicalOperator           -> 责任医生
asymptomatic              -> 无症状（1）
symptomHeadache           -> 头痛 2
symptomDizziness          -> 头晕 3。。。
symptomPalpitation        -> 心悸 4
symptomChestStuffiness    -> 胸闷  5
symptomChestPain          -> 胸痛  6
symptomChronicCough       -> 咳嗽 7
symptomExpectoration      -> 吐痰 8
symptomDyspnea            -> 呼吸困难 9
symptomPolydipsia         -> 多饮 10
symptomPolyuria           -> 多尿 11
symptomWeightLoss         -> 体重下降 12
symptomLackOfPower        -> 乏力 13
symptomJointGall          -> 关节肿痛 14
symptomBlurredVision      -> 视力模糊 15
symptomUrinaryUrgency     -> 尿急 17
symptomHandFootNumbness   -> 手脚麻木 16
symptomDysuria            -> 尿痛 18
symptomConstipation       -> 便秘 19
symptomDiarrhea           -> 腹泻 20
symptomNauseaVomiting     -> 恶心呕吐 21
symptomDazzle             -> 眼花 22
symptomTinnitus           -> 耳鸣 23
symptomBreastBursting     -> 乳房胀痛 24
symptomOther              -> 其他症状
symptomOtherStr           -> 症状(其他)
pulseFrequency            -> 脉率
respiratoryRate           -> 呼吸频率
bloodPressureLeftU        -> 左侧收缩压
bloodPressureLeftD        -> 左侧舒张压
bloodPressureRigthU       -> 右侧收缩压
bloodPressureRigthD       -> 右侧舒张压
height                    -> 身高
weight                    -> 体重
waist                     -> 腰围
bmi                       -> 体质指数
elderlyHealthStatus       -> 老年人健康状态自我评估
elderlySelfCare           -> 老年人生活自理能力自我评估
btnelderlyoneselfassess   -> 老年人认知功能
elderlyCognitiveFun       -> 老年人情感状态
miniMentalStateExamination -> 简易智力状态检查
hardeningFrequency        -> 锻炼频率（1,2,3,4）
everyHardeningTime        -> 每次锻炼时间
insistHardeningTime       -> 坚持锻炼时间
hardeningMode             -> 锻炼方式
eatClitocybineEqualization -> 荤素均衡（有就为1）
eatMeatdietFlash          -> 荤食为主（有就为1）
eatVegetarianFlash        -> 素食为主（有就为1）
eatHobbySalt              -> 嗜盐（有就为1）
eatHobbyOil               -> 嗜油 （有就为1）
eatHobbySugar             -> 嗜糖（有就为1）
smokingCircumstance       -> 吸烟状况（1,2,3）
dailySmokingQuantity      -> 日吸烟量
beginSmokingAge           -> 开始吸烟年龄
quitSmokingAge            -> 戒烟年龄
drinkFrequency            -> 饮酒频率（1,2,3,4）
everyAlcoholTolerance     -> 日饮酒量
isDryOut                  -> 是否戒酒
dryOutAge                 -> 戒酒年龄
beginDrinkAge             -> 开始饮酒年龄
oneYearIsTemulentia       -> 近一年内是否曾醉酒（1,2）
drinkWhiteSpirits         -> 饮酒种类白酒（有就为1）
drinkBeer                 -> 饮酒种类啤酒（有就为1）
drinkRedWine              -> 饮酒种类红酒（有就为1）
drinkYellowWine           -> 饮酒种类黄酒（有就为1）
drinkOthers               -> 饮酒种类其他（有就为1）
drinkOthersStr            -> 饮酒种类其他具体（填写文字）
occHazHistory             -> 职业病危害因素接触史 （无代码为1）
lips                      -> 口唇 （代码为1）
dentitiondenture          -> 齿列 （代码为1）
pharyngealportion         -> 咽部（1,2,3）
visionLeftEye             -> 左眼视力
visionRightEye            -> 右眼视力
straightenVisionLeftEye   -> 左眼矫正视力
straightenVisionRightEye  -> 右眼矫正视力
audition                  -> 听 力（1,2）
motorFunction             -> 运动功能（1,2）
eyeground                 -> 眼底
skin                      -> 皮 肤（1,2,3,4,5,6,7）
skinOthers                -> 皮肤其他（填写文字）
sclera                    -> 巩 膜（1,2,3,4）
scleraOthers              -> 巩膜其他（填写文字）
lymphNode                 -> 淋巴结（1,2,3,4）
lymphNodeOthers           -> 淋巴结其他（填写文字）
lungBarrelChest           -> 桶状胸（1,2）
lungBarrelChestExcep      -> 桶状胸异常（填写文字）
lungBreathSound           -> 呼吸音（1,2）
lungBreathSoundExcep      -> 呼吸音异常
lungRhonchus              -> 罗音（1，2,3,4）
lungRhonchusException     -> 罗音其他
heartRate                 -> 心率
cardiacRhythm             -> 心律（1,2,3）
cardiacSouffle            -> 杂音（1,2）
cardiacSouffleOthers      -> 杂音其他
abdoPressPain             -> 腹部压痛（1,2）
abdoMasses                -> 腹部包块
abdoHepatomegaly          -> 腹部肝大
abdoSplenomegaly          -> 腹部脾大
abdoShiftingDull          -> 腹部移动性浊音
immersionFoot             -> 下肢水肿（1,2,3,4）
dorsumOfFootArteriopalmus -> 足背动脉搏动（2）
hemoglobin                -> 血红蛋白
leukocyte                 -> 白细胞
platelet                  -> 血小板
bloodRoutineOthers        -> 血常规其他（-）
urineRoutineRefuse        -> 尿常规拒检
proteinuria               -> 尿蛋白（-）
urineSugar                -> 尿糖（-）
ket                       -> 尿酮体（-）
urinaryOccultBlood        -> 尿潜血（-）
urineRoutineOthers        -> 尿常规其他（-）
fastingPlasmaGlucoseL     -> 空腹血糖
electrocardiogram         -> 心电图（1,2）
electrocardiogramExcep    -> 心电图异常
liverFunctionSalt         -> 血清谷丙转氨酶
liverFunctionSgot         -> 血清谷草转氨酶
liverFunctionAlbumin      -> 白 蛋 白
liverFunctionTotalBilirubin -> 总 胆 红 素
liverFunctionCb           -> 结合胆红素
renalFunctionCreatinine   -> 血清肌酐
renalFunctionBun          -> 血尿素
bloodFatTc                -> 总胆固醇
bloodFatTriglyceride      -> 甘油三酯
bloodFatLdlc              -> 血清低密度脂蛋白胆固醇
bloodFatHdlc              -> 血清高密度脂蛋白胆固醇
typeBUltrasonic           -> 腹部B超（1）
typeLbUltrasonic          -> B超其他
cvdUndiscovered           -> 脑血管疾病未发现（1）
renalUndiscovered         -> 肾脏疾病未发现（1）
heartUndiscovered         -> 心脏疾病未发现（1）
angiosisUndiscovered      -> 血管疾病未发现（1）
hypertension              -> 血管疾病高血压（1）如果建了高血压专案的
eyeDiseaseUndiscovered    -> 眼部疾病未发现（1）
nervousSystemDisease      -> 神经系统疾病（1）
otherDiseaseNo            -> 其他系统疾病未发现（1）如果建了高血压或糖尿病专案的填（2）
othersSystemDiseaseStr    -> 其他系统疾病具体（建了高血压专案的填高血压，建了糖尿病专案的填糖尿病，两者都有的填高血压，糖尿病）
drugName1                 -> 主要用药药物名称1
drugUsage1                -> 主要用药药物用法1
drugDosage1               -> 主要用药药物用量1
drugDate1                 -> 主要用药用药时间1
drugCompliance1           -> 主要用药服药依从性1
drugName2                 -> 主要用药药物名称2
drugUsage2                -> 主要用药药物用法2
drugDosage2               -> 主要用药药物用量2
drugDate2                 -> 主要用药用药时间2
drugCompliance2           -> 主要用药服药依从性2
drugName3                 -> 主要用药药物名称3
drugUsage3                -> 主要用药药物用法3
drugDosage3               -> 主要用药药物用量3
drugDate3                 -> 主要用药用药时间3
drugCompliance3           -> 主要用药服药依从性3
healthAss1                -> 健康评价（1，正常。2，异常）
healthAss7                -> 健康评价异常1
healthAss8                -> 健康评价异常2
healthAss9                -> 健康评价异常3
healthGuidanceSlowDisease -> 纳入慢性病患者健康管理（如果有慢性病填1）
healthGuidanceInhospital  -> 建议转诊（如果有指标异常填1）
healthGuidanceReview      -> 建议复查（如果有指标异常填1）
hazardQuitSmocking        -> 危险因素控制建议戒烟
hazardHealthDrink         -> 危险因素控制建议健康饮酒
hazardFood                -> 危险因素控制建议饮食
hazardHardening           -> 危险因素控制建议锻炼
hazardLoseWeight          -> 危险因素控制建议减体重
hazardLoseWeightTarget    -> 危险因素控制建议减体重目标体重
hazardVaccination         -> 危险因素控制建议接种疫苗
hazardVaccinationStr      -> 危险因素控制建议接种疫苗名称
hazardOthers              -> 危险因素控制建议其他
hazardOthersStr           -> 危险因素控制建议其他具体
remark                    -> 指导意见
inhospitalAdmissiondate1  -> 住院史
inhospitalCause1          -> 住院原因
inhospitalLeavedate1      -> 出院日期
inhospitalOrgName1        -> 医疗机构名称
inhospitalPatientId1      -> 病案号

Process finished with exit code 0


```
    
    





