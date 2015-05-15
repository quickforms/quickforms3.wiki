# Quickforms Environment #

## Server ##
The Quickforms Server has Quickforms REST service that reads the values (for dropdown lists and reports) from the database and saves information (entered into forms) to the database. The client (i.e. the quickforms app) connects to the server via HTTP using the Quickforms JS library.

## Client ##

The client is the Quickforms app (henceforth known as the "app") that comprises of the forms (HTML and JS code) developed by the app developer (i.e. you). It lives on your computer during development and can be deployed to the server when ready to be launched.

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