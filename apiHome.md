# Quickforms API #

## Here are the quickforms.js API Functions ##

  * [quickforms.extendClass(className, extender)](qfFunctions#quickforms.extendClass(className,_extender))
  * [quickforms.hideLoadingGif()](qfFunctions#quickforms.hideLoadingGif())
  * [quickforms.initLoadingGif(maxTime)](qfFunctions#quickforms.initLoadingGif(maxTime))
  * [quickforms.loadCss(url)](qfFunctions#quickforms.loadCss(url))
  * [quickforms.mixin(destinationObject, sourceObject)](qfFunctions#quickforms.mixin(destinationObject,_sourceObject))
  * [quickforms.registerReadyFunction(callback)](qfFunctions#quickforms.registerReadyFunction(callback))
  * [quickforms.toast(message)](qfFunctions#quickforms.toast(message))
  * [quickforms.tryModule(url, callback)](qfFunctions#quickforms.tryModule(url,_callback))
  * [window.alertJSONError(error)](qfFunctions#window.alertJSONError(error))
  * [window.getCookie(cookieName)](qfFunctions#window.getCookie(cookieName))
  * [window.getParameterByName(name)](qfFunctions#window.getParameterByName(name))
  * [window.isJSONString(string)](qfFunctions#window.isJSONString(string))
  * [window.isNull(object)](qfFunctions#window.isNull(object))
  * [window.isNumber(number)](qfFunctions#window.isNumber(number))
  * [window.setCookie(cookieName, value, numDays)](qfFunctions#window.setCookie(cookieName,_value,_numDays))

# Control Modules List #
  * Form Control Modules - these controls allow you to add form elements to your apps to get input from the user
    * [checkbox.js](checkbox)
    * [date.js](date)
    * [dateTime.js](dateTime)
    * [design.js](design)
    * [fillDiv.js](fillDiv)
    * [form.js](form)
    * [range.js](range)
    * [select.js](select)
    * [tabPopup.js](tabPopup)
    * [text.js](text)
    * [upload.js](upload)
  * App Control Modules - these control the app's configuration and actions itself
    * [authenticate.js](authenticate)
    * [config.js](config)
    * [dom.js](dom)
    * [filterControl.js](filterControl)
    * [login.js](login)
    * [navControl.js](navControl)
    * [tableConfig.js](tableConfig)
    * [tableControl.js](tableControl)
  * Report Modules - these allow you to create reports from the data that's been collected
    * [graph.js](graph)
    * [graphConfig.js](graphConfig)
    * [table.js](table)
    * [tableConfigReport.js](tableConfigReport)

# Server Controls #
  * [executeQuery.js](executeQuery)
  * [getFactData.js](getFactData)
  * [getFieldSelection.js](getFieldSelection)
  * [getLookupCsv.js](getLookupCsv)
  * [getMultiData.js](getMultiData)
  * [putFact.js](putFact)
  * [putFile.js](putFile)
  * [putLookup.js](putLookup)
  * [server.js](server)
  * [updateLookup.js](updateLookup)

# Quickforms DAO Reference #
  * [Execute Named Query (update, delete, insert)](daoExecuteQuery)
  * [List Lookup Values for Form Population](daoGetFieldSelection)
  * [List Multi-dimensional Lookup Values by Category](daoGetMultiData)
  * [Insert form entry into fact table](daoPutFact)
  * [Update lookup table from Excel file or Quickforms design control](daoPutLookup)
  * [Return result set from named query](daoGetFactData)