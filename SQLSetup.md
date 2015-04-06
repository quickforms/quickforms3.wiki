# Steps #
### Add a new user ###
  1. Open SQL Server Management Studio. Use standard login
  1. Under security, right click the Logins folder. Click "New Login.."
  1. Type in a login name
  1. Click "SQL Server authentication"
  1. Type password and confirm password
  1. Uncheck enforce password policy
  1. Click OK
<img src='https://quickforms3.googlecode.com/svn/images/dbCreateUser.png' width='400'></img>
### Allow for remote connection ###
  1. Right click on the current database connection (Eg. "(local) (SQL Server 11.0.2100")
  1. Click properties
  1. Click Security on the "Select a page" menu
  1. Click SQL Server and Windows Authentication mode
<img src='https://quickforms3.googlecode.com/svn/images/dbAllowRemote.png' width='400'></img>
  * Restart the database
    1. Open the start menu and type "run". Click on the first program that is displayed
    1. Type SQLServerManager11.msc and press enter (or in the start menu type SQL Server Configuration Manager)
    1. Click "SQL Server Services"
    1. Right click SQL Server (SERVICENAME)
    1. Click restart
<img src='https://quickforms3.googlecode.com/svn/images/dbRestartService.png' width='550'></img>
  * Verify Connection
    1. Open an new instance of SQL Server Management Studio
    1. Click the drop down next to Authentication, select Sql Server Authentication
    1. Type in the username and password you used in the previous steps
  * Initial Setup is Complete!
  * If problems persist, change the tcp/ip to a static port mode
    1. Open SQL Server Configuration Manager
    1. Click on SQL Server Network Configuration
    1. Click on Protocols for SQLSERVER
    1. Ensure TCP/IP is Enabled
    1. Double click TCP/IP
    1. Click on the IP Addresses tab
    1. Scroll to the bottom, and under IPALL set TCP Dynamic Ports to empty, and TCP Port to 1433
    1. Restart SQL Server again
  * Continue with setup [here](DownloadingAndInstalling#Setting_up_for_App_Development.md)

# Setup `MySql` #
### Create User ###
  1. Open a `MySql` SQL editor (either through the workbench or in the terminal)
  1. Create a user on localhost
> > `  CREATE USER 'userName'@'localhost' IDENTIFIED BY 'mypass';  `
  1. Grand all access to this user
> > `  GRANT ALL PRIVILEGES ON * . * TO 'userName'@'localhost';  `
  1. If making the server public, repeat the steps above for '%' instead of 'localhost'
  1. Verify the connection by testing the login in the terminal (Or continue [here](DownloadingAndInstalling#Setting_up_for_App_Development.md) if using windows)
> > ` mysql -u userName -p `
  1. If using Linux, `MySql` must be started in case insensitive mode. See [here](http://enricogi.blogspot.ca/2008/05/mysql-case-sensitive-in-linux.html) for instructions.