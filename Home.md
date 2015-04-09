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


code:
data:{}
memo:

200 业务成功
400 请求非法
500 服务器异常

### 登录
/signIn
0. POST 请求
1. 请求: userName,password
2. 响应: 成功 `{"code":200,"data":{"accessToken":"testAccessToken"}}`


### 登出

/signOut

0. POST 请求
2. 请求: accessToken
2. 响应: 根据code来判断

### 注册
/register

0. POST 请求
2. 请求: mobile,password
2. 响应: 成功 `{"code":200,"data":{"accessToken":"testAccessToken"}}`


### 首页
/

2. 请求: mobile,password
2. 响应: List<Book>

### 搜索
/search

2. 请求: q=书名(模糊查询)或者ISBN
2. 响应: List<Book>


### 捐书
/book

2. 请求: isbn,type=0,其他书籍需要的字段 
2. 返回: `{"code":200,"data":{"author":"海子","bookStatus":0,"createdAt":1428583319020,"id":1,"imgURL":"http://img.url","isbn":"123456Isbn","memo":"呵呵呵","title":"面朝大海","updatedAt":1428583319020}}`
2. 说明:后台根据isbn去豆瓣获取书籍信息,然后存储

### 享书
/book

2. 请求: isbn,type=1 
2. 返回: `{"code":200,"data":{"author":"海子","bookStatus":1,"createdAt":1428583319020,"id":1,"imgURL":"http://img.url","isbn":"123456Isbn","memo":"呵呵呵","title":"面朝大海","updatedAt":1428583319020}}`
2. 说明:后台根据isbn去豆瓣获取书籍信息,然后存储

### 借书
/book/borrow

2. 请求: id 
2. 返回: 借阅成功 `{"code":200}` 借阅失败 `{"code":700,"data":{"memo":"borrowed already"}}`

2. 说明: 需要校验只能是未捐献的书,乐观锁校验


### 还书
/book/return

2. 请求: id
2. 返回:  
2. 说明: 需要校验只能是自己已经借阅的书




## 附录
### book
	 private Long    id;
    private Date    createdAt;
    private Date    updatedAt;

    private Long    ownerUserId;

    private String  isbn;
    private String  title;
    private String  imgURL;
    private String  author;
    private String  memo;


    private Integer bookStatus;



