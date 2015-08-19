# Overview #

This page shows how to create your own database for an app rather than using an existing one. We are going to use the hospital health app you created in the basic tutorial and create our own hospital database for it.

To follow the steps, you must have already:
* done all the setup tutorials
* installed SQL server and created a local database and account
* completed the [HealthApp project in the Basic Tutorial](https://github.com/uoForms/quickforms3/wiki/Project)
* know basic SQL

# Getting Started #

Read the [Database Naming Conventions](https://github.com/uoForms/quickforms3/wiki/dbConventions) to look at a sample database schema and to read all the rules for how the tables and columns in the database should be named and organized. **You should definitely read that page, don't just keep reading here**

### Summary of Database Organization ###

We use a star schema for our databases. We have FACT tables which store the actual information. Each form in your app corresponds to a FACT table which stores the values for all the fields each time you submit. There are also LKUP tables which store the options in a drop-down selection control.

# (A) Creating a database from a script #

1. Open Microsoft SQL Server Management Studio and connect to your ***local** server (no seriously don't connect to the quickforms server).
2. On the right-hand side you should see the Object Explorer. Right click on the Folder titled Database and chose New Database. In the dialog that opens type the name of the new database which in this case is 'hospital'.
3. Download and open this file: **sample.sql**. That is the sql script for creating all the tables for the sample app database. We will later change these tables for our needs. 
4. The first line of the script should be ` USE [sample] `. Change this to ` USE [hospital] `. If you create more databases, change it to the name of the database you created.
5. Execute the script.

The script will add all the tables and data into the hospital database.

# (B) Renaming the tables/columns

You'll need to rename and alter tables below.

When I say 'Rename' a table:
 - Right-click on the table name in the Object Explorer and choose Rename.

When I say 'Alter' a table:
 - Right-click on the table name in the Object Explorer and choose Design

When I say 'Save' a table:
 - Make sure you are on the correct window and CTRL-S or File->Save.

## FACT_referrals ##

If you remember, the hospital app had one form called the "Patient Info Form" which recorded referrals for patients. So we need a FACT table in our database that stores the fields from the form. Instead of creating a completely new table, we can just rename the already existing 'FACT_Registration' table. 

Rename 'FACT_Registration' to  **'FACT_referrals'**.

Alter the 'FACT_referrals' table. Rename the column 'RegisterationKey' to 'referralsKey'. This column is the primary key for the table, and it should *always* have the format `[FACT table name without FACT_]Key`

Also remember from the Basic Project, the following fields are needed in the form:

| **Field** | **Type** |**Database Data Types**|
|:----------|:---------|:----------------------|
| PatientName (For Patient Name) | Text| varchar(50)|
| Diagnosis (For Diagnosis)| Select| int|
| Gender (For Gender)| Select | int |
| ReferralDate (For Referral Date)| Date| date |
| RefSector (For Referral Facility)| Select | int |
| Status (For Status: Active, deceased and discharged)| Select| int |
| DeceasedDate (For Deceased Date)| Date| date |
| ER2WeeksPrior(For ER2WeeksPrior- Means was the aptient alloted the Emergency Room 2 weeks Prior to death)| Check box| int |
| Register| Button| NA |
| Back| Button| NA |

Notice that Select fields are stored as int. We need a column in the FACT_referrals that corresponds to each field (except the buttons). 

The FACT_referrals table will already have columns because we copied it from a sample app database. Delete these columns ***except for addedBy***. You can run a SQL query to do this, or you can right-click on the column name in the Object Explorer and chose Delete.

Alter the FACT_referrals table. Add a new column for each field in the table above (except the buttons). Make sure the Data Type for the column is the same as the table above. Also make sure the names of the columns are correct. They should be the same as the table above and the 'name' attribute in your html code.

***Save the FACT_referrals table***

##FACT_teamMembers##

To be continued...

