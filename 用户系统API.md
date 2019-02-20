## 1、完善用户信息
请求地址 :http://localhost:8861/api-user/userInfo/addUser

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|userId| long|用户id|否|
|headImg | String| 头像|是|
|nickName| String| 昵称|是|
|fullName| String| 姓名|是|
|gender| Integer| 性别（0:女 1:男）|是|
|birthday| Date| 出生日期|是|

`输入数据示例`
```
{
	"userId":1
	"headImg":"12345"
	"nickName":"炼狱茨木童子"
	"fullName":"福山润"
	"gender":1
	"birthday":"2019/1/1"
}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 10,
        "userId": 1,
        "headImg": "12345",
        "nickName": "炼狱茨木童子",
        "fullName": "福山润",
        "gender": 1,
        "birthday": "2019-01-01 00:00:00",
        "gmtCreate": "2019-02-20 00:00:00",
        "gmtModified": "2019-02-20 10:56:45",
        "state": 0
    }
}
   
```
`输出数据列表` 
```
 {
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 10,
        "userId": 用户id
        "headImg": 头像路径
        "nickName": 昵称
        "fullName": 姓名
        "gender": 性别
        "birthday": 出生日期
        "gmtCreate": 创建
        "gmtModified": 更新时间
        "state": 状态
    }
}
```
---