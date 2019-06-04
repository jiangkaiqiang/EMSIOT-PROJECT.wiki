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
| appUserName | String | 是 | 个人用户账户（用户名或手机号） | - | user1 |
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
        "login_time": "Jun 7, 2018 11:55:39 AM",
        "electCount": 3,
        "alarnCount": 1,
        "haveAddress": false,//是否有选择地址
        "area_name": "东城区",//haveAddress等于true时，就有省市区
        "pro_name": "北京市",
        "city_name": "市辖区",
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

- 【2018-12-03】  
   新增字段：我的车辆数：electCount,我的报警车数：alarnCount
- 【2019-05-30】  
   增加字段：haveAddress是否有选择地址。为true时，会有省市区三个字段，如："pro_id": 530000, "city_id": 533100, "area_id": 533103,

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
| oldPassword | String | 是 | 修改之前的个人用户密码 | - | 1234 |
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
{
"status": 3001,
"message": "旧密码不能为空",
"success": false
}
{
"status": 3001,
"message": "旧密码输入错误",
"success": false
}
```

### 备注说明
修改成功之后会自动清除token，需要重新登录

### 修改日志
- 【2018-05-22】  
   新增个人用户修改密码接口
   
   
## 接口简介
5.获取注册短信验证码接口

## 接口详情

### 请求地址
/i/UserApp/sendSignUpCode

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| telephone | String | 是 | 用户手机号 | - | 18516245109 |

### 返回正确JSON示例
```javascript
{
    "status": 1001,
    "message": "验证码已发送，请查收！",
    "success": true
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 3001,
    "message": "请输入手机号"
}
```
```javascript
{
    "success": false,
    "code": 3001,
    "message": "获取验证码失败"
}
```

### 备注说明
无

### 修改日志
- 【2018-10-14】  
   新增个人用户发送注册手机验证码接口
 

## 接口简介
6.校验手机验证码

## 接口详情

### 请求地址
/i/UserApp/verifySignUpCode

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| signUpCode | String | 是 | 获取到的手机验证码 | - | 28392 |
| telephone | String | 是 | 手机号 | - | 18672131238 |

### 返回正确JSON示例
```javascript
{
    "status": 1001,
    "message": "验证码验证成功",
    "success": true
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 3001,
    "message": "验证码输入错误"
}
```

### 备注说明
无

### 修改日志
- 【2018-10-14】  
   新增个人用户手机验证码校验接口
   

## 接口简介
7.个人用户注册

## 接口详情

### 请求地址
/i/UserApp/addAppUser

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| password | String | 是 | 用户密码 | - | jsi12 |
| userTele | String | 是 | 用户手机号 | - | 18625278292 |
| nickname | String | 是 | 用户昵称 | - | badsy |

### 返回正确JSON示例
```javascript
{
    "status": 1001,
    "message": "注册成功",
    "success": true
}
```
### 返回错误JSON示例
```javascript
{
    "success": false,
    "code": 3001,
    "message": "手机号和密码不能为空"
}
```
```javascript
{
    "success": false,
    "code": 3001,
    "message": "用户手机号已存在"
}
```

### 备注说明
无

### 修改日志
- 【2018-10-14】  
   新增个人用户注册接口

## 接口简介
8.个人用户注册包含验证码

## 接口详情

### 请求地址
/i/UserApp/addAppUserWithSignUpCode

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| password | String | 是 | 用户密码 | - | jsi12 |
| userTele | String | 是 | 用户手机号 | - | 18625278292 |
| nickname | String | 是 | 用户昵称 | - | badsy |
| signUpCode | String | 是 | 注册验证码 | - | SHSH |
| source | Integer | 是 | 注册来源（1：IOS，2：Android，3：小程序） | - | 1 |

### 返回正确JSON示例
```javascript
{
"status": 1001,
"message": "注册成功",
"success": true
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 3001,
"message": "手机号和密码不能为空"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "用户手机号已存在"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "验证码输入错误"
}
```
### 备注说明
无

### 修改日志
- 【2019-05-20】
新增个人用户注册接口包含验证码
- 【2019-05-24】
新增source来源字段

## 接口简介
9.获取登录短信验证码接口

## 接口详情

### 请求地址
/i/UserApp/sendLoginCode

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| telephone | String | 是 | 用户手机号 | - | 18516245109 |

### 返回正确JSON示例
```javascript
{
"status": 1001,
"message": "验证码已发送，请查收！",
"success": true
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 3001,
"message": "请输入手机号"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "获取验证码失败"
}
```

### 备注说明
无

### 修改日志
- 【2019-05-20】
新增个人用户发送登录手机验证码接口

## 接口简介
10.个人登录接口包含验证码

## 接口详情
### 请求地址
/i/UserApp/loginWithLoginCode

### 请求类型
POST

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| appUserName | String | 是 | 个人用户账户（用户名或手机号） | - | user1 |
| loginCode | String | 是 | 登录验证码 | - | 1234 |
| telephone | String | 是 | 手机号 | - | 18672131238 |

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
"message": "用户名不能为空"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "验证码输入错误"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "该用户不存在请先注册"
}
```
### 备注说明
无

### 修改日志
- 【2019-05-20】
新增个人用户登录接口包含验证码

## 接口简介
10.获取找回密码短信验证码接口

## 接口详情

### 请求地址
/i/UserApp/sendFindPasswordCode

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| telephone | String | 是 | 用户手机号 | - | 18516245109 |

### 返回正确JSON示例
```javascript
{
"status": 1001,
"message": "验证码已发送，请查收！",
"success": true
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 3001,
"message": "请输入手机号"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "获取验证码失败"
}
```

### 备注说明
无

### 修改日志
- 【2019-05-21】
新增个人用户获取找回密码短信验证码接口

## 接口简介
11.个人用户找回密码

## 接口详情

### 请求地址
/i/UserApp/findPasswordWithfindPasswordCode

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| password | String | 是 | 用户密码 | - | jsi12 |
| userTele | String | 是 | 用户手机号 | - | 18625278292 |
| findPasswordCode | String | 是 | 找回密码验证码 | - | bads |

### 返回正确JSON示例
```javascript
{
"status": 1001,
"message": "设置成功",
"success": true
}
```
### 返回错误JSON示例
```javascript
{
"success": false,
"code": 3001,
"message": "手机号和密码不能为空"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "用户id不能为空"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "验证码输入错误"
}
```
### 备注说明
无

### 修改日志
- 【2019-05-20】
新增个人用户找回密码接口

## 接口简介
12.修改个人用户车辆备案管理地

## 接口详情

### 请求地址
/i/UserApp/changeArea

### 请求类型
POST/GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| proId | Integer | 是 | 省ID | - | 370000 |
| cityId | Integer | 是 | 市ID | - | 370700 |
| areaId | Integer | 是 | 区ID | - | 370702 |
| token | String | 是 | token | - | bf0e32aceb5b16bd495ff1bc5c9a792077f45598 |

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
"message": "所属省不能为空"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "所属市不能为空"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "所属区/县不能为空"
}
```
```javascript
{
"success": false,
"code": 3001,
"message": "用户不存在"
}
```
### 备注说明
无

### 修改日志
- 【2019-05-24】
修改个人用户车辆备案管理地接口
