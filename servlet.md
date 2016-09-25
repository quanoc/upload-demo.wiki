文件路径：

//1. 类路径

```java
FileOperateUtil.FILEDIR = request.getSession().getServletContext()
.getRealPath("/") + "file/";
```
//2. tomcat路径

```java
System.getProperty("user.dir").replace("bin", "file") + "Upload" ;
```