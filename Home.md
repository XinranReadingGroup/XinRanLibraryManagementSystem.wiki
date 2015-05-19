## 需求说明


## 架构设计
### 物理架构
### 逻辑架构


## 领域模型说明


## 终端接口说明
1.请求为restful参数,响应为json.
除了查看请求是get,其他均为post请求. 
写请求全部要有csrfToken
除了登录,注册,首页,搜索,查看书籍详情不需要用户登录,其余据需要.


200 业务成功
400 请求非法
500 服务器异常

### 注册
0. POST 
1. 请求 http://xinrandushuba.com:8080/mobile/user/signUp?userIdentifier=geecoodeer56&password=hello1234&nickName=nickNameME
2. 响应: 成功 
```
{
    "code": 200,
    "data": {
        "accessToken": "1q37euqdvqt2emhp5hgeyyz8"
    },
    "desc": null
}
```


### 登录

0. POST 请求
1. 请求: http://xinrandushuba.com:8080/mobile/user/signIn?userIdentifier=geecoodeer56&password=hello1234
2. 响应: 成功 

```
{
    "code": 200,
    "data": {
        "accessToken": "testAccessToken"
    }
}
```

### 登出

0. POST 请求
2. 请求: http://xinrandushuba.com:8080/mobile/user/signOut?accessToken=11xtl9eo2b9o51j22m8d0ddaxm
2. 响应: 成功:

```
{
    "code": 200
}
```

### 首页
/

2. 请求: 
2. 响应: List<Book>

### 搜索
/search

2. 请求: q=书名(模糊查询)或者ISBN
2. 响应: List<Book>

### 根据ISBN获取书籍信息

1. 请求: http://xinrandushuba.com:8080/mobile/book/isbn/9787550244146

2. 响应: 
```
{
    "code": 200,
    "data": {
        "id": 1,
        "createdAt": 1428763706074,
        "updatedAt": 1428763706074,
        "isbn": "9787550244146",
        "title": "罗辑思维：成大事者不纠结",
        "imgURL": "http://img3.douban.com/mpic/s28016051.jpg",
        "author": "罗振宇",
        "summary": "【编辑推荐】\n1、罗振宇，自媒体视频脱口秀《罗辑思维》主讲人，互联网知识型社群试水者，资深媒体人和传播专家。曾任CCTV《经济与法》《对话》制片人等。2012年底打造知识型视频脱口秀《罗辑思维》...",
        "price": "42.00元",
        "publisher": "北京联合出版公司"
    },
    "desc": null
}
```

### 捐书
/book/donate/{bookId}

2. 请求: http://xinrandushuba.com:8080/mobile/book/donate/3?location=1&phone=13333333333
2. 返回: 

```
{
    "code": 200,
    "data": {
        "id": 2,
        "createdAt": 1428767063050,
        "updatedAt": 1428767063050,
        "bookId": 1,
        "bookStatus": 1,
        "ownerUserId": null,
        "ownerPhone": "13656637685",
        "location": 1,
        "onStockDate": 1428767063050,
        "offStockDate": null,
        "borrowStatus": 0
    },
    "desc": null
}
```

### 享书
/book/share/{bookId}

2. 请求: /book/share/1?loc=1&phone=13333333333
2. 返回: 

```
{
    "code": 200,
    "data": {
        "id": 2,
        "createdAt": 1428767063050,
        "updatedAt": 1428767063050,
        "bookId": 1,
        "bookStatus": 1,
        "ownerUserId": null,
        "ownerPhone": "13656637685",
        "location": 1,
        "onStockDate": 1428767063050,
        "offStockDate": null,
        "borrowStatus": 0
    },
    "desc": null
}
```

### 借书
/book/borrow

2. 请求: id 
2. 返回: 借阅成功 
```
{
    "code": 200
}
```

借阅失败
```
{
    "code": 700,
    "data": {
        "memo": "borrowed already"
    }
}
```

2. 说明: 需要校验只能是未捐献的书,乐观锁校验


### 还书
/book/return

2. 请求: id
2. 返回:  
2. 说明: 成功:
```
{
    "code": 200
}
```
需要校验只能是自己已经借阅的书

### 通过bookId获取书籍详情
请求示例

```
http://xinrandushuba.com/mobile/book/detail/1
```
返回结果

```
{
    "code": 200,
    "data": {
        "onOffStockRecord": {
            "id": 1,
            "createdAt": 1431923594000,
            "updatedAt": 1431923594000,
            "bookId": 3,
            "bookType": 0,
            "ownerUserId": null,
            "ownerPhone": "13333333333",
            "location": 1,
            "onStockDate": 1431923594000,
            "offStockDate": null,
            "borrowId": null,
            "borrowUserId": null,
            "borrowStatus": 0,
            "book": null
        },
        "book": null
    },
    "desc": null
}
```