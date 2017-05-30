  * Download the sampleapp.zip file from [Software Sources](https://github.com/uoForms/quickforms3/wiki/Software-Sources) and save it to your computer
  * Extract the zip file.

  * Copy the "sample" folder to the tomcat webapps folder as shown below

![https://github.com/uoForms/quickforms3/wiki/images/sampleapp1.png](https://github.com/uoForms/quickforms3/wiki/images/sampleapp1.png)

  * For the sample application to work on your localhost you need to create a resource for your application:
    1. Go to the conf folder inside your tomcat directory, i.e. _C:\Program Files\Apache Software Foundation\Tomcat 8.0\conf_, and edit context.xml file using your Notepad++ editor.
    1. Add this piece of code inside the \<Context> tag 

```xml
<Resource driverClassName="com.microsoft.sqlserver.jdbc.SQLServerDriver"  maxActive="15" maxIdle="5" 
maxWait="5000" name="jdbc/sample" password="segcourse" type="javax.sql.DataSource" 
url="jdbc:sqlserver://137.122.93.142:1433;autoReconnect=true" username="segcourse" />
```

  * The above piece of code represents the name of the database you wish to connect your application to, the username and password to connect to it and the url which defines the IP you would like to connect to.

  * Using a browser, navigate to [http://localhost:8080/sample](http://localhost:8080/sample) to verify it is working. You should see the login page of the sample app as shown below

![https://github.com/uoForms/quickforms3/wiki/images/sampleapp2.png](https://github.com/uoForms/quickforms3/wiki/images/sampleapp2.png)