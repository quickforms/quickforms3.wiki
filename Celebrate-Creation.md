**Migrating Celebrate Creation to the Production Server**

Below are the changes to be made when migrating from Test to Production 



* **Program**

  * Webapps path on Quickforms3 server: **C:\Users\Public\Documents\Tomcat7\webapps**

  * Copy folder pregapp

  * Connect to Quickforms server

  * Destination folder: **C:\Program Files\Apache Software Foundation\Tomcat 8.0\webapps**

  * Paste pregapp folder from Quickforms3 to Quickforms

* **Database**

o   Create a new database called pregapp in Quickforms with all the data copied from Quickforms3

o   Make sure username and password is correct in **conf/context file** under Tomcat folder

 * **Email Notification**

o   Replace all the “quickforms3” with “quickforms” in Java code in pregappSME module (get the latest code from GitHub)

 * **Dashboard(Klipfolio)**

o   REST API: no change needed as the program is totally migrated.

o   Klipfolio data source: change the URL from “**quickforms3**” to “**quickforms**”