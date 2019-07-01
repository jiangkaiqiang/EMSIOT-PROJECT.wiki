# 电动车管理系统管理员模块-电动车管理相关接口
>维护人员：**jiangkaiqiang**  
>创建时间：2018-05-22

## 接口简介
1.添加车辆

## 接口详情

### 请求地址
/i/electSysUserApp/addElect

### 请求类型
POST(multipart request)-带图片上传

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| gua\_card_num | Integer | 是 | 防盗芯片编号 | - | 999999 |
| plate\_num | String | 是 | 车牌号 | - | VSX283 |
| ve\_id_num | String | 否 | 车架号 | - | SC22 |
| elect\_brand | String | 否 | 车辆品牌 | - | 比亚迪 |
| buy\_date | String | 否 | 购买时间 | - | 2016-01-32 |
| elect\_color | String | 否 | 车辆颜色 | - | 红色 |
| motor\_num | String | 否 | 电机号 | - | SS23 |
| note | String | 否 | 备注 | - | 备注一 |
| pro\_id | Integer | 是 | 所属省份id | - | 370000 |
| city\_id | Integer | 是 | 所属城市id | - | 370700 |
| area\_id | Integer | 是 | 所属地区/县id | - | 370786 |
| elect\_type | Integer | 否 | 车辆类型（1：摩托车；2：二轮；3：三轮；4：四轮） | - | 1 |
| insur\_detail | Integer | 否 |投保明细（1：投保；2：不投保） | 2 | 1 |
| elect\_pic | MultipartFile | 否 | 车辆照片 | - | - |
| indentity\_card_pic | MultipartFile | 否 | 车主身份证照片 | - | - |
| record\_pic | MultipartFile | 否 | 备案登记表照片 | - | - |
| install\_card_pic | MultipartFile | 否 | 安装芯片照片 | - | - |
| insur\_pic | MultipartFile | 否 | 保险单图片 | - | - |
| tele\_fee_pic | MultipartFile | 否 | 话费单图片 | - | - |
| owner\_tele | String | 是 | 车主手机号 | - |18627637189 |
| owner\_name | String | 是 | 车主姓名 | - |王涛|
| owner\_address | String | 否 | 车主地址 | - |控江路123号|
| owner\_id | String | 是 | 车主身份证号 | - |370786199301239811|
| recorder\_id | Integer | 是 | 记录人id（即管理员id） | - |11|
| elect\_state | Integer | 是 | 车辆状态：（1：正常；2：黑名单） | 1 |11|
| token | String | 是 | token | - |6c10b408724cb36d921770d66c3131319d16183e|

### 返回正确JSON示例
```javascript
{
    "status": 1001,
    "message": "添加成功",
    "success": true
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 3001,
    "message": "防盗芯片编号不能为空"
}
```
```javascript
{
    "success": false,
    "code": 4001,
    "message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增添加车辆接口

## 接口简介
2.更新车辆

## 接口详情

### 请求地址
/i/electSysUserApp/updateElect

### 请求类型
POST(multipart request)-带图片上传

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| elect\_id | Integer | 是 | 要更新的车辆id | - | 1060 |
| gua\_card_num | Integer | 是 | 防盗芯片编号 | - | 999999 |
| plate\_num | String | 是 | 车牌号 | - | VSX283 |
| ve\_id_num | String | 否 | 车架号 | - | SC22 |
| elect\_brand | String | 否 | 车辆品牌 | - | 比亚迪 |
| buy\_date | String | 否 | 购买时间 | - | 2016-01-32 |
| elect\_color | String | 否 | 车辆颜色 | - | 红色 |
| motor\_num | String | 否 | 电机号 | - | SS23 |
| note | String | 否 | 备注 | - | 备注一 |
| pro\_id | Integer | 是 | 所属省份id | - | 370000 |
| city\_id | Integer | 是 | 所属城市id | - | 370700 |
| area\_id | Integer | 是 | 所属地区/县id | - | 370786 |
| elect\_type | Integer | 否 | 车辆类型（1：摩托车；2：二轮；3：三轮；4：四轮） | - | 1 |
| insur\_detail | Integer | 否 |投保明细（1：投保；2：不投保） | 2 | 1 |
| elect\_pic | MultipartFile | 否 | 车辆照片 | - | - |
| indentity\_card_pic | MultipartFile | 否 | 车主身份证照片 | - | - |
| record\_pic | MultipartFile | 否 | 备案登记表照片 | - | - |
| install\_card_pic | MultipartFile | 否 | 安装芯片照片 | - | - |
| insur\_pic | MultipartFile | 否 | 保险单图片 | - | - |
| tele\_fee_pic | MultipartFile | 否 | 话费单图片 | - | - |
| owner\_tele | String | 是 | 车主手机号 | - |18627637189 |
| owner\_name | String | 是 | 车主姓名 | - |王涛|
| owner\_address | String | 否 | 车主地址 | - |控江路123号|
| owner\_id | String | 是 | 车主身份证号 | - |370786199301239811|
| recorder\_id | Integer | 是 | 记录人id（即管理员id） | - |11|
| elect\_state | Integer | 是 | 车辆状态：（1：正常；2：黑名单） | 1 |11|
| token | String | 是 | token | - |6c10b408724cb36d921770d66c3131319d16183e|

### 返回正确JSON示例
```javascript
{
    "status": 1001,
    "message": "修改成功",
    "success": true
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 3001,
    "message": "防盗芯片编号不能为空"
}
```
```javascript
{
    "success": false,
    "code": 4001,
    "message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增修改车辆接口

## 接口简介
3.根据车辆ID查询车辆

## 接口详情

### 请求地址
/i/electSysUserApp/findElectByID

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| electID | Integer | 是 |车辆id | - |1060 |
| token | String | 是 |token | - | 6c10b408724cb36d921770d66c3131319d16183e |


### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": {
        "electrombile": {
            "elect_id": 1060,
            "gua_card_num": 111111,
            "plate_num": "FMC2191",
            "ve_id_num": "1231C",
            "elect_brand": "小米",
            "buy_date": "2018-05-15",
            "elect_color": "红色",
            "motor_num": "21a",
            "note": "sas",
            "pro_id": 360000,
            "city_id": 360400,
            "area_id": 360101,
            "elect_type": 3,
            "insur_detail": 1,
            "elect_pic": "http://42.121.130.177:8080/data/picture/elect/electPic/electPic111111_1526200690224.jpg",
            "indentity_card_pic": "http://42.121.130.177:8080/data/picture/elect/indCardPic/indCardPic111111_1526200690365.jpg",
            "record_pic": "http://42.121.130.177:8080/data/picture/elect/recordPic/recordPic111111_1526200690505.jpg",
            "install_card_pic": "http://42.121.130.177:8080/data/picture/elect/installCardPic/installCardPic111111_1526200690630.jpg",
            "insur_pic": "http://42.121.130.177:8080/data/picture/elect/installCardPic/insurPic111111_1526200690630.jpg",
            "tele_fee_pic": "http://42.121.130.177:8080/data/picture/elect/installCardPic/teleFeePic111111_1526200690630.jpg",
            "owner_tele": "18512622322",
            "owner_name": "沈先生",
            "owner_address": "江西www",
            "owner_id": "38121228891922",
            "recorder_id": 11,
            "recorder_time": "2018-05-13 16:38:10.0",
            "elect_state": 2
        },
        "provinceName": "江西省",
        "cityName": "九江市",
        "areaName": "市辖区",
        "recordName": "root"
    }
}
```
### 返回错误JSON示例
```javascript
{
    "success": true,
    "code": 2001,
    "message": "未查询到给车辆id对应的车辆信息"
}
```
```javascript
{
    "success": false,
    "code": 4001,
    "message": "登录失效，请先登录"
}
```
### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增根据ID查询车辆信息接口
  
## 接口简介
4.根据条件查询车辆接口

## 接口详情

### 请求地址
/i/electSysUserApp/findElectList

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| pageNum | Integer | 是 | 页码 | - | 1 |
| pageSize | Integer | 是 | 一页的数量 | - | 10 |
| startTime | String | 否 | 所属开始时间 | - | 2018-11-12 11:11:11 |
| endTime | String | 否 | 所属结束时间 | - | 2018-11-13 11:11:11 |
| recorderID | Integer | 否 | 录入人 | - |11 |
| electState | Integer | 否 | 车辆状态：（1：正常；2：黑名单） | - |1 |
| insurDetail | Integer | 否 | 投保明细（1：投保；2：不投保）） | - | 1 |
| pro\_id | Integer | 否 | 所属省份id | - | 370000 |
| city\_id | Integer | 否 | 所属城市id | - | 370700 |
| area\_id | Integer | 否 | 所属地区/县id | - | 370786 |
| keyword | String | 否 | 搜索的关键字 | - | 王晨 |
| token | String | 是 | token | - | 752f83260d86de91af8d26aaf2c96e3d9d2a1a1d |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": {
        "pageNum": 0,
        "pageSize": 10,
        "size": 1,
        "startRow": 1,
        "endRow": 1,
        "total": 1,
        "pages": 1,
        "list": [
            {
                "electrombile": {
                    "elect_id": 1065,
                    "gua_card_num": 1234,
                    "plate_num": "皖M57618",
                    "ve_id_num": "123456",
                    "elect_brand": "奥迪300",
                    "buy_date": "2018-05-09",
                    "elect_color": "红色",
                    "motor_num": "1324j54_d",
                    "note": "外地车牌号",
                    "pro_id": 340000,
                    "city_id": 340100,
                    "area_id": 340104,
                    "elect_type": 4,
                    "insur_detail": 1,
                    "elect_pic": "http://42.121.130.177:8080/data/picture/elect/electPic/electPic1234_1526542305075.jpg",
                    "indentity_card_pic": "http://42.121.130.177:8080/data/picture/elect/indCardPic/indCardPic1234_1526542305359.jpg",
                    "owner_tele": "13685462102",
                    "owner_name": "荣",
                    "owner_address": "安徽合肥",
                    "owner_id": "312215799810200000",
                    "recorder_id": 11,
                    "recorder_time": "2018-05-17 15:31:48.0",
                    "elect_state": 2
                },
                "provinceName": "安徽省",
                "cityName": "合肥市",
                "areaName": "蜀山区",
                "recordName": "root"
            }
        ],
        "firstPage": 1,
        "prePage": 0,
        "nextPage": 1,
        "lastPage": 1,
        "isFirstPage": false,
        "isLastPage": false,
        "hasPreviousPage": false,
        "hasNextPage": true,
        "navigatePages": 8,
        "navigatepageNums": [
            1
        ]
    }
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 4001,
    "message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增根据条件查询车辆接口
   
## 接口简介
5.删除车辆接口

## 接口详情

### 请求地址
/i/electSysUserApp/deleteElectByID

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| electID | Integer | 是 | 车辆id | - | 1065 |
| token | String | 是 | token | - | 752f83260d86de91af8d26aaf2c96e3d9d2a1a1d |

### 返回正确JSON示例
```javascript
{
    "status": 1001,
    "message": "删除成功",
    "success": true
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 4001,
    "message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增删除车辆接口

## 接口简介
6.批量删除车辆接口

## 接口详情

### 请求地址
/i/electSysUserApp/deleteElectByIDs

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| electIDs | Integer[] | 是 | 车辆ids | - | [1065,1064] |
| token | String | 是 | token | - | 752f83260d86de91af8d26aaf2c96e3d9d2a1a1d |

### 返回正确JSON示例
```javascript
{
    "status": 1001,
    "message": "删除成功",
    "success": true
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 4001,
    "message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增批量删除车辆接口

## 接口简介
7.查询已备案车辆数量

## 接口详情

### 请求地址
/i/electSysUserApp/findElectsNum

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | f5e725c9eeb1b4fa659f4fefc5f4bc91db58f132 |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": 7
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 4001,
    "message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2018-06-06】  
   新增查询已备案车辆数量接口

## 接口简介
8.根据车辆的防盗芯片编号返回车辆的车牌号

## 接口详情

### 请求地址
/i/electSysUserApp/findPlateNumByGuaCardNum

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | f5e725c9eeb1b4fa659f4fefc5f4bc91db58f132 |
| guaCardNum | Integer | 是 | 防盗芯片编号 | - | 2515435 |

### 返回正确JSON示例
```javascript
{
"success": true,
"code": 1001,
"message": "查询成功",
"data": "13"  //车牌号
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 4001,
"message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2019-04-13】
新增根据车辆的防盗芯片编号返回车辆的车牌号接口，为手持机提供服务

## 接口简介
9.跟用户的token获取用户所在的区域，并获取到该区域内所有的黑名单车辆

## 接口详情

### 请求地址
/i/electSysUserApp/findBlackElectsByToken

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | f5e725c9eeb1b4fa659f4fefc5f4bc91db58f132 |

### 返回正确JSON示例
```javascript
{
"success": true,
"code": 1001,
"message": "查询成功",
"data": [
{
"elect_id": 1383, //车辆id
"gua_card_num": 2515435, //防盗芯片编号
"plate_num": "13", //车牌号
"pro_id": 320000,
"city_id": 320700,
"area_id": 320723,
"elect_type": 2,
"insur_detail": 1,
"owner_tele": "13", //车主手机号
"owner_name": "13", //车主姓名
"owner_id": "13", //车主身份证号
"recorder_id": 72,
"recorder_time": "2019-03-27 13:09:10.0",
"elect_state": 2,
"provinceName": "云南省",
"cityName": "德宏傣族景颇族自治州",
"areaName": "芒市"
},
{
"elect_id": 1384,
"gua_card_num": 127944,
"plate_num": "aa",
"pro_id": 320000,
"city_id": 320700,
"area_id": 320723,
"elect_type": 2,
"insur_detail": 2,
"owner_tele": "1",
"owner_name": "test130140",
"owner_id": "1",
"recorder_id": 72,
"recorder_time": "2019-04-11 21:41:24.0",
"elect_state": 2,
"provinceName": "云南省",
"cityName": "德宏傣族景颇族自治州",
"areaName": "芒市"
}
]
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 4001,
"message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2019-04-13】
新增跟用户的token获取用户所在的区域，并获取到该区域内所有的黑名单车辆接口，为手持机提供服务

## 接口简介
10.跟用户的token获取用户所在的区域，并获取到该区域内的登记车辆统计图表数据

## 接口详情

### 请求地址
/i/electSysUserApp/findElectDateCount

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | f5e725c9eeb1b4fa659f4fefc5f4bc91db58f132 |
| type | Integer | 是 | type：0、日（当天按小时，默认）1、周 （本周一至今天）2、月（本月一号至今天）3、总（每天的）| - | 1 |

### 返回正确JSON示例
```javascript
{
  "success": true,
  "code": 1001,
  "message": "查询成功",
  "data": [
    {
      "dateKey": "2019-06-10",
      "dateValue": 0
    },
    {
      "dateKey": "2019-06-11",
      "dateValue": 0
    },
    {
      "dateKey": "2019-06-12",
      "dateValue": 0
    },
    {
      "dateKey": "2019-06-13",
      "dateValue": 0
    }
  ]
}
// 如果type=0
{
  "success": true,
  "code": 1001,
  "message": "查询成功",
  "data": [
    {
      "dateKey": "10:00",
      "dateValue": 1
    }
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 4001,
"message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2019-06-13】
新增跟用户的token获取用户所在的区域，并获取到该区域内的登记车辆统计图表数据，为手持机提供服务


## 接口简介
11.跟用户的token获取用户所在的区域，并获取到该区域内的丢失车辆报警统计（近7天）图表数据

## 接口详情

### 请求地址
/i/electSysUserApp/findMissingVehicleAlarmCount

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | f5e725c9eeb1b4fa659f4fefc5f4bc91db58f132 |

### 返回正确JSON示例
```javascript
{
  "success": true,
  "code": 1001,
  "message": "查询成功",
  "data": [
    {
      "dateKey": "2019-06-07",
      "dateValue": 0
    },
    {
      "dateKey": "2019-06-08",
      "dateValue": 0
    },
    {
      "dateKey": "2019-06-09",
      "dateValue": 0
    },
    {
      "dateKey": "2019-06-10",
      "dateValue": 0
    },
    {
      "dateKey": "2019-06-11",
      "dateValue": 0
    },
    {
      "dateKey": "2019-06-12",
      "dateValue": 0
    },
    {
      "dateKey": "2019-06-13",
      "dateValue": 0
    }
  ]
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 4001,
"message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2019-06-13】
新增跟用户的token获取用户所在的区域，并获取到该区域内的丢失车辆报警统计（近7天）图表数据，为手持机提供服务


## 接口简介
12.跟用户的token获取用户所在的区域，并获取到该区域内的基站数和在线离线的数量统计

## 接口详情

### 请求地址
/i/electSysUserApp/findStationCount

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | f5e725c9eeb1b4fa659f4fefc5f4bc91db58f132 |

### 返回正确JSON示例
```javascript
{
  "success": true,
  "code": 1001,
  "message": "查询成功",
  "data": {
    "stationSum": 50,//总
    "stationOnLineSum": 49,//在线
    "stationOffLineSum": 1//离线
  }
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 4001,
"message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2019-06-13】
新增跟用户的token获取用户所在的区域，并获取到该区域内的基站数和在线离线的数量统计，为手持机提供服务


## 接口简介
13.跟用户的token获取用户所在的区域，并获取到该区域内的黑名单数和未处理与已处理的数量统计

## 接口详情

### 请求地址
/i/electSysUserApp/findAlarmCount

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | f5e725c9eeb1b4fa659f4fefc5f4bc91db58f132 |

### 返回正确JSON示例
```javascript
{
  "success": true,
  "code": 1001,
  "message": "查询成功",
  "data": {
    "electBlacklistSum": 0,//黑名单数
    "untreatedBlacklistSum": 0,//未处理
    "processedBlacklistSum": 0//已处理
  }
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 4001,
"message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2019-06-13】
新增跟用户的token获取用户所在的区域，并获取到该区域内的黑名单数和未处理与已处理的数量统计，为手持机提供服务


## 接口简介
14.跟用户的token获取用户所在的区域，并获取到该区域内的查询已备案车辆的数量以及其他三种统计值

## 接口详情

### 请求地址
/i/electSysUserApp/findElectsCount

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | f5e725c9eeb1b4fa659f4fefc5f4bc91db58f132 |

### 返回正确JSON示例
```javascript
{
  "success": true,
  "code": 1001,
  "message": "查询成功",
  "data": {
    "electRegisterSum": 6,//登记车辆数
    "electAlarmSum": 0,//报警总数
    "electBlacklistSum": 0,//黑名单数
    "electOnLineSum": 1//今天活动车辆数
  }
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 4001,
"message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2019-06-13】
新增跟用户的token获取用户所在的区域，并获取到该区域内的查询已备案车辆的数量以及其他三种统计值，为手持机提供服务



## 接口简介
15.跟用户的token获取用户所在的区域，获取该用户下的车辆的报警次数列表

## 接口详情

### 请求地址
/i/electSysUserApp/findElectAlarmList

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 0a26f7aa7bbc5a81aede27c10584cfb4feb30395 |
| pageNum | Integer | 是 | 页码 | - | 1 |
| pageSize | Integer | 是 | 一页的数量 | - | 10 |
| plateNum | String | 否 | 车牌号 | - | 京74186 |
| startTime | String | 否 | 所属开始时间 | - | 2018-11-12 11:11:11 |
| endTime | String | 否 | 所属结束时间 | - | 2018-11-13 11:11:11 |

### 返回正确JSON示例
```javascript
{
  "success": true,
  "code": 1001,
  "message": "查询成功",
  "data": {
    "pageNum": 0,
    "pageSize": 3,
    "size": 3,
    "startRow": 1,
    "endRow": 3,
    "total": 11,
    "pages": 4,
    "list": [
      {
        "electAlarm": {
          "elect_alarm_id": 69512,
          "alarm_gua_card_num": 2509446,
          "alarm_station_phy_num": 29113,
          "alarm_time": "2019-06-19 11:03:58.0"
        },
        "station": {
          "station_id": 1243,
          "station_phy_num": 29113,
          "station_name": "县政府",
          "longitude": "119.245021",
          "latitude": "34.291309",
          "station_type": "SP-RFS-336-391",
          "station_status": 0,
          "install_date": "2019-02-26 00:00:41.0",
          "stick_num": "123123",
          "station_address": "江苏省,连云港市,灌云县, 建设西路,",
          "pro_id": 320000,
          "city_id": 320700,
          "area_id": 320723
        },
        "electrombile": {
          "elect_id": 1526,
          "gua_card_num": 2509446,
          "plate_num": "79435",
          "ve_id_num": "cbsdk",
          "elect_brand": "",
          "buy_date": "2019-06-08",
          "elect_color": "",
          "pro_id": 530000,
          "city_id": 533100,
          "area_id": 533103,
          "elect_type": 2,
          "insur_detail": 2,
          "elect_pic": "http://emsiot.oss-cn-hangzhou.aliyuncs.com/electPic/B2C250EF-34D0-40D4-8056-E94BE0343E3D.jpg",
          "indentity_card_pic": "https://emsiot.oss-cn-hangzhou.aliyuncs.com/picture/ownerPic/34112519940816546X_h.jpg",
          "record_pic": "",
          "install_card_pic": "",
          "owner_tele": "13695654027",
          "owner_name": "毕肖",
          "owner_address": "安徽省定远县毕桥镇毕加村王仙组18号",
          "owner_id": "34112519880811634X",
          "recorder_id": 49,
          "recorder_time": "2019-06-06 00:13:40.0",
          "elect_state": 2,
          "insur_pic": "",
          "tele_fee_pic": "",
          "lock_status": 1,
          "lock_address": "江苏省,连云港市,灌云县, 建设西路,",
          "lock_station": "县政府",
          "lock_time": "2019-06-22 10:05:13",
          "alarm_sms": 0,
          "owner_id_type": "二代身份证",
          "owner_sex": "女",
          "owner_nationality": "汉",
          "owner_id_issuing_authority": "云南县公安局",
          "owner_id_useful_life": "2017.10.06-2027.10.06",
          "owner_born": "1994年8月16日",
          "provinceName": "云南省",
          "cityName": "德宏傣族景颇族自治州",
          "areaName": "芒市"
        }
      }
      ],
    "firstPage": 1,
    "prePage": 0,
    "nextPage": 1,
    "lastPage": 4,
    "isFirstPage": false,
    "isLastPage": false,
    "hasPreviousPage": false,
    "hasNextPage": true,
    "navigatePages": 8,
    "navigatepageNums": [
      1,
      2,
      3,
      4
    ]
  }
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 4001,
"message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2019-06-13】
新增跟用户的token获取用户所在的区域，获取该用户下的车辆的报警次数列表，为手持机提供服务


## 接口简介
16.跟用户的token获取用户所在的区域，获取该用户下的车辆的当天在线活跃车辆列表

## 接口详情

### 请求地址
/i/electSysUserApp/findElectOnLineList

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 0a26f7aa7bbc5a81aede27c10584cfb4feb30395 |
| pageNum | Integer | 是 | 页码 | - | 1 |
| pageSize | Integer | 是 | 一页的数量 | - | 10 |
| electState | Integer | 否 | 车辆状态：（1：正常；2：黑名单） | - |1 |
| insurDetail | Integer | 否 | 投保明细（1：投保；2：不投保）） | - | 1 |
| plateNum | String | 否 | 车牌号 | - | 京74186 |


### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": {
        "pageNum": 0,
        "pageSize": 10,
        "size": 1,
        "startRow": 1,
        "endRow": 1,
        "total": 1,
        "pages": 1,
        "list": [
            {
                "electrombile": {
                    "elect_id": 1065,
                    "gua_card_num": 1234,
                    "plate_num": "皖M57618",
                    "ve_id_num": "123456",
                    "elect_brand": "奥迪300",
                    "buy_date": "2018-05-09",
                    "elect_color": "红色",
                    "motor_num": "1324j54_d",
                    "note": "外地车牌号",
                    "pro_id": 340000,
                    "city_id": 340100,
                    "area_id": 340104,
                    "elect_type": 4,
                    "insur_detail": 1,
                    "elect_pic": "http://42.121.130.177:8080/data/picture/elect/electPic/electPic1234_1526542305075.jpg",
                    "indentity_card_pic": "http://42.121.130.177:8080/data/picture/elect/indCardPic/indCardPic1234_1526542305359.jpg",
                    "owner_tele": "13685462102",
                    "owner_name": "荣",
                    "owner_address": "安徽合肥",
                    "owner_id": "312215799810200000",
                    "recorder_id": 11,
                    "recorder_time": "2018-05-17 15:31:48.0",
                    "elect_state": 2,
                    "lock_status": 0,
                    "alarm_sms": 0
                },
                "provinceName": "安徽省",
                "cityName": "合肥市",
                "areaName": "蜀山区",
                "recordName": "root"
            }
        ],
        "firstPage": 1,
        "prePage": 0,
        "nextPage": 1,
        "lastPage": 1,
        "isFirstPage": false,
        "isLastPage": false,
        "hasPreviousPage": false,
        "hasNextPage": true,
        "navigatePages": 8,
        "navigatepageNums": [
            1
        ]
    }
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 4001,
"message": "登录失效，请先登录"
}
```

### 备注说明
无

### 修改日志
- 【2019-06-13】
新增跟用户的token获取用户所在的区域，获取该用户下的车辆的当天在线活跃车辆列表，为手持机提供服务