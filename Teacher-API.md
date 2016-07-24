## 文档说明
    - 版本：0.1
    - 更新说明：
        - 20160724-版本0.1:


##  统一定义说明       

#### - 响应Code说明

<table>
<thead>
<th>响应码 </th><th> 描述</th>
<thead>
<tbody>
<tr>
<td>200 </td><td> 请求成功</td>
</tr>
<tr>
<td>500 </td><td> 服务器内部错误,错误原因见请获取message属性</td>
</tr>
</tbody>
</table>

##  1. 安卓版本检测接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/common/checkTeacherVersion
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>-</td><td>-</td><td> - </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/common/checkTeacherVersion
  
  
### - 请求响应数据格式
  {"code":"200","downloadUrl":"http://www.safphone.com:8081/download/teacher_version_4.apk ","version":"4"}

##  2. 登录接口(获取token,开发时间问题暂时把过期时间设置很长) ###
    - URL：http://120.76.43.225:8081/bizServer/service/oauth/token
    
    - 请求类型：POST
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>grant_type</td><td>授权方式</td><td> passowrd </td><td></td>
</tr>
<tr>
<td>phone</td><td>手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>password</td><td>密码</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/oauth/token

### - 参数格式
  {
      "grant_type":"passowrd"
      "phone": "18811881188", 
      "password": "123456", 
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"成功获取token"
    ,"access_token":"qweqweasdasd1231238shdgsdh",
    ,"expires_in": 259200,
    ,"token_type": "Bearer"
    ,"refresh_token":"7fd15938c823cf58e78019bea2af142f9449696a"
  }

## 客户端保存refresh_token,并在其他需要的接口中将access_token放到header里 ###
    - Authorization: Bearer qweqweasdasd1231238shdgsdh
    - Connection: keep-alive
    - Host: 120.76.43.225:8081

##  3. 找回密码 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/findPassword
    
    - 请求类型：POST
    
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
    http://120.76.43.225:8081/bizServer/service/teacher/findPassword

### - 参数格式
  {
      "phone": "18811881188"
  }
  
### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"获取验证码成功"
    ,"verify_code":"8188"
  }

##  4. 退出接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/logout
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>-</td><td>-</td><td> - </td><td>-</td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/logout

### - 参数格式

  
### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"退出成功"
  }

##  5. 修改资料 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/editProfile
    
    - 请求类型：POST
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>real_name</td><td>姓名</td><td> N </td><td></td>
</tr>
<tr>
<td>gender</td><td>性别</td><td> N </td><td>1：男, 2:女</td>
</tr>
<tr>
<td>subject</td><td>科目</td><td> N </td><td>会提供对应的list hash map,比如：1:语文,2:数学,3:历史</td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/editProfile

### - 参数格式
  {
      "real_name": "袁腾飞",
      "gender": "1",
      "subject":"3"
  }
  
### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"修改资料成功"
  }


##  6. 获取权限接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/getPermission
    
    - 请求类型：GET
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>real_name</td><td>姓名</td><td> N </td><td></td>
</tr>
<tr>
<td>gender</td><td>性别</td><td> N </td><td>1：男, 2:女</td>
</tr>
<tr>
<td>subject</td><td>科目</td><td> N </td><td>会提供对应的list hash map,比如：1:语文,2:数学,3:历史</td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/editProfile

### - 参数格式
  {
      "real_name": "袁腾飞",
      "gender": "1",
      "subject":"3"
  }
  
### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"修改资料成功"
  }

##  7. 重新获取token(可以暂时不用) ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/oauth/token
    
    - 请求类型：POST
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>grant_type</td><td>授权方式</td><td> refresh_token </td><td></td>
<td>refresh_token</td><td></td><td> 之前保存到客户端的token </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/oauth/token

### - 参数格式
  {
      "grant_type":"refresh_token",
      'refresh_token':"7fd15938c823cf58e78019bea2af142f9449696a"
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"重新获取token"
    ,"access_token":"12312321312sdfsdfdsfds",
    ,"expires_in": 259200,
    ,"token_type": "Bearer"
    ,"refresh_token":"zcasdcsdfasdfdsfds123213sadsadsad"
  }

##  8. 获取已完成的考试接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/examin/list
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    state=finish&page=1&pageSize=10
<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td>
</tr>
<tr>
<td>list</td><td> 消息列表集合，见**消息对象**说明</td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/examin/list?state=finish&page=1&pageSize=10

### - 请求响应数据格式
{
    "code": "200",
    "list": [
        {
            "examinId": "1",
            "examinName": "数学期中考试",
            "startTime": "2016-08-19 01:36:52",
            "state": "finish"
        }
    ]
}

##  9. 登录成绩接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/examin/addResult
    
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
<td>examinId</td><td>授权方式</td><td> refresh_token </td><td></td>
<td>refresh_token</td><td></td><td> 之前保存到客户端的token </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/oauth/token

### - 参数格式
  {
      "grant_type":"refresh_token",
      'refresh_token':"7fd15938c823cf58e78019bea2af142f9449696a"
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"重新获取token"
    ,"access_token":"12312321312sdfsdfdsfds",
    ,"expires_in": 259200,
    ,"token_type": "Bearer"
    ,"refresh_token":"zcasdcsdfasdfdsfds123213sadsadsad"
  }

