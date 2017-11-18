These instructions will get you a Brewery Pi development environment on a computer running Windows 10 64-bit.

# 1. Install Prerequisite for MySQL

Find the “Visual C++ Redistributable Packages for Visual Studio 2013” from [here](https://www.microsoft.com/en-us/download/details.aspx?id=40784). Click "Download", choose “vcredist_x86.exe”, hit “Next” then complete the prompts to install.

# 2. Install MySQL Server & MySQL Workbench

Download and run the MySQL installer from [here](https://dev.mysql.com/downloads/windows/installer/5.7.html). 

Choose "Custom".

Add "MySQL Server 5.7.20 - X64" and "MySQL Workbench 6.3.9 - X64" from "Available Products" to "Products/Features To Be Installed:".

Click "Next" and then "Execute".

Use the default settings for "Type and Networking".

For "Accounts and Roles" set the root password to "MySQL" and add a user account with "Username" of "pi" and "Password" of "brewery".

Use the default settings for "Windows Service".

Use the default settings for "Plugins and Extensions".

Finally, press "Execute".

# 3. Install Git

Download and install Git from [here](https://github.com/git-for-windows/git/releases/download/v2.15.0.windows.1/Git-2.15.0-64-bit.exe) using the defaults for installation.

# 4. Install Python

Download the installer for Python 3.6.3 for x86-64 [here](https://www.python.org/ftp/python/3.6.3/python-3.6.3-amd64-webinstall.exe).

At the setup screen check "Add Python 3.6 to PATH" and then select "Install Now".

## 4.1 Verify Installation

Launch a new "Windows PowerShell" terminal and confirm that you can start Python by typing "python". Type "quit()" to exit Python.

# 5. Install Visual Studio Code

## 5.1 Configure Prerequisite

Open a "Windows PowerShell" using "Run as administrator" and run the following command:

PS C:\WINDOWS\system32>Set-ExecutionPolicy RemoteSigned

This will allow you to run scripts in PowerShell.

## 5.2 Add MySQL bin Directory to User Path Environment Variable

Type "Edit environment variables for your account" in the Windows search bar.

Click "Broswe..." and find the bin directory for MySQL which should be located at "C:\Program Files\MySQL\MySQL Server 5.7\bin".

Click "OK" twice.

## 5.3 Install Visual Studio Code

Download and install Visual Studio Code [here](https://code.visualstudio.com/download) using the defaults.

# 6 Install Virtualenv

Open the integrated terminal in Visual Studio Code (View → Integrated Terminal or Ctrl+~)and enter the following commands:

PS C:\Users\username\Documents>pip install --upgrade pip setuptools

PS C:\Users\username\Documents>pip install virtualenv

# 7. Configure Brewery Pi

## 7.1 Git Brewery Pi

The following commands will place the project in PS C:\Users\username\Documents\brewerypi:

PS C:\Users\username>cd Documents

PS C:\Users\username\Documents>git clone https://github.com/DeschutesBrewery/brewerypi

## 7.2 Create Brewery Pi Database

PS C:\Users\username\Documents>cd brewerypi

PS C:\Users\username\Documents\brewerypi>cmd /c "mysql -u root -p < .\db\brewerypi.sql"

When prompted for a password enter "mysql".

## 7.3 Configure Brewery Pi Database Permissions

Open MySQL Workbench.

Select "Users and Privileges", then "pi" under "User Accounts". Click on the "Schema Privileges" tab and then "Add Entry..." button.

Click on the "Selected schema:" radio button and make sure "brewerypi" is selected and click the "OK" button.

Click the '"Select "All"' button and then press the "Apply" button.

## 7.4 Configure Virtualenv

Make sure you're in the brewerypi folder.

PS C:\Users\username\Documents\brewerypi>virtualenv venv

PS C:\Users\username\Documents\brewerypi>venv\Scripts\activate

PS C:\Users\username\Documents\brewerypi>pip install -r requirements.txt

# 8. Start Brewery Pi

Enter the following commands from a "Windows PowerShell":

PS C:\Users\username>cd Documents\brewerypi

PS C:\Users\username\Documents\brewerypi>python manage.py runserver

Point a web browser at [http://127.0.0.1:5000](http://127.0.0.1:5000).