So you are now at least a semi-guru of Quickforms and you want to deploy your app to one of our servers (most likely the DEV server). Congratulations! You are on the right page. This page will instruct you how to deploy your app while keeping our server, future app developers, server administrators, and also anyone who joins the lab and contributes to this project, sane (and not ridden with anxiousness like I am while writing this.)

# Deploying an App

## Please follow the following steps:

1. Your app is ready to be deployed. Create a zipped folder of it following this convention: appname_yyyy_mm-dd.zip
For example, if your app name is "francine" and today we are the 13th of August 2015, its name would be "francine_2015_08_13.zip"
1. Create a folder in the server builds folder of the server to which you want to deploy. (It is probably quickforms3/BUILDS-Dev/) This folder must be named after your deployment's date and follow this convention: yyyy_mm_dd. For example, if your deployment's date if the 13th of August 2015, it should be named "2015_08_13".
1. Put your zipped app in that folder.
1. Commit your changes.
1. On the server itself, there should be a version controlled folder of quickforms3 on the Desktop. Update it to the latest version.
1. You can now deploy your app directly on the server! Simply unzip what you've zipped during step 1 on the server in the "webapps" folder. If you don't have to modify the "context.xml" you do not need to restart the server (otherwise you do, same if you modify any configuration files on the server).

The reason for keeping a zipped version of every app in the build folder of the server is so that we can restore everything as it was if the server crashed or restore it to a previous version if the newer version contains a critical bug that shouldn't be deployed. This is especially important for our production servers. In addition, we are doing the same for the quickforms deployment (quickforms.war and qfdao.jar.)