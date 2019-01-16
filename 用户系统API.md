### 用户资料修改
**请求地址** /api-usesr/update

请求类型：post

`入参列表`

|入参  |数据类型| 描述 | 非空  |
|--|--|--|--|
| userId |long |用户ID|true|
|headImg|String|头像|false|
|nickName|String|昵称|false|
|fullName|String|姓名|false|
|gender|int|性别|true|
birthday|Date|生日|false
state|int|状态|true

`输出示例`

```
{
  "code":200,
  "msg":"成功"，
  "data":null
}
```

`出参列表`

出参|数据类型|描述
--|--|--
无|

### 用户详细资料查看
**请求地址**/api-usesr/information

请求类型：get

`入参列表`

入参|数据类型|描述|非空
|--|--|--|--|
userId|long|用户ID|true

`输出示例`

```
{
  "code":200，
  "msg":"成功"，
  "data":[
       {
         "userId":110,
         "headImg":"img",
         "nickName":"小甜甜",
         "fullName":"张丽"，
         "gender":"女"
         "birthday":"1998-10-10"
         "state":"1"
     }
  ]
}
```

`出参列表`

|出参|数据类型|描述|
--|--|---|
|userId|long|用户ID|
|headImg|String|头像|
|nickName|String|昵称|
|name|String|姓名|
|gender|int|性别|
birthday|Date|生日|
state|int|状态|

### 用户绑定设备

**请求地址：**/api-user/deviceBindding

请求类型：post

`入参列表`

|入参|数据类型|描述|非空|
|--|--|--|--|
|userId|long|用户ID|true|
|deviceNo|String|设备编号|true
|deviceName|String|设备名称|true
|state|int|状态|true

`输出示例`

```
{
  "code":200,
  "msg":"成功"，
  "data":null
}
```

`出参列表`

|出参|数据类型|描述|
|--|--|--|
|无

### 用户预约炒菜

**请求类型：**post

**请求地址：**/api-user/bespeak

`入参列表`

|入参|数据类型|描述|非空|
|--|--|--|--|
|userId|long|用户|true|
|recipeId|long|菜谱ID|true
|deviceNO|long设备编号|true
|bespeakTime|date|预约时间|true

`输出示例`

```
{
  "code":200,
  "data":"成功",
  "msg":null
}
```

`出参列表`

|出参|数据类型|描述|
|--|--|--|
|无

### 添加/修改收获地址

**请求地址：**/api-user/addAddress

**请求类型：**post

`入参列表`

|入参|数据类型|描述|非空|
|--|--|--|--|
|userId|long|用户ID|true
|areaCode|String|地区编码|true
|address|String|详细地址|true
|consignee|String|收货人|true
phone|String|联系电话|true
isDefault|int|是否默认地址|false
alias|String|别名|false
state|int|状态|true

`输出示例`
```
{
  "code":200,
  "data":"成功"
  "msg":null
}
```
`出参列表`

|出参|数据类型|描述
|--|--|--|
|无|

`删除收货地址`

**请求地址：**/api-user/delAddress

**请求方式：**post

`入参列表`

|入参|数据类型|描述|非空
|--|--|--|--|
|userId|long|用户id|true
|id|long|地址ID|true

`输出示例`
```
{
  "code":200,
  "data":"成功"
  "msg":null
}
```
`出参列表`

|出参|数据类型|描述
|--|--|--|
|无|
