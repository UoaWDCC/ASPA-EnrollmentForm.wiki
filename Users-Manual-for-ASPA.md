# Users Manual
## Data Storage - Spreadsheets

To maintain compatibility with ASPA's current membership spreadsheet (and simplify development), we use Google Sheets as a data store and control panel.

#### Membership Spreadsheet

* `Membership Spread` this document lists out all the registered members in the ASPA database (either those who signed up with ASPA). 
* This `Membership Spread` needs to be shared with the email address `wdcc-aspa@aspa-270401.iam.gserviceaccount.com` for the system to gain access to it.
* This spreadsheet should strictly follow that members who have paid their ASPA membership fee will be highlighted in green, and **only** those members that are highlighted are able to proceed to registering/paying for an ASPA event. The system currently checks for any highlighting, so other highlighted colors counts as paid members too.

#### Event Registration Sheet

* `Event Registration Sheet`
this document lists out controls for the current event displayed on the website on the `CurrentEventDetails` sheet. Each new event will be created as a separate sheet with the sheet name set in the spreadsheet. Read the descriptions of the different values/controls to find out what they do.