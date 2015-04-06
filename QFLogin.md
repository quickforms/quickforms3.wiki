# Login/Team Members #

## Introduction ##

The login page is the first page of most of the Quickforms apps. It is used to verify the account username and password and grant access to different functions of the app depending on the user profile.

The sample app developed for this course uses a login page which looks like this:

![http://imgur.com/u27dku3.png](http://imgur.com/u27dku3.png)

Once logged into the app, 'Team Members' tab (third tab in the navigation panel) is used to add/edit users to the application. Depending on login user role, i.e administrator or user, a user will have different privilegies to add/modify user's accounts. When you are logged as an Administrator you can add/edit user accounts. When you log into the app as user you will be able to edit your own account information. The following pictures show different views according to user role for sample application.

| **Administrator** | **User**|
|:------------------|:--------|
| ![https://quickforms3.googlecode.com/svn/images/Login%20Admin%20View.png](https://quickforms3.googlecode.com/svn/images/Login%20Admin%20View.png) | ![https://quickforms3.googlecode.com/svn/images/Team%20Members%20User%20View.png](https://quickforms3.googlecode.com/svn/images/Team%20Members%20User%20View.png) |

The buttons Create Team Member, Edit Account will allow you to add/edit a user and looks like this when clicked:

![http://imgur.com/8Gzmf1p.png](http://imgur.com/8Gzmf1p.png)

This is a simple form which is used to add accounts with the details: First Name, Last Name, Password, Email and Role. The main feature of this form is the user 'Role' which is of two types: User and Administrator. The access rights of both vary. The administrator is allowed to view all the user data of the application, whereas the users are only allowed to view and edit data which is particular to their login.

So, by creating a login, you should be able to see a login page and also add features to your team members tab.

### Backend ###

In order to create a login page, we need the following files:

  * JS files - auth.js
  * HTML files - index.html

Also, for the Team members tab we need to create a separate folder under the main folder called users. This folder contains a separate section of JS files and html files as follows:

  * JS files - config.js, teammember.js
  * HTML files - index.html, nav.html, teamMember.html

## Tutorials ##

To learn more about how to create a login for the application go through the below listed tutorial:

  * [Create a Login for your App](QF3Login.md)
  * [Create a Basic Quikforms App](QF3HelloWorld.md)

