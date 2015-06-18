## Quickforms App ##
The Quickforms App is a web application (henceforth known as the "app") that is built with quickforms controls, which are comprised of the forms (HTML and JavaScript code), and developed by the app developer (i.e. you). It could call the Quickforms Service, which is running in the same web server, to get and process data from database to display on quickforms controls. Also it gathers information from quickforms controls and input to database through Quickforms Service. 
It lives on your computer during development and can be deployed to the server when ready to be launched.

## Quickforms Service ##
The Quickforms Service is a web application that runs on a web server to provide basic service for Quickforms Apps. The service it provides include getting data, for quickform controls, from the database and storing information, from quickforms controls, to the database. The Quickforms App connects to the Quickforms Service via HTTP using the Quickforms JavaScript library.

## Quickforms DAO ##
The Quickforms DAO (Data Access Object) is a predefined Java program that consists several rigid methods for Quickfroms Service to access the database, each of which provide a unique view on the data or metadata within. The DAO service is a refinement or specialization of the DAO pattern with a special restricted set of interface calls (available by REST) that provide just the specific functionality will be needed by the Quickforms Service.

## Quickforms Database ##
The Quickforms Database is the data source for each Quickforms App. This is a standardized systematic star schema database with structured naming conventions and table relationships that is designed to optimize reporting functionality and flexibility.


To develop apps, you will need the following tools (all available from the [Software Sources](SoftwareSources
) page)

  * **uOttawa VPN:** Client software to allow your laptop to connect to the University network. Not needed if you are working from a lab computer. Only needed if you are using your personal laptop.
  * **Notepad++:** An advanced text editor that allows you to edit the HTML, JS (Javascipt) and CSS (Cascading Style Sheets) for your app.
  * **Java JRE:** The runtime environment for Java applications. You need this for Apache Tomcat (below) which is a Java application.
  * **Apache Tomcat:** The "web container" in which your app will live and allows the app to communicate with the Quickforms Server.
  * **SQL Server Management Studio:** A nice graphical user interface (GUI) application that allows you to connect to the database (that your app is reading from and writing to) and see the data.
  * **QFDao.jar:** An open source middleware, Quickforms Service-REST, simplifies the task of building such mobile apps and data marts in an integrated fashion.
  * **quickforms.war:** The quickforms JS library packaged as an archive. You need this to develop your app.
  * **sampleapp.zip:** A simple quickforms app in a zip file that we will use to illustrate concepts and play around with.

## Tutorials ##

The following tutorials explain how to setup all of the above on your computer:

> _Notes:_

> 1. _You will need admin access on your computer to properly install the tools._

> 1. _You may download all the software from their respective websites. However, the tutorials assume that you have downloaded the tools from the link provided above._

  * [uOttawa VPN setup tutorial](tutorial_uovpn)
  * [Notepad++ setup tutorial](tutorial_notepad)
  * [Java JRE setup tutorial](tutorial_jre)
  * [Tomcat setup tutorial](tutorial_tomcat)
  * [SQL Server Management Studio setup tutorial](tutorial_SQLstudio)
  * [QFDao Setup](tutorial_QFDao)
  * [Deploying quickforms.war tutorial](tutorial_quickformswar)
  * [Deploying sampleapp tutorial](tutorial_sampleapp)

## W3C Schools Tutorials ##

Quickforms applications are built using Hypertext Markup Language (HTML), Javascript (JS) and Cascading Style Sheets (CSS). The following are links to W3C Schools tutorials on these technologies.

  * HTML: [http://www.w3schools.com/html/](http://www.w3schools.com/html/)
  * Javascript: [http://www.w3schools.com/js/](http://www.w3schools.com/js/)
  * CSS: [http://www.w3schools.com/css/](http://www.w3schools.com/css/)

Continuing parts of this course assume basic knowledge of these technologies. For beginners, it is HIGHLY RECOMMENDED to go through the above tutorials to gain a basic understanding.