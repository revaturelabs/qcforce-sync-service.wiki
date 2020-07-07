# What is left to be done?

## 1. Replacing Google Forms with an Angular web application for the QC Surveys
**Problem**: Currently, the Sync Service must filter Google Sheets survey data in order to send data that can be adequately analyzed by the Survey Service. This is due to the fact that every time an associate submits a survey, the data gets populated into a google sheet in such a way that the google sheet contains duplicate columns and different survey versions change the order of the columns that represent the questions being answered. This requires the Sync Service to do extra work with respect to data cleaning when this shouldn't be the Sync Service's job.

**Possible Solutions**: Creating an Angular application that represents a form will allow the Sync Service to retrieve structured data that does not need to be cleaned before sending it to the messaging queue. 

## 2. Removing the need to schedule syncs and constantly monitor whether or not survey data is up to date 
**Problem**: The Sync Service must constantly monitor and trigger the syncing process in order to ensure that the data being sent is up to date. This should be an automatic process that doesn't need a scheduler. When an associate submits a survey, that survey data should automatically be sync. 

**Possible Solution**: Call the synchronization process present in the Sync Service on a survey submittal from an Angular web application. 

## 3. Removing/separating the .p12 Google credentials file from the Sync Service application
**Problem**: Currently, the .p12 Google credentials file can be found within the application. This is a security issue. However, currently, in order to read the .p12 file, the file must be in the application.

**Possible Solutions**: One solution would be to try to use other Google API key alternatives - especially if a GSuite account is provided given one can use a private Google API key. Another possible solution (although one needs to research more into this), if a GSuite account is provided, one can even execute a Google Script from the Sync Service Application that retrieves Google spreadsheet information directly. 

## 4. Removing the hard-coded google service account URL (CLIENT_ID), google service account scopes URL's (SCOPES), Google spreadsheet ID (SPREAD_SHEET_ID), and .p12 Google credentials file name from the SheetsServiceConfig class
**Problem**: Currently, there is hard-coded information for configuring/connecting to the Google Sheets API in the SheetsServiceConfig class.

**Possible Solution**: Adding these values as environment variables in an application.yml file.

## 5. Removing the hard-coded queue names, exchange names and routing key names from the RabbitMQConfig class
**Problem**: Currently, the queues, exchanges, and routing keys have their names hard-coded.

**Possible Solution**: Adding these values as environment variables in an application.yml file.

## 6. Adding clusters of messaging queues
**Problem**: Currently, there only exist two messages queues: one publishing to Survey Service and another publishing to the training service. Hence, if these messaging queues go down, then there will be no stable way of transferring data to the two services and there will be no way of displaying new information on the web application.

**Possible Solution**: Adding a cluster of messaging queues for the Survey Service and another cluster for the Training Service would tremendously reduce the probability of the web application no longer becoming useful. 