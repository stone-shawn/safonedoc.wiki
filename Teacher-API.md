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
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/renewPassword
    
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
<td>verify_code</td><td>短信验证码</td><td> N </td><td></td>
</tr>
<tr>
<td>new_password</td><td>新密码</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/renewPassword

### - 参数格式
  {
      "phone": "18811881188",
      "verify_code", "8899",
      "new_password":"888888"
  }
  
### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"设置成功"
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
<td>grant_type</td><td>授权方式</td><td> N </td><td>固定值：refresh_token</td>
</tr>
<tr>
<td>refresh_token</td><td></td><td> N </td><td>之前保存到客户端的refresh_token</td>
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
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/examins
    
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
    http://120.76.43.225:8081/bizServer/service/teacher/examins?state=finish&page=1&pageSize=10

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
<td>examinId</td><td>考试ID</td><td> N </td><td></td>
</tr>
<tr>
<td>studentId</td><td>学生ID</td><td> N </td><td></td>
</tr>
<tr>
<td>score</td><td>分数</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/examin/addResult

### - 参数格式
  {
    "examinId":"1"
    ,"studentId":"100"
    ,"score":"99"
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"登录成绩成功"
  }

##  10. 考评接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/judge
    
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
<td>studentId</td><td>学生ID</td><td> N </td><td></td>
</tr>
<tr>
<td>comment</td><td>评价</td><td> N </td><td>文本评价内容</td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/judge

### - 参数格式
  {
    ,"studentId":"100"
    ,"comment":"学习努力，听话，上课爱睡觉"
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"考评成功"
  }


##  11. 发送通知接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/notice
    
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
<td>parentIds</td><td>家长IDS</td><td> N </td><td>多选就是"1,2,3,4,5,6" 全选就是"all"</td>
</tr>
<tr>
<td>title</td><td>通知标题</td><td> N </td><td>-</td>
</tr>
<tr>
<td>content</td><td>通知内容</td><td> N </td><td>通知内容</td>
</tr>
<tr>
<td>link</td><td>文件链接</td><td> N </td><td>文件链接</td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/notice

### - 参数格式
  {
    ,"studentIds":"1,2,3,4,5,6,7,8" //全选就是"all"
    ,"title":"通知标题"
    ,"content":"下周停电放假"
    ,"link":"http://120.76.43.225:8081/download/test.zip"
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"通知成功"
  }

##  12. 获取班级列表 ###
    - URL：http://120.76.43.225:8081/bizServer/service/classes
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    page=1&pageSize=10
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
    http://120.76.43.225:8081/bizServer/service/classes?page=1&pageSize=10

### - 请求响应数据格式
{
    "code": "200",
    "list": [
        {
            "classId": "1",
            "className": "班级名称"
        }
    ]
}

##  13. 获取学生接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/students
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    page=1&pageSize=10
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
    http://120.76.43.225:8081/bizServer/service/students?page=1&pageSize=10

### - 请求响应数据格式
{
    "code": "200",
    "list": [
        {
            "studentId": "100",
            "classId": "2",
            "studentName": "李雷"
        }
    ]
}

##  14. 获取学生定位接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/studentLocation
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    studentId=1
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
    http://120.76.43.225:8081/bizServer/service/studentLocation?studentId=100

### - 请求响应数据格式
{
    "code": "200",
    "location": {
        "lat":"123.23123123",
        "lon":"123.23123123"
    }
}

##  15. 发作业接口 ###
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/sendHomework
    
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
<td>classId</td><td>班级ID</td><td> N </td><td></td>
</tr>
<tr>
  <td>title</td><td>作业标题</td><td> Y </td><td>总标题，比如周一数学作业</td>
</tr>
<tr>
  <td>head</td><td>段落标题</td><td> Y </td><td>比如：计算题</td>
</tr>
<tr>
  <td>content</td><td>文字内容</td><td> Y </td><td>段落文字内容</td>
</tr>
<tr>
  <td>imageUrl</td><td>图片链接</td><td> Y </td><td>图片链接</td>
</tr>
</tbody>
</table>

### - URL样例
    http://120.76.43.225:8081/bizServer/service/teacher/sendHomework

### - 参数格式
  {
      "title", "周一数学作业"
      [
        {
            "head":"计算题",
            "content":"作业段落文字内容",
            "imageUrl":"http://120.76.43.225:8081/upload/images/zuoye1.jpg"
        },
        {
            "head":"问答题",
            "content":"作业段落文字内容",
            "imageUrl":""
        },
      ]
  }
  - 这相当于是一个段落一个段落的，每个段落包括head,content,imageUrl,他们都可以为空

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"发送作业成功"
  }


##  16. 上传图片接口
    - URL：http://120.76.43.225:8081/bizServer/service/teacher/uploadPic
    
    - 请求类型：POST
    
    - 其他说明：
      - Form表单需指定multipart/form-data
    

### - 请求参数

<table>
<thead>
<th>参数</th> <th>参数名称</th> <th>允许为空</th><th>参数说明</th>
</thead>
<tbody>
<tr>
<td>file</td><td>图片数据</td><td> N </td><td></td>
</tr>
</table>

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":""
    ,"path":"http://120.76.43.225:8081/teacher/upload/images/20160616164405322.jpg"
  }
