### 加入购物车

**请求地址：**/api-mall/addCart

**请求方式：**post

`入参方式`

入参|数据类型|描述|非空
|--|--|--|--|
userId|long|用户ID|true
itemId|long|食材ID|true
number|int|数量|true
itemName|string|食材名称|true
itemPrise|int|价格|true
itemWeight|int|重量|true
cartState|int|购物车状态|true


`输出示例`

```

```

`出参列表`

入参|数据类型|描述|
|--|--|--|
userId|long|用户ID|
itemId|long|食材ID|
number|int|数量|
itemName|string|食材名称|
itemPrise|int|价格|
itemWeight|int|重量
cartState|int|购物车状态|

### 购物车列表

**请求地址：**/api-mall/showCart

**请求方式：**post

`入参列表`

|入参|数据类型|描述|非空|
|--|--|--|--|
userID|long|用户ID|true

`输出示例`

```
```

`出参列表`

入参|数据类型|描述|
|--|--|--|
userId|long|用户ID|
itemId|long|食材ID|
number|int|数量|
itemName|string|食材名称|
itemPrise|int|价格|
itemWeight|int|重量
cartState|int|购物车状态|

`删除购物车`

`入参列表`

|入参|数据类型|描述|非空|
|--|--|--|--|
cartId|long|购物车ID|true
userId|long|用户ID|true

`输出示例`

```

```

`出参列表`

|出参|数据类型|描述|
|--|--|--|
|无|

### 添加食材分类

**请求地址：**/api-mall/addItemCate

**请求方式：**post

`入参列表`

|入参|数据类型|描述|非空
|--|--|--|--|
cateName|String|分类名称|true
cateImg|String|分类图片|true
state|int|状态|true

`输出示例`

```
```

{
  "code":"200",
  "msg":"成功",
  "data":"null"
}

|出参|数据类型|描述|
|--|--|--|
|无|

### 食材列表

**请求地址：**/api-mall/showItem

**请求方式：**get

|入参|数据类型|描述|true|
|无|

`输出示例`

```
{
   "code":200,
   "msg":"成功"
   "data":[]
}
```

`出参列表`

|出参|数据类型|描述|
|--|--|--|
|itemCate|String|食材分类
itemName|String|食材名称
itemImg|String|食材图片
itemPrise|int|价格
itemWeight|int|重量

### 食材详情

**请求地址：**/api-mall/itemInfo

**请求方式：**get

|入参|数据类型|描述|非空
itemId|long|食材ID|true
state|int|状态|true

`输出示例`

```
  "code":200,
  "msg":"成功"
  "data":[]
```

`出参列表`

|出参|数据类型|描述|
|--|--|--|
|itemCate|String|食材分类
itemName|String|食材名称
itemImg|String|食材图片
itemPrise|int|价格
itemWeight|int|重量
itemSpec|String|配菜配料
cookingTime|Date|烹饪时间
spicy|int|辣度参考
des|String|详情描述

### 删除食材

**请求地址：**/api-mall/delItem

**请求方式：**post

`入参列表`

|入参|数据类型|描述|非空
|--|--|--|--|
itemId|long|食材ID|true

`输出示例`

```
{
   "code":200,
   "msg":"成功"
   "data":null
}
```

`出参列表`

|出参|数据类型|描述|
|--|--|--|
无|

### 添加销售区域

**请求地址：**/api-mall/addSale

**请求方式：**post

`入参列表`

|入参|数据类型|描述|非空
|--|--|--|--|
name|String|销售区域名称|true
saleTerritory|long|销售区域Id|true
areaCode|String|行政区域编码|true

`出参列表`
|出参|数据类型|描述|
|无

### 销售区域列表

**请求地址：**/api-mall/saleList

**请求方式：**get

`入参列表`

|入参|数据类型|描述|非空|
|--|--|--|--|
|无

`输出示例`

```
```

`出参列表`

|入参|数据类型|描述|
|--|--|--|
name|String|销售区域名称|
saleTerritory|long|销售区域Id|
areaCode|String|行政区域编码|
areaName|String|行政区名