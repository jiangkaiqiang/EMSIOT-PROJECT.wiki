# app-自动更新相关接口
>维护人员：**jiangkaiqiang**  
>创建时间：2019-05-23
  
## 接口简介
1.获取app的版本号链接地址接口

## 接口详情

### 请求地址
/i/application/getApplicationInfo

### 请求类型
GET

### 请求参数
| 参数名 | 类型 | 必填 | 描述 | 默认值 | 参考值 |
| --- | :---: | :---: | --- | --- | --- |
| app_name | String | 是 | app的名称 | - | chequnar_android_personal |

### 返回正确JSON示例
```javascript
{
"success": true,
"code": 1001,
"message": "查询成功",
"data": {
"app_name": "chequnar_android_personal",
"app_version": "1.0.0",
"app_url": "https://emsiot.oss-cn-hangzhou.aliyuncs.com/installation/chequnar1.0.0.apk.1"
}
}
```
### 返回错误JSON示例


### 备注说明

### 修改日志
- 【2019-05-23】
   新增获取app的版本号链接地址接口
