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