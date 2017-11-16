# Getting Started on Windows

## 1. Install Prerequisite for MySQL

Find the “Visual C++ Redistributable Packages for Visual Studio 2013” from [here](https://www.microsoft.com/en-us/download/details.aspx?id=40784). Click "Download", choose “vcredist_x86.exe”, hit “Next” then complete the prompts to install.

## 2. Install MySQL Server & MySQL Workbench

Download and run the MySQL installer from [here](https://dev.mysql.com/downloads/windows/installer/5.7.html). 

Choose "Custom".

Add "MySQL Server 5.7.20 - X64" and "MySQL Workbench 6.3.9 - X64" from "Available Products" to "Products/Features To Be Installed:".

Click "Next" and then "Execute".

Use the default settings for "Type and Networking".

For "Accounts and Roles" set the root password to "MySQL" and add a user account with "Username" of "pi" and "Password" of "brewery".

Use the default settings for "Windows Service".

Use the default settings for "Plugins and Extensions".

Finally, press "Execute".

## 3. Configure MySQL Database Permissions

Open MySQL Workbench.

Select "Users and Privileges", then "pi" under "User Accounts", then the "Schema Privileges" tab and finally the "Add Entry..." button.

Click on the "Selected schema:" radio button and make sure "brewerypi" is selected.