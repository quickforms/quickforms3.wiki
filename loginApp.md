### Add login page to your tabs application ###

  * Create a new index.html file in your application folder
    * View Source    [index.html](https://quickforms3.googlecode.com/svn/QF3%20Apps/palis3/test/index.html)

> <tt>Make sure to add your link main page as mentioned in the line below in index.html(Already added)</tt>

```
    <td><input type="button" onclick = "quickforms.currentLogin.logIn()" value="Log In" href="tabsApp.html"/></td>
```

  * Execute [login script](https://quickforms3.googlecode.com/svn/QF3%20Apps/palis3/test/database&LoginSetup.sql) in SQL Server Management Studio.

  * To create SQL server username and password follow steps
> > ### Add a new user ###
    1. Open SQL Server Management Studio. Use standard login
    1. Under security, right click the Logins folder. Click "New Login.."
    1. Type in a login name
    1. Click "SQL Server authentication"
    1. Type password and confirm password
    1. Uncheck enforce password policy
    1. Click OK
<img src='https://quickforms3.googlecode.com/svn/images/dbCreateUser.png' width='400'></img>
  * Navigate to Tomcat\_directory\conf (EXAMPLE:Tomcat 8.0\conf)and paste the following code in context.xml under the `<context>` tag
```
<Resource driverClassName="com.microsoft.sqlserver.jdbc.SQLServerDriver" maxActive="15" maxIdle="5" 
maxWait="5000" name="jdbc/tabs_tutorial" password="password" type="javax.sql.DataSource" 
url="jdbc:sqlserver://localhost:1433;autoReconnect=true" username="username"/> 
```

  * Test your application connection with the database
    * Enter localhost:8080/quickforms/ in your browser and you should see Connection succeeded as shown below
> > > https://quickforms3.googlecode.com/svn/QF3%20Apps/palis3/Images/DB%20Connection%20Check.JPG


  * Test your tabs\_tutorial application on your browser


> localhost:8080/tabs\_tutorial/
  * Now you should see a Login Page
> https://quickforms3.googlecode.com/svn/QF3%20Apps/palis3/Images/login.JPG
  * Enter login credentials

> Username: admin

> Password: admin

