### 加入购物车

**请求地址：**/api-mall/addCart

**请求方式：**post

`入参方式`

```
入参|数据类型|描述|非空
|--|--|--|--|
userId|long|用户ID|true
itemId|long|食材ID|true
number|int|数量|true
itemName|string|食材名称|true
itemPrise|int|价格|true
itemWeight|int|重量true
cartState|int|购物车状态|true

```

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
