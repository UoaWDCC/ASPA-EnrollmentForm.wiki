This document will list all the tools you need to develop with this project, including collaboration software.

### Git: (For both Windows and Mac)

Download git from https://git-scm.com/downloads

Download git user interface from https://git-fork.com/ (The GUI for Git, if you are professional with Git command or you already have other GUI in your computer you don’t have to download this one)

### Slack:
https://slack.com/intl/en-nz/downloads/mac (Mac)
https://slack.com/intl/en-nz/downloads/windows (Windows)

### Trello:
https://apps.apple.com/app/trello/id1278508951?ls=1&mt=12 (Mac)
https://www.microsoft.com/en-nz/p/trello/9nblggh4xxvw?rtc=1&activetab=pivot:overviewtab (Windows)

### IDE:
(Any of the following or your own code editor)
Visual Studio Code: https://code.visualstudio.com/download
Sublime text: https://www.sublimetext.com/3
IntelliJ: https://www.jetbrains.com/idea/download/#section=windows
Eclipse: https://www.eclipse.org/downloads/

### Environment for PHP:
Download MAMP for Mac: https://www.mamp.info/en/downloads/
Download XAMPP for Windows: https://www.apachefriends.org/download.html
(Move website files into the file called htdoc after installation)

-------------------------------------------

### Project Specific
Database setup for PHP: 
There will be a file called `sampledatabase.php` in the config folder in the git repo, copy all code into a new PHP file, name it `database.php` and config database username & password based on PHPMyAdmin in MAMP/XAMPP.

### Install composer on windows:
If composer is not installed on your machine, then download Composer https://getcomposer.org/download/ click on Windows installer, download Composer-Setup.exe and set it up following the instructions. Keep all default settings when running installer. 
Then go to the terminal and cd to the root level of the project, and run `composer install`. This might take a few mins. Then you will see /vendor/ folder in your project.

### Getting GoogleSheets API credentials.json
https://drive.google.com/file/d/1Jh82a1OYjC5Ot10jVzmByZ3byGlpYBnJ/view?usp=sharing
Download this file from google drive and place it in the root level of the repository (same level as the application, assets, system folders)

