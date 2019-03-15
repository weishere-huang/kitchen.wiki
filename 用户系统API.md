## 1、完善用户信息
请求地址 :http://localhost:8861/api-user/userInfo/addUser

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|userId| long|用户id|否|
|headImg | String| 头像|是|
|nickName| String| 昵称|是|
|fullName| String| 姓名|是|
|gender| Integer| 性别（0:女 1:男）|是|
|birthday| Date| 出生日期|是|

`输入数据示例`
```
{
	"userId":1
	"headImg":"12345"
	"nickName":"炼狱茨木童子"
	"fullName":"福山润"
	"gender":1
	"birthday":"2019/1/1"
}
```
`输出数据示例` 
```
{
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 10,
        "userId": 1,
        "headImg": "12345",
        "nickName": "炼狱茨木童子",
        "fullName": "福山润",
        "gender": 1,
        "birthday": "2019-01-01",
        "gmtCreate": "2019-02-20 00:00:00",
        "gmtModified": "2019-02-20 10:56:45",
        "state": 0
    }
}
   
```
`输出数据列表` 
```
 {
    "code": 200,
    "msg": "成功",
    "data": {
        "id": 10,
        "userId": 用户id
        "headImg": 头像路径
        "nickName": 昵称
        "fullName": 姓名
        "gender": 性别
        "birthday": 出生日期
        "gmtCreate": 创建
        "gmtModified": 更新时间
        "state": 状态
    }
}
```
---
## 2、个人已购买菜谱
请求地址 :http://localhost:8861/api-user/myRecipe/findMyRecipes

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
|userId|Long|用户id|否|
|page|int|分页数|是|
|size|int|分页条数|是|


`输入数据示例`
```
{
	"userId":2

}
```
`输出数据示例` 
```
{
    {
    "code": 200,
    "msg": "成功",
    "data": {
        "content": [
            {
                "id": 35,
                "recipeName": "京酱肉丝",
                "recipeImg": "img",
                "recipePrice": 20000,
                "weight": 20,
                "ingredient": "肉",
                "accessories": "葱",
                "spec": "盐",
                "cookingTime": 15,
                "spicy": 1,
                "introduce": "京酱肉丝菜谱介绍",
                "step": "先这样,然后那样",
                "process": "先这样,然后那样",
                "processId": 10,
                "processName": null,
                "cateId": null,
                "cateName": null,
                "gmtCreate": "2019-03-13 11:32:40",
                "gmtModified": "2019-03-13 11:35:44",
                "state": 0
            },
            {
                "id": 37,
                "recipeName": "鱼香肉丝",
                "recipeImg": "img",
                "recipePrice": 20000,
                "weight": 20,
                "ingredient": "肉",
                "accessories": "葱",
                "spec": "盐",
                "cookingTime": 15,
                "spicy": 1,
                "introduce": "京酱肉丝菜谱介绍",
                "step": "先这样,然后那样",
                "process": "先这样,然后那样",
                "processId": 23,
                "processName": null,
                "cateId": null,
                "cateName": null,
                "gmtCreate": "2019-03-13 13:35:58",
                "gmtModified": "2019-03-13 13:35:58",
                "state": 0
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
               "id": 菜谱id
                "recipeName": 菜谱名称
                "recipeImg": 菜谱图片
                "recipePrice": 菜谱价格 需要除以100
                "weight": 菜谱重量 需要除以100
                "ingredient": 主料
                "accessories": 辅料
                "spec": 配菜配料
                "cookingTime": 烹饪时长
                "spicy": 辣度参考
                "introduce": "菜谱介绍
                "step": 步骤说明
                "process": 菜谱流程JSON
                "processId": 菜谱流程id
                "processName":菜谱流程名称
                "cateId": 菜谱分类ID
                "cateName": 菜谱分类名称
                "gmtCreate":  创建时间
                "gmtModified": 更新时间
                "state": 状态 0 上架,  1 下架
            }
        ],
        "totalElement": 2
    }
}
```
---
