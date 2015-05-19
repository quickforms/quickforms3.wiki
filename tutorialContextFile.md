Note: Remember to add your application name in place of App Name

```xml
<Resource driverClassName="com.microsoft.sqlserver.jdbc.SQLServerDriver" maxActive="15" maxIdle="5" 
maxWait="5000" name="jdbc/App_Name" password="password" type="javax.sql.DataSource" 
url="jdbc:sqlserver://localhost:1433;autoReconnect=true" username="username"/> 
```