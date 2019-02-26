## 1、食材列表
请求地址 :http://localhost:8861/api-mall/mallManage/itemList

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|states|String|食材状态集合 "," 分隔开|是|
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
    }
}
```
---