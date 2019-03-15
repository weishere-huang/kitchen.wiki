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
`
   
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