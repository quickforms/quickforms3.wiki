# Organization of Source Control Folder #

When you push an app your created into source control, the folder name should be the name of the app.

Inside your main app folder you should have:

- `js` folder with all your JavaScript code (except the code related to Team Members)
- `users` folder containing:
    - `js` folder with all your JavaScript code relating to Team Members)
    - html code relating to the Team Members page (index, nav, form, etc.)
- `db_script` folder to store script(s) that generate the database for your app
- any html code files for your app
- `css` folder if needed for defining the styles for your app
- `reports` folder ***if*** your app requires extensive reports and you want to organize them separately, containing:
    - `js` folder with the JavaScript code for formatting reports (ex. config.js, ageGenderTable.js, summaryReport.js)
    - html code for your reports pages

