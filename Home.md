## 需求说明


## 架构设计
### 物理架构
### 逻辑架构


## 领域模型说明


## HTTP接口说明
1. 终端请求为restful参数,请求url需要加/mobile(web不需要加入), 响应为json.
2. web请求为restful参数,响应因需求而已.
3. 除了查看请求是get,其他均为post请求. 写请求全部要有csrfToken
4. 除了登录,注册,首页,搜索,查看书籍详情不需要用户登录,其余都需要.
5. 返回错误码说明	
```
	200 业务成功
	400 请求非法
	500 服务器异常
```

### 注册界面(web)

0. GET 
1. 请求 /user/session/signUp
2. 响应: 页面跳转
3. **web的登录,注册通过cookie来控制. 所以和下面的接口规范略有不同.**

### 注册请求
0. POST 
1. 请求 /user/signUp?userIdentifier=geecoodeer56&password=hello1234&nickName=nickNameME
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

### 登录界面(web)

0. GET 
1. 请求 /user/session/signIn
2. 响应: 页面跳转


### 登录请求

0. POST 请求
1. 请求: /user/signIn?userIdentifier=geecoodeer56&password=hello1234
2. 响应: 成功 

```
{
    "code": 200,
    "data": {
        "accessToken": "testAccessToken"
    }
}
```

### 登出请求

0. POST 请求
2. 请求: /user/signOut?accessToken=11xtl9eo2b9o51j22m8d0ddaxm
2. 响应: 成功:

```
{
    "code": 200
}
```

### 编辑用户请求

0. POST 请求
2. 请求: /user//profile
3. 参数key:userId,area,nickName,signature
3. 响应: 成功:

```
{
    "code": 200
}
```

### 首页


2. 请求: 
2. 响应: List<Book>

### 搜索

2. 请求: /book/search/{keyword} 或者ISBN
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
        "imgUrl": "http://img3.douban.com/mpic/s28016051.jpg",
        "author": "罗振宇",
        "summary": "【编辑推荐】\n1、罗振宇，自媒体视频脱口秀《罗辑思维》主讲人，互联网知识型社群试水者，资深媒体人和传播专家。曾任CCTV《经济与法》《对话》制片人等。2012年底打造知识型视频脱口秀《罗辑思维》...",
        "price": "42.00元",
        "publisher": "北京联合出版公司"
    },
    "desc": null
}
```

### 捐书请求

2. 请求: book/donate/1?location=1&qrCode=xxxx 1 bookId, location 书籍所在地
2. 返回: 下面是格式是BookDetail的toString()方法返回值

```

BookDetail(Book=Book(id=1, createdAt=Sat May 02 17:21:20 CST 2015, updatedAt=Sat May 02 17:21:20 CST 2015, isbn=9787550244146, title=罗辑思维：成大事者不纠结, imgUrl=http://img3.douban.com/mpic/s28016051.jpg, author=罗振宇, summary=【编辑推荐】
1、罗振宇，自媒体视频脱口秀《罗辑思维》主讲人，互联网知识型社群试水者，资深媒体人和传播专家。曾任CCTV《经济与法》《对话》制片人等。2012年底打造知识型视频脱口秀《罗辑思维》。半年内，由一款互联网自媒体视频产品，逐渐延伸成长为全新的互联网社群品牌。
他对商业和互联网的独到见解，影响了80后90后的知识结构和对互联网的认识：人类正在从工业化时代进入互联网时代。新的时代将彻底改变人类协作的方式，使组织逐渐瓦解、消融，而个体生命的自由价值得到充分释放，未来将属于基于用户体验的“手艺人”经济。
2、罗辑思维是目前影响力最大的互联网知识社群，以“有种、有料、有趣”凝聚350+万爱智求真、积极上进、自由阳光、人格健全的年轻人，是国内社群运作的典范。
罗辑思维社群目前有350万+年轻人，《罗辑思维》视频节目是互联网上最多人喜爱的知识脱口秀，优酷播放量196,270,177次，每日新增播放量10万+次。
3、《罗辑思维·成大事者不纠结》从《罗辑思维》志在缓解当代迷茫年轻人的成长焦虑。
每一个时代都有迷茫，每一代人都在寻求出路。我们现在遇到的所有问题，在历史上也曾一次次出现。回到历史的具体情境中，去看当时的大人物们如何解决如何解答，启发自己换个姿势奔跑，活出自由主义的人生。
《罗辑思维》是一张人生船票，通往自由的彼岸。
——腾讯董事会主席兼首席执行官马化腾
4、随书赠送高价值牛人手册，与50+位牛人连接学习。一个人能走多远，关键是与谁同行。
图书不仅仅是知识与思想的载体，更成为成为一个入口，连通过罗辑思维与众多手艺人连接，产生无限可能与想象力。
【内容简介】
我们从《罗辑思维》众多节目中,精选出如下典型案例：
活在妄念中的张廷玉，一个公务员的海市蜃楼；
专注当下的曾国藩，成大事者不纠结；
妄图恢复拿破仑一世光荣的拿破仑三世，别被过去绑架；
作为读书人的卢梭，换个姿势有新活法；
英明伟大到一事无成，死守正确不敢犯错的loser嘉庆；
不沉浸在于过去恩怨，不跟未来较劲，不被人际关系绑定的李鸿章，成为迷茫时代的明白人；
少谈些主义，多研究些问题的胡适，孤独而独立地活在这个世界上
……
每一个时代都有迷茫，每一代人都在寻求出路。迷茫时代，怎么当个明白人？, price=42.00元, publisher=北京联合出版公司), onOffStockRecord=OnOffStockRecord(id=3, createdAt=Tue Jun 02 21:24:06 CST 2015, updatedAt=Tue Jun 02 21:24:06 CST 2015, bookId=1, bookType=0, ownerUserId=1, ownerPhone=null, location=1, onStockDate=Tue Jun 02 21:24:06 CST 2015, offStockDate=null, borrowId=null, borrowUserId=null, borrowStatus=0), ownerUserVO=BasicUserVO(id=1, nickName=nickNameME, imgId=null), bookLocationVO=BookLocationVO(province=浙江省, city=杭州市, county=滨江区, detail=阿里巴巴总部1号楼3层), histroicBorrowedRecordList=null)

``` 

 
### 享书请求

2. 请求: /book/share/1?location=1  1 bookId, location 书籍所在地
2. 返回: 同上 



### 借书请求

2. 请求: book/borrow?qrCode=xxx 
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


### 还书请求

2. 请求: /book/return?qrCode=xxx
2. 返回:  


```
{
    "code": 200
}
```
需要校验只能是自己已经借阅的书

### 通过bookId获取书籍详情请求

2. 请求: /book/detail/98
2. 返回: 见 捐书接口的返回值 

### 查询所有图书地址接口

2. 请求: /book/address/query
2. 返回:  


```
{
	"code": 200,
	"data": [{
		"id": 1,
		"createdAt": "2015-11-23 03:53:39",
		"updatedAt": "2015-11-23 04:02:54",
		"lat": 0.0,
		"lng": 0.0,
		"type": "123",
		"userId": 123,
		"province": "zhejiang",
		"city": "hangzhou",
		"county": "zhongguo",
		"detail": ""
	}, {
		"id": 3,
		"createdAt": "2015-11-24 12:14:40",
		"updatedAt": "2015-11-24 12:14:40",
		"lat": null,
		"lng": null,
		"type": null,
		"userId": 2,
		"province": null,
		"city": null,
		"county": null,
		"detail": null
	}],
	"desc": null
}
```

### 增加地址信息

1. 请求: book/address/add?province=shandong&country=china&city=hangzhou&detail=wangshanglu699
2. 返回: 

```
{
	"code": 200,
	"data": {
		"id": 7,
		"createdAt": "2015-12-13 05:06:03",
		"updatedAt": "2015-12-13 05:06:03",
		"lat": null,
		"lng": null,
		"type": null,
		"userId": 2,
		"province": "shandong",
		"city": "hangzhou",
		"county": null,
		"detail": "wangshanglu699"
	},
	"desc": null
}
```

### 修改地址信息

1. 请求: /book/address/update?id=7&province=shandong&country=lishui&city=hangzhou&detail=wangshanglu699
2. 返回: 

```
{"code":200,"data":1,"desc":null}
```

### 删除地址信息

1. 请求: /book/address/delete?id=7
2. 返回: 

```
{"code":200,"data":1,"desc":null}
```

### 查询省份列表

1. 请求: http://localhost:8080/book/location/provinces/
2. 返回: 

```
{
	"code": 200,
	"data": [{
		"id": 4,
		"createdAt": "2015-11-24 12:15:22",
		"updatedAt": "2015-11-24 12:15:22",
		"lat": null,
		"lng": null,
		"type": null,
		"userId": 2,
		"province": "shandong",
		"city": "hangzhou",
		"county": null,
		"detail": null
	}, {
		"id": 1,
		"createdAt": "2015-11-23 03:53:39",
		"updatedAt": "2015-11-23 04:02:54",
		"lat": 0.0,
		"lng": 0.0,
		"type": "123",
		"userId": 123,
		"province": "zhejiang",
		"city": "hangzhou",
		"county": "zhongguo",
		"detail": ""
	}],
	"desc": null
}
```
### 查询城市列表

1. 请求: http://localhost:8080/book/location/provinces/{province}/cities
	参数 省
2. 返回:  该省下所有的城市

```
{
	"code": 200,
	"data": [{
		"id": 1,
		"createdAt": "2015-11-23 03:53:39",
		"updatedAt": "2015-11-23 04:02:54",
		"lat": 0.0,
		"lng": 0.0,
		"type": "123",
		"userId": 123,
		"province": "zhejiang",
		"city": "hangzhou",
		"county": "zhongguo",
		"detail": ""
	}],
	"desc": null
}
```

### 查询乡列表

1. 请求: http://localhost:8080/book/location/cities/{city}/counties	参数城市
2. 返回: 该城市下所有的乡

```
{
	"code": 200,
	"data": [{
		"id": 1,
		"createdAt": "2015-11-23 03:53:39",
		"updatedAt": "2015-11-23 04:02:54",
		"lat": 0.0,
		"lng": 0.0,
		"type": "123",
		"userId": 123,
		"province": "zhejiang",
		"city": "hangzhou",
		"county": "zhongguo",
		"detail": ""
	}],
	"desc": null
}
```


### 其他一些web页面请求
1. http://www.xinrandushuba.com/book/share/new  享书页面
2. http://www.xinrandushuba.com/book/donate/new 捐书页面
3. http://www.xinrandushuba.com/book/donate/records 享书记录请求
4. http://www.xinrandushuba.com/book/share/records	 捐书记录请求 
5. http://www.xinrandushuba.com/book/return/records 还书记录请求
6. http://www.xinrandushuba.com/book/borrow/records 借书记录请求
7. http://www.xinrandushuba.com/book/location/provinces 获取省份地址
8. http://www.xinrandushuba.com/book/location/cities/province=?
9. http://www.xinrandushuba.com/book/offstock/{stockId}
10. http://www.xinrandushuba.com/book/location/provinces/   省份列表
11. http://www.xinrandushuba.com/book/location/provinces/1/cities 城市列表
    http://www.xinrandushuba.com/book/location/provinces/{province}/cities
12. http://www.xinrandushuba.com/book/location/cities/1000/counties 区县列表
    http://www.xinrandushuba.com/book/location/cities/{city}/counties
13. http://www.xinrandushuba.com/book/address/add?province=1&city=1000&county=100000
14. http://www.xinrandushuba.com/book/location/new  获取所有地址页面
15. http://www.xinrandushuba.com/admin/activities 管理员活动管理页
16. http://www.xinrandushuba.com/admin/activity/new 管理员添加活动页
17. http://www.xinrandushuba.com/mobile/activities?status=available&pageSize=?&pageNo=? 获取用户可以参与的活动
18. http://www.xinrandushuba.com/mobile/activity/convert/{activityId} 积分兑换某个活动接口