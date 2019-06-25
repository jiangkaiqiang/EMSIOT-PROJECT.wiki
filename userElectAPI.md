# 电动车管理系统个人用户模块-电动车管理相关接口
>维护人员：**jiangkaiqiang**  
>创建时间：2018-06-07

## 接口简介
1.根据车辆ID查询车辆

## 接口详情

### 请求地址
/i/electUserApp/findElectByID

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| electID | Integer | 是 |车辆id | - |1060 |
| token | String | 是 |token | - | bf0e32aceb5b16bd495ff1bc5c9a792077f45598 |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": {
        "elect_id": 1060,
        "gua_card_num": 111111,
        "plate_num": "FMC2192",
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
        "owner_tele": "18512622322",
        "owner_name": "沈先生",
        "owner_address": "江西www",
        "owner_id": "38121228891922",
        "recorder_id": 11,
        "recorder_time": "2018-05-13 16:38:10.0",
        "elect_state": 2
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
2.查询车辆位置

## 接口详情

### 请求地址
/i/electUserApp/findElectLocation

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| plateNum | String | 是 | 车牌号 | - | FMC2192 |
| token | String | 是 | token | - | 752f83260d86de91af8d26aaf2c96e3d9d2a1a1d |

### 返回正确JSON示例
```javascript
 {
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": {
        "station_id": 1053,
        "station_phy_num": 111111,
        "station_name": "基站",
        "longitude": "117.101071",//经度
        "latitude": "36.656272",//纬度
        "station_type": "SP-RFS-336-391",
        "station_status": 0,
        "install_date": "2018-05-16 05:05:54.0",
        "soft_version": "1",
        "contact_person": "姜先生",
        "contact_tele": "19621652281",
        "stick_num": "123123",
        "install_pic": "http://42.121.130.177:8080/data/picture/station/stationPic/electPic111111_1526202773365.jpg",
        "station_address": "山东省,济南市,历下区, 霞景路,"
    }
}
```
### 返回错误JSON示例
```javascript
{
    "success": true,
    "code": 0,
    "message": "未查询到车辆的位置信息"
}
```

### 备注说明
只需要拿到经纬度，直接定位到该经纬度的位置就可以

### 修改日志
- 【2018-05-22】  
   新增查询车辆位置接口

## 接口简介
3.查询车辆轨迹

## 接口详情

### 请求地址
/i/electUserApp/findElectTrace

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| plateNum | String | 是 | 车牌号 | - | FMC2192 |
| startTimeForTrace | String | 是 | 查询开始时间 | - | 2018-05-13 17:26:06 |
| endTimeForTrace | String | 是 | 查询结束时间 | - | 2018-05-14 17:26:06 |
| token | String | 是 | token | - | 53c8fe8339dfebda04882ef48b234311828b3fb3 |

### 返回正确JSON示例
```javascript
 {
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": [
        {
            "crossTime": "2018-05-13 17:26:08.0",
            "station": {
                "station_id": 1055,
                "station_phy_num": 333333,
                "station_name": "基站3",
                "longitude": "116.003666",//经度
                "latitude": "29.710713",//纬度
                "station_type": "SP-RFS-336-391",
                "station_status": 0,
                "install_date": "2018-05-15 05:05:21.0",
                "soft_version": "3",
                "contact_person": "杜女士",
                "contact_tele": "1851625612",
                "stick_num": "123123",
                "install_pic": "http://42.121.130.177:8080/data/picture/station/stationPic/electPic333333_1526203044990.jpg",
                "station_address": "江西省,九江市,浔阳区, ,"
            }
        },
        {
            "crossTime": "2018-05-13 17:26:11.0",
            "station": {
                "station_id": 1053,
                "station_phy_num": 111111,
                "station_name": "基站",
                "longitude": "117.101071",
                "latitude": "36.656272",
                "station_type": "SP-RFS-336-391",
                "station_status": 0,
                "install_date": "2018-05-16 05:05:54.0",
                "soft_version": "1",
                "contact_person": "姜先生",
                "contact_tele": "19621652281",
                "stick_num": "123123",
                "install_pic": "http://42.121.130.177:8080/data/picture/station/stationPic/electPic111111_1526202773365.jpg",
                "station_address": "山东省,济南市,历下区, 霞景路,"
            }
        },...
```
### 返回错误JSON示例
```javascript
{
    "success": true,
    "code": 2001,
    "message": "未查询到该车辆的轨迹"
}
```

### 备注说明
暂时只需要拿到经纬度，将其连起来就可以

### 修改日志
- 【2018-05-22】  
   新增查询车辆轨迹接口
   
## 接口简介
4.查询该用户拥有的车辆

## 接口详情

### 请求地址
/i/electUserApp/findMyElect

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 53c8fe8339dfebda04882ef48b234311828b3fb3 |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": [
        {
            "elect_id": 1061,
            "gua_card_num": 222222,
            "plate_num": "FMC2191",
            "ve_id_num": "1231C",
            "elect_brand": "小米",
            "buy_date": "2018-05-15",
            "elect_color": "红色",
            "motor_num": "21a",
            "note": "sas",
            "pro_id": 370000,
            "city_id": 370100,
            "area_id": 370101,
            "elect_type": 3,
            "insur_detail": 1,
            "elect_pic": "http://42.121.130.177:8080/data/picture/elect/electPic/electPic222222_1526200729146.jpg",
            "indentity_card_pic": "http://42.121.130.177:8080/data/picture/elect/indCardPic/indCardPic222222_1526200729255.jpg",
            "record_pic": "http://42.121.130.177:8080/data/picture/elect/recordPic/recordPic222222_1526200729380.jpg",
            "install_card_pic": "http://42.121.130.177:8080/data/picture/elect/installCardPic/installCardPic222222_1526200729536.jpg",
            "owner_tele": "18512622322",
            "owner_name": "沈女士",
            "owner_address": "山东www",
            "owner_id": "38121228891922",
            "recorder_id": 11,
            "recorder_time": "2018-05-13 16:38:49.0",
            "elect_state": 2,
            "lock_status":0,//锁定状态（0、未锁定，1、锁定）
            "lock_address":"",//锁定前的基站地址
            "lock_station":"",//锁定前经过的基站名
            "lock_time":""//锁定时间
        },
        {
            "elect_id": 1060,
            "gua_card_num": 111111,
            "plate_num": "FMC2192",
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
            "owner_tele": "18512622322",
            "owner_name": "沈先生",
            "owner_address": "江西www",
            "owner_id": "38121228891922",
            "recorder_id": 11,
            "recorder_time": "2018-05-13 16:38:10.0",
            "elect_state": 2,
            "lock_status":0,//锁定状态（0、未锁定，1、锁定）
            "lock_address":"",//锁定前的基站地址
            "lock_station":"",//锁定前经过的基站名
            "lock_time":""//锁定时间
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
- 【2018-05-22】  
   新增查询该用户拥有的车辆接口
   
   
## 接口简介
5.添加车辆报警

## 接口详情

### 请求地址
/i/electUserApp/addElectAlarm

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| plate_num | String | 是 | 车牌号 | - | FMC2192 |
| case_occur_time | String | 否 | 案件发生时间 | - | 2018-05-13 17:26:06 |
| case_address_type | String | 否 | 案件发生地址类型 | - | 商场 |
| case_detail | String | 否 | 案件详情 | - | 车辆被盗 |
| detail_address | String | 否 | 案件发生详细地址 | - | 山东省，济南市，历下区，193号 |
| token | String | 是 | token | - | 53c8fe8339dfebda04882ef48b234311828b3fb3 |

### 返回正确JSON示例
```javascript
 {
    "success": true,
    "code": 1001,
    "message": "添加成功"
}
```
### 返回错误JSON示例
```javascript
{
    "status": 3001,
    "message": "该车牌号不存在！",
    "success": true
}
{
    "status": 3001,
    "message": "该车辆已经报警成功！",
    "success": true
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增添加车辆报警接口
   
   
## 接口简介
6.查询该用户所有的报警信息

## 接口详情

### 请求地址
/i/electUserApp/findMyAlarmElectsList

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 |token | - | bf0e32aceb5b16bd495ff1bc5c9a792077f45598 |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": [
        {
      "blackelect": {
        "black_id": 305,
        "plate_num": "jskl638",
        "owner_tele": "13695654027",
        "owner_name": "张三",
        "pro_id": 130000,
        "city_id": 139000,
        "area_id": 139002,
        "case_address": "河北省省直辖县级行政区划辛集市",
        "case_address_type": "医院",
        "deal_status": 2,
        "comfirm_sysuser_name": "mangshi",
        "deal_sysuser_name": "mangshi",
        "deal_sysuser_time": "2019-06-05 21:38:58.0"
      },
      "electrombile": {
        "elect_id": 1497,
        "gua_card_num": 64381,
        "plate_num": "jskl638",
        "pro_id": 530000,
        "city_id": 533100,
        "area_id": 533103,
        "elect_type": 2,
        "insur_detail": 2,
        "elect_pic": "https://emsiot.oss-cn-hangzhou.aliyuncs.com/picture/electPic/64381_1559740139636.jpg",
        "record_pic": "https://emsiot.oss-cn-hangzhou.aliyuncs.com/picture/recordPic/64381_1559740139870.jpg",
        "install_card_pic": "https://emsiot.oss-cn-hangzhou.aliyuncs.com/picture/installCardPic/64381_1559740139901.jpg",
        "owner_tele": "13695654027",
        "owner_name": "张三",
        "owner_address": "安徽省庐江县泥河镇泥河组",
        "owner_id": "342622198204156474",
        "recorder_id": 49,
        "recorder_time": "2019-06-05 21:06:03.0",
        "elect_state": 1,
        "insur_pic": "https://emsiot.oss-cn-hangzhou.aliyuncs.com/picture/insurPic/64381_1559740139933.jpg",
        "tele_fee_pic": "https://emsiot.oss-cn-hangzhou.aliyuncs.com/picture/telefeePic/64381_1559740141573.jpg",
        "lock_status": 0,
        "alarm_sms": 0,
        "owner_id_type": "二代身份证",
        "owner_sex": "男",
        "owner_nationality": "汉",
        "owner_id_issuing_authority": "庐江县公安局",
        "owner_id_useful_life": "2016.09.27-2036.09.27",
        "owner_born": "1987年4月15日"
      }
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
- 【2018-05-22】  
   新增查询该用户所有的报警信息接口

## 接口简介
7.删除、取消报警

## 接口详情

### 请求地址
/i/electUserApp/deleteMyAlarmElect

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 |token | - | bf0e32aceb5b16bd495ff1bc5c9a792077f45598 |
| blackID | Integer | 是 |报警id | - | 124 |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "删除成功"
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
- 【2018-07-14】  
   新增删除、取消报警接口


## 接口简介
8.修改布防状态

## 接口详情

### 请求地址
/i/electUserApp/lockMyElect

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 |token | - | bf0e32aceb5b16bd495ff1bc5c9a792077f45598 |
| plateNum | String | 是 |车牌号 | - | FMC2192 |
| lockStatus | Integer | 是 |修改状态 | - | 1（0、未锁定，1、锁定） |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "修改成功"
}
```

### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 4001,
    "message": "登录失效，请先登录"
}
{
    "success": false,
    "code": 3001,
    "message": "该车牌号不存在！"
}
{
    "success": false,
    "code": 2001,
    "message": "该车牌号未经过任何基站,无法锁定！"
}
{
    "success": false,
    "code": 5001,
    "message": "该用户已有布防车辆，（仅限布防单个车辆）！"
}
```
### 备注说明
无

### 修改日志
- 【2019-05-14】  
   修改布防状态 接口


## 接口简介
9.查询布防记录

## 接口详情

### 请求地址
/i/electUserApp/lockMyElectTrack

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 |token | - | bf0e32aceb5b16bd495ff1bc5c9a792077f45598 |
| plateNum | String | 是 |车牌号 | - | FMC2192 |
| lockTime | String | 是 |布防时间 | - | 2019-06-12 14:14:54 |

### 返回正确JSON示例
```javascript
{
  "success": true,
  "code": 1001,
  "message": "查询成功",
  "data": [
    {
      "plateNum": "京74186",
      "lockTime": "2019-06-12 14:14:54",
      "traceStation": [
        {
          "crossTime": "2019-06-12 14:15:08",
          "station": {
            "station_phy_num": 28973,
            "station_name": "团结大街美好家园购物中心",
            "longitude": "98.592623",
            "latitude": "24.446866",
            "station_address": "云南省,德宏傣族景颇族自治州,芒市, 团结大街,114号"
          }
        },
        {
          "crossTime": "2019-06-12 14:16:31",
          "station": {
            "station_phy_num": 28992,
            "station_name": "德宏州老公安局",
            "longitude": "98.5881",
            "latitude": "24.452026",
            "station_address": "云南省,德宏傣族景颇族自治州,芒市, 芒市大街,32号"
          }
        },
        {
          "crossTime": "2019-06-12 14:17:20",
          "station": {
            "station_phy_num": 28950,
            "station_name": "团结大街南马路",
            "longitude": "98.593719",
            "latitude": "24.448786",
            "station_address": "云南省,德宏傣族景颇族自治州,芒市, 团结大街,73"
          }
        }
      ]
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
{
    "success": false,
    "code": 3001,
    "message": "该车牌号不存在！"
}
{
    "success": false,
    "code": 3001,
    "message": "该车牌号未经过任何基站！"
}

```
### 备注说明
无

### 修改日志
- 【2019-06-12】  
   查询布防记录 接口