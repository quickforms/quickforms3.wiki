**Accessing the source Code**

 Below link shows the latest configurable files
  https://github.com/uoForms/quickforms3/commit/b1e347ad44df50ff29a5f3958deac3e361ce46d8

**How to Edit the Email Notification**

1. An XML file called "Pregapp.xml" has been created on the server "137.122.93.142" , with the location "C:\TaskScripts\Settings"

<img width="986" alt="1st" src="https://cloud.githubusercontent.com/assets/15662347/16573589/affd7970-4243-11e6-8b97-8685cd5e4982.png">


2. The email body is fully HTML so changes can be done directly when needed.
  Two placeholders @@WeekNumber of the week number and @@Subscriber for the name of the subscriber has been added.
  Note that the subscriber name is Hardcoded as “Subscriber” since we don’t have subscriber user table.

<img width="1396" alt="2nd" src="https://cloud.githubusercontent.com/assets/15662347/16573595/c0b958e2-4243-11e6-86f9-e0b1b39bcf08.png">


