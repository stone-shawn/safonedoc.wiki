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

##  2. 登录接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/login
    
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
<tr>
<td>password</td><td>密码</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/login

### - 参数格式
    {
      "phone": "18811881188", 
      "password": "123456", 
  }
  
### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"登陆成功"
    ,"token":"qweqweasdasd1231238shdgsdh"
  }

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