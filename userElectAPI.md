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
只需要拿到经纬度就可以

### 修改日志
- 【2018-05-22】  
   新增查询车辆位置接口
   
## 接口简介
5.删除车辆接口

## 接口详情

### 请求地址
/i/SysUserApp/deleteElectByID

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
/i/SysUserApp/deleteElectByIDs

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

