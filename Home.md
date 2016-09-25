Welcome to the uploadDemo wiki!

这是一个SpringMvc注解实现的文件上传下载的小Demo。

其中记录一些学习过程以及遇到的问题总结。

### 问题记录
#### 1. 上传文件：中文文件名乱码问题。使用以下方式解决：
```java
String fileName = new String(multipartFile.getOriginalFilename()
.getBytes("ISO-8859-1"), "UTF-8");
```
> 还不确定multipartFile获取到的文件名为什么是ISO编码的？

#### 2. 返回前端的json中文乱码问题：解决方式如下：
```java
@RequestMapping(value={"/",""}, method=RequestMethod.POST,
 produces = {"application/json;charset=UTF-8"})
```
使用了@ResponseBody向前端返回json时，中文出现乱码，添加produces = {"application/json;charset=UTF-8"}解决乱码问题。

#### 3. 日志配置：
tomcat的web项目日志，tomcat默认加载自己的log配置文件。所以暂时确定使用apache.commons.logging.Log作为日志输出。

> 目前日志框架有：util.log/apache.commons.logging/log4j等

#### 4. EL表达式显示问题
项目中使用了EL显示文件列表，但是开始表达式没有显示出后台的数据。后来上网查询，发现问题：
```jsp
<%@ page isELIgnored="false" %><%--关闭EL的忽略解析--%>
```
[EL不正常显示](http://johntostring.github.io/p/2015/02/09/model-value-is-not-displayed-in-jsp-via-el.html)