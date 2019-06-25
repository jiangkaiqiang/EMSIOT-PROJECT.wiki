# 省市区
>维护人员：**jiangkaiqiang**  
>创建时间：2018-05-22

## 接口简介
1.获得全部省

## 接口详情

### 请求地址
/i/cityApp/findProvinceList

### 请求类型
GET

### 请求参数
无

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": [
        {
            "_id": 1,
            "name": "北京市",
            "province_id": "110000"
        },
        {
            "_id": 2,
            "name": "天津市",
            "province_id": "120000"
        },
        {
            "_id": 3,
            "name": "河北省",
            "province_id": "130000"
        },
        {
            "_id": 4,
            "name": "山西省",
            "province_id": "140000"
        },
        {
            "_id": 5,
            "name": "内蒙古自治区",
            "province_id": "150000"
        },
        {
            "_id": 6,
            "name": "辽宁省",
            "province_id": "210000"
        },
        {
            "_id": 7,
            "name": "吉林省",
            "province_id": "220000"
        },
        {
            "_id": 8,
            "name": "黑龙江省",
            "province_id": "230000"
        },
        {
            "_id": 9,
            "name": "上海市",
            "province_id": "310000"
        },
        {
            "_id": 10,
            "name": "江苏省",
            "province_id": "320000"
        },
        {
            "_id": 11,
            "name": "浙江省",
            "province_id": "330000"
        },
        {
            "_id": 12,
            "name": "安徽省",
            "province_id": "340000"
        },
        {
            "_id": 13,
            "name": "福建省",
            "province_id": "350000"
        },
        {
            "_id": 14,
            "name": "江西省",
            "province_id": "360000"
        },
        {
            "_id": 15,
            "name": "山东省",
            "province_id": "370000"
        },
        {
            "_id": 16,
            "name": "河南省",
            "province_id": "410000"
        },
        {
            "_id": 17,
            "name": "湖北省",
            "province_id": "420000"
        },
        {
            "_id": 18,
            "name": "湖南省",
            "province_id": "430000"
        },
        {
            "_id": 19,
            "name": "广东省",
            "province_id": "440000"
        },
        {
            "_id": 20,
            "name": "广西壮族自治区",
            "province_id": "450000"
        },
        {
            "_id": 21,
            "name": "海南省",
            "province_id": "460000"
        },
        {
            "_id": 22,
            "name": "重庆市",
            "province_id": "500000"
        },
        {
            "_id": 23,
            "name": "四川省",
            "province_id": "510000"
        },
        {
            "_id": 24,
            "name": "贵州省",
            "province_id": "520000"
        },
        {
            "_id": 25,
            "name": "云南省",
            "province_id": "530000"
        },
        {
            "_id": 26,
            "name": "西藏自治区",
            "province_id": "540000"
        },
        {
            "_id": 27,
            "name": "陕西省",
            "province_id": "610000"
        },
        {
            "_id": 28,
            "name": "甘肃省",
            "province_id": "620000"
        },
        {
            "_id": 29,
            "name": "青海省",
            "province_id": "630000"
        },
        {
            "_id": 30,
            "name": "宁夏回族自治区",
            "province_id": "640000"
        },
        {
            "_id": 31,
            "name": "新疆维吾尔自治区",
            "province_id": "650000"
        },
        {
            "_id": 32,
            "name": "台湾省",
            "province_id": "710000"
        },
        {
            "_id": 33,
            "name": "香港特别行政区",
            "province_id": "810000"
        },
        {
            "_id": 34,
            "name": "澳门特别行政区",
            "province_id": "820000"
        }
    ]
}
```
### 返回错误JSON示例


### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增获得所有省接口

## 接口简介
2.根据省ID获取所有市

## 接口详情

### 请求地址
/i/cityApp/findCitysByProvinceId

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| provinceID | Integer | 是 | 省ID | - | 370000 |

### 返回正确JSON示例
```javascript
{"success":true,"code":1001,"message":"查询成功","data":[{"_id":135,"city_id":"370100","name":"济南市","province_id":"370000"},{"_id":136,"city_id":"370200","name":"青岛市","province_id":"370000"},{"_id":137,"city_id":"370300","name":"淄博市","province_id":"370000"},{"_id":138,"city_id":"370400","name":"枣庄市","province_id":"370000"},{"_id":139,"city_id":"370500","name":"东营市","province_id":"370000"},{"_id":140,"city_id":"370600","name":"烟台市","province_id":"370000"},{"_id":141,"city_id":"370700","name":"潍坊市","province_id":"370000"},{"_id":142,"city_id":"370800","name":"济宁市","province_id":"370000"},{"_id":143,"city_id":"370900","name":"泰安市","province_id":"370000"},{"_id":144,"city_id":"371000","name":"威海市","province_id":"370000"},{"_id":145,"city_id":"371100","name":"日照市","province_id":"370000"},{"_id":146,"city_id":"371200","name":"莱芜市","province_id":"370000"},{"_id":147,"city_id":"371300","name":"临沂市","province_id":"370000"},{"_id":148,"city_id":"371400","name":"德州市","province_id":"370000"},{"_id":149,"city_id":"371500","name":"聊城市","province_id":"370000"},{"_id":150,"city_id":"371600","name":"滨州市","province_id":"370000"},{"_id":151,"city_id":"371700","name":"菏泽市","province_id":"370000"}]}
```
### 返回错误JSON示例


### 备注说明
无

### 修改日志
- 【2018-05-22】  
   根据省ID获取所有市

## 接口简介
3.根据市ID获取所有区

## 接口详情

### 请求地址
/i/cityApp/findAreasByCityId

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| cityID | Integer | 是 | 市ID | - | 370700 |



### 返回正确JSON示例
```javascript
{"success":true,"code":1001,"message":"查询成功","data":[{"_id":1386,"name":"市辖区","area_id":"370701","city_id":"370700"},{"_id":1387,"name":"潍城区","area_id":"370702","city_id":"370700"},{"_id":1388,"name":"寒亭区","area_id":"370703","city_id":"370700"},{"_id":1389,"name":"坊子区","area_id":"370704","city_id":"370700"},{"_id":1390,"name":"奎文区","area_id":"370705","city_id":"370700"},{"_id":1391,"name":"临朐县","area_id":"370724","city_id":"370700"},{"_id":1392,"name":"昌乐县","area_id":"370725","city_id":"370700"},{"_id":1393,"name":"青州市","area_id":"370781","city_id":"370700"},{"_id":1394,"name":"诸城市","area_id":"370782","city_id":"370700"},{"_id":1395,"name":"寿光市","area_id":"370783","city_id":"370700"},{"_id":1396,"name":"安丘市","area_id":"370784","city_id":"370700"},{"_id":1397,"name":"高密市","area_id":"370785","city_id":"370700"},{"_id":1398,"name":"昌邑市","area_id":"370786","city_id":"370700"}]}
```
### 返回错误JSON示例


### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增根据市ID获取所有区
  
## 接口简介
4.锁定管理员位置

## 接口详情

### 请求地址
/i/cityApp/findCityNameByUser

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 752f83260d86de91af8d26aaf2c96e3d9d2a1a1d |

### 返回正确JSON示例
```javascript
{"success":true,"code":1001,"message":"查询成功","data":{"name":"上海"}}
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
根据管理员的token直接定位该管理员所属的区域（超级管理员默认定位上海，如果是省管理员则定位到省会）

### 修改日志
- 【2018-05-22】  
   新增锁定管理员位置接口

## 接口简介
5.获取当前管理员的省市区

## 接口详情

### 请求地址
/i/cityApp/findCityByUser (管理端)

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 653f53e3e5258bab4eb52072d7eb1d4e173cec0e |

### 返回正确JSON示例
```javascript
{
  "success": true,
  "code": 1001,
  "message": "查询成功",
  "data": {
    "provinceId": 530000,
    "provinceName": "云南省",
    "cityId": 533100,
    "cityName": "德宏傣族景颇族自治州",
    "areaId": 533103,
    "areaName": "芒市"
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
根据管理员的token直接定位该管理员所属的省市区

### 修改日志
- 【2018-05-22】  
   新增获取当前管理员的省市区