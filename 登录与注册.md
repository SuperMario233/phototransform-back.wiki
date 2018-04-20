* 等原型和数据库定下来了可能还要改，改完了前后端确认没有问题就可以直接开发了。  
***

## 接口
### 1.发送短信验证码
* URL: /auth-code
* METHOD: POST
* Special Header：None
* Description: 接受一个手机号，后台向该手机发送一条验证码短信，并返回验证码内容。 
* Request Parameters: 
```
  1. String mobile
```
* Response Parameters：
```
  1. String statusCode
  2. String authCode

  example：
  {
     "statusCode" : "200",
     "authCode" : "452369"
  }
```
* STATUS CODE: 
```
  * 412：手机号错误等
  * 200：成功
  * ......
```

### 2.登录
* URL: /sign-in
* METHOD: POST
* Special Header：None
* Description: 接受用户名和密码，在数据库中比对之后，返回登录操作的结果和用户对应的sessionKey。 对于qq用户，就把qq号当作用户名，把qq返回的tokenID当作密码。
* Request Parameters: 
```
  1. String userName
  2. String pwd
```
* Response Parameters：
```
  1. String statusCode
  2. String sessionKey

  example：
  {
     "statusCode" : "401",
     "sessionKey" : "375245fsdgrd63ghjgh6382"
  }
```
* STATUS CODE: 
```
  * 401：账号或密码错误
  * 200：成功
  * ......
```

### 3.注册
* URL: /sign-up
* METHOD: POST
* Special Header：None
* Description: 接受一系列用户资料，然后讲新用户插入到数据库中，并生成其sessionKey，最后返回处理结果和sessionKey。 
* Request Parameters: 
```
  1. String userName
  2. String pwd
  3. String nickName
  4. String sex
  5. String description
```
* Response Parameters：
```
  1. String statusCode
  2. String sessionKey

  example：
  {
     "statusCode" : "200",
     "sessionKey" : "375245fsdgrd63ghjgh6382"
  }
```
* STATUS CODE: 
```
  * 401：用户已经被注册
  * 200：成功
  * ......
```
### 修改用户资料
* URL: /modifiy-user
* METHOD: POST
* BODY: 
```
  String account;
  String password;
  String mobile;
  String authCode;
```
* CODE:
  * 412： 账号、手机号错误等
  * 401： 验证码错误



### QQ登录
* 

## 存储
* todo