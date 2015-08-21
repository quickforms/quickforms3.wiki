Note: Not sure about the placement of this page in Advanced section.

# <u> Program Requirements</u> #

#### For Quickforms App Development ####
  * Compatible databases : [MySql Community Edition](http://dev.mysql.com/downloads/mysql/), [SQL Server Express](http://www.microsoft.com/en-ca/download/details.aspx?id=29062), [SQL Server 2008 R2 Standard (more powerful)](https://e5.onthehub.com/WebStore/ProductSearchOfferingList.aspx?srch=SQL+Server+2008+R2+Standard&ws=f911074f-b08b-e011-969d-0030487d8897&vsro=8)
  * Java JRE 7 [java](http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html)
  * Application Server : [Tomcat8](http://tomcat.apache.org/download-80.cgi)
  * Quickforms war file : [quickforms](https://code.google.com/p/quickforms3/source/browse/BUILDS-Prod/latest/quickforms.war) (_This must go in the tomcat "webapps" folder_)
  * QFDao jar file : [qfdao](https://github.com/uoForms/quickforms3/blob/master/BUILDS-Prod/latest/qfdao-1.09.jar) (_This must go int the tomcat "lib" folder_)
  * Better text editor (Recommended) : [Notepad++](http://notepad-plus-plus.org/)

#### For Quickforms API Development ####
  * J2EE IDE : [Netbeans](https://netbeans.org/downloads/start.html?platform=windows&lang=en&option=javaee)
  * SVN Version Control : [Tortoise SVN](http://tortoisesvn.net/downloads.html), [Rapid SVN](http://rapidsvn.tigris.org/)

# <u> Setup</u> #

### Setting up for App Development ###
  1. Set up SQL Server (See [SQLSetup](SQLSetup) page, or [MySql Setup](SQLSetup#Setup_MySql))
  1. Configure JDBC Connection to database
    1. Navigate a file explorer to (tomcat directory)/conf
    1. Edit context.xml in a text editor (This file may be read only, may have to run text editor as administrator)
    1. Paste the following code under the `<context>` tag

 For Microsoft SQL Server: 

```XML
<Resource driverClassName="com.microsoft.sqlserver.jdbc.SQLServerDriver" maxActive="15" maxIdle="5" 
maxWait="5000" name="jdbc/appname" password="examplePassword" type="javax.sql.DataSource" 
url="jdbc:sqlserver://localhost:1433;autoReconnect=true" username="exampleUsername"/> 
```

 For MySql:

```XML
<Resource driverClassName="com.mysql.jdbc.Driver" maxActive="15"  maxIdle="5" 
maxWait="5000" name="jdbc/appname" password="examplePassword"  type="javax.sql.DataSource" 
url="jdbc:mysql://localhost:3306/appname? useOldAliasMetadataBehavior=true" username="exampleUsername"/> 
```
  1. Edit the `appName` tag to the title of your application (database name) Eg. name="jdbc/rpp"
  1. Edit the username and password to match the created username and password during database setup
  1. Start the tomcat server.
    * If using the Tomcat msi windows installer, simply double click on Tomcat8.exe in the tomcat8.0/bin folder
    * If using the Tomcat zip folder, set your JAVA\_HOME and CATALINA\_HOME environment variables ([Instructions](http://stackoverflow.com/questions/14579661/how-to-set-catalina-home-variable-in-windows-7)), and then run startup.bat in tomcat8.0/bin
  1. Copy and paste quickforms.war in the webapps folder of tomcat. “Apache Software Foundation\Tomcat 8.0\webapps”
  1. Your local machine will be up and running at http://localhost:8080/
  1. Verify that the datasource connection is valid by navigating to http://localhost:8080/quickforms (wait up to 20 seconds for error message)

### Setting up Quickforms API Development ###
  1. Make a folder on your machine where you will store all of the quickforms API files
  1. Right click on the folder and click on “SVN checkout”
  1. It will ask for URL of the repository. Paste the following : https://github.com/uoForms/quickforms3
  1. Enter the URL and click OK. Files will be downloaded.
  1. You can click SVN update to get latest version of files.
  1. Open Netbeans and click open project. Point it to the quickforms API svn folder.
  1. When changes are made, click the build button. Navigate to the API folder/dist/ and copy quickforms.war
  1. Paste this new file in tomcat8.0/webapps/ and wait for 30 seconds for tomcat to update