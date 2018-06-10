* 等原型和数据库定下来了可能还要改，改完了前后端确认没有问题就可以直接开发了。  
***

## 1. 总体规定
### 1.1 错误响应
Freestyle手机客户端拟采用RESTful错误响应，所有访问当出现错误时，HTTP响应应该包含以下Header信息：<br>
Content-Type：application/json<br>
HTTP响应码，3xx，4xx，5xx<br>
HTTP Body包含具体错误描述信息

### 1.2 编码
所有编码统一使用utf-8

### 1.3 请求url
暂时直接通过服务器公网IP访问，公网IP为：39.107.120.201

**更新公网IP：47.92.69.29，正式端口80，用户测试端口8000，目前用户测试没有接入正式端口**

### 1.4 后端平台说明
```
后端使用：
Python 2.7.12
Flask 0.12.2
Uwsgi
Nginx
PyMySQL 0.8.0
MySQL 5.7.21
```


## 2.具体接口
### 2.1 用户相关接口

#### 2.1.1 发送短信验证码（废弃）

* URL: /auth-code
* METHOD: POST
* Special Header：None
* Description: 接受一个手机号，后台向该手机发送一条验证码短信，并返回验证码内容。 
* Request Parameters: 

```
  String mobile
```

* Response Parameters：

```
  String statusCode
  String authCode

  example：
  {
     "statusCode" : "200",
     "authCode" : "452369"
  }
```

* statusCode: 

```
  * 412：手机号错误等
  * 200：成功
```

#### 2.1.2 登录
* URL: /sign-in
* METHOD: POST
* Special Header：None
* Description: 接受用户名和密码，在数据库中比对之后，返回登录操作的结果和用户对应的sessionKey。 对于qq用户，检查openid是否存在于数据库，如果不存在则生成一个用户账户username。后端判断逻辑，如果pwd为空则为qq用户。
* Request Parameters: 

```
  String userName
  String pwd
```

* Response Parameters：

```
  String statusCode
  String sessionKey

  example：
  {
     "statusCode" : "200",
     "sessionKey" : "375245fsdgrd63ghjgh6382"
  }
```

* statusCode: 

```
  * 401：账号或密码错误
  * 200：成功
```

#### 2.1.3 注册
* URL: /sign-up
* METHOD: POST
* Special Header：None
* Description: 接受一系列用户资料，然后讲新用户插入到数据库中，并生成其sessionKey，最后返回处理结果和sessionKey。 
* Request Parameters: 

```
  String userName
  String pwd
  String nickName
  String sex
  String mobile
  String birthday
  String portrait
```

* Response Parameters：

```
  String statusCode
  String sessionKey

```

* STATUS CODE: 

```
  * 401：用户已经被注册
  * 200：成功
```

* Notice:

```
   1.昵称只能由字母、数字和下划线构成。
   2.账号只能由字母和数字构成，而且必须二者皆有。后端不会检查合法性，只检查是否存在
   3.密码不得短于5位，且必须包含数字和字母。密码在后端先使用AES256算法解码，密钥为1Hbfh667adfASDFG,然后拼接一段salt，再做一次md5， 后端不会检查合法性。
     再存入数据库中。
   4.性别男用M表示，女用F表示
   5.生日格式为 yyyy-mm-dd
```

#### 2.1.4 修改用户资料
* URL: /modifiy-user
* METHOD: POST
* Special Header：None
* Description: 接受一个待修改项列表和一个修改内容列表，根据它们修改数据库中的用户资料，然后
* Request Parameters: 

```
  String userName
  String pwd
  String nickname
  String sex   
  String mobile
  String birthday 
  String portrait
  String sessionKey

```

* Response Parameters：

```
  String statusCode
  String sessionKey
```

* STATUS CODE: 


```
  * 401：用户不存在
  * 200：成功
```

* Notice:

```
   1.昵称不可以修改
```

#### 2.1.5 用户信息获取
* URL: /get-userinfo
* METHOD: POST
* Special Header：None
* Description: 返回用户的昵称、头像、性别、使用历史、我的收藏
* Request Parameters: 


```
  String sessionKey
```

* Response Parameters：


```
  String statusCode
  String nickName
  String portrait
  String sex
  String history
  String favorite
```

* STATUS CODE: 

```
  * 401：不存在
  * 200：存在
```

* Notice:

```
   1.需要将使用历史和我的收藏的ID列表转化成String,格式为以\t链接的int列表。
```

#### 2.1.6 退出登录
* URL: /log-out
* METHOD: POST
* Special Header：None
* Description: 
* Request Parameters: 

```
  String sessionKey
```

* Notice:

```
   1.没有返回内容。
```

#### 2.1.7 收藏滤镜
* URL: /star-filter
* METHOD: POST
* Special Header：None
* Description: 
* Request Parameters: 

```
  String sessionKey
  String favorite 
```
* Response Parameters：

```
  String statusCode
  String favorite
```

* STATUS CODE: 

```
  * 401：不存在
  * 200：存在
```

* Notice:

```
   1.返回favorite为成功的列表。
```

#### 2.1.8 取消收藏滤镜
* URL: /star-remove
* METHOD: POST
* Special Header：None
* Description: 
* Request Parameters: 

```
  String sessionKey
  String remove 
```
* Response Parameters：

```
  String statusCode
  String remove
```

* STATUS CODE: 

```
  * 401：不存在
  * 200：存在
```

* Notice:

```
   1.类似于收藏滤镜。
```

### 2.2 滤镜相关接口
#### 2.2.1 渲染图片
* URL: /render
* METHOD: GET
* Special Header：None
* Description: 接受一张风格图片和一张内容图片，以及请求渲染的用户的sessionKey，把风格图片的美术风格迁移到内容图片上，返回渲染后的内容图片。
* Request Parameters: 
```
  1. String style
  2. String content
  3. String sessionKey
```
* Response Parameters：
```
  1. String statusCode
  2. String content
```
* STATUS CODE: 
```
  * 401：内部错误
  * 200：成功
  * ......
```
* Notice:
```
   1.需要将图片转换成字符串，可以利用base64
   2.style为风格编号。
```

### 2.2.2 最热列表获取
* URL: /get-hotest
* METHOD: GET
* Special Header：None
* Description: 返回最热滤镜列表
* Request Parameters: 
```
  1. String sessionKey
```
* Response Parameters：
```
  0. String statusCode
  1. String hotest
  example：
  {
      "statusCode" : "200",
      "hotest"     : "3\t5\t7",
}
```
* STATUS CODE: 
```
  * 400：不存在
  * 200：存在
  * ......
```
* Notice:
```
   1.需要将最热的ID列表转化成String。
```

### 2.2.3 滤镜获取
* URL: /get-filter
* METHOD: GET
* Special Header：None
* Description: 接受一个滤镜ID，返回该滤镜相关信息
* Request Parameters: 
```
  1. String filterID
  2. String sessionKey
```
* Response Parameters：
```
  1. String name
  2. String like
  3. String photo_url
  4. String description
```
* STATUS CODE: 
```
  * 400：不存在
  * 200：存在
  * ......
```
