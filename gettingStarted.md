## What do you need to develop an app? ##

**Note**: If you want to take the quickforms course, these are the best instructions but If you are a developer who wants to set up their machine so they can work completely standalone, this would require you to install and manage sql server on your own please click [Advanced Getting Started] (AdvancedGettingStarted) for further instructions. 
 
### Tools ###
To develop apps, you will need the following tools. Click on their name to open the setup instructions page for that tool. Scroll down for the download links for these tools.
) page)

  * [**uOttawa VPN:**](https://github.com/uoForms/quickforms3/wiki/uOttawa%20VPN%20Setup) Client software to allow your laptop to connect to the University network. Not needed if you are working from a lab computer. Only needed if you are using your personal laptop.
  * [**Notepad++:**](https://github.com/uoForms/quickforms3/wiki/Notepad%20Setup) An advanced text editor that allows you to edit the HTML, JS (Javascipt) and CSS (Cascading Style Sheets) for your app.
  * [**Java JRE:**](https://github.com/uoForms/quickforms3/wiki/Java%20JRE%20Setup) The runtime environment for Java applications. You need this for Apache Tomcat (below) which is a Java application.   
  * [**Apache Tomcat:**](https://github.com/uoForms/quickforms3/wiki/Tomcat%20Setup) The "web container" in which your app will live and allows the app to communicate with the Quickforms Server.
  * [**QFDao.jar:**](https://github.com/uoForms/quickforms3/wiki/QFDao%20Tutorial) An open source middleware, Quickforms Service-REST, simplifies the task of building such mobile apps and data marts in an integrated fashion.
  * [**quickforms.war:**](https://github.com/uoForms/quickforms3/wiki/Deploying%20quickformswar) The Quickforms Service web application packaged as an archive. You need this to provide basic service for the Quickforms App you developed.
  * [**sampleapp.zip:**](https://github.com/uoForms/quickforms3/wiki/Deploying%20sampleapp%20zip) A simple Quickforms App in a zip file that we will use to illustrate concepts and play around with.

You can also download SQL Server if you want to view and edit the data in the database that your apps connect to. However you do not need to download SQL server to get the sample app up and running, since there is already a database on the server, and you do not need to create one.
  * [**SQL Server Management Studio:**](https://github.com/uoForms/quickforms3/wiki/SQL%20Server%20Management%20Studio%20Setup) A nice graphical user interface (GUI) application that allows you to connect to the database (that your app is reading from and writing to) and see the data.


### Download Links ###

> _IMPORTANT NOTE: The following links are accessible only if you are connected to the University network, i.e. from a lab computer or from your personal laptop using the uOttawa VPN. If you are working on your laptop, and do not have the VPN client set up already, then you will need to download the appropriate client below from a lab computer and copy the setup file to your laptop using a CD or a USB flash drive. The files are also small enough to e-mail it to yourself as an attachment. Alternatively, you may get the VPN client from the uOttawa Support Site  [here](http://www.uottawa.ca/support)_

Needed to get sample app up and running:
  * [uOttawa VPN Client (32-bit)](http://oslerbpm.site.uottawa.ca/vpnclient32_5007.zip)
  * [uOttawa VPN Client (64-bit)](http://oslerbpm.site.uottawa.ca/vpnclient64_5007.zip)
  * [Notepad++](http://oslerbpm.site.uottawa.ca/npp.6.6.6.zip)
  * [Java JRE 7u60 (32-bit)](http://oslerbpm.site.uottawa.ca/jre-7u60-windows-i586.zip)
  * [Java JRE 7u60 (64-bit)](http://oslerbpm.site.uottawa.ca/jre-7u60-windows-x64.zip)
  * [Apache Tomcat 8.0.8](http://oslerbpm.site.uottawa.ca/tomcat-8.0.8.zip)
  * [quickforms.war](http://quickforms3.googlecode.com/svn/BUILDS-Prod/latest/quickforms.war)
  * [sampleapp.zip](http://oslerbpm.site.uottawa.ca/sampleapp.zip) _Updated: Saturday, 06/09/2014_

Needed to create new apps from scratch (that is creating the database as well):
  * [SQL Server 2008 R2 Management Studio Express (32-bit)]
(http://download.microsoft.com/download/0/4/B/04BE03CD-EAF3-4797-9D8D-2E08E316C998/SQLEXPRWT_x64_ENU.exe)
  * [SQL Server 2008 R2 Management Studio Express (64-bit)](http://download.microsoft.com/download/0/4/B/04BE03CD-EAF3-4797-9D8D-2E08E316C998/SQLEXPRWT_x86_ENU.exe)
  * [SQL Server 2008 RS Standard](https://e5.onthehub.com/WebStore/ProductSearchOfferingList.aspx?srch=SQL+Server+2008+R2+Standard&ws=f911074f-b08b-e011-969d-0030487d8897&vsro=8) A more powerful version of SQL Server. It is free for students in Engineering at uOttawa. Use your SITE login to sign in and download.



 
### Skills ###
Quickforms applications are built using Hypertext Markup Language (HTML), Javascript (JS) and Cascading Style Sheets (CSS). The following are links to W3C Schools tutorials on these technologies.

  * [HTML](http://www.w3schools.com/html/)
  * [Javascript](http://www.w3schools.com/js/)
  * [CSS](http://www.w3schools.com/css/)
  * [SQL](http://www.w3schools.com/sql/)

Continuing parts of this course assume basic knowledge of these technologies. For beginners, it is HIGHLY RECOMMENDED to go through the above tutorials to gain a basic understanding.

#### [Link](https://github.com/uoForms/quickforms3/wiki/Get%20Started) to tutorial for making sample app yourself