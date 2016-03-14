# OpenMRS Installation Wizard
Follow all the steps exactly as shown in the images to finish the OpenMRS installation.

Whenever asked for username, password, database name enter: **openmrs**

Which is the default used by this repository.

## Start
Go to [http://localhost:8080/openmrs/](http://localhost:8080/openmrs/) and press the green button

[[images/openmrs-installation-wizard/1.png]]

## Type of installation

[[images/openmrs-installation-wizard/2.png]]

## Database connection settings

[[images/openmrs-installation-wizard/3.png]]


Step 1 of 5, Do you currently have an OpenMRS database installed that you would like to connect to? => No
If no, what would you like to name this database? Database name => openmrs
A user that has "CREATE DATABASE" privileges must be specified here...
Username => openmrs
Password => openmrs
Step 2 of 5, Do you currently have a database user other than root that has read/write access to the openmrs database? => Yes
If yes, specify the login user name and password for that database user
Username => openmrs
Password => openmrs
Complete the remaining steps of the wizard
Refer to openmrs-module-radiology on how to build and deploy the radiology module in OpenMRS.

