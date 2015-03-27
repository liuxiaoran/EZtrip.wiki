###全局返回值
返回值|类型|定义
---|---|---
status|Number|错误状态
message|string|错误信息
各API返回数据附加在后面

例子
```json
{
    "status": 0,
    "message": "success",
    "something": "else",
    "another": "thing"
}
```

### 通过用户id和城市名查找该用户收藏的该城市的景点
####/users/profile/collections `GET`

参数|定义
---|---
id|用户id
city|城市名

响应


返回值|类型|定义
---|---|---
count|int|景点数量
name|String|景点名称
address|String|景点地址

例子
```json
{
    "status": 0,
    "message": "success",
    "count": 2,
    "detail": [
        {
            "name": "景点A",
            "address":"地址A"
        },
        {
            "name": "景点B",
            "address":"地址B"
        }
    ]
}
```
###用户上传收藏的景点
####/users/profile/collections `POST`

参数|定义 
---|--- 
id|用户id
city_id|城市id
sid|景点id
title|景点名字
url|景点链接
seller|销售方
grade|景点等级
price_min|最低门票
comm_cnt|评价次数
address|景点地址
imgurl|图片链接
intro|景点介绍



### 通过景点名称查找景点的推荐游览时间
####/spots/profile `GET`

注：需要建立景点信息表，其中至少有4个字段：景点id，景点名(String)，景点推荐游览时间(int类型，单位：分钟)，景点推荐游览时间是否有可靠数据来源（int类型：值为1为是，0为否），其余的景点数据暂时通过聚合数据查找。
<br/>
项目开发过程中，若查找的景点不存在，则新增该景点的信息，推荐游览时间暂定为2小时，推荐游览时间数据来源可靠性设为否。

参数|定义
---|---
name|景点名称
city|所在城市

响应


返回值|类型|定义
---|---|---
time|int|建议游览时间（单位：分钟）
reliable|int|建议游览时间是否可靠

例子
```json
{
    "status": 0,
    "message": "success",
    "time": 120,
    "reliable": 0
}
```

### 提交生成的旅行线路
####/users/profile/routes `POST`

提交数据的格式为json

参数|定义
---|---
content|提交的数据内容

json格式

参数|类型|定义
---|---|---
id|Number|用户id
name|String|路线名称
city|String|目的地城市
start_date|String|开始日期（格式：YYYY-MM-DD）
day_length|int|旅游天数
event|数组|旅行具体行程，数组的每一项代表单个行程
day|int|单个行程相对于出发日期所在的天数（1-n）
type|String|单个行程的类型（有如下几种可能值：spot（景点），diet（餐饮），traffic（交通），accommodation（住宿），others（其他））
start_time|String|开始时间（格式：HH:MM）
finish_time|String|结束时间（格式：HH:MM）
detail|String|行程描述
places|数组|该行程过程中的地理位置信息
latitude|String|纬度
longitude|String|经度
address|String|地址
例子
```json
{
    "id": 1,
    "name": "名字",
    "city": "城市A",
    "start_date": "2015-11-11",
    "day_length": 2,
    "event":[
        {
            "day":1,
            "type":"spot",
            "start_time":"09:00",
            "finish_time":"11:00",
            "detail":"游览景点A",
            "places":[
                {
                    "latitude":"50.222222",
                    "longitude":"60.222222",
                    "address":"地址1"
                }
            ]
        },
        {
            "day":2,
            "type":"traffic",
            "start_time":"08:00",
            "finish_time":"08:15",
            "detail":"从位置B到位置C",
            "places":[
                {
                    "latitude":"50.222222",
                    "longitude":"60.222222",
                    "address":"地址2"
                },
                {
                    "latitude":"50.222223",
                    "longitude":"60.222224",
                    "address":"地址3"
                }
            ]
        }
    ]
}
```

响应 无额外响应