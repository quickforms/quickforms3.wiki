## **How to Create a Login Form for your App** ##

[Back to table of Contents](QF)

This tutorial will teach you how to create a Login for your sample application. The Login screen will look like this:

> ![](https://github.com/uoForms/quickforms3/wiki/images/sampleAppLogin.JPG)


1. Inside your _**js**_ folder create a new **_auth.js_** file needed for login. This file is used to authenticate the user during the application login.

The auth.js file looks like this:

```javascript

define(['helper/helper','dom/form/text'],
function (){
	
	var loginPage = "/"+quickforms.app+"/index.html"
	var username = getCookie('username'),
		userId = getCookie('userid');
	if(isNull(username) 
		&& window.location.pathname.indexOf( loginPage) < 0
		&& !quickforms.offline)
	{
		window.location = quickforms.loginLocation;
	}
	else
	{
		var header = $('div[data-role="header"]'),
			logoutDiv = $('<div class="ui-btn-right" data-role="controlgroup" data-type="horizontal" ></div>'),
			logoutButton = $('<a href="#"  data-role="button" data-theme="c" onclick="quickforms.logout()" style="position:relative;top:-5px">Logout</a>'),
			reportButton = $('<a href="mailto:'+quickforms.qfEmail+'" data-role="button" data-rel="dialog" data-theme="c" style="position:relative;top:-5px">Report a Problem</a>'),
			topRightContainer = $('<div data-role="controlgroup" data-type="horizontal" ></div>');
		topRightContainer.append(reportButton);
		topRightContainer.append(logoutButton);
		header.children().first().append(' - '+username);
		header.append (logoutDiv);
		logoutDiv.append(topRightContainer);
		header.trigger('create');
		quickforms.form.domParsers.push(function(formObj){
				
                var addedBy = $('input[name="addedBy"]');
				if(addedBy.length<=0)
					addedBy = $('<input type="hidden" name="addedBy" value="'+username+'" />');
                //$('form').append(addedBy);
                var texObj = new quickforms.TextElement(addedBy,formObj);
				texObj.summary = function(){
					return '';
				};
				texObj.parseDom(formObj);
           });
		
		
	}
	quickforms.logout = function()
	{
		setCookie('username','',1);
		window.location = quickforms.loginLocation;
	}
});
```

2. Create a new **index.html** file in your application folder in Tomcat webapp directory. Example: C:\Program Files\Apache Software Foundation\Tomcat 8.0\webapps\\_**Application\_name**_\\_**index.html**_.  This file is your login page file and will be the first page to be displayed when you run your application. It includes fields such as username, password and login button.

The index.html file looks like this:
```HTML
<meta http-equiv="X-UA-Compatible" content="IE=Edge">
<html class = "ui-mobile-rendering">
<head>
	<meta name="viewport" content="width=device-width, initial-scale=1">	
	<link rel="stylesheet" href="/quickforms/css/quickforms/quickforms.css" />
	<script src = "/quickforms/js/require.min.js" ></script>
</head>
<body>
<div data-role="page" id="loadQuickformsTemplate">
	<script type="text/javascript">
	require(['/quickforms/js/quickforms.js'],function(){
			quickforms.registerReadyFunction(function()
			{
				require(['dom/login'],// This is the only module needed
					function(){
						quickforms.setupLogin();
					});
			});
		});
	</script>
	
	<div class ="container">	
			
			<p id="app" style="font-size:x-large">Login </p>
			<hr />
			<p id="versioning" style="color:gray"></p>
            <form id="loginfrm">
				<table border = "0" cellpadding="2"><tr>
                <td><label for="username">Username:</label></td>
                <td><input type="text" name="username" id="username" value=""  /></td>
				</tr><tr>
                <td><label for="password">Password:</label></td>
                <td><input type="password" name="password" id="password" value="" /></td>
				</tr><tr><td></td>
				<td><input id="rememberMe" type="checkbox" name="rememberMe" />
				<label for="rememberMe">Remember me next time.</label></td></tr>
				<tr><td></td>
                <td><input type="button" onclick = "quickforms.currentLogin.logIn()" value="Log In" href="forms.html"/></td>
				</tr></table>
            </form>	
			<hr />
			<a href ="mailto:quickforms@gmail.com?Subject=Password%20reset">Forgot your password?</a>
	</div>
	<div align="center">
	Copyright &copy; 2014 Quickforms
	</div>
	

</div>
</body>
</html>
```



> <tt>Make sure to have a link to the main page of your application in the in index.html file (href="forms.html"), as shown in the line below (Already added)</tt>

```HTML
    <td><input type="button" onclick = "quickforms.currentLogin.logIn()" value="Log In" href="forms.html"/></td>
```

3. After you have completed the above steps you need to create a folder called **users** to add team members functionality to your application. Create this folder inside **sample** folder.

4. Inside **users** folder create a new **js** folder.

5. Inside **js** folder create the following files:

  * **config.js**

Example:C:\Program Files\Apache Software Foundation\Tomcat 8.0\webapps\sample\users\js\\_**config.js**_

The config.js file looks like this:
```javascript
define(function(){ 
	var config = {};
	config.app = 'sample'; 
	config.loginLocation = '../index.html';
	config.extraScripts=['../js/auth.js'];
	config.dataTransferType = "text";
	return config;
});
```

  * **teamMember.js**

Example: C:\Program Files\Apache Software Foundation\Tomcat 8.0\webapps\sample\users\js\\_**teamMember.js**_

The teamMember.js file looks like this:

```javascript
define(['dom/form/form', 'server/getFactData'],function(){
	window.verification=function(button){
		if ($("#user_pass_confirm").val() != $("#password").val()) {
			var message = "Check your password, please!";
			quickforms.toast(message);
		} else {
			
			var username = $('#userName').val();
			quickforms.getFactData({queryName:'checkUsername',
									params: 'userName='+username,
									callback:function(data){
										if (!isJSONString(data)) {
											quickforms.putFact(button,'index.html');
										} else {
											var message = "This username already exist!";
											quickforms.toast(message);
										}
									}
			});
			
		}
	}
});
```

6. Now go back to **users** folder and create the following files:

  * **index.html** file.  Please note that this is a new index.html file inside users folder which verifies that if, and only if, admin is logged into your application then only he/she can create a new team member.

Example: C:\Program Files\Apache Software Foundation\Tomcat 8.0\webapps\sample\users\\_**index.html**_

The index.html file looks like this:

```HTML

<meta http-equiv="X-UA-Compatible" content="IE=Edge">
<html class = "ui-mobile-rendering">
<head>
	<meta name="viewport" content="width=device-width, initial-scale=1">	
	<link rel="stylesheet" href="../../quickforms/css/quickforms/quickforms.css" />
	<script src = "../../quickforms/js/require.min.js" ></script>
</head>
<body>
<div data-role="page" id="loadQuickformsTemplate">
	<script type="text/javascript">
	require(['../../quickforms/js/quickforms.js'],function(){
            quickforms.registerReadyFunction(function()
            {
                require(['dom/tableControl','dom/navControl'],
                        function(){
 			    quickforms.loadNav('nav.html','navDiv');
                            quickforms.loadTable(//appName*, queryName, parameterList*, callback*
                                    {
                                    queryName:'getTeamMembers',
                                    parameterList:'',
                                    callback:function(){
                                         
		                        var userRole = getCookie('userRole');
		                        if(userRole == 'Administrator')
		                        {
		                                $('form').children('a').attr("onclick","window.location='teamMember.html'");
		                                $('form').children('a').find('span span[class="ui-btn-text"]').html("Create Team Member");
		                        }
					else
					{
						$('#mainData').undelegate('tbody tr','click');
					}                                       
                                    }});

                    });
            });
        });
	</script>
	<div data-role="header">
	   <h1>Student Registration Team Members</h1>
	</div>
	<div id="navDiv"></div>
	<div data-role="content">
		
		<form id="tableTemplate">
			<h1>Team Members</h1>
			<a onclick="window.location='teamMember.html?id='+getCookie('userid')"
                           rel="external" data-theme="b" data-icon="plus" data-role="button">Edit Account</a>

			<table id ="mainData"></table>
			
			<a onclick="window.location='teamMember.html?id='+getCookie('userid')"
                           rel="external" data-theme="b" data-icon="plus" data-role="button">Edit Account</a>
		</form>
	</div>
		
	<div data-role="footer">
	   <h4></h4>
	</div>

</div><!-- /page -->

</body>
</html>
```

  * **nav.html** file. This file is used to define navigation tab actions. Example: When you click on Students you will proceed to forms.html page.

The nav.html file looks like this:

```HTML
<div data-role="navbar">
	<ul>
            <li qf-users = 'Administrator'><a href="../forms.html" rel="external">Students</a></li>
                <li qf-users = 'Administrator'><a href="../reports.html" rel="external">Report</a></li>
			<li qf-users = 'Administrator'><a href="index.html" rel="external">Team Members</a></li>
	</ul>
</div><!-- /navbar -->
```

**NOTE** - In the above nav.html, we have added _qf-user_ as **Administrator**. This is what admin will see when logs in to the application. The admin will see 3 tabs
> |Students|Reports|Team Members|
|:-------|:------|:-----------|


  * **teamMember.html** file in **users** folder. This is the form the admin will see when creating a new user for the application.
> > Example: C:\Program Files\Apache Software Foundation\Tomcat  8.0\webapps\sample\users\teamMember.html

The teamMember.html file  looks like this:

```HTML
<meta http-equiv="X-UA-Compatible" content="IE=Edge">
<html class = "ui-mobile-rendering">
<head>
	<meta name="viewport" content="width=device-width, initial-scale=1">	
	<link rel="stylesheet" href="../../quickforms/css/quickforms/quickforms.css" />
	<script src = "../../quickforms/js/require.min.js" ></script>
</head>
<body>
<div data-role="page" id="loadQuickformsTemplate">
	<script type="text/javascript">
		require(['../../quickforms/js/quickforms.js'],function(){
				quickforms.registerReadyFunction(function()
				{
					require(['dom/form/text','dom/form/select','dom/form/design', 'js/teamMember'],
						function(){
							quickforms.parseForm({formId:"mainForm",fact:"teamMembers"});
						});
				});
			});
	</script>
        
	<div data-role="header">
		<h1 id="header">Student Registration Team Member</h1>
	</div><!-- /header -->

	<div data-role="content" data-inset="true">
	
	
        <!-- FORM START -->
        <form id ="mainForm" >
            
            <div class="buttons delete design">
				<a onclick="window.history.back()" rel="external" data-role="button" data-inline="true" data-icon="back">Back</a>
				<a href="#" rel="external" onClick="passwordVerification(this)" data-role="button" data-inline="true" data-theme="b" data-icon="check">Submit</a>
            </div>
			<br/>
            
            <label for="firstName" class ="ui-input-text">First Name:</label>
            <input type="text" id ="firstName" name ="firstName" />
            
            <label for="lastName" class ="ui-input-text">Last Name:</label>
            <input id ="lastName" name ="lastName" type ="text"/>
            
            <label for="userName" class ="ui-input-text">User Name:</label>
            <input id ="userName" name ="userName" type ="text"/>
            
            <label for="email" class ="ui-input-text">Email:</label>
            <input name="email" id="email" type="text" >
            
            <label for="password" class ="ui-input-text">Password:</label>
            <input id ="password" name ="password" type ="password"/>
            
            <label for="user_pass_confirm" class ="ui-input-text">Confirm Password:</label>
            <input id ="user_pass_confirm" name ="password" type ="password"/>
            
			<label for="userRole" >Role:</label>
            <select id ="userRole" name ="userRole" ><option></option></select>
			
            <br/>
           
		    <div class="buttons delete design">
            <a onclick="window.history.back()" rel="external" data-role="button" data-inline="true" data-icon="back">Back</a>
            <a href="#" rel="external" onClick="verification(this)" data-role="button" data-inline="true" data-theme="b" data-icon="check">Submit</a>
			</div>
        </form>
        <!-- FORM END -->
    
    
	</div>	
		
	<div data-role="footer">
	   <h4></h4>
	</div>

</div><!-- /page -->

</body>
</html>
```

  * Now test your Login Page: localhost:8080/sample/

  * Once you are authenticated into the app, the app will take you to the landing page you mention in your Application\_name\index.html file, in this case the landing page is forms.html. We will create this page in the next tutorial [Create a Basic Quickforms App](QF3HelloWorld).