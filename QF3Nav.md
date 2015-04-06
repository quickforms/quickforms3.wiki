## How to Add Navigation Options to your App ##

[Back to table of Contents](sidebar.md)

This tutorial will teach you how to create a navigation bar for your application. The navigation bar will look like this:

![https://quickforms3.googlecode.com/svn/images/Navigation_Bar%20TIFF.png](https://quickforms3.googlecode.com/svn/images/Navigation_Bar%20TIFF.png)

In order to add navigation to the sample application, we need to create a new **nav.html** file inside sample folder.

EXAMPLE:C:\Program Files\Apache Software Foundation\Tomcat 8.0\webapps\**_sample\nav.html_**

The sample application nav.html looks like this:
```
<div data-role="navbar">
	<ul>
            <li  qf-users = 'Administrator'><a href="forms.html" rel="external">Students</a></li>
            <li  qf-users = 'Administrator'><a href="reports.html" rel="external" >Reports</a></li>
	    <li  qf-users = 'Administrator'><a href="users/index.html" rel="external">Team Members</a>  </li>        
	</ul>
</div><!-- /navbar -->
```

**NOTE** - In the above nav.html, we have added _qf-user_ as **Administrator**. This is what admin will see when logs in to the application. The admin will see 3 tabs
> |Students|Reports|Team Members|
|:-------|:------|:-----------|

This navigation file is used for the application. Also, we have different navigation html files defining the various linked pages respectively.

For example, under the users folder, we have previously created another nav.html (tutorial Create a Login/Team members for your App, step 7) which looks like this:
```
<div data-role="navbar">
	<ul>
            <li  qf-users = 'Administrator'><a href="../forms.html" rel="external">Students</a></li>
            <li  qf-users = 'Administrator'><a href="../reports.html" rel="external">Report</a></li>
	    <li  qf-users = 'Administrator'><a href="index.html" rel="external">Team Members</a></li>
	</ul>
</div><!-- /navbar -->
```
**NOTE** - In the above nav.html, we have added _qf-user_ as **Administrator**. This is what admin will see when he logs into the application. The admin will see 3 tabs
> |Students|Reports|Team Members|
|:-------|:------|:-----------|
When comparing the above two nav.html files, we see that links to the tabs are different and hence we can add them according to what page we want them to navigate to.

  * Now you can test your application.

  * In our next tutorial [Create a Form](QF3PlainForm.md), a student registration form will be created. This form will be accessed when you click on **New Registration form** button.