# 服务网点API
## 1、新增服务网点
请求地址 :/serviceNet/add

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| title | String | 网点名称 | 否 |
| areas | String | 网点地址 | 否 |
| address | String | 网点地址 | 否 |
| phone | String | 服务电话 | 否 |
| workingHours| String | 工作时间 | 否 |
| serviceMode| String | 服务方式 | 否 |

`输出数据示例`
```
{
    "code":200,
    "msg":"成功",
    "data":null
}

```
|出参| 数据类型| 描述 |
|--|--|--|
| 无| ||
---

## 2、修改服务网点
请求地址 :http://192.168.1.166:8080/role/add

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| id | Long | 网点ID | 否 |
| title | String | 网点名称 | 否 |
| areas | String | 网点地址 | 否 |
| address | String | 网点地址 | 否 |
| phone | String | 服务电话 | 否 |
| workingHours| String | 工作时间 | 否 |
| serviceMode| String | 服务方式 | 否 |


`输出数据示例`
```
{
    "code":200,
    "msg":"成功",
    "data":null
}

```
|出参| 数据类型| 描述 |
|--|--|--|
| 无| ||
---

## 3、删除服务网点
请求地址 :/network/delete

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| id | Long | 网点ID | 否 |


`输出数据示例`
```
{
    "code":200,
    "msg":"成功",
    "data":null
}

```
|出参| 数据类型| 描述 |
|--|--|--|
| 无| ||
---

## 4、服务网点列表
请求地址 :/network/list

请求类型：GET

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| page | Integer | 第几页，从1开始，为-1时查询出所有 | 否 |
| size | Integer | 每页条目数 | 否 |

`输出数据示例`
```
{
    "code":200,
    "msg":"成功",
    "data":{

           }
}

```
|出参| 数据类型| 描述 |
|--|--|--|
| 无| ||
---