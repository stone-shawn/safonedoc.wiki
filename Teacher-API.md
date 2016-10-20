## 整理后能使用的API文档说明
    - 版本：0.1
    - 更新说明：
        - 20160921-版本0.1.6:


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
####  为了和家长api区分开，接口链接、端口有点变化，参数基本不变

##  1. 登录接口(获取token,开发时间问题暂时把过期时间设置很长) ###
    - URL：http://www.safphone.com:8806/teacherapi/oauth/token
    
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
    http://www.safphone.com:8806/teacherapi/oauth/token

### - 参数格式
  {
      "grant_type":"password",
      "phone": "18811881188", 
      "password": "123456"
  }

### - 请求响应数据格式
{
    "code":200,
    "message":"\u83b7\u53d6token\u6210\u529f",
    "access_token":"bzxxz07ybx8q4vgh86vp1068",
    "expires_in":1537612890,
    "token_type":"Bearer",
    "refresh_token":"jaa9rxxt3jiseehs345k1068"
}


### - 请求响应数据格式
{
    "code":200,
    "message":"\u83b7\u53d6token\u6210\u529f",
    "access_token":"bzxxz07ybx8q4vgh86vp1068",
    "expires_in":1537612890,
    "token_type":"Bearer",
    "refresh_token":"jaa9rxxt3jiseehs345k1068",
    "permission":{
        "mainRole":2,
        "classAndRoles":[
            {"role":"1","classId":"1027"},
            {"role":"1","classId":"1024"},
            {"role":"2","classId":"1022"}
        ]
    }
}
#### 返回结果多了permission字段，用于客户端做权限判断。
#### 角色mainRole有四种，普通教师,班主任,年级主任,校长,值分别是整数：1,2,3,4
#### 角色role有两种：普通教师,班主任，值分别是1,2，对应着班级classId

### 客户端保存access_token和refresh_token,并在其他需要的接口中将access_token放到header里 ###
    - Authorization: Bearer qweqweasdasd1231238shdgsdh
    - Connection: keep-alive
    - Host: www.safphone.com:8806

##  2. 退出接口 ###
    - URL：http://www.safphone.com:8806/teacherapi/oauth/logout
    
    - 请求类型：POST
    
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
    http://www.safphone.com:8806/teacherapi/oauth/logout

### - 参数格式

  
### - 请求响应数据格式
  {
    "code":"200"
    ,"message":"退出成功"
  }


##  3. 修改资料 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/editProfile
    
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
    http://www.safphone.com:8806/teacherapi/teacher/editProfile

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


##  4. 重新获取token(可以暂时不用，获取的token过期时间设置的很长) ###
    - URL：http://www.safphone.com:8806/teacherapi/oauth/token
    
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
    http://www.safphone.com:8806/teacherapi/oauth/token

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


 ##  5. 获取已完成的考试接口 ### 
    - URL：http://www.safphone.com:8806/teacherapi/examin/items 
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    classId=601806&state=finished&page=1&pageSize=10
<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>classId</td><td> 班级id</td>
</tr>
<tr>
<td>state</td><td> finished表示已经考完的考试</td>
</tr>
<tr>
<td>page</td><td> 当前页</td>
</tr>
<tr>
<td>pageSize</td><td> 每页显示多少条</td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8806/teacherapi/examin/items?classId=601806&state=finished&page=1&pageSize=10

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

##  6. 获取班级列表 ###
    - URL：http://www.safphone.com:8806/teacherapi/school/classes
    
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
   http://www.safphone.com:8806/teacherapi/school/classes?page=1&pageSize=10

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

##  7. 获取学生定位接口 ###
    - URL：http://www.safphone.com:8806/teacherapi/student/location
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    imei=863879020118900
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
    http://www.safphone.com:8806/teacherapi/student/location?imei=863879020118900

### - 请求响应数据格式
{
    "code": "200",
    "location": {
      "lat":"29.5263279",
      "lon":"106.5779826",
      "type":"0",
      "address":"\u91cd\u5e86\u5e02\u5357\u5cb8\u533a\u5357\u576a\u9547\u5eb7\u5fb7\u56fd\u4f1a\u5c71",
      "time":"2016-01-23 17:57:18"
    }
}

##  8. 获取学生列表接口 ###
    - URL：http://www.safphone.com:8806/teacherapi/student/getList
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    classId=601806&page=1&pageSize=2
<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>code</td><td> 响应码,见Code说明</td>
</tr>
<tr>
<td>list</td><td> </td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8806/teacherapi/student/getList?classId=601806&page=1&pageSize=2

### - 请求响应数据格式
{"code":200,"message":"\u83b7\u53d6\u5b66\u751f\u6210\u529f","list":[{"studentId":"160000000","studentNumber":"20160829","avatar":"","phone":"182325510141","schoolId":"1002","schoolName":"\u5929\u53f0\u5c97\u5c0f\u5b66\u96c5\u5c45\u4e50\u5206\u6821","classId":"1060","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","imei":"12154","realName":"\u5f20\u4e00","avgScore":null},{"studentId":"160000020","studentNumber":"2022211111","avatar":"","phone":null,"schoolId":"1002","schoolName":"\u5929\u53f0\u5c97\u5c0f\u5b66\u96c5\u5c45\u4e50\u5206\u6821","classId":"1060","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","imei":"869876543210011","realName":"\u5434\u5c0f\u96e8","avgScore":null},{"studentId":"160000001","studentNumber":"00000000001","avatar":"","phone":null,"schoolId":"1002","schoolName":"\u5929\u53f0\u5c97\u5c0f\u5b66\u96c5\u5c45\u4e50\u5206\u6821","classId":"1060","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","imei":"000000000111","realName":"\u6d4b\u8bd5\u5b66\u751f1","avgScore":null}]}
### - 注意：返回结果的avgScore是考评的平均分

##  9. 班主任通过学生家长加入班级 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/approveParent
    
    - 请求类型：POST
    
    - 其他说明：
    

### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>parentId</td><td>家长ID</td><td> N </td><td></td>
</tr>
<tr>
<td>classId</td><td>班级ID</td><td> N </td><td></td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/approveParent

### - 参数格式
  {
      "parentId": 1001,
      "classId": 12626
  }

### - 请求响应数据格式
{"code":200,"message":"\u901a\u8fc7\u6210\u529f"}

##  10. 登录成绩 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/logScore
    
    - 请求类型：POST
    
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
    http://www.safphone.com:8806/teacherapi/teacher/logScore

### - 参数格式
{
    "examinId":1001,
    "studentId":1003,
    "score":60
}

### - 请求响应数据格式
{"code":200,"message":"\u767b\u8bb0\u6210\u7ee9\u6210\u529f"}


##  11. 获取老师考评项目接口 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/getCommentSubjects
    
    - 请求类型：POST
    
    - 其他说明：
    
### - 参数格式
    classId=12626


### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/getCommentSubjects?classId=12626

### - 请求响应数据格式
{"code":200,"message":"\u83b7\u53d6\u8003\u8bc4\u9879\u76ee\u6210\u529f","list":[{"subjectId":"4","name":"2016\u4e0a\u534a\u671f\u671f\u4e2d\u8003\u8bd5"},{"subjectId":"5","name":"2016\u4e0a\u534a\u671f\u671f\u672b\u8003\u8bd5"},{"subjectId":"6","name":"\u601d\u60f3\u54c1\u5fb7"}]}

###将subjectId应用到"老师考评"接口里

##  12. 老师考评 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/commentStudent
    
    - 请求类型：POST
    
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
<td>subjects</td><td>所有考评项目</td><td> N </td><td>具体参考下面的参数格式范例</td>
</tr>
<td>comment</td><td>评语文字内容</td><td> Y </td><td>对学生的总体评价</td>
</tr>
</tbody>
</table>


### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/commentStudent

### - 参数格式
{
    "studentId":602027,
    "subjects": [
        {
            "subjectId":1,
            "score":2
        },
        {
            "subjectId":2,
            "score":1
        },
        {
            "subjectId":3,
            "score":5
        }
    ],
    "comment":"对娃娃的总体评价测试1"
}

### - 请求响应数据格式
{"code":200,"message":"\u767b\u8bb0\u6210\u7ee9\u6210\u529f"}


##  13. 发送通知接口 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/notice
    - 请求类型：POST
    
    - 其他说明：
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>classId</td><td>班级ID</td><td> Y </td><td>可以为空，全选的时候要带上班级ID</td>
</tr>
<tr>
<td>studentIds</td><td>学生的ID</td><td> Y </td><td>部分选择的时候，格式是"1001,1003,1002",使用英文逗号,当classId也有值得时候会以studentIds为主</td>
</tr>
<tr>
<td>content</td><td>通知文字内容</td><td> Y </td><td>当没有下载链接的时候可以为空，也可以两者都有值</td>
</tr>
<tr>
<td>fileUrl</td><td>文件下载链接</td><td> Y </td><td>可以为空</td>
</tr>
</tbody>
</table>


### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/notice

### - 参数格式
{
    "classId":12626,
    "content":"下学期开学须知",
    "imgUrls":"/files/images/upload/14709771925805.png,/files/images/upload/14709771925803.png,/files/images/upload/14709771925111.png"
}
### 或者：
{
    "studentIds":"1001,1002,1003",
    "content":"下学期开学须知",
    "imgUrls":"/files/images/upload/14709771925805.png,/files/images/upload/14709771925803.png,/files/images/upload/14709771925111.png"
}

### - 请求响应数据格式
{"code":200,"message":"\u901a\u77e5\u6210\u529f"}


##  14. 布置作业接口 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/sendHomeWork
    - 请求类型：POST
    
    - 其他说明：
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>classId</td><td>班级ID</td><td> Y </td><td>可以为空，全选的时候要带上班级ID</td>
</tr>
<tr>
<td>studentIds</td><td>学生的ID</td><td> Y </td><td>部分选择的时候，格式是"1001,1003,1002",使用英文逗号,当classId也有值得时候会以studentIds为主</td>
</tr>
<tr>
<td>title</td><td>作业标题</td><td> Y </td><td>注意可以为空</td>
</tr>
<tr>
<td>content</td><td>作业文字内容</td><td> Y </td><td>当没有下载链接的时候可以为空，也可以两者都有值</td>
</tr>
<tr>
<td>imgUrls</td><td>作业图片链接</td><td> Y </td><td>可以为空</td>
</tr>
</tbody>
</table>


### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/sendHomeWork

### - 参数格式
{
    "classId":12626,
    "title":"作业标题1",
    "content":"作业内容，内容内容内容",
    "imgUrls":"/files/images/upload/14709771925805.png,/files/images/upload/14709771925803.png,/files/images/upload/14709771925111.png"
}

### 或者：
{
    "studentIds":"1001,1002,1003",
    "title":"作业标题2",
    "content":"作业内容，内容内容内容2222",
    "imgUrls":"/files/images/upload/14709771925805.png,/files/images/upload/14709771925803.png,/files/images/upload/14709771925111.png"
}
###以上imgUrls参数，每个图片用英文逗号隔开，如果只有一张图，后面就不要跟上逗号

### - 请求响应数据格式
{"code":200,"message":"\u5e03\u7f6e\u4f5c\u4e1a\u6210\u529f"}


##  15. 上传图片接口 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/uploadPic
    - 请求类型：POST
    
    - 其他说明：
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>pic1</td><td>图片文件file1</td><td> N </td><td>至少第一张不能为空</td>
</tr>
<tr>
<td>pic2</td><td>图片文件file2</td><td> Y </td><td>可以为空</td>
</tr>
<tr>
<td>pic3</td><td>图片文件file3</td><td> Y </td><td>可以为空</td>
</tr>
<tr>
<td>pic4</td><td>图片文件file4</td><td> Y </td><td>可以为空</td>
</tr>
<tr>
<td>pic5</td><td>图片文件file5</td><td> Y </td><td>可以为空</td>
</tr>
<tr>
<td>pic6</td><td>图片文件file6</td><td> Y </td><td>可以为空</td>
</tr>

</tbody>
</table>
###可以再往后pic7、pic8...

### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/uploadPic

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u4e0a\u4f203\u5f20\u56fe\u7247,\u5931\u8d250\u5f20","imgPaths":["\/files\/images\/upload\/14709843528499.png","\/files\/images\/upload\/14709843528966.png","\/files\/images\/upload\/14709843529008.png"]}


##  16. 获取成绩接口 ###
    - URL： http://www.safphone.com:8806/teacherapi/examin/scores
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    examinId=1006&classId=601806&page=1&pageSize=5&keyword=小明
#### -keyword可以为空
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
    http://www.safphone.com:8806/teacherapi/examin/scores?examinId=1006&classId=601806&page=1&pageSize=5&keyword=小明

### - 请求响应数据格式
{"code":200,"message":"\u83b7\u53d6\u6210\u7ee9\u5217\u8868\u6210\u529f","list":[{"studentId":"602025","studentNumber":null,"examinId":1006,"score":"20","avatar":null,"phone":"18323414793","classId":"601806","imei":"863879020004357","realName":null},{"studentId":"602025","studentNumber":null,"examinId":1006,"score":"99","avatar":null,"phone":"18323414793","classId":"601806","imei":"863879020004357","realName":null},{"studentId":"602023","studentNumber":null,"examinId":1006,"score":null,"avatar":null,"phone":"18323414793","classId":"601806","imei":"863879020001411","realName":null},{"studentId":"602019","studentNumber":null,"examinId":1006,"score":null,"avatar":null,"phone":"18323414793","classId":"601806","imei":"863879020002674","realName":null},{"studentId":"602027","studentNumber":null,"examinId":1006,"score":null,"avatar":null,"phone":"18323414793","classId":"601806","imei":"863879020002187","realName":null},{"studentId":"602021","studentNumber":null,"examinId":1006,"score":null,"avatar":null,"phone":"18323414793","classId":"601806","imei":"863879020002658","realName":null}]}

##  17. 发送短信验证码接口 ###
    - URL： http://www.safphone.com:8806/teacherapi/teacher/sendVerifyCode
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    phone=15023171479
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
    http://www.safphone.com:8806/teacherapi/teacher/sendVerifyCode?phone=15023171479

### - 请求响应数据格式
{"code":200,"message":"\u53d1\u9001\u6210\u529f"}


##  18. 修改密码 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/editPassword
    
    - 请求类型：POST
    
    - 其他说明：
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>用户手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>code</td><td>收到的短信验证码</td><td> N </td><td></td>
</tr>
<td>newPassword</td><td>新的密码</td><td> N </td><td></td>
</tr>
</tr>
<td>repeatNewPassword</td><td>重复新的密码</td><td> N </td><td></td>
</tr>
</tbody>
</table>


### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/editPassword

### - 参数格式
{
    "phone":"15023171479",
    "code":"4003",
    "newPassword":"111111",
    "repeatNewPassword":"111111"
}

### - 请求响应数据格式
{"code":200,"message":"\u5bc6\u7801\u4fee\u6539\u6210\u529f"}


##  19. 获取考评接口 ###
    - URL： http://www.safphone.com:8806/teacherapi/teacher/getEvaluation
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    studentId=602027
<table>
<thead>
<th>参数 </th><th> 参数名称</th>
</thead>
<tbody>
<tr>
<td>studentId</td><td> 学生ID</td>
</tr>
</tbody>
</table>

### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/getEvaluation?studentId=602027

### - 请求响应数据格式
{"code":200,"message":"\u83b7\u53d6\u8003\u8bc4\u6210\u529f","subjects":[{"id":"1042","subjectId":"3","subjectName":"\u624d\u827a","score":"5"},{"id":"1040","subjectId":"1","subjectName":"\u601d\u60f3\u54c1\u5fb7","score":"2"},{"id":"1041","subjectId":"2","subjectName":"\u4f53\u80b2\u8bfe\u5916","score":"1"}],"comment":"\u5bf9\u5a03\u5a03\u7684\u603b\u4f53\u8bc4\u4ef7\u6d4b\u8bd51"}

### - 如果之前没有评论，则返回：
{"code":200,"message":"\u8bf7\u7ed9\u5b66\u751f\u505a\u8003\u8bc4","subjects":[{"subjectId":"1","name":"\u601d\u60f3\u54c1\u5fb7","score":null},{"subjectId":"2","name":"\u4f53\u80b2\u8bfe\u5916","score":null},{"subjectId":"3","name":"\u624d\u827a","score":null}],"comment":null}

##  20. 获取进校离校时间接口 ###
    - URL： http://www.safphone.com:8806/teacherapi/student/enterAndLeave
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    imei=3049270406&date=2016-07-13


### - URL样例
    http://www.safphone.com:8806/teacherapi/student/enterAndLeave?imei=3049270406&date=2016-07-13

### - 请求响应数据格式
{"code":200,"message":"\u83b7\u53d6\u5230\u6821\u548c\u79bb\u6821\u65f6\u95f4\u6210\u529f","enterTime":"2016-07-13 09:36:19","leaveTime":"2016-07-13 17:59:45"}
### - 补充说明：如果enterTime和leaveTime为null 说明没有记录。

##  21. 注册家长到环信(只给祖兵使用) ###
    - URL：http://127.0.0.1:8806/teacherapi/parent/registerToEase
    
    - 请求类型：POST
    
    - 其他说明：
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>phone</td><td>家长手机号</td><td> N </td><td></td>
</tr>
<tr>
<td>password</td><td>密码</td><td> N </td><td></td>
</tr>
<td>nickName</td><td>家长的称呼</td><td> Y </td><td>可以为空</td>
</tr>
</tbody>
</table>


### - URL样例
    http://127.0.0.1:8806/teacherapi/parent/registerToEase

### - 参数格式
{
    "phone":"18888118888",
    "password":"123456",
    "nickName":"李明"
}

### - 请求响应数据格式
{"code":200,"message":"\u6ce8\u518c\u5230\u73af\u4fe1\u6210\u529f"}

##  22. 获取教师资料接口 ###
    - URL： http://www.safphone.com:8806/teacherapi/teacher/profile
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式


### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/profile

### - 请求响应数据格式
{"code":200,"message":"\u83b7\u53d6\u6559\u5e08\u8d44\u6599\u6210\u529f","profile":{"teacherId":"1101","realName":"\u8096\u78ca\u6d4b\u8bd51","phone":"13684087366","sex":"1","subject":"\u8bed\u6587","schoolId":"1002","schoolName":"\u5929\u53f0\u5c97\u5c0f\u5b66\u96c5\u5c45\u4e50\u5206\u6821","avatar":"http:\/\/www.safphone.com:8806\/files\/images\/upload\/14730659905541.png"}}
#### - sex字段，1表示男，2表示女，null表示未知，环信账号就是手机号phone


##  23. 获取家长列表接口(用于家长列表打电话等功能界面上)###
    - URL： http://www.safphone.com:8806/teacherapi/teacher/getParents
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    page=1&pageSize=10&classId=1001
#### - 注意：classId可以为空，为空的时候获取到教师所在班级的家长
### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/getParents?page=1&pageSize=10&classId=1001

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u83b7\u53d6\u597d\u53cb","list":[{"phone":"13008319217","realName":null,"realPhone":"13008319217"}]}
#### - realPhone是家长的号码也是家长的环信账号，phone用于打电话,注意realName会显示XXX家长


##  24. 教师登陆状态下修改密码 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/updatePassword
    
    - 请求类型：POST
    
    - 其他说明：
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>oldPassword</td><td>旧密码</td><td> N </td><td></td>
</tr>
<tr>
</tr>
<td>newPassword</td><td>新的密码</td><td> N </td><td></td>
</tr>
<tr>
<td>repeatNewPassword</td><td>重复新的密码</td><td> N </td><td></td>
</tr>
</tbody>
</table>


### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/updatePassword

### - 参数格式
{
    "oldPassword":"123456",
    "newPassword":"111111",
    "repeatNewPassword":"111111"
}

### - 请求响应数据格式
{"code":200,"message":"\u5bc6\u7801\u4fee\u6539\u6210\u529f"}


##  25. 上传头像图片接口 ###
    - URL：http://www.safphone.com:8806/teacherapi/teacher/uploadAvatar
    - 请求类型：POST
    
    - 其他说明：
### - 请求参数
<table>
<thead>
<th>参数 </th><th> 参数名称</th><th> 允许为空</th><th> 参数说明</th>
</thead>
<tbody>
<tr>
<td>avatar</td><td>图片文件</td><td> N </td><td></td>
</tr>

</tbody>
</table>

### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/uploadAvatar

### - 请求响应数据格式
<pre>
    <code>
{"code":200,"message":"\u6210\u529f\u4e0a\u4f20","avatarPath":"http:\/\/www.safphone.com:8806\/files\/images\/upload\/14730659905541.png"}
    </code>
</pre>

##  26. Android版本接口 ###
    - URL： http://www.safphone.com:8806/teacherapi/version/current
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式


### - URL样例
    http://www.safphone.com:8806/teacherapi/version/current

### - 请求响应数据格式
<pre>
    <code>
{
    "code":200,
    "message":"\u83b7\u53d6\u7248\u672c\u6210\u529f",
    "downloadUrl":"http:\/\/www.safphone.com:8806\/download\/3.apk",
    "releaseNoteUrl":"http:\/\/127.0.0.1:1026\/teacherapi\/version\/content",
    "version":3
}
    </code>
</pre>
##  28. 获取好友列表接口###
    - URL： http://www.safphone.com:8806/teacherapi/teacher/getFriends
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    page=1&pageSize=10

### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/getFriends?page=1&pageSize=10

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u83b7\u53d6\u597d\u53cb","list":[{"realName":"\u5468\u6770\u4f26","phone":"18081889988"}]}
#### - phone是好友的号码也是好友的环信账号


##  29. 获取教师发过的通知列表接口###
    - URL： http://www.safphone.com:8806/teacherapi/teacher/notices
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    page=1&pageSize=10&classId=1001
#### - classId可以为空

### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/notices?page=1&pageSize=10&classId=1001

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u901a\u77e5\u5217\u8868","list":[{"id":"1671","content":null,"images":["http:\/\/www.safphone.com:8806\/files\/images\/upload\/14725265354047.jpg"],"sendTime":""},{"id":"1670","content":null,"images":["http:\/\/www.safphone.com:8806\/files\/images\/upload\/14725265134828.jpg"],"sendTime":""},{"id":"1666","content":null,"images":["http:\/\/www.safphone.com:8806\/files\/images\/upload\/14725259310141.jpg"],"sendTime":""},{"id":"1663","content":"\u4f60\u597d","images":[],"sendTime":""},{"id":"1661","content":null,"images":["http:\/\/www.safphone.com:8806\/files\/images\/upload\/14725244959516.jpg"],"sendTime":""},{"id":"1660","content":"\u4f60\u554a\u6211","images":["http:\/\/www.safphone.com:8806\/files\/images\/upload\/14725244580922.png"],"sendTime":""}]}
#### - 注意这里sendTime暂时为空，后面来调

##  30. 获取教师布置过的作业列表接口###
    - URL： http://www.safphone.com:8806/teacherapi/teacher/homeworks
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    page=1&pageSize=10&classId=1001
#### - classId可以为空

### - URL样例
    http://www.safphone.com:8806/teacherapi/teacher/homeworks?page=1&pageSize=10&classId=1001

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u4f5c\u4e1a\u5217\u8868","list":[{"id":"1720","title":null,"content":"Hlokhhhbvnn","images":["http:\/\/www.safphone.com:8806\/files\/images\/upload\/14744268537295.png","http:\/\/www.safphone.com:8806\/files\/images\/upload\/14744268537295.png"],"sendTime":""},{"id":"1700","title":null,"content":"\u5bb6\u5ead\u4f5c\u4e1a","images":[],"sendTime":""},{"id":"1600","title":null,"content":"Gig","images":[],"sendTime":""},{"id":"1540","title":null,"content":null,"images":["http:\/\/www.safphone.com:8806\/files\/images\/upload\/14727112103781.jpg"],"sendTime":""},{"id":"1480","title":null,"content":"\u4f60\u770b\u770b","images":[],"sendTime":""}]}
#### - 注意这里sendTime暂时为空，后面来调


##  31. 获取家长好友接口（祖兵使用）###
    - URL： http://www.safphone.com:8806/teacherapi/parent/getFriends
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    phone=13637795254&page=1&pageSize=20

### - URL样例
    http://www.safphone.com:8806/teacherapi/parent/getFriends?phone=13637795254&page=1&pageSize=20

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u83b7\u53d6\u597d\u53cb","list":[{"teacherId":"1380","phone":"18166465622","name":"\u77f3\u5e06","sex":"1","avatar":null,"subject":"\u5386\u53f2"}]}

##  32. 获取班级考勤信息列表接口###
    - URL： http://www.safphone.com:8806/teacherapi/checkin/day
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    ?date=2016-08-01&classId=1001
#### class_id可以为空，当为空的时候获取到该教师所有班级的考勤情况
### - URL样例
    http://www.safphone.com:8806/teacherapi/checkin/day?date=2016-08-01&classId=1001

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u83b7\u53d6\u73ed\u7ea7\u8fdf\u5230\u65e9\u9000\u7edf\u8ba1\u4fe1\u606f\u5217\u8868","list":[{"classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","date":"2016-10-13","totalCount":"21","lateCount":2,"earlyCount":1,"noRecord":19,"virtalCount":0}]}
#### - virtalCount是虚拟imei的数量

##  33. 获取班级学生卡列表接口###
    - URL： http://www.safphone.com:8806/teacherapi/checkin/studentCards
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    ?classId=1320&page=1&pageSize=3
### - URL样例
    http://www.safphone.com:8806/teacherapi/checkin/studentCards?classId=1320&page=1&pageSize=3

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u83b7\u53d6\u73ed\u7ea7\u5b66\u751f\u5361\u5217\u8868","list":[{"studentId":"160000702","imei":"666666666666684","realName":"9","classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","studentNumber":"26","avatar":""},{"studentId":"160000701","imei":"666666666666683","realName":"8","classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","studentNumber":"25","avatar":""},{"studentId":"160000681","imei":"666666666666677","realName":"9","classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","studentNumber":"19","avatar":""},{"studentId":"160000680","imei":"666666666666676","realName":"8","classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","studentNumber":"18","avatar":""},{"studentId":"160000674","imei":"666666666666669","realName":"2","classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","studentNumber":"12","avatar":""},{"studentId":"160000673","imei":"666666666666668","realName":"1","classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","studentNumber":"11","avatar":""},{"studentId":"160000667","imei":"666666666666662","realName":"2","classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","studentNumber":"12","avatar":""},{"studentId":"160000666","imei":"666666666666661","realName":"1","classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","studentNumber":"11","avatar":""},{"studentId":"160000264","imei":"869884020021965","realName":"\u5434\u73ca\u96e8\u59d1","classId":"1320","className":"\u4e00\u5e74\u7ea7\u4e8c\u73ed","studentNumber":"0000000000567","avatar":"http:\/\/www.safphone.com:8081\/photo\/20160926141538604.jpg"}]}

##  34. 获取学生某天进校离校时间接口###
    - URL： http://www.safphone.com:8806/teacherapi/checkin/info
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    ?imei=1110992171&date=2016-9-29
### - URL样例
    http://www.safphone.com:8806/teacherapi/checkin/info?imei=1110992171&date=2016-9-29

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u83b7\u53d6\u5b66\u751f\u8fdb\u6821\u79bb\u6821\u65f6\u95f4","logs":[{"checkType":"1","checkTime":"2016-10-18 10:38:13"},{"checkType":"1","checkTime":"2016-10-18 14:15:50"},{"checkType":"1","checkTime":"2016-10-18 16:42:15"},{"checkType":"0","checkTime":"2016-10-18 16:42:55"},{"checkType":"1","checkTime":"2016-10-18 16:45:17"},{"checkType":"0","checkTime":"2016-10-18 16:46:49"}]}

##  35. 获取学生某时间段进校离校时间接口###

    - URL： http://www.safphone.com:8806/teacherapi/checkin/infoList
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    ?imei=1110992171&startDate=2016-9-23&endDate=2016-9-29
### - URL样例
    http://www.safphone.com:8806/teacherapi/checkin/infoList?imei=1110992171&startDate=2016-9-23&endDate=2016-9-29

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u83b7\u53d6\u5b66\u751f\u8fdb\u6821\u79bb\u6821\u65f6\u95f4\u5217\u8868","list":[{"date":"2016-10-15","logs":[]},{"date":"2016-10-16","logs":[]},{"date":"2016-10-17","logs":[]},{"date":"2016-10-18","logs":[{"checkType":"1","checkTime":"2016-10-18 10:38:13"},{"checkType":"1","checkTime":"2016-10-18 14:15:50"},{"checkType":"1","checkTime":"2016-10-18 16:42:15"},{"checkType":"0","checkTime":"2016-10-18 16:42:55"},{"checkType":"1","checkTime":"2016-10-18 16:45:17"},{"checkType":"0","checkTime":"2016-10-18 16:46:49"}]}]}

##  36. 获取学生某一天的考勤记录###

    - URL： http://www.safphone.com:8806/teacherapi/checkin/logs
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    ?imei=869884020022222&date=2016-10-18
### - URL样例
    http://www.safphone.com:8806/teacherapi/checkin/logs?imei=869884020022222&date=2016-10-18

### - 请求响应数据格式
{"code":200,"message":"\u6210\u529f\u83b7\u53d6\u8bb0\u5f55","list":[{"checkType":"1","checkTime":"2016-10-18 10:38:13"},{"checkType":"1","checkTime":"2016-10-18 14:15:50"},{"checkType":"1","checkTime":"2016-10-18 16:42:15"},{"checkType":"0","checkTime":"2016-10-18 16:42:55"},{"checkType":"1","checkTime":"2016-10-18 16:45:17"},{"checkType":"0","checkTime":"2016-10-18 16:46:49"}]}


##  37. 家长成为教师好友接口(祖兵本地调用)###

    - URL： http://www.safphone.com:8806/teacherapi/parent/tobeTeacherFriend
    
    - 请求类型：GET
    
    - 其他说明：
    
### - 参数格式
    ?parentId=1150
### - URL样例
    http://www.safphone.com:8806/teacherapi/parent/tobeTeacherFriend?parentId=1150

### - 请求响应数据格式
{"code":200,"message":"成功添加15个好友,如果是0或者成功好友数不对,说明班级可能没有老师或者远程添加环信好友出错,已记录日志"}

#### -该接口调用后要等后台处理一会儿才会有新的好友