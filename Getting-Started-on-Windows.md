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

## 3. Install Visual Studio Code

### 3.1 Configure Prerequisite

Open a "Windows PowerShell" using "Run as administrator" and run the following command:

PS C:\WINDOWS\system32>Set-ExecutionPolicy RemoteSigned

This will allow you to run scripts in PowerShell.

### 3.2 Add MySQL bin Directory to User Path Environment Variable

Type "Edit environment variables for your account" in the Windows search bar.

Click "Broswe..." and find the bin directory for MySQL which should be located at "C:\Program Files\MySQL\MySQL Server 5.7\bin".

Click "OK" twice.

### 3.3 Install Visual Studio Code

Download and install Visual Studio Code [here](https://code.visualstudio.com/download) using the defaults.

## 4. Configure MySQL Database Permissions

Open MySQL Workbench.

Select "Users and Privileges", then "pi" under "User Accounts", then the "Schema Privileges" tab and finally the "Add Entry..." button.

Click on the "Selected schema:" radio button and make sure "brewerypi" is selected.