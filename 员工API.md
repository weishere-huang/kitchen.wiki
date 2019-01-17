# 员工API

## 1、添加员工信息接口
请求地址: /employee/add

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| employeeNo| String|员工编号| 否 |
| name| String|员工姓名| 否 |
| gender| Integer |性别id| 否 |
| birthday| Date|生日| 否 |
| phone| String|电话| 否 |
| position| String|职位| 否 |
| account| String|员工账号| 否 |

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

## 2、修改员工信息接口
请求地址 :http://192.168.1.166:8080/employee/update

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| id | Long|员工id| 否 |
| employeeNo| String|员工编号| 否 |
| name| String|员工姓名| 否 |
| gender| Integer |性别id| 否 |
| birthday| Date|生日| 否 |
| phone| String|电话| 否 |
| position| String|职位| 否 |
| account| String|员工账号| 否 |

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

## 3、修改员工状态
请求地址 : /employee/updatestate

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空 |
|--|--|--|--|
| employeeId | String |员工id| 否 |
| state | Integer| 0代表正常 1代表禁用| 否 |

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

## 4、查询员工详细信息接口
请求地址 : /employee/findOne

请求类型：GET

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| employeeId| Long|员工id| 否 |

`输出数据示例`
```
{
    "code":200,
    "msg":"成功",
    "data":{
        "birthday":"1996-06-07T16:00:00.000+0000",
        "graduateSchool":"四川师范大学",
        "gmtModified":"2018-11-13T08:10:29.000+0000",
        "img":"e:/photo/img.img",
        "gender":1,
        "idCardNo":"511602199606081312",
        "workingYears":3,
        "employeeNo":"s01",
    }
}

```
|出参| 数据类型| 描述 |
|--|--|--|
| employeeNo| String|员工编号|
| name| String|员工姓名|
| gender| Integer |性别id|
| birthday| Date|生日|
| phone| String|电话|
| position| String|职位|
| account| String|员工账号| 否 |
---

## 5、根据员工编号、姓名、手机号、部门、岗位模糊查询
请求地址 : /employee/search

请求类型：GET

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| condition| String|查询条件| 是 |
| currentPage|Long|第几页，从1开始，为-1时查询出所有| 是 |
| pageSize|Long|每页数量| 是 |

`输出数据示例`
```
{
    "code":200,
    "msg":"成功",
    "data":[
        {
            "entryTime":"2018-11-12T16:00:00.000+0000",
            "id":143,
            "organizeName":"长虹智能制造",
            "phone":"13344445555",
            "position":"java技术员",
            "employeeNo":"s01",
            "name":"张三",
            "userName":"user89228",
            "state":-1,
            "organizeCode":"1000"
        },
        {
            "organizeCode":"1001",
            "phone":"3",
            "userName":"user94256",
            "id":146,
            "name":"1",
            "position":"123",
            "entryTime":"2018-11-03T16:00:00.000+0000",
            "state":-1,
            "employeeNo":"2",
            "organizeName":"长虹电子系统有限公司"
        }
    ]
}

或

{
    "code":200,
    "msg":"成功",
    "data":{
        "content":[
            {
                "entryTime":"2018-11-12T16:00:00.000+0000",
                "id":143,
                "organizeName":"长虹智能制造",
                "phone":"13344445555",
                "position":"java技术员",
                "employeeNo":"s01",
                "name":"张三",
                "userName":"user89228",
                "state":-1,
                "organizeCode":"1000"
            },
            {
                "organizeCode":"1001",
                "phone":"3",
                "userName":"user94256",
                "id":146,
                "name":"1",
                "position":"123",
                "entryTime":"2018-11-03T16:00:00.000+0000",
                "state":-1,
                "employeeNo":"2",
                "organizeName":"长虹电子系统有限公司"
            }
        ],
        "pageable":{
            "sort":{
                "sorted":false,
                "unsorted":true
            },
            "offset":0,
            "pageSize":10,
            "pageNumber":0,
            "paged":true,
            "unpaged":false
        },
        "totalElements":2,
        "last":true,
        "totalPages":1,
        "number":0,
        "size":10,
        "sort":{
            "sorted":false,
            "unsorted":true
        },
        "numberOfElements":2,
        "first":true
    }
}

```
|出参| 数据类型| 描述 |
|--|--|--|
| id | Long|员工id|
| employeeNo| String |员工编号|
| name| String |员工姓名|
| phone| String |员工电话|
| userName| String |用户名|
| organizeCode| String |所属组织代码|
| organizationName| String |组织名称|
| position| String |职位|
| entryTime| Date |入职时间|
| state| Integer |状态（0：正常 -1：删除）|
---
