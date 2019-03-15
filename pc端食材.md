## 1、食材列表
请求地址 :http://localhost:8861/api-mall/mallManage/itemList

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|state|int|食材状态 （-2表示所有状态）|是|
|cate|String|食材类别|是|
|name|String|食材名称|是|

`输入数据示例`
```
{
	"states":"-1,0"
	"name":"肉"
	"cate":""
}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "content": [
            {
                "id": 8,
                "itemCate": "肉",
                "itemName": "五花肉",
                "itemImg": "1241",
                "itemPrice": 1,
                "itemWeight": 1,
                "itemSpec": "hehhee",
                "cookingTime": 3,
                "spicy": 1111,
                "des": "自己学",
                "gmtCreate": "2019-01-22 16:45:22",
                "gmtModified": "2019-01-22 16:45:22",
                "state": 0,
                "stockNow": 0,
                "stockFrozen": 0
            },
            {
                "id": 7,
                "itemCate": "肉",
                "itemName": "五花肉",
                "itemImg": "12312",
                "itemPrice": 1,
                "itemWeight": 1,
                "itemSpec": "hahaha",
                "cookingTime": 3,
                "spicy": 111,
                "des": "自己学",
                "gmtCreate": "2019-01-22 16:25:52",
                "gmtModified": "2019-01-22 16:25:52",
                "state": 0,
                "stockNow": 0,
                "stockFrozen": 0
                "recommendType": {"newMenu":false," hotMenu":false}
            }
        ],
        "totalElement": 2
    }
}
   
```
`输出数据列表` 
```
 {
    "code": 200,
    "msg": "成功",
    "data": {
        "content": [
            {
                "id": 8,
                "itemCate": 食材分类
                "itemName": 食材名称
                "itemImg": 食材图片地址
                "itemPrice": 价格
                "itemWeight": 重量
                "itemSpec": 配菜配料
                "cookingTime": 烹饪时长
                "spicy": 辣度参考
                "des": 详情描述
                "gmtCreate": 创建时间
                "gmtModified": 修改时间
                "state": 状态
                "stockNow": 当前库存
                "stockFrozen":冻结库存
                "recommendType": 推荐类型
            }
        ],
        "totalElement": 2
    }
}
```
---
## 2、食材详情
请求地址 :http://localhost:8861/api-mall/mallManage/findById

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|id|Long|食材id|否|

`输入数据示例`
```
{
	"id":7
	
}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
 "id": 7,
        "itemCate": "肉",
        "itemName": "五花肉",
        "itemImg": "12312",
        "itemPrice": 1,
        "itemWeight": 1,
        "itemSpec": "hahaha",
        "cookingTime": 3,
        "spicy": 111,
        "des": "自己学",
        "gmtCreate": "2019-01-22 16:25:52",
        "gmtModified": "2019-01-22 16:25:52",
        "state": 0,
        "stockNow": 0,
        "stockFrozen": 0
       "recommendType": {"newMenu":false," hotMenu":false}
    }
}
   
```
`输出数据列表` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
         "id": 7,
                "itemCate": 食材分类
                "itemName": 食材名称
                "itemImg": 食材图片地址
                "itemPrice": 价格
                "itemWeight": 重量
                "itemSpec": 配菜配料
                "cookingTime": 烹饪时长
                "spicy": 辣度参考
                "des": 详情描述
                "gmtCreate": 创建时间
                "gmtModified": 修改时间
                "state": 状态
                "stockNow": 当前库存
                "stockFrozen":冻结库存
               "recommendType": 推荐类型
    }
}
```
---
## 3、食材添加
请求地址 :http://localhost:8861/api-mall/mallManage/addItem

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| itemCate | String| 食材分类 | 否 |
| itemName| String | 食材名称 | 否 |
| itemImg  | String | 食材图片路径 | 否 |
| itemPrice| int | 食材价格（单位：元） | 否 |
| itemWeight |int| 食材重量 | 否 |
| itemSpec |String | 配菜配料 | 否 |
| cookingTime | int | 烹饪时长 | 否 |
| spicy | int | 辣度参考 | 否 |
| des |String | 详情描述 | 是 |
| recommendType | String | 推荐类型(json类型 如：{"newMenu":false," hotMenu":false}) | 否 |
| state | int | 状态（0：上架 -1：下架） | 否 |
| menuId | Long | 菜谱id | 否 |
| stockNow | Int | 库存 | 否 |


`输入数据示例`
```
{
	"itemCate":"102"
	"itemName":"红烧狮子头呀"
	"itemImg":"1241"
	"itemPrice":50
	"itemWeight":50
	"itemSpec":"肉"
	"cookingTime":50
	"spicy":1
	"des":"红烧狮子头"
	"recommendType":"{"newMenu":true,"hotMenu":false}"
	"state":1
	"menuId":35
	"sortLevel":100
	"stockNow":50
	
}
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 359,
        "itemCate": "102",
        "itemName": "红烧狮子头呀",
        "itemImg": "1241",
        "itemPrice": 5000,
        "itemWeight": 5000,
        "itemSpec": "肉",
        "cookingTime": 50,
        "spicy": 1,
        "des": "红烧狮子头",
        "gmtCreate": "2019-03-15 10:21:04",
        "gmtModified": "2019-03-15 10:21:04",
        "state": 1,
        "stockNow": 50,
        "stockFrozen": 50,
        "recommendType": "{\"newMenu\":true,\"hotMenu\":false}",
        "menuId": 35,
        "sortLevel": 100,
        "cateName": "家常小炒",
        "salesTerritoryId": 1682
    }
}
}
   
```
`输出数据列表` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 11,
        "itemCate": 食材分类
        "itemName": 食材名称
        "itemImg": 食材图片
        "itemPrice": 价格
        "itemWeight": 重量
        "itemSpec": 配菜配料
        "cookingTime": 烹饪时长
        "spicy": 辣度参考
        "des":详情描述
        "gmtCreate":创建时间
        "gmtModified": 修改时间
        "state":状态
        "stockNow": 当前库存
        "stockFrozen": 冻结库存
        "recommendType": 推荐类型
    }
}
```
---
## 4、食材修改
请求地址 :http://localhost:8861/api-mall/mallManage/updateItem

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| id| Long | 食材id | 否 |
| itemCate | String| 食材分类 | 是 |
| itemName| String | 食材名称 | 是 |
| itemImg  | String | 食材图片路径 | 是 |
| itemPrice| int | 食材价格（单位：元） | 是 |
| itemWeight |int| 食材重量 | 是 |
| itemSpec |String | 配菜配料 | 是 |
| cookingTime | int | 烹饪时长 | 是 |
| spicy | int | 辣度参考 | 是 |
| des |String | 详情描述 | 是 |
| recommendType | String | 推荐类型（0：新品 1：推荐;","隔开 | 是 |
| state | int | 状态（0：上架 -1：下架） | 是 |

`输入数据示例`
```
{
        "id":12
	"itemCate":"水产"
	"itemName":"清蒸蟹"
	"itemImg":"1123214"
	"itemPrice":100
	"itemWeight":1000
	"itemSpec":"葱蒜姜"
	"cookingTime":100
	"spicy":1
	"des":"吃的"
	"recommendType":"0,1"
	"state":0
	
}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 11,
        "itemCate": "水产",
        "itemName": "清蒸蟹",
        "itemImg": "1123214",
        "itemPrice": 100,
        "itemWeight": 1000,
        "itemSpec": "葱蒜姜",
        "cookingTime": 100,
        "spicy": 1,
        "des": "吃的",
        "gmtCreate": "2019-02-26 10:33:08",
        "gmtModified": "2019-02-26 10:33:08",
        "state": 0,
        "stockNow": null,
        "stockFrozen": null,
        "recommendType": "{"newMenu":false," hotMenu":false}"
    }
}
   
```
`输出数据列表` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 11,
        "itemCate": 食材分类
        "itemName": 食材名称
        "itemImg": 食材图片
        "itemPrice": 价格
        "itemWeight": 重量
        "itemSpec": 配菜配料
        "cookingTime": 烹饪时长
        "spicy": 辣度参考
        "des":详情描述
        "gmtCreate":创建时间
        "gmtModified": 修改时间
        "state":状态
        "stockNow": 当前库存
        "stockFrozen": 冻结库存
        "recommendType": 推荐类型
    }
}
```
---
## 5、食材删除
请求地址 :http://localhost:8861/api-mall/mallManage/delItem

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| itemId| Long | 食材id | 否 |
|

`输入数据示例`
```
{
	"itemId":7
	
}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": null
}
   
```
`输出数据列表` 
```
{
    "code": 200,
    "msg": "成功",
    "data": null
}
```
---