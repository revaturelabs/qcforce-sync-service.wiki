# What is left to be done?

## 1. Replacing Google Forms with an Angular web application for the QC Surveys
**Problem**: Currently, the Sync Service must filter Google Sheets survey data in order to send data that can be adequately analyzed by the Survey Service. This is due to the fact that every time an associate submits a survey, the data gets populated into a google sheet in such a way that the google sheet contains duplicate columns and different survey versions change the order of the columns that represent the questions being answered. This requires the Sync Service to do extra work with respect to data cleaning when this shouldn't be the Sync Service's job.

**Possible Solutions**: Creating an Angular application that represents a form will allow the Sync Service to retrieve structured data that does not need to be cleaned before sending it to the messaging queue. 

## 2. Removing the need to schedule syncs and constantly monitor whether or not survey data is up to date 
**Problem**: The Sync Service must constantly monitor and trigger the syncing process in order to ensure that the data being sent is up to date. This should be an automatic process that doesn't need a scheduler. When an associate submits a survey, that survey data should automatically be sync. 

**Possible Solution**: Call the synchronization process present in the Sync Service on a survey submittal from an Angular web application. 




 