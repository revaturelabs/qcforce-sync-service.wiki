# How does one start up the Sync Service?

## Enabling Permissions for Google Sheets
1. Create a Gmail account that can be used for creating a Google service account.
2. [Click on this link](https://console.cloud.google.com/getting-started) and login to the Gmail account that you decided to use.
3. Create a project and make sure the Gmail account that was created is classified as an owner of the project.

4. Click on **IAM & Admin** and create a Google service account
4. [Click on **APIs & Services** and click on **Library**](https://console.cloud.google.com/apis/library)
5. [Search for Google Sheets API and click on **enable**](https://console.cloud.google.com/apis/library/sheets.googleapis.com?q=Sheets&id=739c20c5-5641-41e8-a938-e55ddc082ad1).
6. In **APIs & Services** click on **Credentials** that can be found within the sidebar. 
7. Add the Google service account that was made and create credentials for this account. In the first sprint, we used a .p12 file Google credentials file.
8. Add the .p12 file to the following file classpath: **src/main/resources**
9. Share the Google spreadsheet with the Google service account and give it editor permissions.
