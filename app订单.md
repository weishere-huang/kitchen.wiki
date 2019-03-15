## 1、订单新增
请求地址 :http://localhost:8861/api-order/order/addOrder

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|userId|Long|用户id|否|
|itemIds|String|食材id字符串 ","隔开|否|
|addressId|Long|收货地址id|否|
|startTime|Date|期望收货开始时间|否|
|endTime|Date|期望收货结束时间|否|




`输入数据示例`
```
{
	"userId":2
	"itemIds":"14,15"
	"addressId":23
	"startTime":2019/1/1
	"endTime":2019/1/3

}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 111,
        "userId": 2,
        "orderNo": "1552638248305",
        "orderMoney": 2274,
        "address": "{\"id\":23,\"userId\":2,\"areaCode\":\"1\",\"address\":\"长虹科技大厦\",\"consignee\":\"邹绿春\",\"gender\":1,\"phone\":\"12464546459\",\"isDefault\":0,\"alias\":null,\"gmtCreate\":\"2019-02-21 13:07:05\",\"gmtModified\":\"2019-02-21 13:07:05\",\"state\":0}",
        "startTime": "2019-01-01 00:00:00",
        "endTime": "2019-01-03 00:00:00",
        "gmtCreate": "2019-03-15 16:24:08",
        "gmtModified": "2019-03-15 16:24:08",
        "state": 0,
        "items": [
            {
                "id": 112,
                "itemId": 14,
                "number": 2,
                "itemCate": "101",
                "itemName": "测试",
                "itemImg": "123",
                "itemPrice": 1135,
                "itemWeight": 113300,
                "itemSpec": "五花肉",
                "cookingTime": 232,
                "spicy": 1,
                "qrCode": null,
                "state": 0,
                "cookingNum": 2,
                "cookingFlow": "先这样,然后那样"
            },
            {
                "id": 113,
                "itemId": 15,
                "number": 2,
                "itemCate": "104",
                "itemName": "红烧肉",
                "itemImg": "123",
                "itemPrice": 2,
                "itemWeight": 185000,
                "itemSpec": "五花肉，八角，桂皮，草果",
                "cookingTime": 1022,
                "spicy": 0,
                "qrCode": null,
                "state": 0,
                "cookingNum": 2,
                "cookingFlow": "先这样,然后那样"
            }
        ],
        "phone": "",
        "payType": "支付宝",
        "payTime": null,
        "platformState": 0,
        "sendGoodTime": null,
        "postFee": 0,
        "supplierId": 1
    }
}
   
```
`输出数据列表` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 订单id
        "userId": 用户id
        "orderNo": 订单编号
        "orderMoney": 订单价格
        "address": 收货地址json字符串
        "startTime":期望收货开始时间
        "endTime": 期望收货结束时间
        "gmtCreate": 创建时间
        "gmtModified": 更新时间
        "state": 状态
        "items": [
            {
                "id":订单详细信息id
                "itemId": 食材id
                "number": 食材数量
                "itemCate": 食材分类
                "itemName": 食材名称
                "itemImg": 食材图片
                "itemPrice": 食材价格 需要除以100
                "itemWeight": 食材重量 需要除以100
                "itemSpec": 配菜配料
                "cookingTime": 烹饪时长
                "spicy": 辣度参考
                "qrCode": 二维码
                "state": 状态
                "cookingNum":赠送烹饪次数
                "cookingFlow": 烹饪流程
            }
        ],
        "phone": 电话号码
        "payType": 支付方式
        "payTime": 支付时间
        "platformState": 平台状态
        "sendGoodTime": 送货时间
        "postFee":运费
        "supplierId": 供应商id
    }
}
```
---
## 2、订单支付
请求地址 :http://localhost:8861/api-order/order/orderPay

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|orderId|Long|订单id|否|




`输入数据示例`
```
{
	"orderId":11

}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "code": null,
        "msg": null,
        "subCode": null,
        "subMsg": null,
        "body": "alipay_sdk=alipay-sdk-java-3.3.2&app_id=2019011462937037&biz_content=%7B%22body%22%3A%22%E8%AE%A2%E5%8D%95%22%2C%22out_trade_no%22%3A%221552638248305%22%2C%22product_code%22%3A%22QUICK_MSECURITY_PAY%22%2C%22subject%22%3A%221552638248305%22%2C%22timeout_express%22%3A%2260m%22%2C%22total_amount%22%3A%2222.74%22%7D&charset=utf-8&format=json&method=alipay.trade.app.pay&notify_url=%22http%3A%2F%2Flocalhost%3A8764%2Fpay%2FalipayNotify&sign=ObGzqQ2QCSAauwIwDmdD5glVbaPY%2Fok9hgrrZZtsqWZI2T%2FPx1RCRhcIs%2FMdjFgY038YyfeVjfHGl4dvF9V6BYX4DXVdc8CD2zqEigr6XqehJIj4Vp%2FNTdUBLLyAFVGFNpbcE83GS6GFKSuo3G379pIzAeek2Hiwe24fvw7%2FfEz208l7Cm%2F%2FPzs1abk1zJQhZ92BadR7aDSlqQk3dytOkF4ttERI7y1CNQ%2FNRUlPPFXeojy37tQX22AcFlbTvqbN9Abw%2FYklW1%2FYcJGECloEABER24w34o80vJJUoWro%2Bxi1VaVrHFvp%2B8LsoxSEkUlSvgYTxib0W8r7HW9jmNYZwQ%3D%3D&sign_type=RSA2&timestamp=2019-03-15+16%3A38%3A28&version=1.0",
        "params": null,
        "outTradeNo": null,
        "sellerId": null,
        "totalAmount": null,
        "tradeNo": null,
        "success": true,
        "errorCode": null
    }
}
   
```
`输出数据列表` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "code": null,
        "msg": null,
        "subCode": null,
        "subMsg": null,
        "body": 支付宝返回信息
        "params": null,
        "outTradeNo": null,
        "sellerId": null,
        "totalAmount": null,
        "tradeNo": null,
        "success": true,
        "errorCode": null
    }
}
```
---

