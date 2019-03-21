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
   "data":{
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

## 2、获取token
请求地址 :http://localhost:8861/api-sso/user/getToken

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|key| String|用户名或手机号|否|

`输入数据示例`
```
{
	"key":13300000000
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":"A/pj51pd2oo="
}
   
```

## 3、获取验证码
请求地址 :http://localhost:8861/api-sso/user/forgetPwdVerifyCode

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|phone| String|手机号|否|

`输入数据示例`
```
{
	"phone":13300000000
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":"100100"
}
   
```

## 4、忘记密码
请求地址 :http://localhost:8861/api-sso/user/forgetPwd

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|phone| String|手机号|否|
|newPassword| String|新密码|否|
|verifyCode| String|验证码|否|

`输入数据示例`
```
{
	"phone":"13300000000"
        "newPassword":"123456"
        "verifyCode":"100100"
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":{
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


## 5、注册时获取验证码
请求地址 :http://localhost:8861/api-sso/user/getVerifyCode

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|phone| String|手机号|否|

`输入数据示例`
```
{
	"phone":13300000000
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":"100100"
}
   
```

## 6、重置密码
请求地址 :http://localhost:8861/api-sso/user/resetpassword

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|id| Long|用户ID|否|

`输入数据示例`
```
{
	"id":25
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":null
}
   
```

## 7、修改手机号
请求地址 :http://localhost:8861/api-sso/user/changePhone

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|id| Long|用户ID|否|
|oldPhone| String|旧手机号|否|
|newPhone| String|新手机号|否|
|oldCode| String|旧验证码|否|
|newCode| String|新验证码|否|

`输入数据示例`
```
{
	"id":25
	"oldPhone":"13300000000"
	"newPhone":"13300000001"
	"oldCode":"100100"
	"newCode":"100101"
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":{
	"userName":"13300000001",
	"phone":"13300000001",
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


## 8、修改密码
请求地址 :http://localhost:8861/api-sso/user/updatePwd

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|id| Long|用户ID|否|
|oldPwd| String|旧密码|否|
|newPwd| String|新密码|否|

`输入数据示例`
```
{
	"id":25
	"oldPwd":"123456"
	"newPwd":"1234567"
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":null
}
   
```

## 9、禁用用户
请求地址 :http://localhost:8861/api-sso/user/forbiddenUser

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|userId| Long|用户ID|否|


`输入数据示例`
```
{
	"userId":25
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":{
	"userName":"13300000001",
	"phone":"13300000001",
	"email":null,
	"password":null,
	"state":1,
	"headImg":"12412",
	"nickName":"214124",
	"fullName":"1231",
	"gender":1,
	"birthday":"2019-03-21",
	"userId":25
	}
}
   
```

## 10、删除用户
请求地址 :http://localhost:8861/api-sso/user/deleteUser

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|userId| Long|用户ID|否|


`输入数据示例`
```
{
	"userId":25
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":{
	"userName":"13300000001",
	"phone":"13300000001",
	"email":null,
	"password":null,
	"state":-1,
	"headImg":"12412",
	"nickName":"214124",
	"fullName":"1231",
	"gender":1,
	"birthday":"2019-03-21",
	"userId":25
	}
}
   
```

## 11、启用用户
请求地址 :http://localhost:8861/api-sso/user/startUse

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|userId| Long|用户ID|否|


`输入数据示例`
```
{
	"userId":25
}
```
`输出数据示例` 
```
{
  "code":200,
   "msg":"成功",
   "data":{
	"userName":"13300000001",
	"phone":"13300000001",
	"email":null,
	"password":null,
	"state":0,
	"headImg":"12412",
	"nickName":"214124",
	"fullName":"1231",
	"gender":1,
	"birthday":"2019-03-21",
	"userId":25
	}
}
   
```