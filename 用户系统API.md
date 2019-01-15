### 用户资料修改
**请求地址** /api-usesr/update

请求类型：post

`入参列表`

|入参  |数据类型| 描述 | 非空  |
|--|--|--|--|
| userId |long |用户ID|false|
|headImg|String|头像|true|
|nickName|String|昵称|true|
|fullName|String|姓名|false|
|gender|int|性别|false|
birthday|Date|生日|false
state|int|状态|false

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
userId|long|用户ID|false

`出参列表`

|出参|数据类型|描述|
--|--|---|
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
|userId|long|用户ID|false|
|deviceNo|String|设备编号|false
|deviceName|String|设备名称|false
|state|int|状态|false

