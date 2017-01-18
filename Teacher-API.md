## 文档说明
    - 版本：0.1
    - 更新说明：
        - 20160725-版本0.1:

##  1. 注册接口(获取token) ###
    - URL：http://211.149.229.223:1086/api/user/register
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>type</td><td>类型</td><td> N </td><td>1表示普通用户,2表示心理咨询师</td>
</tr>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>password</td><td>密码</td><td> N </td><td></td>
</tr>
<tr>
<td>password_repeat</td><td>重复输入密码</td><td> N </td><td></td>
</tr>
<tr>
<td>real_name</td><td>姓名</td><td> N </td><td></td>
</tr>
<tr>
<td>gender</td><td>性别</td><td> N </td><td></td>
</tr>
<tr>
<td>verify_code</td><td>短信验证码</td><td> N </td><td>通过发送短信接口获取</td>
</tr>
<tr>
<td>agree_terms</td><td>同意条款</td><td> N </td><td>值为1</td>
</tr>
</tbody>
</table>

### - URL样例
    http://121.40.76.214:1118/api/user/register

### - 参数格式
  {
      "phone": "18811881188", 
      "type": "1", 
      "password": "123456", 
      "password_repeat": "123456", 
      "real_name": "奥巴马", 
      "gender": "1", 
      "verify_code": "8866", 
      "agree_terms": "1"
  }

### - 请求响应数据格式
{"success":1,"code":200,"msg":"\u6ce8\u518c\u5e76\u767b\u9646\u6210\u529f","uid":"14","type":2,"real_name":"\u771f\u5b9e\u540d\u5b575","phone":"18999009915","gender":1,"token":"e704m557he2gi169lu2os77nr4jt35MTg5OTkwMDk5MTU="}

#### - 注意：type=2时，返回的用户status=0,表示心理咨询师还没有通过审核，前端可以跳转到编辑上传用户证件的页面

### 客户端保存token，并在其他需要的接口中将token放到header里 ###
    - Authorization: Bearer qweqweasdasd1231238shdgsdh
    - Connection: keep-alive
    - Host: www.safphone.com:8806

##  2. 发送短信接口（目前是假发送，自己在返回结果里找） ###
    - URL：http://121.40.76.214:1118/api/user/sendVerfiyCode
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://121.40.76.214:1118/api/user/sendVerfiyCode

### - 参数格式
  {
      "phone": "18811881188"
  }

### - 请求响应数据格式
{
  "success":1,
  "code":"4361",
  "msg":"\u53d1\u9001\u6210\u529f"
}

##  3. 用户登陆(获取token) ###
    - URL：http://121.40.76.214:1118/api/user/login
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>password</td><td>密码</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://121.40.76.214:1118/api/user/login

### - 参数格式
  {
      "phone": "18811881188",
      "password": "123456"
  }

### - 请求响应数据格式
{
  "success":1,
  "code":200,
  "msg":"\u767b\u9646\u6210\u529f",
  "uid":"9",
  "real_name":"\u5965\u5df4\u9a6c",
  "phone":"18980891101",
  "gender":"1",
  "token":"rabr7qm5vr7xyt6v08wr0vi7w"
}

##  4. 获取普通用户接口 ###
    - URL：http://121.40.76.214:1118/api/user/getUsers
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数


### - URL样例
    http://121.40.76.214:1118/api/user/getUsers?page=1&page_size=10

### - 请求响应数据格式
{"success":1,"code":200,"msg":"\u6210\u529f\u83b7\u53d6\u7528\u6237\u5217\u8868","users":[{"uid":"13","real_name":"\u771f\u5b9e\u540d\u5b574","gender":"1","phone":"18999009914","avatar":"\/images\/male.png"},{"uid":"12","real_name":"\u771f\u5b9e\u540d\u5b573","gender":"1","phone":"18999009913","avatar":"\/images\/male.png"},{"uid":"11","real_name":"\u771f\u5b9e\u540d\u5b572","gender":"1","phone":"18999009912","avatar":"\/images\/male.png"},{"uid":"9","real_name":"\u5965\u5df4\u9a6c","gender":"1","phone":"18980891101","avatar":"\/images\/male.png"},{"uid":"8","real_name":"\u78ca\u53d41","gender":"1","phone":"18980891100","avatar":"\/images\/male.png"},{"uid":"7","real_name":"\u8001\u8096","gender":"1","phone":"13684087367","avatar":"\/images\/male.png"},{"uid":"1","real_name":"\u7ba1\u7406\u5458","gender":null,"phone":"18980662731","avatar":"\/images\/famale.png"}],"pageInfo":{"totalPageCount":1,"pageSize":8,"currentPage":1}}

##  5. 获取专家用户接口 ###
    - URL：http://121.40.76.214:1118/api/user/getExperts
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数


### - URL样例
    http://121.40.76.214:1118/api/user/getExperts?page=1&page_size=10

### - 请求响应数据格式
{"success":1,"code":200,"msg":"\u83b7\u53d6\u7a7a\u7684\u5fc3\u7406\u54a8\u8be2\u4e13\u5bb6\u5217\u8868","users":[{"uid":"14","real_name":"\u771f\u5b9e\u540d\u5b575","gender":"1","phone":"18999009915","avatar":"\/images\/male.png"},{"uid":"10","real_name":"\u771f\u5b9e\u540d\u5b571","gender":"1","phone":"18999009911","avatar":"\/images\/male.png"}],"pageInfo":{"totalPageCount":1,"pageSize":8,"currentPage":1}}



##  6. 创建房间 ###
    - URL：http://121.40.76.214:1118/api/room/create
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>name</td><td>房间名</td><td> Y </td><td>可以为空，但是会有个“默认房间名称”</td>
<td>uids</td><td>用户uids</td><td> Y </td><td>可以为空，就是房间没有人，格式为:7,8,9</td>
</tr>
</tbody>
</table>

### - URL样例
    http://121.40.76.214:1118/api/room/create

### - 参数格式
{
  "name":"我找骂",
  "uids":"7,8,9"
}

### - 请求响应数据格式
{
  "success":1,
  "code":200,"msg":"\u521b\u5efa\u623f\u95f4\u6210\u529f",
  "room_id":"1",
  "name":"\u6211\u9a82"
}
#### - room_id就是房间号

##  7. 获取房间用户 ###
    - URL：http://121.40.76.214:1118/api/room/users
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>room_id</td><td>房间号</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://121.40.76.214:1118/api/room/users

### - 参数格式
{
  "room_id":"1"
}

### - 请求响应数据格式
{"success":1,"code":200,"msg":"\u6210\u529f\u83b7\u53d6\u623f\u95f4\u7528\u6237\u5217\u8868","users":[{"uid":"7","real_name":"\u8001\u8096","gender":"1","phone":"13684087367","avatar":"\/images\/male.png"},{"uid":"8","real_name":"\u78ca\u53d41","gender":"1","phone":"18980891100","avatar":"\/images\/male.png"},{"uid":"9","real_name":"\u5965\u5df4\u9a6c","gender":"1","phone":"18980891101","avatar":"\/images\/male.png"}]}

##  8. 解散房间 ###
    - URL：http://121.40.76.214:1118/api/room/close
    
    - 请求类型：POST
    - Content-Type:application/json;charset=utf-8

    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>room_id</td><td>房间号</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://121.40.76.214:1118/api/room/close

### - 参数格式
{
  "room_id":"1"
}

### - 请求响应数据格式
{"success":1,"code":200,"msg":"\u5173\u95ed\u623f\u95f4\u6210\u529f"}