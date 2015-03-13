###全局返回值
返回值|类型|定义
---|---|---
status|Number|错误状态
message|string|信息
各API返回数据附加在后面

例子
```json
{
    "status": "1",
    "message": "success",
    "something": "else",
    "another": "thing"
}
```
####/auth/login `POST`

参数|定义
---|---
plat_type|第三方平台类型（0-QQ 1-微信 2-微博）
plat_id|第三方平台id
或|
phone|手机号
password|密码

响应

返回值|类型|定义
---|---|---
id|string|用户id
profile|array|profile中的信息

例子
```json
{
    "status": "1",
    "message": "success",
    "id": "1",
    "profile":
    {
    "name": "asdf123",
    "nickname": "asdf",
    "gender": "1",
    "phone": "12312312312",
    "email": "test@sample.com"
    }
}
```

####/users/profile `GET`

参数|定义
---|---
id|用户id

响应

返回值|类型|定义
---|---|---
name|String|姓名
nickname|String|昵称
gender|Number|性别
phone|String|手机号
email|String|电子邮箱
avatar|String|头像url

例子
```json
{
    "status": "1",
    "message": "success",
    "name": "asdf123",
    "nickname": "asdf",
    "gender": "1",
    "phone": "12312312312",
    "email": "test@sample.com"
}
```

####/auth/register `POST`

参数|定义
---|---
plat_type|第三方平台类型
plat_id|第三方平台id
phone|手机号
password|密码(可选)

注：通过第三方注册时会忽略password，通过手机号注册时会要求有密码！

响应

返回值|类型|定义
---|---|---
id|string|用户id
new|Boolean|是否为新用户

例子
```json
{
    "status": 1,
    "message": "success",
    "id": "1",
    "new": true
}
```

####/user/profile `POST`

参数|定义
---|---
id|用户id
name|真实姓名(可选)
nickname|昵称(可选)
gender|性别(可选)
email|电子邮箱(可选)
phone|手机号(可选, 如未修改不发送该数据)
password|密码(可选)
avatar|头像url(可选)
待补充|待补充

响应
无额外响应
