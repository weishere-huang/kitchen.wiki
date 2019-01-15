# 员工API

## 1、添加员工信息接口
请求地址: /employee/add

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| name| String|员工姓名| 否 |
| gender| Integer |性别id| 否 |
| birthday| Date|生日| 否 |
| phone| String|电话| 否 |
| position| String|职位| 否 |
| account| String|员工账号| 是 |
| password| String|员工密码| 是 |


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
请求地址 : /employee/update

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| id | Long|员工id| 否 |
| name| String|员工姓名| 否 |
| gender| Integer |性别id| 否 |
| birthday| Date|生日| 否 |
| phone| String|电话| 否 |
| position| String|职位| 否 |
| account| String|员工账号| 是 |
| password| String|员工密码| 是 |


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

## 3、禁用/启用员工接口
请求地址: /employee/enableOrDisable

请求类型：POST

`入参列表`

|入参| 数据类型| 描述 | 可空 |
|--|--|--|--|
| userIds | String |员工id集| 否 |
| enableOrDisable | Integer|0代表禁用 1代表启用| 否 |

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

## 4、获取员工列表接口
请求地址: /employee/findEmployeeList

请求类型：GET

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| page| Long|第几页，从1开始，为-1时查询出所有| 是 |
| size| Long|每页显示多少条| 是 |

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
            "state":0,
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
            "state":0,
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
                "state":0,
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
                "state":0,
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
            "pageNumber":0,
            "pageSize":10,
            "unpaged":false,
            "paged":true
        },
        "totalPages":1,
        "totalElements":2,
        "last":true,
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
| state| Integer |状态（0：正常 -1：删除）|

---

## 5、查询员工详细信息接口
请求地址 :http://192.168.1.166:8080/employee/selectOne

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
---

## 6、根据员工编号、姓名、手机号、部门、岗位模糊查询
请求地址 :http://192.168.1.166:8080/employee/search

请求类型：GET

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| condition| String|查询条件| 是 |
| page|Long|第几页，从1开始，为-1时查询出所有| 是 |
| size|Long|每页显示多少条| 是 |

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
