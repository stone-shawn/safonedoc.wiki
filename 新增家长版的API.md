##  1. 获取班级列表 ###
    - URL：http://www.safphone.com:8081/bizServer/service/classes
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    schoolId=6&page=1&pageSize=10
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
    http://www.safphone.com:8081/bizServer/service/classes?schoolId=6&page=1&pageSize=10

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

##  2. 加入班级接口 ###
    - URL：http://www.safphone.com:8081/bizServer/service/class/join
    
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
<td>imei</td><td> 终端号</td><td> N </td><td> 当前需充值的终端号</td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8081/bizServer/service/class/join

### - 参数格式
  {
    ,"classId":"100",
    ,"studentId":"8"
  }
  - 如果imei为空，那最好不用了，因为studentId是唯一的，用学号也可能有问题，因为不同学校可能有相同学号
### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"加入成功"
  }


##  3. 查询成绩接口 ###
    - URL：http://www.safphone.com:8081/bizServer/service/search/score
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    studentId=8&examinName=期中考试&page=1&pageSize=10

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
    http://www.safphone.com:8081/bizServer/service/search/score?studentId=8&examinName=期中考试&page=1&pageSize=10

### - 请求响应数据格式
{
    "code": "200",
    "list": [
        {
            "studentId": "100",
            "studentIdName": "李雷",
            "examinId": "6",
            "examinName": "数学期中考试",
            "examinStartTime": "2016-05-18 09:00:00",
            "score": "96.5"
        },
        {
            "studentId": "100",
            "studentIdName": "李雷",
            "examinId": "6",
            "examinName": "语文期中考试",
            "examinStartTime": "2016-05-18 09:00:00",
            "score": "96.5"
        }
    ]
}

##  4. 查询考评接口 ###
    - URL：http://www.safphone.com:8081/bizServer/service/search/judge
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    studentName=李雷&&page=1&pageSize=10&imei=135265354875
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
    http://www.safphone.com:8081/bizServer/service/search/judge?studentName=李雷&&page=1&pageSize=10&imei=135265354875

### - 请求响应数据格式
{
    "code": "200",
    "list": [
        {
            "studentId": "100",
            "studentIdName": "李雷",
            "teacherId": "6",
            "teacherName": "袁腾飞",
            "comment": "学历努力，上课不睡觉",
            "commentTime": "2016-05-18 09:00:00" //考评时间
        },
        {
            "studentId": "100",
            "studentIdName": "李雷",
            "teacherId": "9",
            "teacherName": "易中天",
            "comment": "学历努力，上课不睡觉，爱体育锻炼",
            "commentTime": "2016-05-18 09:00:00" //考评时间
        }
    ]
}


##  4. 查询通知接口 ###
    - URL：http://www.safphone.com:8081/bizServer/service/search/notice
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    page=1&pageSize=10&imei=135265354875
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
    http://www.safphone.com:8081/bizServer/service/search/notice?page=1&pageSize=10&imei=135265354875

### - 请求响应数据格式
{
    "code": "200",
    "list": [
        {
            "noticeId": "100",
            "title": "下周放假",
            "content": "下周停电了，放假了",
            "link": "http://www.safphone.com:8081/download/test.zip",
            "noticeTime": "2016-07-26 09:00:00",
            "is_read": false 
        },
        {
            "noticeId": "101",
            "title": "家长会",
            "content": "下下周家长会",
            "link": "http://www.safphone.com:8081/download/test.docx",
            "noticeTime": "2016-07-21 09:00:00",
            "is_read": true 
        }
    ]
}

##  5. 查询作业接口 ###
    - URL：http://www.safphone.com:8081/bizServer/service/search/homework
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    studentId=8&page=1&pageSize=10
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
    http://www.safphone.com:8081/bizServer/service/search/homework?studentId=8&page=1&pageSize=10

### - 请求响应数据格式
{
    "code": "200",
    "list": [
        {
            "homeworkId": "100",
            "title": "周一数学作业",
            "detailUrl": "http://www.safphone.com:8081/homework/100", //一张html页面，用webView显示
            "createTime": "2016-07-26 09:00:00",  //发布作业时间
        },
        {
            "homeworkId": "102",
            "title": "周二数学作业",
            "detailUrl": "http://www.safphone.com:8081/homework/102",
            "createTime": "2016-07-22 09:00:00",  //发布作业时间
        }
    ]
}


##  6. 注册接口 ###
    - URL：http://www.safphone.com:8081/bizServer/service/parent/register
    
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
<td>username</td><td>用户名</td><td> Y </td><td>客户端请验证是否是字母数字下划线的</td>
</tr>
<tr>
  <td>password</td><td>密码</td><td> N </td><td>-</td>
</tr>
<tr>
  <td>verify_code</td><td>短信验证码</td><td> N </td><td>通过手机短信验证码接口获取</td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8081/bizServer/service/parent/register

### - 参数格式
  {
      "phone", "18899881188",
      "username", "bekehanmu",
      "password":"123456",
      "verify_code": "8866"
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"注册成功"
  }

##  7. 发送手机短信验证码 ###
    - URL：http://www.safphone.com:8081/bizServer/service/sms/sendCode
    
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
<td>type</td><td>发送类型</td><td> N </td><td>注册用：register,找回密码：find_password</td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8081/bizServer/service/sms/sendCode

### - 参数格式
  {
      "phone", "18899881188",
      "type", "register"
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"发送成功"
    ,"verify_code":"8866"
  }


##  8. 密码找回接口 ###
    - URL：http://www.safphone.com:8081/bizServer/service/parent/renewPassword
    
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
<td>verify_code</td><td>短信验证码</td><td> N </td><td></td>
</tr>
<tr>
<td>new_password</td><td>新密码</td><td> N </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://www.safphone.com:8081/bizServer/service/parent/renewPassword

### - 参数格式
  {
      "phone", "18899881188",
      "verify_code", "8899",
      "new_password":"888888"
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"设置成功"
  }


##  9. 登录 ###
    - URL：http://www.safphone.com:8081/bizServer/service/parent/oauth/token
    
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
    http://www.safphone.com:8081/bizServer/service/parent/oauth/token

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

## 客户端保存refresh_token,并在其他需要的接口中将access_token放到header里，比如绑定学生机接口 ###
    - Authorization: Bearer qweqweasdasd1231238shdgsdh
    - Connection: keep-alive
    - Host: www.safphone.com:8081


##  10. 绑定学生机 ###
    - URL：http://www.safphone.com:8081/bizServer/service/parent/bindChild
    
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
<td>phone</td><td>学生机号码</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8081/bizServer/service/parent/bindChild

### - 参数格式
  {
      "phone", "18899881188"
  }

### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"绑定成功"
    ,"imei" => "123123213213213"   //学生机的imei，可以保存起来
  }

