# 电动车管理系统管理员模块-管理员相关接口
>维护人员：**jiangkaiqiang**  
>创建时间：2018-05-22

## 接口简介
1.管理员登录接口

## 接口详情

### 请求地址
/i/SysUserApp/login

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| sysUserName | String | 是 | 管理员账户 | - | root |
| password | String | 是 | 管理员密码 | - | root |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "登录成功",
    "data": "752f83260d86de91af8d26aaf2c96e3d9d2a1a1d" //token
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 3001,
    "message": "用户名和密码不能为空"
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增管理员登录接口

## 接口简介
2.查询登录状态接口，返回用户信息

## 接口详情

### 请求地址
/i/SysUserApp/findSysUser

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 752f83260d86de91af8d26aaf2c96e3d9d2a1a1d |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1,
    "message": "用户已登录",
    "data": {
        "user_id": 11,
        "user_name": "root",
        "nickname": "change21321",
        "password": "********",
        "opt_power": 1,
        "menu_power": "console;traceSearch;location;electManage;electRecord;blackManage;alarmTrack;electAdd;electDelete;electExport;electEdit;blackAdd;blackDelete;blackEdit;alarmDelete;stationManageWhole;stationManage;stationDeviceManage;stationAdd;stationDelete;stationDeviceDelete;stationDeviceUpdate;specialAreaManage;limitAreaManage;sensitiveAreaManage;AreaAlarmManage;limitAlarmManage;sensitiveAlarmManage;dataAnalysis;userManage;userAdd;userDelete;userEdit",
        "area_power": "-1",
        "pro_power": "-1",
        "city_power": "-1",
        "login_time": "May 22, 2018 8:28:49 PM",
        "create_time": "May 6, 2018 11:19:14 AM",
        "user_tel": "111111112321"
    }
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 4001,
    "message": "登录已过期，请重新登录"
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增查询用户状态接口

## 接口简介
3.管理员注销接口

## 接口详情

### 请求地址
/i/SysUserApp/logout

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 752f83260d86de91af8d26aaf2c96e3d9d2a1a1d |


### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "注销成功"
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 3001,
    "message": "请输入token"
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增管理员注销接口
  
## 接口简介
4.管理员修改密码接口

## 接口详情

### 请求地址
/i/SysUserApp/changePwd

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| sysUserID | Integer | 是 | 管理员id | - | 11 |
| password | String | 是 | 修改之后的管理员密码 | - | root123 |
| token | String | 是 | token | - | 752f83260d86de91af8d26aaf2c96e3d9d2a1a1d |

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
    "code": 4001,
    "message": "登录失效，请先登录"
}
```

### 备注说明
修改成功之后会自动清除token，需要重新登录

### 修改日志
- 【2018-05-22】  
   新增管理员修改密码接口
   
## 接口简介
5.查询所有管理员，For电动车筛选

## 接口详情

### 请求地址
/i/SysUserApp/findAllUsers

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 009dba3aa9ec935021113f7efdb5ea4726a91158 |


### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "查询成功",
    "data": [
        {
            "user_id": 45,
            "user_name": "kuiwen"
        },
        {
            "user_id": 44,
            "user_name": "changyi"
        },
        {
            "user_id": 43,
            "user_name": "qingdao"
        },
        {
            "user_id": 42,
            "user_name": "weifang"
        },
        {
            "user_id": 40,
            "user_name": "shandong"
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
   新增查询所有管理员，For电动车筛选接口
