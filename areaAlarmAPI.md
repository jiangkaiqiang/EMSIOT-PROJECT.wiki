# 电动车管理系统PC-区域报警相关接口
>维护人员：**jiangkaiqiang**  
>创建时间：2018-06-30

## 接口简介
1.根据条件查询报警信息

## 接口详情

### 请求地址
/i/limitareaalarm/findAllLimitAreaAlarmByOptions

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| pageNum | Integer | 是 |第几页（页码） | - |1 |
| pageSize | Integer | 是 |一页几行 | - | 10 |
| plateNum | String | 是 |车牌号 | - | 新电Q26B58 |
| areaName | String | 是 |区域名 | - | ceshi|
| alarmDateStart | String | 是 |起始时间 | - | yyyy-MM-dd - HH:mm:ss |
| alarmDateEnd | String | 是 |结束时间 | - | yyyy-MM-dd - HH:mm:ss |
| proPower | Integer | 是 |管理员省权限 | - |320000 |
| cityPower | Integer | 是 |管理员省权限 | - |320700 |
| areaPower | Integer | 是 |管理员省权限 | - |320723 |

### 返回正确JSON示例
```javascript
{
    "status": 1,
    "message": "查询成功",
    "success": true,
    "data": {
        "pageNum": 1,
        "pageSize": 10,
        "size": 7,
        "startRow": 1,
        "endRow": 7,
        "total": 7,
        "pages": 1,
        "list": [
            {
                "alarm_id": 4,
                "area_type": 2,
                "area_name": "ceshi",
                "enter_plate_num": "新电Q26B58",
                "enter_time": "Jun 30, 2018 11:56:02 AM",
                "process_state": 0
            },
            {
                "alarm_id": 2,
                "area_type": 2,
                "area_name": "测试区",
                "enter_plate_num": "新电QM6397",
                "enter_time": "Jun 30, 2018 11:23:37 AM",
                "process_state": 0
            },
            {
                "alarm_id": 3,
                "area_type": 2,
                "area_name": "ceshi",
                "enter_plate_num": "新电Q60b80",
                "enter_time": "Jun 30, 2018 11:56:02 AM",
                "process_state": 0
            },
            {
                "alarm_id": 5,
                "area_type": 2,
                "area_name": "ceshi",
                "enter_plate_num": "新电Q97H34",
                "enter_time": "Jun 30, 2018 11:56:02 AM",
                "process_state": 0
            },
            {
                "alarm_id": 6,
                "area_type": 2,
                "area_name": "测试区",
                "enter_plate_num": "新电Q20B81",
                "enter_time": "Jun 30, 2018 11:23:37 AM",
                "process_state": 0
            },
            {
                "alarm_id": 7,
                "area_type": 2,
                "area_name": "测试区",
                "enter_plate_num": "新电QR6653",
                "enter_time": "Jun 30, 2018 11:23:37 AM",
                "process_state": 0
            },
            {
                "alarm_id": 8,
                "area_type": 2,
                "area_name": "ceshi",
                "enter_plate_num": "新电Q37E98",
                "enter_time": "Jun 30, 2018 11:56:02 AM",
                "process_state": 0
            }
        ],
        "firstPage": 1,
        "prePage": 0,
        "nextPage": 0,
        "lastPage": 1,
        "isFirstPage": true,
        "isLastPage": true,
        "hasPreviousPage": false,
        "hasNextPage": false,
        "navigatePages": 8,
        "navigatepageNums": [
            1
        ]
    }
}
```
### 返回错误JSON示例
无
### 备注说明
无

### 修改日志
- 【2018-06-30】  
   新增根据条件查询报警信息接口
   
## 接口简介
2.删除区域报警信息接口

## 接口详情

### 请求地址
/i/limitareaalarm/deletelimitAreaAlarmByID

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| area_alarm_id | Integer | 是 |区域报警id | - |2 |

### 返回正确JSON示例
```javascript
{
    "status": 0,
    "message": "删除成功",
    "success": true
}
```
### 返回错误JSON示例
```javascript
{
    "status": -1,
    "message": "请输入要删除的id",
    "success": false
}
```
### 备注说明
无

### 修改日志
- 【2018-06-30】  
   新增删除区域报警信息接口


## 接口简介
3.批量删除区域报警信息接口

## 接口详情

### 请求地址
/i/limitareaalarm/deleteLimitAreaAlarmByIDs

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| area_alarm_ids | Integer[] | 是 |区域报警ids| - |[2,3,4] |

### 返回正确JSON示例
```javascript
{
    "status": 0,
    "message": "删除成功",
    "success": true
}
```
### 返回错误JSON示例
```javascript
{
    "status": -1,
    "message": "请输入要删除的ids",
    "success": false
}
```
### 备注说明
无

### 修改日志
- 【2018-06-30】  
   新增批量删除区域报警信息接口

  
