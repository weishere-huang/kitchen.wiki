# 角色API
## 1、新增服务网点
请求地址 :http://192.168.1.166:8080/network/add

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|

| name| Long|角色名称| 否 |
| name| Long|角色名称| 否 |
| name| Long|角色名称| 否 |
| name| Long|角色名称| 否 |
| name| Long|角色名称| 否 |
| permissionIds| String|权限id集字符串，用 “，” 间隔| 否 |
| description| String|描述| 是 |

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

## 2、获取角色详细信息接口
请求地址 :http://192.168.1.166:8080/role/get/{roleId}

请求类型：GET

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| token | String | 用户token（请求头）| 是 |
| roleId| Long|角色id| 否 |

`输出数据示例`
```
{
    "code":200,
    "msg":"成功",
    "data":{
        "id":88,
        "roleCode":"9999",
        "name":"超级管理员",
        "description":"超管描述信息",
        "organizeCode":"org9999",
        "organizeName":"管理组",
        "gmtCreate":"2018-11-13T03:37:49.000+0000",
        "gmtModified":"2018-11-13T03:37:49.000+0000",
        "state":0
    }
}

```
|出参| 数据类型| 描述 |
|--|--|--|
| id| Long|角色id|
| roleCode| String|角色编码|
| name| String|角色名称| 
| description| String|描述| 
| organizeCode| String|所属组织代码|
| organizeName| String|所属组织名称| 
| gmtCreate| Date|创建时间|
| gmtModified| Date|修改时间|
| state| Integer |状态（0：正常 -1：删除）|
---


## 3、修改角色信息接口
请求地址 :http://192.168.1.166:8080/role/update   

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| token | String | 用户token（请求头）| 是 |
| id| Long|角色id| 否 |
| name| Long|角色名称| 否 |
| permissionIds| String|权限id集字符串，用 “，” 间隔| 否 |
| description| String|描述| 是 |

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
