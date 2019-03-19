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

## 3、食材删除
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
## 4、食材修改
请求地址 :http://localhost:8861/api-mall/mallManage/updateItem

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|itemCate|String|食材分类code|是|
|itemName|String|食材名称|是|
|itemPrice|double|食材价格|是|
|itemWeight|double|食材净含量|是|
|recommendType|String|推荐类型（如：{"newMenu":false,"hotMenu":false}）|是|
|state|Int|状态（上架或下架）|是|
|menuId|Long|菜谱id|是|
|stockNow|Int|库存|是|
|id|long|食材id|是|



`输入数据示例`
```
{
	"itemCate":"102"
	"itemName":"麻辣小香锅"
	"itemPrice":50
	"itemWeight":50
	"recommendType":"{"newMenu":true,"hotMenu":false}"
	"state":1
	"menuId":35
	"stockNow":50
	"id":372
	
}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 372,
        "itemCate": "102",
        "itemName": "麻辣小香锅",
        "itemImg": "img",
        "itemPrice": 5000,
        "itemWeight": 5000,
        "itemSpec": "盐",
        "cookingTime": 15,
        "spicy": 1,
        "des": "京酱肉丝菜谱介绍",
        "gmtCreate": "2019-03-15 14:11:21",
        "gmtModified": "2019-03-15 14:25:29",
        "state": 1,
        "stockNow": 50,
        "stockFrozen": 50,
        "recommendType": "{\"newMenu\":true,\"hotMenu\":false}",
        "menuId": 35,
        "sortLevel": 101,
        "cateName": "家常小炒",
        "salesTerritoryId": 1682
    }
}
   
```
`输出数据列表` 
```
{
   "id": 372,
        "itemCate": 分类code
        "itemName": 食材名称
        "itemImg": "图片路径
        "itemPrice": 价格 需要除以100
        "itemWeight": 重量 需要除以100
        "itemSpec": 配菜配料
        "cookingTime": 烹饪时长
        "spicy": 辣度参考
        "des": "京酱肉丝菜谱介绍",
        "gmtCreate": 创建时间
        "gmtModified": 更新时间
        "state": 状态 上架或者下架
        "stockNow": 当前库存
        "stockFrozen": 冻结库存
        "recommendType": 推荐类型
        "menuId": 菜谱id
        "sortLevel": 排序等级
        "cateName": 分类名称
        "salesTerritoryId": 供应商id
}
```
---
## 5、食材添加
请求地址 :http://localhost:8861/api-mall/mallManage/addItem

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|itemCate|String|食材分类code|否|
|itemName|String|食材名称|否|
|itemPrice|double|食材价格|否|
|itemWeight|double|食材净含量|否|
|recommendType|String|推荐类型（如：{"newMenu":false,"hotMenu":false}）|否|
|state|Int|状态（上架或下架）|否|
|menuId|Long|菜谱id|否|
|stockNow|Int|库存|否|




`输入数据示例`
```
{
	"itemCate":"102"
	"itemName":"麻辣香锅"
	"itemPrice":50
	"itemWeight":50
	"recommendType":"{"newMenu":true,"hotMenu":false}"
	"state":1
	"menuId":35
	"stockNow":50

}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 412,
        "itemCate": "102",
        "itemName": "麻辣香锅",
        "itemImg": "img",
        "itemPrice": 5000,
        "itemWeight": 5000,
        "itemSpec": "盐",
        "cookingTime": 15,
        "spicy": 1,
        "des": "京酱肉丝菜谱介绍",
        "gmtCreate": "2019-03-15 14:32:14",
        "gmtModified": "2019-03-15 14:32:14",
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
```
`输出数据列表` 
```
同上
```
---
## 6、平台管理员食材列表
请求地址 :http://localhost:8861/api-mall/mallManage/itemListOnAdmin

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|cate|String|食材分类 -2时查询全部分类|否|
|state|int|食材状态 -2时查询全部状态|否|
|name|String|食材名称或供应商名称|是|
|page|int |分页数|是|
|size|int|页面显示条数|是|

`输入数据示例`
```
{
	"cate":"-2"
	"state":-1
	"name":"一号"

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
                "id": 453,
                "itemCate": "102",
                "itemName": "鱼香肉丝",
                "itemImg": "http://192.168.1.104:8080/kitchenimg/2019/03/14/6199a132474e4049a7f73ab97fd94bee.jpg",
                "itemPrice": 40000,
                "itemWeight": 50000,
                "itemSpec": "猪肉、胡萝卜、莴笋",
                "cookingTime": 5,
                "spicy": 3,
                "des": "好吃不贵",
                "gmtCreate": "2019-03-18 11:32:01",
                "gmtModified": "2019-03-19 10:19:54",
                "state": 1,
                "stockNow": 999,
                "stockFrozen": 999,
                "recommendType": "{\"newMenu\":true,\"hotMenu\":true}",
                "menuId": 47,
                "sortLevel": 1000,
                "cateName": "家常小炒",
                "salesTerritoryId": 1682,
                "salesTerritoryName": "一号供应商"
            }
        ],
        "totalElement": 1
    }
}
   
```
`输出数据列表` 
```
同上
```
---
