## 1、食材查询
请求地址 :http://localhost:8861/api-mall/mallManage/findItems

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|type|String|新品或热销（新品："new" 热销："hot"） |与cate二选一|
|cate |String|分类code| 与type二选一|
|areaCode|String|区域代码|否|
|userId|Long|用户id|否|
|keyWord|String|关键字（名称或详情）|是|


`输入数据示例`
```
{
	"type":nhot
	"areaCode":"11009"
	"userId":2
	"keyWord":五花
	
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
                "itemImg": "123",
                "gmtModified": "2019-02-27T06:58:38.000+0000",
                "cookingTime": 232,
                "gmtCreate": "2019-02-26T06:59:55.000+0000",
                "spicy": 1,
                "count": 2,
                "itemWeight": 113300,
                "recommendType": "{\"newMenu\":true,\"hotMenu\":true}",
                "cateName": "",
                "des": "",
                "id": 14,
                "itemName": "测试",
                "itemPrice": 1135,
                "sortLevel": 10055,
                "itemCate": "101",
                "itemSpec": "五花肉",
                "state": 1,
                "menuId": 35
            },
            {
                "itemImg": "123",
                "count": 2,
                "recommendType": "{\"newMenu\":true,\"hotMenu\":true}",
                "spicy": 0,
                "cateName": "炖品",
                "cookingTime": 1022,
                "itemCate": "104",
                "des": "",
                "id": 15,
                "itemWeight": 185000,
                "gmtModified": "2019-03-12T05:53:37.000+0000",
                "itemPrice": 2,
                "gmtCreate": "2019-02-26T07:02:40.000+0000",
                "state": 1,
                "menuId": 35,
                "sortLevel": 100556,
                "itemSpec": "五花肉，八角，桂皮，草果",
                "itemName": "红烧肉"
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
                "itemImg": 图片路径
                "gmtModified": 更新时间
                "cookingTime": 232,
                "gmtCreate": 创建时间
                "spicy": 辣度参考
                "count": 购物车内数量
                "itemWeight": 重量
                "recommendType":推荐类型
                "cateName": 分类名称
                "des": 详情
                "id": id
                "itemName": 食材名称
                "itemPrice": 价格（需要除以100）
                "sortLevel":排序
                "itemCate": 分类代码
                "itemSpec": 配菜配料
                "state": 状态，上架或下架
                "menuId": 绑定菜谱id
            }
        ],
        "totalElement": 2
    }
}
```
---
## 2、购物车内食材价格
请求地址 :http://localhost:8861/api-mall/mallManage/moneySum

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|itemIds|String|食材id字符串，","隔开|否|


`输入数据示例`
```
{
	"itemIds":"983,924,904"

}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "total": 16480,
        "shippingFee": 0,
        "subtotal": 16480
    }
}
   
```
`输出数据列表` 
```
         "total": 合计
        "shippingFee": 运费
        "subtotal": 小计
```
---
