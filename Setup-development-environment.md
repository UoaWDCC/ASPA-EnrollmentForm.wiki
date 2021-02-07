To setup the development environment, you need the following files, and these can all be found in the Google Drive folder for the ASPA project.


### Environment Setup

#### CodeIgniter initiation

There will be a file named `sample_database.php` in the `application/config` folder. Make a copy of this file and rename to `database.php`. Inside the file, configure `username` and `password` fields (line `79` and `80`) to be `root` and `root` (or equivalent for your local PHP environment.

### Security Keys

#### Google authentication credentials

* `credentials.json`
This can be found in the ASPA project folder inside Google Drive.


### ASPA Development "Database"

To maintain compatibility with ASPA's current membership spreadsheet (and simplify development), we use Google Sheets as a data store and control panel.

#### Membership Spreadsheet

* `Membership Spread` 
this document lists out all the registered members in the ASPA database (either those who signed up with ASPA). The members who have paid their ASPA membership fee will be highlighted in green, and only those members highlighted in green are able to proceed to registering/paying for an ASPA event.

#### Event Registration Sheet

* `Event Registration Sheet`
this document lists out controls for the current event displayed on the website on the `CurrentEventDetails` sheet. Each new event will be created as a separate sheet with the sheet name set in the spreadsheet. Read the descriptions of the different values/controls to find out what they do.