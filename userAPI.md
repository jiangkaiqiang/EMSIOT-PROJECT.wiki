# 电动车管理系统个人用户模块-个人用户相关接口
>维护人员：**jiangkaiqiang**  
>创建时间：2018-05-22

## 接口简介
1.个人登录接口

## 接口详情
### 请求地址
/i/UserApp/login

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| appUserName | String | 是 | 个人用户账户 | - | user1 |
| password | String | 是 | 个人用户密码 | - | 123 |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "登录成功",
    "data": "59af6adac8ea8c84b2bb1df61f13ffa34884c8bb"
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 3001,
    "message": "用户名密码错误"
}
```

### 备注说明
无

### 修改日志
- 【2018-05-22】  
   新增个人用户登录接口

## 接口简介
2.查询登录状态接口，返回个人用户信息

## 接口详情

### 请求地址
/i/UserApp/findAppUser

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 59af6adac8ea8c84b2bb1df61f13ffa34884c8bb |

### 返回正确JSON示例
```javascript
{
    "success": true,
    "code": 1001,
    "message": "用户已登录",
    "data": {
        "user_id": 1,
        "user_name": "user1",
        "password": "********",
        "user_tele": "18616527189",
        "login_time": "Jun 7, 2018 11:55:39 AM"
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
   新增查询个人用户状态接口

## 接口简介
3.个人用户注销接口

## 接口详情

### 请求地址
/i/SysUserApp/logout

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| token | String | 是 | token | - | 59af6adac8ea8c84b2bb1df61f13ffa34884c8bb |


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
   新增个人用户注销接口
  
## 接口简介
4.个人用户修改密码接口

## 接口详情

### 请求地址
/i/UserApp/changePwd

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| appUserID | Integer | 是 | 个人用户id | - | 1 |
| password | String | 是 | 修改之后的个人用户密码 | - | 1234 |
| token | String | 是 | token | - | 59af6adac8ea8c84b2bb1df61f13ffa34884c8bb |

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
   新增个人用户修改密码接口
