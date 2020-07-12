# How does one start up the Sync Service?

## Enabling Permissions for Google Sheets
* **NOTE**: Some of these steps do not need to be done is the exact order that is presented below.
1. Create a Gmail account that can be used for creating a Google service account.
2. [Click on this link that leads to the **Google Cloud Platform** page](https://console.cloud.google.com/getting-started) and login to the Gmail account that you decided to use.
3. [Create a project and make sure the Gmail account that was created is classified as an owner of the project](https://user-images.githubusercontent.com/56474640/86691780-24882f00-bfd7-11ea-8f26-6d9da7709e7a.png)
4. [Click on **IAM & Admin** and create a Google service account. Here is a link so that one can see where to look.](https://user-images.githubusercontent.com/56474640/86694628-c9a40700-bfd9-11ea-88ed-c13b912ca7aa.png)
4. [Click on **APIs & Services** and click on **Library**](https://console.cloud.google.com/apis/library)
5. [Search for Google Sheets API and click on **enable**](https://console.cloud.google.com/apis/library/sheets.googleapis.com?q=Sheets&id=739c20c5-5641-41e8-a938-e55ddc082ad1). 
     * [Click this link to see what the page should look like.](https://user-images.githubusercontent.com/56474640/86692007-5f8a6280-bfd7-11ea-90e1-5fd668d87cf7.png)
6. [Click on **IAM & Admin** and give the Google service account permissions.](https://user-images.githubusercontent.com/56474640/86692331-ac6e3900-bfd7-11ea-8857-3a6896fd82ba.png)
6. In **APIs & Services** click on **Credentials** that can be found within the sidebar. 
7. [Add the Google service account that was made and create credentials for this account. In the first sprint, we used a .p12 Google credentials file.](https://user-images.githubusercontent.com/56474640/86691494-dc690c80-bfd6-11ea-869e-bef48a62352d.png)
8. Add the downloaded .p12 file to the following classpath: **src/main/resources**
9. Share the Google spreadsheet with the Google service account and give it editor permissions.
