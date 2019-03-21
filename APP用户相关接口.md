## 1、用户登录
请求地址 :http://localhost:8861/api-sso/user/login

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|params| String|用户名或手机号|否|
|password | String| 登录密码|否|
|address| String| 登录地址|是|

`输入数据示例`
```
{
	"params":13300000000
	"password":"123456"
	"address":"成都市青羊区"
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data{
		"userName":"13300000000",
		"phone":"13300000000",
		"email":null,
		"password":null,
		"state":null,
		"headImg":"12412",
		"nickName":"214124",
		"fullName":"1231",
		"gender":1,
		"birthday":"2019-03-21",
		"userId":25
		}
     }
   
```