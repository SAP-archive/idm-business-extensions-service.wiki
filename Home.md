Welcome to the idm-business-extensions-service wiki!

Copyright
© 2016 SAP SE or an SAP affiliate company.  All rights reserved.
No part of this publication may be reproduced or transmitted in any form or for any purpose without the express permission of SAP SE.  The information contained herein may be changed without prior notice.
Some software products marketed by SAP SE and its distributors contain proprietary software components of other software vendors.
National product specifications may vary.
These materials are provided by SAP SE and its affiliated companies ("SAP Group") for informational purposes only, without representation or warranty of any kind, and SAP Group shall not be liable for errors or omissions with respect to the materials. The only warranties for SAP Group products and services are those that are set forth in the express warranty statements accompanying such products and services, if any. Nothing herein should be construed as constituting an additional warranty. 
SAP and other SAP products and services mentioned herein as well as their respective logos are trademarks or registered trademarks of SAP SE in Germany and other countries. Please see http://www.sap.com/corporate-en/legal/copyright/index.epx#trademark for additional trademark information and notices.


***


<table>
<tbody>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;Revision</td>
<td style="height: 23px;">Change Date</td>
<td style="height: 23px;">Description</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">0</td>
<td style="height: 23px;">2016-03-15</td>
<td style="height: 23px;">NN: Initial Creation</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">1&nbsp;</td>
<td style="height: 23px;">2016-03-29</td>
<td style="height: 23px;">RF: High level review, small updates + comments</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">2&nbsp;</td>
<td style="height: 23px;">2016-07-26</td>
<td style="height: 23px;">RF: Final Developer Review</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">3&nbsp;</td>
<td style="height: 23px;">2018-02-13</td>
<td style="height: 23px;">NN: Updates SP2</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">4&nbsp;</td>
<td style="height: 23px;">2018-08-03</td>
<td style="height: 23px;">NN: Updates SP2 patch 2</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">5&nbsp;</td>
<td style="height: 23px;">2020-01-23</td>
<td style="height: 23px;">NN: Updates for SP3</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">6&nbsp;</td>
<td style="height: 23px;">2020-11-25&nbsp;</td>
<td style="height: 23px;">NN: Updates for SP4</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">7&nbsp;</td>
<td style="height: 23px;">2021-03-02&nbsp;</td>
<td style="height: 23px;">NN: Updates for Mass Admin Configuration of Custom Jobs</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">8&nbsp;</td>
<td style="height: 23px;">2021.06-29&nbsp;</td>
<td style="height: 23px;">NN: Updates for new version of rule engine</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">9</td>
<td style="height: 23px;">2021-12-17</td>
<td style="height: 23px;">NN: Added negation rules for rule engine (!)</td>
</tr>
</tbody>
</table>


***


![ICONs](https://user-images.githubusercontent.com/92148547/158428257-48560fab-f4d6-4a3a-8076-dcae422db3df.PNG)



***



***

**Identity Management 8.0 - Setup and Provisioning: Configuration Guide**

# 1 Purpose 
The purpose of this document is to describe the general configuration steps required to manually set up the configuration for the SAP IDM 8.0 rapid-deployment solution within the system landscape that has already been installed using the corresponding installation or configuration guides for installation.



***


***

# 2 Preparation
## 2.1 Prerequisites
### 2.1.1 Import of SAP Standard Packages
The SAP Provisioning Framework and its Schema are required to be installed on the Identity Management system before installing the content of this rapid deployment solution. In version SAP IDM 8.0 the SAP Provisioning Framework does not consist of only one single package but is a combination of several standard packages provided with the SAP IDM 8.0 standard product. 
Following packages need to be installed (in the below order):
* SAP Provisioning Framework:
* http://help.sap.com/saphelp_nwidmic_80/helpdata/en/7a/a8af2aa16e4996973ad7df64b8b569/content.htm (https://help.sap.com/viewer/a5d3eaaab562431388ed9d2d5edd1af7/7.2/en-US/d5774d3306174d869dadc6ec4453a258.html)     
  *  com.sap.idm.provisioning.engine
  *  com.sap.idm.util.notification
  *  com.sap.idm.connector.custom
  *  Further connectors according to the project requirements (e.g. package com.sap.idm.abap if you intend to connect SAP AS ABAP systems to the Identity Management solution). 
* Additionally those packages can be installed:
  *  com.sap.idm.forms.default
  *  com.sap.idm.forms.html5 

Further explanations about the package structure of the SAP Provisioning Framework you can find here: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/19/0596659b1245399f0fed52b4349154/content.htm?frameset=/en/19/0596659b1245399f0fed52b4349154/frameset.htm.
It is recommended to put all the packages of the SAP Provisioning Framework into a subfolder like shown on the picture below.

![Bild Seite 9](https://user-images.githubusercontent.com/92148547/158562907-aab80b2b-8ce9-4533-93c2-541f823706ef.png)  
**Figure 1 - Recommended Folder Structure in Eclipse - SAP**

An explanation about the package structure of the rapid deployment solution can be found in Figure 2 - Recommended Folder Structure in Eclipse.

## 2.2 Unzip the Solution Package
The content of the solution package is shipped in a ZIP file. Unzip the file in the file system of your SAP Identity Management system.
The solution package contains the following file structure (which is referenced in subsequent chapters):
* Database Related Files 
  *  Contains new views and stored procedures for Microsoft SQL Server and Oracle
![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158563458-ebc29655-8d8e-4979-9064-289753c4290e.png)
Please have a look at SAP note 2297163 - SAP NetWeaver Identity Management rapid-deployment solution V2.80 (IDM 8.0) (https://launchpad.support.sap.com/#/notes/1691375/E) for more details on database specific limitations and specialties. 
* RDS Configuration Packages 
  *  Contains the files needed for the import of the solution package into your system 
* Templates 
  *  Contains various templates shipped with the solution package, such as e-mail notification templates, and *.csv file templates for the upload jobs 
* Examples 
  *  Contains *.csv upload files with sample data 

## 2.3 Import the IDM RDS Packages 
In this step, you import the following files into your SAP Identity Management system: 
* _IDM_80_Identity_Store_Schema_v[xx].idmschema_
Import the identity store schema of the rapid-deployment solution: 
1. Open Eclipse
2. Go to your identity store where you want to import of the solution package. 
3. Right click on _Identity store schema_.
4. From the context menu, choose _Import_...
5. Select _IDM80_RDS_Identity_Store_Schema_V[xx].idmschema_ (always use the latest version) file and choose Open 

Import the rapid-deployment solution packages:
1. Open Eclipse.
2. Go to your identity store where you want to import the solution package.
3. It is recommended to create a separate subfolder for the packages of the rapid-deployment solution as shown in the picture below: 
![Bild Seite 10](https://user-images.githubusercontent.com/92148547/158568671-ba8b21a6-08d9-419e-80a6-577c1a18a95e.png)      
**Figure 2 - Recommended Folder Structure in Eclipse - RDS**

4. In the context menu of the (sub-) folder where you want to import the packages, choose _Import_...
5. Select the packages to import and repeat the process for all required packages in the following order:
   5.1 com.sap.rds.idm.core
   5.2 com.sap.rds.idm.system.administration
   5.3 com.sap.rds.idm.configitem
   5.4 com.sap.rds.idm.mass.administration 
![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158570598-9bcb7192-248b-4b34-aed3-bd38b2b56ca4.png)
Other packages (for example the forms and approval packages) must only be imported after other initial configuration steps have been performed successfully (See section 3.1.5 - ImportAdditionalConfigurationPackages).  
![Leuchte](https://user-images.githubusercontent.com/92148547/158571528-f1abf339-5821-47fe-b830-8fac85b23254.png)  
There might be missing dependencies during the package-import due to dependency-circles. Those will be resolved later, when all packages are imported.



***


***


# 3 Initial Configuration
## 3.1 Initial System Setup
### 3.1.1 Changing Settings of Standard Attributes
It is recommended to check (and if needed change) some settings of standard SAP IDM attributes for better usability. 
* Open the _Identity Management Developer Studio_ (Eclipse)
* Go to your active _Identity store_, choose the following navigation path: _Identity Store Schema_ --> _Attributes_ or _Identity Store Schema_ --> _Entry Types_ 
* Open the attributes / entry types as listed below and change the recommended settings as shown in the table below 
* For more details about the different settings please have a look at the official documentation in the SAP Help Portal 

<table>
<tbody>
<tr style="height: 23px;">
<td style="height: 23px;">Attribute / Entry Type&nbsp;</td>
<td style="height: 23px;">&nbsp;Recommended Settings</td>
</tr>
<tr style="height: 33px;">
<td style="height: 33px;">MXREF_MX_PRIVILEGE</td>
<td style="height: 33px;">
<p>&nbsp;Tab <em>Presentation</em>:</p>
<ul>
<li>Activate <em>Show Search Field</em></li>
<li>If needed activate <em>List entries on Load</em></li>
</ul>
<p>&nbsp;Tab <em>Assignments</em>:</p>
<ul>
<li>Activate <em>Show Advanced Search</em></li>
</ul>
<p>&nbsp;Set <em>Status Filter</em> to <em>All</em></p>
</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;MXREF_MX_ROLE</td>
<td style="height: 23px;">&nbsp;Same as MXREF_MX_PRIVILEGE</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;MXREF_MX_GROUP</td>
<td style="height: 23px;">
<p>&nbsp;Tab <em>Presentation</em>:</p>
<ul>
<li>Activate <em>Show Search Field</em></li>
</ul>
&nbsp;If needed activate <em>List entries on Load</em></td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;MXREF_MX_DYNAMIC_GROUP</td>
<td style="height: 23px;">&nbsp;Same as MXREF_MX_GROUP</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;MXMEMBER_MX_PERSON</td>
<td style="height: 23px;">&nbsp;Same as MXREF_MX_PRIVILEGE</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;MX_ASSIGNMENT</td>
<td style="height: 23px;">&nbsp;Tab <em>Presentation</em>:
<ul>
<li>Activate <em>Show Search Field</em></li>
<li>If needed activate <em>List entries on Load</em></li>
<li><em>Number of Lines: 10</em></li>
</ul>
<p>&nbsp;Tab <em>Assignments</em>:</p>
<ul>
<li>Activate <em>Show Advanced Search</em></li>
<li>Set <em>Status Filter</em> to <em>All</em></li>
</ul>
&nbsp;Activate <em>Include Direct Assignments Only</em></td>
</tr>
<tr style="height: 23.5px;">
<td style="height: 23.5px;">&nbsp;MX_PERSON</td>
<td style="height: 23.5px;">&nbsp;Tab <em>Attributes</em>:
<ul>
<li>MXREF_* attributes &agrave; button <em>Edit Property</em></li>
<li>Check and adapt the settings based on your requirements</li>
</ul>
&nbsp;Please be aware that not all MXREF_* attributes have the <em>Edit Property</em> button enabled</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;MX_ROLE</td>
<td style="height: 23px;">&nbsp;Same as MX_PERSON</td>
</tr>
</tbody>
</table>  

![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158574256-3635f871-e8ff-4283-a04c-8f01cb5d7ddf.png) 

The option _List entries on Load_ can lead to negative performance impacts, especially on the attribute MX_ASSIGNMENT, because this attribute is calculating the whole assignment hierarchy on load. It is still recommended to activate this option but in case the performance of the user interface is influenced negatively when loading UI forms, showing one of the attributes mentioned above, it might need to be deactivated again. In this case the attribute values are only loaded when clicking the _Search_ button in the according UI forms.

![Lustiges kleines Textfeld](https://user-images.githubusercontent.com/92148547/158576966-c4a3d0bc-ab8d-445d-a1e9-0a4ada27c8ca.png)  
The _Status Filter_ setting allows you to see assignments that are not in status OK (for example pending and failed assignments). It might be confusing for the end user to not see them, for example if they want to apply for a role that they don’t see (because the state is pending) but can also not request because they are requested already. Thus why it is recommended to set the _Status Filter_ always to _All_, on all reference attributes used.

### 3.1.2 Initial Configuration of Folder Structure

To be able to execute mass administration jobs and certain system setup jobs, it is required to create folders in the file system that the dispatcher can access and configure the package constants of package com.sap.rds.idm.mass.administration accordingly (see section 3.1.3 SettingIDMRDSPackageConstants)

1. Create a folder in your file system for file downloads (either on the SAP Identitiy Management server directly, or as a network share that is accessible from the SAP Identitiy Management server) (for example, D:\IDM_WORKAREA\DOWNLOAD)
2. Create a folder in your file system for file uploads (either on the SAP Identitiy Management server directly, or as a network share that is accessible from the SAP Identitiy Management server) (for example, D:\IDM_WORKAREA\UPLOAD)
3. Create a folder to store mail attachments temporarily (either on the SAP Identitiy Management server directly, or as a network share that is accessible from the SAP Identitiy Management server) (for example, D:\IDM_WORKAREA\TEMP)
4. Create the necessary folder structure as shown on figure Figure 3 - Folder Structure on File  below (for example, D:\IDM_WORKAREA\DOWNLOAD\IDENTITY). Necessary folders are:

![Aufzählung 12](https://user-images.githubusercontent.com/92148547/158578414-51029776-e4cb-4a55-9a39-8cee7ae315af.PNG)

![Bild Seite 13](https://user-images.githubusercontent.com/92148547/158579045-767cf488-b015-47c8-ba1d-341e6dcc7b2a.png)    
**Figure 3 - Folder Structure on File System**

![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158579252-79dc16ab-9c36-4f52-ab86-50263837f439.png)    
The operating system user in which name the dispatchers are executed, needs to have full access to those folders in order to create, manipulate or read files (for example the windows system user of the system the dispatchers are running on).    

![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158579300-26b6e7a4-a7d5-492a-ac60-4f451597fa70.png)    
Be aware of the different syntax of file system paths on Windows and UNIX based systems.   

![Leuchte](https://user-images.githubusercontent.com/92148547/158579371-549d32d0-73f2-4e82-b6ad-369cde50e0ca.png)     
Other sub folders might be required later, if custom mass administration jobs are created for other entry types (more about custom mass administration jobs in section).

### 3.1.3 Setting IDM RDS Package Constants
The following package constants are required to be maintained in the SAP IDM Administration and Monitoring interface. To do that, open the Administration and Monitoring interface (http(s)://[host]:[port]/idm/admin), change to tab System Configuration, select Packages in the left-hand pane, click Go (or filter first for your desired package) and select the package to set the constants as described below. Please be aware that you have to maintain constants of standard packages and IDM RDS packages.
* **com.sap.idm.util.notification**: If you want to use E-Mail notification, please make sure you maintained the necessary details for the notification package of the standard SAP Provisioning Framework.
A detailed explanation of the standard package constants can be found here http://help.sap.com/saphelp_nwidmic_80/helpdata/en/66/b9be6cac10458b8bd5aeaae1ef276f/content.htm?frameset=/en/66/b9be6cac10458b8bd5aeaae1ef276f/frameset.htm.    
* **com.sap.rds.idm.core**: 

<table>
<tbody>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;Constant</td>
<td style="height: 23px;">Default / Suggestion</td>
<td style="height: 23px;">Description&nbsp;</td>
</tr>
<tr style="height: 63px;">
<td style="height: 63px;">&nbsp;SAPC_MASTER_IDS_ID</td>
<td style="height: 63px;">&nbsp;1</td>
<td style="height: 63px;">ID of Master Identity&nbsp; Store for IDM RDS&nbsp; Package</td>
</tr>
<tr style="height: 83px;">
<td style="height: 83px;">&nbsp;SAPC_LOG_LEVEL</td>
<td style="height: 83px;">&nbsp;2 for development systems, 1 elsewhere</td>
<td style="height: 83px;">Log level used in tasks&nbsp; and jobs (0=off, 1=error,&nbsp; 2=info, 3=debug)</td>
</tr>
<tr style="height: 23.5px;">
<td style="height: 23.5px;">&nbsp;SAPC_ERROR_MAIL_SMTP_HOST</td>
<td style="height: 23.5px;">&nbsp;</td>
<td style="height: 23.5px;">SMTP Settings for error mail notifications (only required if error mail notification is to be used)</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;SAPC_ERROR_MAIL_SMTP_PORT</td>
<td style="height: 23px;">&nbsp;</td>
<td style="height: 23px;">SMTP Settings for error mail notifications (only required if error mail notification is to be used)</td>
</tr>
<tr style="height: 43px;">
<td style="height: 43px;">&nbsp;SAPC_ERROR_MAIL_ORIGINATOR</td>
<td style="height: 43px;">&nbsp;SAP IDM RDS 8.0 &lt;donotreply@yourcompany.com&gt;</td>
<td style="height: 43px;">SMTP Settings for error mail notifications (only required if error mail notification is to be used)</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;SAPC_ERROR_MAIL_RECEIVER</td>
<td style="height: 23px;">&nbsp;</td>
<td style="height: 23px;">Semicolon separated list of error notification receivers</td>
</tr>
</tbody>
</table>  

* **com.sap.rds.idm.system.administration**: 
<table>
<tbody>
<tr>
<td>&nbsp;Constant</td>
<td>Default / Suggestions</td>
<td>Description</td>
</tr>
<tr>
<td>SAPC_ADMINISTRATOR_USER_NAME&nbsp;</td>
<td>&nbsp;Administrator</td>
<td>The name of the development administrator user (only single value is supported here; if more administrative users need to be setup this has to be done after RDS system setup)</td>
</tr>
</tbody>
</table>    

* **com.sap.rds.idm.approval**:
<table>
<tbody>
<tr>
<td>Constant&nbsp;</td>
<td>Default / Suggestion</td>
<td>Description&nbsp;</td>
</tr>
<tr>
<td>SAPC_APPROVAL_ROLE</td>
<td>IDM_APPROVERS</td>
<td>(SAPC) Approval role. Members are used as approvers in "Role Member" approval step</td>
</tr>
</tbody>
</table> 

* **com.sap.rds.idm.mass.administration**: package constants that are not mentioned in the table don’t necessarily need to be changed. Please note that the folders set in these constants need to exist on the file system where the dispatcher(s) are running that will execute the mass administration and system setup jobs. More details about the mass administration in section InitialConfigurationOfFolderStructure.

<table>
<tbody>
<tr>
<td>Constant&nbsp;</td>
<td>Default / Suggestion</td>
<td>Description&nbsp;</td>
</tr>
<tr>
<td>SAPC_PATH_UPLOAD</td>
<td>&lt;drive&gt;:/IDM_WORKAREA/UPLOAD</td>
<td>Master Folder for File Upload</td>
</tr>
<tr>
<td>SAPC_PATH_DOWNLOAD</td>
<td>&lt;drive&gt;:/IDM_WORKAREA/DOWNLOAD</td>
<td>Master Folder for File Download</td>
</tr>
<tr>
<td>
<p>SAPC_UPLOAD_USER</p>
</td>
<td>IDM_UPLOAD</td>
<td>MSKEYVALUE of user that is used for audit information of upload jobs. The default value IDM_UPLOAD is created by system setup job.<br />If this value needs to be adapted, the entered user needs to exist in SAP IDM database. </td>
</tr>
</tbody>
</table>   
It is not necessary to change the other path variables. This is only necessary, if the folder structure and file names have to be different than the default values.   

![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158582102-1d9ba9d7-235a-41e2-bcaf-f11c96577361.png)   
Be aware of the different syntax of file system paths on Windows and UNIX based systems.


### 3.1.4 Create Minimum Data in the System 
**Create Minimum Data**
Execute the job _SAPC_CreateMinimumData_ to create basic data required for next steps.
1. Go to the Monitoring and Administration Interface (http(s)://[host]:[port]/idm/admin) and chose tab _System Configuration_.
2. In the left hand pane select Packages and search for package _com.sap.rds.idm.configitem_.
3. In the lower section of the page select the tab _Jobs_.
4. Select job _SAPC_CreateMinimumData_ from the table shown in the left panel of the lower section, check that the dispatcher settings for the job are fine and run the job by clicking _Run Now_ from the information section. 

![Bild Seite 15](https://user-images.githubusercontent.com/92148547/158592104-b1e70ef3-99ee-45d4-8b46-5a7e93c52d7e.png)   
**Figure 4 - Run Job from Admin UI**

5. Check the job log for potential issues by selecting the job log on the lower section of the information section and clicking on details.  
The result of the job is:
* UI from access privileges for the config item related forms are created. 

Execute the job _SAPC - Create Minimum Data_ to create basic data required for next steps. 
6. Copy the file _SAPC_Form_Privileges.csv_ from the RDS templates folder to the _UPLOAD_ folder created in step 3.1.2.
7. Go to the Monitoring and Administration Interface (http(s)://[host]:[port]/idm/admin) and chose tab _System Configuration_.
8. In the left hand pane select _Packages_ and search for package _com.sap.rds.idm.system.administration_.
9. In the lower section of the page select the tab _Jobs_.
10. Select job _SAPC Create Minimum Data_ from the table shown in the left panel of the lower section, check that the dispatcher settings for the job are fine and run the job by clicking _Run Now_ from the information section.

![Bild Seite 16](https://user-images.githubusercontent.com/92148547/158594442-9b803adf-1c02-486a-a943-5939c6b799c2.png)   
**Figure 5 - Run Job from Admin UI**  

**The result of the job is:**
* MX_PERSON IDM_UPLOAD is created
* The following MX_ROLE objects are created:
  *  SAPC_IDM_ADMINISTRATORS
  *  SAPC_IDM_DISPLAY_ALL
  *  SAPC_IDM_ESCALATION_APPROVERS
  *  SAPC_IDM_REPORT_ALL
  *  SAPC_IDM_SYSTEM_ADMINISTRATORS
  *  The privileges granting access to the RDS Forms will be created (_SAPC_PRIV:FORM_:*) and assigned to the roles SAPC_IDM_ADMINISTRATORS and SAPC_IDM_SYSTEM_ADMINISTRATORS 

**Upload Default Translation Texts**   
In order to set translation texts for attributes created in the schema only at runtime, when a system is being connected to Identity Management (for example License Type – HCM as the English display value for the license type attribute for the repository HCM), it is necessary to upload a set of predefined translation values into the database.

![Leuchte](https://user-images.githubusercontent.com/92148547/158595590-dc99a76d-d716-4ac9-b266-7d51b135c263.png)  
The translation texts can be adapted in the file mentioned below before being uploaded into the database. 

Execute the job SAPC – Upload Default Translation Texts for System Spec Attributes in order to have language translation templates in the database, which will be used later when the systems are connected.
1. Copy the file _SAPC_Translations_Upload_SystemSpecificAttributes.csv_ from the templates delivered with the RDS to the folder [your upload]\TRANSLATION and adapt it if necessary (for example if further languages are required).
2. Navigate to the jobs of the package _com.sap.rds.idm.system.administration_ as shown in Figure 4 - Run Job from Admin UI.
3. Select the job _SAPC Upload Default Translation Texts for System Spec Attributes_ and click _Run Now_.
4. Check the job log for potential issues. 

**Run Mass Administration Job Initialization**       
With SP2 for RDS for SAP IDM 8.0 the mass administration jobs have to be started as requests (SAPC Request) from the IDM UI. In order to proceed with the configuration, an initial load job has to be executed.
1. Navigate to the jobs of the package _com.sap.rds.idm.mass.administration_ as shown in Figure 4 - Run Job from Admin UI.
2. Select the job _SAPC Setup Mass Operations_ and click _Run Now_.
3. heck the job log for potential issues.

**Import Notification Templates**    
The notification templates of the IdM Business Extensions Service are supposed to be imported with the core package. Nevertheless, sometimes this import does not work as expected. Please check in the IdM Administration UI, whether the SAPC-Template class exist, and the templates are imported before executing the following steps. If the class and the templates are there already, please skip the following steps.

![Bild Seite 17](https://user-images.githubusercontent.com/92148547/158607059-0f05a0f0-23ae-4f5e-9db4-c919319d6506.png)

The former RDS comes with its own notification templates and its own template class. Those templates must be uploaded.
1. Copy the file _SAPC_NotificationTemplateImport.csv_ from the folder Templates\NOTIFICATION to the NOTIFICATION folder in your upload folder, created in step 3.1.2.
2. Navigate to the jobs of the package _com.sap.rds.idm.system.administration_ as shown in Figure 4 - Run Job from Admin UI.
3. Select the job _SAPC Import Notification Templates_ and click _Run Now_.
4. Check the job log for potential issues.

**Upload Attribute Help Data**    
Certain attributes in the schema require value help information in the database. The job _SAPC Read AttrValueHelp_ can be utilized to upload value help information for the attributes of the RDS and can also be used to upload custom attribute value help information, for custom attributes.
1. Log in to SAP Identity Management User Interface (IDM UI on http(s)://[J2EE-host]:[J2EE-port]/idm) and chose the Manage tab entry type SAPC Request.
2. Click the Create… button and chose the task Create Mass Administration Request from folder Mass Administration Forms (RDS). Click on Chose Task.

![Bild Seite 18-1](https://user-images.githubusercontent.com/92148547/158608093-f0432887-2c8e-4b95-8380-144a960a4635.png)   
**Figure 5 - Run Mass Administration Job II**

3. In the opened form enter a description (for example Upload Value Help for RDS Initial Configuration). Choose activity SAPC Attribute Value Help – Upload. Click on _Choose File_ and select the file _SAPC_attrValueHelp.csv_ from the templates delivered with the RDS. Click the _Save_ button. 

![Bild Seite 18-2](https://user-images.githubusercontent.com/92148547/158608529-984b3b0a-e89b-4ed8-be61-01be81a6a238.png)  
**Figure 6 - Run Mass Administration Job II**

4. In the Manage tab you can search for your request and monitor its state.

![Bild Seite 18-3](https://user-images.githubusercontent.com/92148547/158608754-e0b1ccdc-5470-4b3c-9b90-d14383a3b0dd.png)

5. Check the job log for potential issues.

### 3.1.5 Import Additional Configuration Packages
After the necessary roles and users have been created by the job SAPC – Create Minimum Data, you can import the remaining necessary packages. Those are:
* **com.sap.rds.forms.default**: All IDM RDS package forms for the SAP Identity SAP IDM UI.

![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158611140-05438149-929a-4392-9a51-9a5b3e333f76.png)   
   Maintain constant SAPC_NOTIFICATION_TEMP_FOLDER of that package in order to be able to send mail attachments like report results.
   Maintain constant SAPC_SEND_PW_RESET_NOTIFICATION of that package. If this constant is flagged true, a mail will be send to the person, a password 
   reset has been requested for. It is recommend to be disabled if it is planned to use the standard notifications. The difference between standard 
   notification mails and the RDS mail is that the RDS mail is one collective mail for all repositories, send at the time of requesting password reset, 
   while the standard password reset notification is send after a successful password reset has been executed for a certain system. Nevertheless it is 
   possible to use both notifications in parallel.

* **com.sap.rds.idm.rule.engine**: See section ### (if required).
* **com.sap.rds.idm.approval**: See section ApprovalConfiguration (if required).
* The required connector packages **com.sap.rds.idm.connector.*** according to the project requirements.
* **com.sap.rds.idm.forms.systemspecific**: This package contains form templates for system specific attributes, which need to be customized for the customer implementation. It is recommended to import this package into another subfolder than the other packages (for example a folder called Custom like shown in the picture Figure 2 - Recommended Folder Structure in Eclipse).

### 3.1.6 Web UI Login
Use the following URLs to log on to the SAP Identitiy Management Web UI:

IDM 8.0 Web UI: http(s):// [SAP Netweaver Java Server]:[port]/idm  
IDM 8.0 Web UI for Admin:  http(s)://[SAP Netweaver Java Server]:[port]/idm/admin

**Prerequisites**
* Administrator user has been created in SAP Identitiy Management with the _SAPC - Create Minimum Data_ job and has role _SAPC_IDM_ADMINISTRATORS_ assigned.
* Your own UI user administration user
* You have to assign the role _SAPC_IDM_ADMINISTRATORS_ to your user administration user to see all Web enabled tasks of this solution package.

### 3.1.7 Import of Database enhancements  
There are two enhancements delivered with the rapid-deployment solution that you may need to import into your database. Determine which of those you need by the explanation below and perform the steps described next for the ones needed in your implementation:
* **Database View _SAPC_LINK_EXT_HYBRID_**: A view that allows you to analyze user to privilege assignments in an enhanced view that shows not only assignments the user has, but also where the assignments are inherited from. This information is not visible in the standard idmv_link_* views. This view is not required for any of the RDS functionality but recommended to be used for data analysis and custom reporting.  
* **Stored Procedure _SAPC_MC_REPOSITORY_DELETE_**: A stored procedure allowing IDM to call standard procedure _mc_repository_delete_ in order to allow job SAPC Removal of Repository to delete a repository.  
* **Stored Procedure _SAPC_MXP_ATTR_DELETE_**: A stored procedure allowing IDM to call standard procedure _mxp_attr_delete_ in order to allow job SAPC Removal of Repository to delete system specific attributes.  
* **Stored Procedure _sapc_mxp_xadd_link_audit_**: A stored procedure allowing the IDM RDS Approval Framework to store additional auditing information while executing the approval process. It is called in the processes _SAPC – Write Link Audit Information_: * as shown in the picture below.  

![Bild Seite 20](https://user-images.githubusercontent.com/92148547/158621435-bd54b897-9af8-4b15-aca9-74f5cef16dee.png)  
**Figure 7 - Usage of Procedure sapc_mxp_xadd_link_audit** 

* This stored procedure is required to be deployed on the database, if the approval package of the solution is intended to be used, or if the same kind of enhanced link audit information is supposed to be stored in a custom approval workflow.

**In case of Microsoft SQL Server:**
1. Log on to the database using the _SQL Server Management Studio_ tool for Microsoft SQL Server. For this operation, you need a user with administrative access rights (for example, user _mxmc_oper_).
2. To open a new editor window, choose _New Query_.
3. Make sure that you are connected to the proper database of your SAP Identitiy Management installation (standard database is _mxmc_db_).
4. Paste the content of the files _IDM_BE_sapc_mxp_add_link_audit_MS-SQL.sql_, _IDM_BE_sapc_link_ext_hybrid_[lang]_MS-SQL.sql_, _IDM_BE_sapc_mc_repository_delete_MS-SQL.sql_ and _IDM_BE_sapc_mxp_attr_delete_MS-SQL.sql_ into the editor window. The scripts should be executed separately.
5. Execute the SQL code.
6. Verify that the code was executed without errors.

**In case of Sybase ASE:**
1. Log on to the database using the _SQL Server Management Studio_ tool for Sybase ASE (for example iSQL or Squirrel). For this operation, you need a user with administrative access rights (for example, user _mxmc_oper_).
2. To open a new editor window, choose _New Query_.
3. Make sure that you are connected to the database schema of your SAP Identitiy Management installation (standard database is _mxmc_db_).
4. Paste the content of the files _IDM_BE _sapc_mxp_add_link_audit_ASE.sql,_ _IDM_BE _sapc_link_ext_hybrid_[lang]_ASE.sql_, _IDM_BE _sapc_mc_repository_delete_ASE.sql_ and _IDM_BE _sapc_mxp_attr_delete_ASE.sql_ into the editor window. The scripts should be executed separately.
Execute the SQL code.
5. Verify that the code was executed without errors.

**In case of Oracle:**
1. Log on to the database using the _Oracle SQL Developer_. For this operation, you need a user with administrative access rights (for example, user _mxmc_oper_, for DB2: _IC_OPER_).
2. To open a new editor window, choose _New Query_.
3. Make sure that you are connected to the proper database of your SAP Identitiy Management installation (standard database is _mxmc_db_; for DB2 it is called _IC_).
4. Paste the content of the files _IDM_BE_sapc_mxp_add_link_audit_ORACLE.sql_, _IDM_BE_sapc_link_ext_hybrid_[lang]_ORACLE.sql_, _IDM_BE_sapc_mc_repository_delete_ORACLE.sql_ and _IDM_BE_sapc_mxp_attr_delete_ORACLE.sql_ into the editor window. The scripts should be executed separately.
5. Replace _&&PREFIX_ with your database prefix (for example, _MXMC_).
6. Execute the SQL code.
7. Verify that the code was executed without errors.

**In case of DB2:**
1. Log on to the database using the _DB2 Data Studio_. For this operation, you need a user with administrative access rights (for example, user _mxmc_oper_, for DB2: _IC_OPER_).
2. Open a new project or use an existing one.
3. Right click _Stored Procedures_ and chose _New -> Stored Procedure_. Chose _Language=SQL_ and _Template=Deploy & Run IN/OUTparameters_
4. Enter the name for the stored procedure _sapc_mxp_xadd_link_audit_. Paste the content of the file _IDM_BE_sapc_mxp_link_audit_DB2.sql_ into the editor pane.
5. Right click on the new procedure in the left handed navigation panel and chose _Deploy_ from the context menu. Make sure that you deploy to the database schema of your SAP Identity Management installation (standard database for DB2 it is called _IC_).
6. Repeat steps 3 to 5 for script _IDM_BE_sapc_mc_repository_delete_DB2.sql_ and _IDM_BE_sapc_mxp_attr_delete_DB2.sql_.
7. Open a query editor in DB2 Data Studio and connect to the Identity Center database.
8. Paste the content of the file _IDM_BE_sapc_link_ext_hybrid_[lang]_DB2.sql_ into the editor window.
9. Replace _&&PREFIX_ with your database prefix (for example, _MXMC_).
10. Execute the SQL code.
11. Verify that the code was executed without errors.

### 3.1.8 Modify Grants on Database Tables 
To enable following functionality, you need to add permissions to the runtime user on the database.
* Upload of translation values for attributes: This, for example, will be performed by the initial load jobs in order to set the language translation for the system specific attributes.  
* Delete Repositories: This is required for the Job _SAPC Administration - Removal Of Repository of package com.sap.rds.idm.system.administration_.
* Add additional link audit information on approval workflows (see Figure 7 - Usage of Procedure _sapc_mxp_xadd_link_audit_)  
Follow the steps below to perform those changes.

**In case of Microsoft SQL Server or Sybase ASE:**
1. Log on to the database using the _SQL Server Management Studio_ tool for Microsoft SQL Server or the correlating tool for Sybase ASE (for example Squirrel). For this, you need a user with administrative access rights (user _sa_ or the operating system user).
2. To open a new editor window, choose _New Query_.
3. Make sure that you are connected to the proper database of your SAP Identitiy Management installation (standard database is _mxmc_db_).
4. Execute the following SQL code:  
**GRANT select,insert,update,delete ON mc_language_translations TO [your db prefix]_rt_role**  
**GRANT select on SAPC_LINK_EXT_HYBRID TO [your db prefix]_rt_role**  
**GRANT select on idmv_packages TO [your db prefix]_rt_role**  
**GRANT execute on sapc_mxp_xadd_link_audit TO [your db prefix]_rt_role**  
**grant select on mcv_syslog_ext to [your db prefix] _rt_role**
5. Verify that the code was executed without errors. 

**In case of Oracle or IBM DB2:**
1. Log on to the database using the _Oracle SQL Developer_ tool (or a correlating tool for DB2). For this, you need a user with administrative access rights (user _mxmc_oper_ or _IC_OPER_ for DB2 or the operating system user).
2. Make sure that you are connected to the proper database of your SAP Identitiy Management installation (standard database is _mxmc_db_).
Execute the following SQL code:   
**GRANT select,insert,update,delete ON mc_language_translations TO [your db prefix]_rt_role;**   
**GRANT select on SAPC_LINK_EXT_HYBRID TO [your db prefix]_rt_role;**  
**GRANT select on idmv_packages TO [your db prefix]_rt_role;**  
**GRANT execute on sapc_mxp_xadd_link_audit TO [your db prefix]_rt_role;**  
**grant select on mcv_syslog_ext to [your db prefix] _rt_role**  
**COMMIT;**  
3. Verify that the code was executed without errors.

### 3.1.9 Enable Attribute Eventing
You need to assign certain attributes in the system to an event task that inherits changes of the global attribute to the existing system-specific attributes.   

![Lustiges kleines Textfeld](https://user-images.githubusercontent.com/92148547/158637171-b50ac56d-f3c3-499c-bd9e-7ba26cca39a4.png)  
For example if the global validity of a user gets extended, but the validity on the local system remains unchanged, the user will not be extended on the connected systems, because the validity on the system overrules the global validity. Assigning this event process as described in the following, will automate inheritance of changes to the global valid to date _MX_VALIDTO_ to the valid to dates for the connected systems (_SAPC_IDEN_VALIDTO_%$rep.NAME%_).  


1. In your identity store, choose the following navigation path: _Identity store schema_ → _Attributes_.
2. Open the attributes listed below, navigate to the Event tasks tab and link the following processes for the events Add, Modify, and Delete according to the event: SAPC_Handle_System_Specific_Attribute_[operation] (located in package com.sap.rds.idm.core)
* MX_VALIDFORM  
* MX_VALIDTO


### 3.1.10 Check and Update Special Attribute Settings
The attributes SAPC_IDEN_TEMP_RESET_PW_REPOSITORIES and SAPC_IDEN_REPOSITORIES_DISABLED_UI contain a database-specific SQL statement, which, if necessary, has to be checked and adapted.
In your identity store, choose the following navigation path: _Identity store schema_ → _Attributes_.
Open the attribute _SAPC_IDEN_TEMP_RESET_PW_REPOSITORIES_ and choose the _Attribute values_ tab and choose SQL Query.
Enter the following SQL statement or check and compare the existing one:  
* For Microsoft SQL and Sybase ASE:     
**select rep_name, CASE WHEN displayName = '' THEN rep_name ELSE (CASE WHEN displayName is null THEN rep_name ELSE displayName END) END as displayName from**  
**(select rep_id, rep_name from mc_repository, mc_repository_vars where rep_id = Repository and varName = 'SAPC_REP_PRODUCTIVE' and VarValue = '1'**  
**and rep_name in (SELECT SUBSTRING(attrname,8,30) FROM idmv_value_basic WHERE attrname LIKE 'ACCOUNT%' AND ATTRNAME NOT LIKE 'ACCOUNTMETA%' AND mskey = %USERMSKEY%)) as repName**  
**LEFT JOIN**  
**(select Repository as rep_id, VarValue as displayName from mc_repository_vars where VarName = 'SAPC_REP_DISPLAYNAME') as displayName**  
**on repName.rep_id = displayName.rep_id**  
**order by displayName**   
* For Oracle and IBM DB2:    
**select rep_name, CASE WHEN displayName = '' THEN rep_name ELSE (CASE WHEN displayName is null THEN rep_name ELSE displayName END) END as displayName from**  
**(select rep_id, rep_name from mc_repository, mc_repository_vars where rep_id = Repository and varName = 'SAPC_REP_PRODUCTIVE' and VarValue = '1'**  
**and rep_name in (SELECT SUBSTR(attrname,8,30) FROM idmv_value_basic WHERE attrname LIKE 'ACCOUNT%' AND ATTRNAME NOT LIKE 'ACCOUNTMETA%' AND mskey = %USERMSKEY%)) repName**  
**LEFT JOIN**  
**(select Repository as rep_id, VarValue as displayName from mc_repository_vars where VarName = 'SAPC_REP_DISPLAYNAME') displayName**  
**on repName.rep_id = displayName.rep_id**  
**order by displayName**     

Repeat the above procedure for attribute _SAPC_IDEN_REPOSITORIES_DISABLED_UI_.
Open the attribute _SAPC_IDEN_TEMP_JOB_GUID_ and choose the _Attribute values_ tab and choose SQL Query.  
Enter the following SQL statement or check and compare the existing one:  
* For Microsoft SQL and Sybase ASE: 
**select jobs_.JobGuid,**  
  **CASE WHEN tasks_.TaskId is null AND jobs_.Repository is null  THEN CAST(jobs_.JobId as VARCHAR) + '/' + jobs_.Name**  
    **WHEN tasks_.TaskId is null AND jobs_.Repository is not null THEN CAST(jobs_.JobId as VARCHAR) + '/' + jobs_.Name + ' (' + jobs_.Repository + ')'**  
    **WHEN tasks_.TaskId is not null AND jobs_.Repository is null THEN CAST(jobs_.JobId as VARCHAR) + '/' + jobs_.Name + ' (Task: ' + CAST(tasks_.TaskId as VARCHAR) + '/' + tasks_.TaskName + ')'**  
    **ELSE CAST(jobs_.JobId as VARCHAR) + '/' + jobs_.Name + ' (Task: ' + CAST(tasks_.TaskId as VARCHAR) + '/' + tasks_.TaskName + ')' + ' (' + jobs_.Repository + ')'**  
	**END AS JobDescr**  
                **from**  
**(select JobGuid, JobId, Name, mcPackageID, Repository**  
                **from mc_jobs where mcObsoletedTime is null ) jobs_**  
**LEFT JOIN**  
**(select TaskId, TaskName, JobGuid from mxp_tasks where mcObsoletedGUID is null) tasks_**  
**ON jobs_.JobGuid = tasks_.JobGuid**       
* For Oracle and IBM DB2:
**select jobs_.JobGuid,**    
  **CASE WHEN tasks_.TaskId is null AND jobs_.Repository is null  THEN CAST(jobs_.JobId as VARCHAR(255)) || '/' || jobs_.Name**  
    **WHEN tasks_.TaskId is null AND jobs_.Repository is not null THEN CAST(jobs_.JobId as VARCHAR(255)) || '/' || jobs_.Name || ' (' || jobs_.Repository || ')'**    
    **WHEN tasks_.TaskId is not null AND jobs_.Repository is null THEN CAST(jobs_.JobId as VARCHAR(255)) || '/' || jobs_.Name || ' (Task: ' || CAST(tasks_.TaskId as VARCHAR(255)) || '/' || tasks_.TaskName || ')'**  
    **ELSE CAST(jobs_.JobId as VARCHAR(255)) || '/' || jobs_.Name || ' (Task: ' || CAST(tasks_.TaskId as VARCHAR(255)) || '/' || tasks_.TaskName || ')' || ' (' || jobs_.Repository || ')'**  
	**END AS JobDescr**  
                **from**  
**(select JobGuid, JobId, Name, mcPackageID, Repository**    
                **from mc_jobs where mcObsoletedTime is null ) jobs_**  
**LEFT JOIN**  
**(select TaskId, TaskName, JobGuid from mxp_tasks where mcObsoletedGUID is null) tasks_**  
**ON jobs_.JobGuid = tasks_.JobGuid**    
Open the attribute _MX_MODIFYTASK_ATTR_ and choose the _Attribute values_ tab and choose SQL Query.
Enter the following SQL statement or check and compare the existing one:  
* For Microsoft SQL and Sybase ASE:
**select Attr_ID, CAST(Attr_ID AS VARCHAR) + '/' +  AttrName displayname from MXI_Attributes**  
* For Oracle and IBM DB2:
**select Attr_ID, CAST(Attr_ID AS VARCHAR) || '/' ||  AttrName displayname from MXI_Attributes**  

### 3.1.11 Configure Password Policy  
It is recommended to adapt password requirements according to the needs by the system landscape to be provisioned. To do so please follow the procedure described here: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/b7/27a46854e242e2859cf1061befb10f/content.htm.  

![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158773890-f2fdffe8-8859-4707-a1b2-cf6b2931f2a9.png)  
The password policy has to be strong enough to cover the requirements of all systems to be provisioned. If the password policy is weaker than any system provisioned by SAP IDM, the provision actions might fail towards that system.  


## 3.2 E-Mail Notification Configuration  
A notification framework is provided by SAP Identity Management allowing to send mails on occurrence of provisioning events (for example creation of user or assignment of authorizations to a user) as well as approval and attestation events like a notification for approvers about a new approval item.
In addition to the standard notification abilities of the product, the rapid-deployment solution package comes with additional notification templates and abilities for further notification events that will be described in this section. 

### 3.2.1 Prerequisites  
The notification settings of the standard product are set up and maintained correctly. In order to perform the required actions, please follow the steps on http://help.sap.com/saphelp_nwidmic_80/helpdata/en/66/b9be6cac10458b8bd5aeaae1ef276f/content.htm.   
When using the IDM RDS package you have to consider carefully which notifications you want to use for which events during provisioning. There are lots of standard notifications provided by the standard SAP Provisioning Framework as described in above documentation.
The notification package of the rapid-deployment solution is deployed on the system and the notification templates have been uploaded like described in Error! Reference source not found.

### 3.2.2 Maintain the error notification constants of package com.sap.rds.idm.core as described in section Changing Settings of Standard Attributes

It is recommended to check (and if needed change) some settings of standard SAP IDM attributes for better usability.
* Open the _Identity Management Developer Studio_ (Eclipse)
* Go to your active identity store, choose the following navigation path: _Identity Store Schema_ --> _Attributes_ or _Identity Store Schema_ --> _Entry Types_  
* Open the attributes / entry types as listed below and change the recommended settings as shown in the table below
* For more details about the different settings please have a look at the official documentation in the SAP Help Portal

<table>
<tbody>
<tr>
<td>&nbsp;Attribute / Entry Type</td>
<td>Recommended Settings</td>
</tr>
<tr>
<td>&nbsp;MXREF_MX_PRIVILEGE</td>
<td>
<p>&nbsp;Tab <em>Presentation</em>:</p>
<ul>
<li>Activate <em>Show Search Field</em></li>
<li>If needed activate <em>List entries on Load</em></li>
</ul>
<p>&nbsp;Tab <em>Assignments</em>:</p>
<ul>
<li>Activate <em>Show Advanced Search</em></li>
</ul>
&nbsp;Set <em>Status Filter</em> to <em>All</em></td>
</tr>
<tr>
<td>&nbsp;MXREF_MX_ROLE</td>
<td>&nbsp;Same as MXREF_MX_PRIVILEGE</td>
</tr>
<tr>
<td>&nbsp;MXREF_MX_GROUP</td>
<td>
<p>&nbsp;Tab <em>Presentation</em>:</p>
<ul>
<li>Activate <em>Show Search Field</em></li>
</ul>
&nbsp;If needed activate <em>List entries on Load</em></td>
</tr>
<tr>
<td>&nbsp;MXREF_MX_DYNAMIC_GROUP</td>
<td>&nbsp;Same as MXREF_MX_GROUP</td>
</tr>
<tr>
<td>&nbsp;MXMEMBER_MX_PERSON</td>
<td>&nbsp;Same as MXREF_MX_PRIVILEGE</td>
</tr>
<tr>
<td>&nbsp;MX_ASSIGNMENT</td>
<td>&nbsp; Tab <em>Presentation</em>:
<ul>
<li>Activate <em>Show Search Field</em></li>
<li>If needed activate <em>List entries on Load</em></li>
<li><em>Number of Lines: 10</em></li>
</ul>
<p>&nbsp;Tab <em>Assignments</em>:</p>
<ul>
<li>Activate <em>Show Advanced Search</em></li>
<li>Set <em>Status Filter</em> to <em>All</em></li>
</ul>
&nbsp;Activate <em>Include Direct Assignments Only</em></td>
</tr>
<tr>
<td>&nbsp;MX_PERSON</td>
<td>&nbsp; Tab <em>Attributes</em>:
<ul>
<li>MXREF_* attributes &agrave; button <em>Edit Property</em></li>
<li>Check and adapt the settings based on your requirements</li>
</ul>
&nbsp;Please be aware that not all MXREF_* attributes have the <em>Edit&nbsp; &nbsp;Property</em> button enabled</td>
</tr>
<tr>
<td>&nbsp;MX_ROLE</td>
<td>&nbsp;Same as MX_PERSON</td>
</tr>
</tbody>
</table>   

![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158776372-76d2913c-a014-4fb7-92aa-f79a17a5364f.png)  
The option _List entries on Load_ can lead to negative performance impacts, especially on the attribute MX_ASSIGNMENT, because this attribute is calculating the whole assignment hierarchy on load. It is still recommended to activate this option but in case the performance of the user interface is influenced negatively when loading UI forms, showing one of the attributes mentioned above, it might need to be deactivated again. In this case the attribute values are only loaded when clicking the Search button in the according UI forms.

![Lustiges kleines Textfeld](https://user-images.githubusercontent.com/92148547/158776584-5ec616a5-fd8b-4f7f-b782-902afdc52436.png)  
The _Status Filter_ setting allows you to see assignments that are not in status OK (for example pending and failed assignments). It might be confusing for the end user to not see them, for example if they want to apply for a role that they don’t see (because the state is pending) but can also not request because they are requested already. Thus why it is recommended to set the _Status Filter_ always to _All_, on all reference attributes used.


### 3.2.3 Initial Configuration of Folder Structure  

To be able to execute mass administration jobs and certain system setup jobs, it is required to create folders in the file system that the dispatcher can access and configure the package constants of package com.sap.rds.idm.mass.administration accordingly (see section 3.1.3 SettingIDMRDSPackageConstants).  
1. Create a folder in your file system for file downloads (either on the SAP Identitiy Management server directly, or as a network share that is accessible from the SAP Identitiy Management server) (for example, _D:\IDM_WORKAREA\DOWNLOAD_)
2. Create a folder in your file system for file uploads (either on the SAP Identitiy Management server directly, or as a network share that is accessible from the SAP Identitiy Management server) (for example, _D:\IDM_WORKAREA\UPLOAD_)
3. Create a folder to store mail attachments temporarily (either on the SAP Identitiy Management server directly, or as a network share that is accessible from the SAP Identitiy Management server) (for example, _D:\IDM_WORKAREA\TEMP_)
4. Create the necessary folder structure as shown on figure Figure 3 - Folder Structure on File  below (for example, _D:\IDM_WORKAREA\DOWNLOAD\IDENTITY_). Necessary folders are:

![Bild Seite 27-1](https://user-images.githubusercontent.com/92148547/158779988-846f2d19-c372-42bf-a579-18158ec0de26.PNG)  


![Bild Seite 13](https://user-images.githubusercontent.com/92148547/158780018-3aa8da86-b7da-43ec-86b6-1b97a91d986f.png)  
**Figure 3 - Folder Structure on File System**  

![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158780101-c05b5945-2f47-40d5-af35-108ea3d57061.png)   
The operating system user in which name the dispatchers are executed, needs to have full access to those folders in order to create, manipulate or read files (for example the windows system user of the system the dispatchers are running on).

![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158780101-c05b5945-2f47-40d5-af35-108ea3d57061.png)    
Be aware of the different syntax of file system paths on Windows and UNIX based systems.  


![Leuchte](https://user-images.githubusercontent.com/92148547/158780184-becd1cc6-c24d-489a-a31d-224fcf330741.png)   
Other sub folders might be required later, if custom mass administration jobs are created for other entry types (more about custom mass administration jobs in section.   
Setting IDM RDS Package Constants.


### 3.2.4 The Script sapc_sendNotification  

The script sapc_sendNotification (content of the package _com.sap.rds.idm.core_) is an enhanced version of the script _sap_sendNotification_ of the standard notification package. The enhancements are:  
* Ability for context variables bigger than 2000 characters (uGetContextVar and uSetContextVar only support up to 2000 characters).  
* Skipping approval complete notification if further approval tasks are outstanding for the current assignment. This is useful if the approval workflow is dynamic and can end at different points.  
* Possibility to replace host and port in approval URL   
* sapc_sendNotification supports notification parameters containing HTML coding. Those parameters will have same naming convention as others in the template (PAR_...) but the context variable has to be of name #MSG_HTML_PAR_... instead of #MSG_ PAR_... .  

It is not possible to change the notification process for standard provisioning notifications (for example user creation or authorization assignments). If one of the mentioned enhancements is required in the standard notification on provisioning events, it is necessary to replace the content of the script sap_sendNotification with the content of sapc_sendNotification. Thus but requires a change in the standard package and should only be performed if necessary.
On all other events like approval processes the notification process can be maintained and thus set to the notification process of the rapid-deployment solution in order to make use of those enhancements.  

### 3.2.5 Customize E-Mail Templates  

Notification templates can be maintained in the Monitoring and Administration interface of SAP Identity Management in the tab _Message Template_. The template categories and templates created by the steps executed in UploadNotificationTemplates are visible here and can be adapted to project needs.  


![3 2 5](https://user-images.githubusercontent.com/101656115/159237318-162ae387-ce74-4f1b-bd51-60cecbd9762f.PNG)     

![Leuchte](https://user-images.githubusercontent.com/92148547/158781197-07eedcc3-08b6-4f0f-920b-8560553cfd9c.png)   
Own notification templates can be created as well if this is required. The context variable #MSG_TEMPLATE needs to be set to the name of the template (example: uSetContextVar("#MSG_TEMPLATE", "SAPC Report Result");). A detailed example of the adaption of notification templates and the usage of its context variables can be found here: http://scn.sap.com/community/idm/blog/2014/03/06/using-the-assignment-notification-template-for-non-assignment-messages.

![Leuchte](https://user-images.githubusercontent.com/92148547/158781197-07eedcc3-08b6-4f0f-920b-8560553cfd9c.png)      
The notification context variable PAR_SAPC_PASSWORD can also be used in standard notification templates, if the password reset has been initialized by the RDS process of package com.sap.rds.forms.default.  

### 3.2.6 Job Error Handler  
The Job error handler is a script that is writing job errors only into a file that will not be reset automatically on every job execution. The file name is _SAPC_Error_Log.txt_ and it is located in the runtime folder of the job (%$ddm.ddmpath%).
If that file exists it will be used later for the notification (see Job Result Notification).

* ![Leuchte](https://user-images.githubusercontent.com/92148547/158781197-07eedcc3-08b6-4f0f-920b-8560553cfd9c.png)  
The reason why mail notifications are not send by that script itself is, that notifications would be send as much as errors occur during execution of the job.  
* ![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158781660-b797e151-770b-4b14-9b32-577bcfc9ebce.png)  
Even though those files only capture errors, they will keep growing over time if job errors occur frequently. In that case, a frequent cleanup has to be setup, either as an SAP IDM job or as an operating system script).  

In order to make use of that script in your job, it needs to be linked into the job scripts and set as script to be called in case of error on _Logging_ section of the job properties.  

![Bild Seite 29-1](https://user-images.githubusercontent.com/92148547/158781953-5a34617d-be63-414d-8a38-f885dace9225.png)  
**Figure 8 - Set Job Error Handler Script**   


### 3.2.7 Job Result Notification  
After the completion of a job, a notification can be send to an administrator user, informing about the job result and errors by sending the log files (DSE log, Job log and SAPC_Error_Log).  
In order to activate the notification on job results, link the script _sapc_sendJobLog_ of package _com.sap.rds.idm.core_ into the scripts of your job. Copy the pass SAPC Send Final Job Error Mail from job _SAPC Send Final Job Error Mail_ of package _com.sap.rds.idm.core_ at the end of the job to be monitored and remove the prefix Copy of.  

### 3.2.8 SAP PF Notifications  
The standard notifications of the SAP Provisioning Framework can be used and might be combined with the IDM RDS package notification for the Password Reset scenario.
An overview about the SAP IDM standard notifications is available at the following link:
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/66/b9be6cac10458b8bd5aeaae1ef276f/content.htm?frameset=/en/b0/7ffcc98fc24bb4aa7079da64754126/frameset.htm
When you are using the RDS notifications you should disable the respective standard notification (_NOTIFYEVENT_PASSWORD_CHANGED_ --> _PF Changed password notification_).  



***

***


# 4 System Connectivity - Source Systems
## 4.1 SAP HCM Integration  
If you want to connect an SAP HCM System as your source system for personnel records being loaded as identity data into the SAP IDM system you have to configure the integration based on the standard SAP Provisioning Framework and following the standard documentation available at:
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/0c/0075a4a025422587257d16b22461ea/content.htm?frameset=/en/66/b9be6cac10458b8bd5aeaae1ef276f/frameset.htm  
* ![Leuchte](https://user-images.githubusercontent.com/92148547/158781197-07eedcc3-08b6-4f0f-920b-8560553cfd9c.png)  
It is possible to handle the persons of the HCM system and the SU01 ABAP users separately. This might be necessary if not all persons have an SU01 account on the HCM system. This can be achieved by creating two separate repositories, one representing the HCM system (must be of type ABAP Business Suite) and one representing the underlying ABAP stack for the SU01 users, whereby the constant _NO_USER_ACCOUNT_ is set to 1 on the repository representing the HCM system.  
* ![Leuchte](https://user-images.githubusercontent.com/92148547/158781197-07eedcc3-08b6-4f0f-920b-8560553cfd9c.png)  
Manager information are stored in the attribute MX_PERSONNEL_NUMBER_OF_MANAGER. It is recommended to create an event process resolving the person to that personnel number and storing it on the attribute MX_MANAGER. An example implementation can be found in the folder Attribute Modification Handler of package _com.sap.rds.idm.core_ with the name _SAPC Handle MX_FS_PERSONNEL_NUMBER_OF_MANAGER_.  

## 4.2 Microsoft Active Directory / LDS  

If you want to connect Microsoft Active Directory or LDS as your source system for user / identity data please follow the configuration steps to connect the system as backend system as described in chapter Connecting Microsoft Active Directory / LDS.  
The difference compared to using this system just as a backend system is that you clearly have to configure the _Initial Load Job / Update Job_ accordingly to meet the projects requirements and allow local changes on the system to be reflected into SAP IDM. When using the system just as backend system you normally would not consider / allow local changes (or just in a limited manner).  
Typical examples for such modifications are:  
* Modify trigger on SYSTEM privilege  
* Creation and/or assignment(s) of ACCOUNT and SYSTEM privilege  
* Creation and/or assignment(s) of privileges  
* Setting of attributes (such as ACCOUNT attribute)  
* Eventing on privileges  

## 4.3 SAP AS ABAP  

If you want to connect an SAP AS ABAP system (special case: SAP CUA – Central User Administration) as your source system for user / identity data please follow the configuration steps to connect the system as backend system as described in chapter Connecting an SAP AS ABAP System.   
The difference compared to using this system just as a backend system is that you clearly have to configure the _Initial Load Job / Update Job_ accordingly to meet the projects requirements and allow local changes on the system to be reflected into SAP IDM. When using the system just as backend system you normally would not consider / allow local changes (or just in a limited manner).  
Typical examples for such modifications are:  
* Modify trigger on SYSTEM privilege  
* Creation and/or assignment(s) of ACCOUNT and SYSTEM privilege 
* Creation and/or assignment(s) of privileges   
* Setting of attributes (such as ACCOUNT attribute)  
* Eventing on privileges  

## 4.4 SAP AS Java  
If you want to connect an SAP AS Java system / SAP Enterprise Portal as your source system for user / identity data please follow the configuration steps to connect the system as backend system as described in chapter Connecting an SAP AS Java System.
The difference compared to using this system just as a backend system is that you clearly have to configure the Initial Load Job / Update Job accordingly to meet the projects requirements and allow local changes on the system to be reflected into SAP IDM. When using the system just as backend system you normally would not consider / allow local changes (or just in a limited manner).
Typical examples for such modifications are:  
* Modify trigger on SYSTEM privilege  
* Creation and/or assignment(s) of ACCOUNT and SYSTEM privilege 
* Creation and/or assignment(s) of privileges   
* Setting of attributes (such as ACCOUNT attribute)  
* Eventing on privileges  

## 4.5 SAP SuccessFactors   
To use SAP SuccessFactors as your source system please follow the configuration steps of the standard documentation:
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/bc/7c98740824425494df38ec8a428e97/content.htm?frameset=/en/f9/0d3de3dc0f47c6bbcc17c4e83f27f7/frameset.htm

## 4.6 Text File Based Upload  
If you want to use a text file as the source of user / identity information (for instance based on the file extract from another system that cannot easily be integrated directly with SAP IDM) you can either use and adapt the already existing IDM RDS mass administration job SAPC Identity Upload – Creation or you have to create the respective upload job(s) yourself.   



***



***


# 5 System Connectivity - Backend Systems  

The following chapters provide details on how to connect the different supported backend systems to the SAP IDM system.

## 5.1 General Rules 
#### 5.1.1 Job Execution General  
Please be aware of the following exceptions and special cases when executing the jobs described in the next chapters:
* In certain jobs a cleanup of existing temporary database tables is performed at the beginning. During the first execution of such jobs (when those temporary database tables do not exist yet) you might see error messages like this:
  *  SQL Update failed. SQL:delete from sapc_recon_ADDEMO_idm_users
java.lang.Throwable: Invalid object name 'sapc_recon_ADDEMO_idm_users'.  

### 5.1.2 Initial Load Job  
The following specialties have to be considered when executing the _Initial Load_ job of any given backend system.  
* ![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158785522-d883969c-3727-4ce0-a65c-5bc60e7431f0.png)  
Certain information will be stored globally (repository independent) but might differ between the repositories. An identity, for example, can have different display names on different systems. Global information will only be set on new users (users that will be created in SAP IDM by the load job itself). Existing users will only be updated with their system specific attributes. That means, the information loaded from the first backend system has higher priority than information from systems that are connected to SAP IDM later. The system with the most accurate data should typically be chosen to be connected first. 

* ![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158785522-d883969c-3727-4ce0-a65c-5bc60e7431f0.png)  
The _Initial Load_ job has been designed to be executed once only. If it is required to synchronize information from the backend system into SAP IDM more than once or regularly, the _Update Job_ needs to be utilized.  

* ![Leuchte](https://user-images.githubusercontent.com/92148547/158785474-aa9ed253-c72c-44f2-b055-a3b356eabcd9.png)  
It is possible that the _Initial Load_ job needs to be adapted. If this is required, it is recommended to create a copy of the job in a custom package. In order to be able to copy the job to your custom package it is required to check out the RDS package where the job needs to be copied from. Nevertheless, that checkout can be reverted by choosing the option _Revert Package_ from the context menu of the package after the job has been copied.  

![Bild Seite 34](https://user-images.githubusercontent.com/92148547/158785911-20b3230e-3575-4d2f-b43a-f2632e9dc90e.png)  
              **Figure 9 - Reverting a Package**  


* ![Leuchte](https://user-images.githubusercontent.com/92148547/158785474-aa9ed253-c72c-44f2-b055-a3b356eabcd9.png)  
The Initial Load job can be executed in several separate steps. This can be done by enabling the pass Enable this pass to interrupt the execution of the job at this point, to stop the execution in between. This requires the package that contains the job to be checked out.  
* ![Leuchte](https://user-images.githubusercontent.com/92148547/158785474-aa9ed253-c72c-44f2-b055-a3b356eabcd9.png)  
Check which value help data is required for your scenarios and enable or disable the passes as required. This requires the package that contains the job to be checked out. Example for SAP AS ABAP:
  *  Groups  
  *  Printer  
  *  License Type  
  *  Start Menu  


### 5.1.3 Update Load Job  
The following specialties have to be considered when executing the _Update_ job of any given backend system.  
* ![Leuchte](https://user-images.githubusercontent.com/92148547/158785474-aa9ed253-c72c-44f2-b055-a3b356eabcd9.png)  
The _Update_ job is utilizing the delta mechanism of SAP IDM, which automates handling of removed items like privileges and privilege assignments from the target system. It not only creates new privileges but also removes those that have been deleted from the target system.  

* ![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158786872-92d5e476-ba15-4d5b-8411-23aba75272fb.png)  
The delta mechanism has a security function to prevent malfunction. It has a maximum of items to be deleted. For example if no roles could be read from a connected system, IDM will not delete all roles for that system but print a warning message in the job log informing about the not performed delete operations due to overstepping delta limitations. If this is the case you can either temporarely increase the limit of items allowed to be deleted, or clean up removed items manually (for example by deleting a bunch of roles with a custom job).
The chance of this issue to arise is high during authorization management projects.  

* ![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158786872-92d5e476-ba15-4d5b-8411-23aba75272fb.png)  
The _Update_ job is utilizing the build in delta mechanism of SAP IDM. This allows IDM to automatically delete privileges and privilege assignments in the database, if they have been deleted on the target system during the execution of the _Update Job_. If the execution fails, it is recommended to reset the delta in order to avoid malfunction of the job. If this is required to be done, the job “SAPC – [repository type] Reset Delta” needs to be executed from the _Administration and Monitoring Interface_ as described in ExecuteRepositoryJob.  

* ![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158786872-92d5e476-ba15-4d5b-8411-23aba75272fb.png)  
The _Update_ Job can be enabled to read modified user attributes (that have been changed locally on the backend system) into SAP IDM. This can be done in the pass that is writing the user data to the SAP IDM identity store (example for SAP AS ABAP: _WriteABAPUsers [modified]_). By default all attributes are configured in a way that only new entries will be written but already existing entries will not be updated. You have to enable each attribute (by removing the dot in front of the attribute) that is needed based on customer requirements.   


### 5.1.4 System Privilege Settings  
The system privilege, which is created by the Initial Load job is holding a reference to all attributes that are update relevant (MODIFY event) for the according system. This means, if one of those attributes is changed at an identity, SAP IDM will trigger a modify event to synchronize that change to the connected system. It is possible to adapt the list of preconfigured attributes in the pass _Update System Privilege trigger attributes [modified]_. This requires the package that contains the job to be checked out.  
* ![Leuchte](https://user-images.githubusercontent.com/92148547/158785474-aa9ed253-c72c-44f2-b055-a3b356eabcd9.png)  
You can either include a list of attributes by using the _script sap_core_setPrivilegeModifyTriggerAttributes_, or you can exclude a list of attributes by using the script _sap_core_setPrivilegeModifyTriggerIgnoreAttributes_.
A good approach is to use as few as possible to avoid unnecessary events being triggered in the system.  

An overview about the system specific attributes of the IDM RDS package and a copy and configuration template for each supported repository type can be found in document _IDM_RDS_List of system specific attributes.xlsx_ available in IDM RDS package folder “_Examples_”.  

### 5.1.5 Handling of System Specific Attributes  
The IDM RDS package supports the handling of system specific attributes for each connected backend system. This means that you can have a global attribute value for a given attribute and a system specific attribute value for the same attribute.
A good example for this logic is the validity and the lock status of a user:  
* The user can have a global validity like this:  
  *  Valid from (MX_VALIDFROM):		01.01.2016    
  *  Valid to (MX_VALIDTO):		31.12.2020    
  *  Lock status (MX_LOCKED):		unlocked     

* But for one special consolidation system the user has to be locked and limited for a given time period; to support such use cases the system specific attributes can be used. Let’s say the consolidation system is called BST100 and the system specific attributes for this system can have the following values:  
  *  Valid From BST100:	01.01.2016  
     *  Attribute Name: SAPC_IDEN_REP_VALIDFROM_BST100  
  *  Valid To BST100:		31.05.2016    
     *  Attribute Name: SAPC_IDEN_REP_VALIDTO_BST100       
  *  Lock status BST100:	locked    
     *  Attribute Name: SAPC_IDEN_REP_DISABLED_BST100     

When SAP IDM provisions the user data to the backend system the logic how to retrieve which attribute values should be written works like this:  
* First IDM checks if there is a system specific attribute value for the given attribute and the given system; if yes this system specific value is used    
* If no system specific value is available it checks for the respective global attribute value; if no global attribute value is available nothing will be written  
* That means the system specific attribute value has a higher priority than the global attribute value  

What happens if global attribute values are changed in SAP IDM?  
* You can configure certain global attributes (depending on your requirements) in a way that a global attribute value is automatically inherited to the system specific attributes  
* How to configure this eventing is described in chapter 3.1.9 - Enable Attribute Eventing   

The system specific attributes are created by the Initial Load job for each repository.
The list of system specific attributes that are created and supported by the standard IDM RDS package configuration are described in document IDM_RDS_List of system specific attributes.xlsx provided in IDM RDS Package folder “Examples”.

## 5.2 Connecting an SAP AS ABAP System
### 5.2.1 General Information 
The connectivity to an SAP AS ABAP system is based on the standard SAP Provisioning Framework containing specific enhancements. For the general usage of the SAP Provisioning Framework, you can refer to the standard documentation that describes the architecture, technical overview, and detailed configuration of SAP Provisioning Framework here:  
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/ce/3f5d445c824350b8a3a436ff7ede3f/content.htm?frameset=/en/ce/3f5d445c824350b8a3a436ff7ede3f/frameset.htm  

The subsequent sections in this guide contain detailed information about settings specific to this solution package. When going through these steps, the reader is assumed to be familiar with the standard SAP Provisioning Framework.
Please make yourself familiar with the restrictions that apply to all connectors and to SAP AS ABAP connector only.    
Restrictions that Apply to All Connectors: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e5/4b384d2cc14813891fb687bbe3d587/content.htm  
Restrictions for SAP AS ABAP System Connectors:
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/20/14e54bf1e2424dbd70e1b51fab6cd3/content.htm  
 
### 5.2.2 Repository Type ABAP and ABAP Business Suite  
Repository types are similar to what was called repository templates in previous versions of SAP Identity Management.    
There are two different repository types that can be used in order to connect an ABAP system to SAP Identity Management: _SAPC_ABAPSystem_ and _SAPC_ABAPBusinessSuite_. A brief explanation about the differences between those packages can be found in the following section. A more detailed explanation can be found in the document _DL0_IDM80_BB_ConfigGuide_EN_XX.docx_ (Master Guide).  
Both types support dual stack systems and connection via message server as well as connection via load balancing and come with the same set of jobs and functionalities.

#### Repository Type SAPC_ABAPSystem 
* Using Java Class toSAP which is calling RFCs in the connected ABAP system.  
* Backwards compatible to all R/3 versions.  
* Incapable to handle:  
  *  Delta role and profile assignment (to only add or remove roles or profiles that have been changed, without full overwrite of the user).  
  *  BAPI filters for user exits and Business Suite capabilities (for example to maintain HCM communication information or CRM business partner via Identity Management)   

#### Repository type SAPC_ABAPBusinessSuite
Using Java Class toSAPidentity which is calling BAPIs in the connected SAP AS ABAP systems. It is required to be chosen if you want to utilize business suite capabilities or provision delta role or profile assignments.  
It is required for the connected system to be of version NetWeaver 7.0 EHP 1 (or complementary) at least if this connector is chosen. A full list of required SP levels for the different NetWeaver versions can be found in version note 1469551.  
This connector cannot be used connecting a CUA source system to SAP Identity Management.  

### 5.2.3 Preparation Steps
Before you can connect an SAP AS ABAP system to SAP Identity Management, you need a service user that is used to establish the connection.  
To create the service user, you create a custom copy of the PFCG role _SAP_BC_SEC_IDM_COMMUNICATION_ and rename it to a custom role, such as _Z_SAP_BC_SEC_IDM_COMMUNICATION_.

#### Procedure

1. In the SAP Easy Access menu, choose the Create role pushbutton or access transaction **PFCG**.
2. Enter the name of the delivered standard role: **SAP_BC_SEC_IDM_COMMUNICATION**.
3. To copy the standard role, choose Copy role and enter a new name: **Z_ SAP_BC_SEC_IDM_COMMUNICATION**.  
* ![Ausrufezeichen](https://user-images.githubusercontent.com/92148547/158800918-f41eac83-029d-4dbe-9b43-0c45305769ce.png)  
Do not change the delivered standard roles (SAP_*), but rather only the copies of these roles (Z_*). Otherwise, the standard roles that you have modified will be overwritten by newly delivered standard roles during a later upgrade or release change.  
4. Choose _Change_.
5. On the Authorizations tab, choose _Change authorization data_.
6. To display the names of authorization objects, choose: _Utilities_ → _Settings_ → Show _Technical Names On_
7. Choose _Change Authorization Data_.
8. Choose Manually and add the authority object _S_TABU_NAM_.
9. Enter the following values:   
<table>
<tbody>
<tr>
<td>&nbsp;Field Name</td>
<td>User Action and Values</td>
</tr>
<tr>
<td>&nbsp;Activity</td>
<td>03 (Display)</td>
</tr>
<tr>
<td>Tables names</td>
<td>TUTYPNOW, USR02, USR04, USH02, USH04, AGR_AGRS, AGR_DEFINE, AGR_1252</td>
</tr>
</tbody>
</table>  

10. Add **NC** to Table _Authorization Group_ of authorization object _S_TABU_DIS_.
11. Navigation path to _S_TABU_DIS_ → open node _Basis_: _Administration → Table Maintenance_ (via standard tools such as SM30)
12. Save and generate the profile for the role.
13. To create the service user, access transaction SU01 and assign the new custom role _Z_SAP_BC_SEC_IDM_COMMUNICATION_. You should select user type _Service_ for this user to exclude it from password change intervals.

  * ![Leuchte](https://user-images.githubusercontent.com/92148547/158801924-843f05ef-fbf8-4d5f-82b3-96dc422f200b.png)  
If the communication user is supposed to write back Infotype 105 information system user name and mail address (0001 and 0010), please assign a copy of the role SAP_HR_COMM_IDM_INTEGRATION to the communication user as well.  
  * ![Leuchte](https://user-images.githubusercontent.com/92148547/158801924-843f05ef-fbf8-4d5f-82b3-96dc422f200b.png)  
If the assigned role does not provide all necessary authorizations, check SAP Note 1691375 for additional information and necessary enhancements of the authorizations (which are dependent on the back-end system release).  

### 5.2.4 Cleanup of Inconsistencies in the ABAP System

SAP Identity Management is loading user management data from the back-end system. In some cases, there are inconsistencies on the SAP AS ABAP system, which need to be corrected before running the initial load job.  
If these inconsistencies are not corrected, the initial load job will still run, but error messages will be raised for certain issues. Potential issues are:  
* Users are assigned to license types that do not exist anymore in the back-end system
* Users are assigned to roles that do not exist anymore in the back-end system
* Users have the same role assigned several times with overlapping assignment dates  
Inconsistencies related to role assignments can be corrected as described here http://help.sap.com/saphelp_nwidmic_80/helpdata/en/8c/ab0b1b96b8492688f8e76114f347a6/content.htm.  
Inconsistencies related to license types can be corrected using transaction **/nUSMM**.  

### 5.2.5 Creating the SAP AS ABAP Repository
Before connecting an SAP AS ABAP system to SAP Identity Management, the notes and remarks on the official help page regarding creation of repositories should be considered. This information can be found here:  
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/9d/a17e94cf624066a5958322c07139a6/content.htm?frameset=/en/e1/312e41e4a34f09a43924c49ca30ea6/frameset.htm  
#### Procedure
1. In the _Administration and Monitoring_ interface for Identity Management (http(s)://[host]:[port]/idm/admin) open the tab _System Configuration_.
2. Make sure _Repositories_ is selected in the left hand pane of the screen.
3. Click the _Create_ button in the second level navigation and chose _Create New Repository_ from the pop up menu.   
![Figure 10](https://user-images.githubusercontent.com/101656115/159242355-bcc0f20d-af4f-4a32-9cee-ae00a6705394.png)           
**Figure 10 - Create SAP AS ABAP Repository**  
4. Select SAPC_ABAPSystem or SAPC_ABAPBusinessSuite from the selection menu in the popup window. Enter a name and a description for the repository to be created.    

![Figure 11](https://user-images.githubusercontent.com/101656115/159242418-e757feae-624f-472f-aa61-119f03a72f13.png)    
**Figure 11 - Define SAP AS ABAP Repository**  
5. Click _OK_.   
6. Select the repository created by you in the upper table and set the connection information in the table in the bottom of the page. Necessary information that are required to be maintained are described here (sections about repository constants):   
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/fe/47443874bb47a3b313c48cd68ad21c/content.htm.  
7. Maintain additional (RDS specific) information as described in the table below:   
<table>
<tbody>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;Name</td>
<td style="height: 23px;">Current Value</td>
<td style="height: 23px;">Description</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;MX_REQ_PRIV_NOMASTER_TASK</td>
<td style="height: 23px;">&nbsp;SAPC No Master Process</td>
<td style="height: 23px;">Process that will be called if the account privilege is missing on an identity. The default process will assign the missing account privilege automatically and thus trigger the creation of the user after an assignment has been added. Remove the process if that is not wanted.</td>
</tr>
<tr style="height: 23.5px;">
<td style="height: 23.5px;">&nbsp;SAPC_REP_PRODUCTIVE</td>
<td style="height: 23.5px;">&nbsp;(TRUE - CheckBox)</td>
<td style="height: 23.5px;">Enable if repository should be active in the system (for instance to be displayed in forms: <em>Reset Password, Enable/Disable Identity</em>)</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;SAPC_REP_DISPLAYNAME</td>
<td style="height: 23px;">&nbsp;</td>
<td style="height: 23px;">Display name of the repository, used in user interfaces for end users.&nbsp;</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;SAPC_LOAD_FILTER_*</td>
<td style="height: 23px;">&nbsp;</td>
<td style="height: 23px;">
<p>Those constants can be used to filter objects to be read. If for example only Z_* roles should be read a filter value for SAPC_LOAD_FILTER_ROLE would be &ldquo;where uniquename like 'Z_%'&rdquo;<br /> Can also be used like blacklist, if for examples test users shall not be loaded the filter value for SAPC_LOAD_FILTER_USERS would be &ldquo;where logonuid not like 'TMP_%' or logonuid not like 'Z_TEST%'&rdquo;</p>
</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;</td>
<td style="height: 23px;">&nbsp;</td>
<td style="height: 23px;">!!! Depending on your database type and the way you loaded your data into SAP IDM please be aware of lowercase / uppercase during filtering and adapt your filter accordingly. !!!</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;SAPC_LOAD_SKIP_CHANGES_FROM_BE</td>
<td style="height: 23px;">&nbsp;true</td>
<td style="height: 23px;">This flag is used to control whether the update load job is loading changes on user from the connected systems (false). If it is true (default), only roles, profiles and additional user information will be read from the SAP AS ABAP system. If it is false, also changes on attributes and role or profile assignments will by synchronized back into SAP IDM.</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;SAPC_PROVISION_DELTA</td>
<td style="height: 23px;">&nbsp;false</td>
<td style="height: 23px;">
<p>Only available for SAP AS ABAP Business Suite connector.</p>
This flag is used when provisioning authorization assignments, to determine whether only the change (added removed assignment) will be provisioned (true) or all user assignments will be overwritten on the target system (default behavior).</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;SAPC_PROVISION_VALIDITY</td>
<td style="height: 23px;">&nbsp;true</td>
<td style="height: 23px;">Determine whether or not validity dates on assignments should be provisioned into the target systems.</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;SAPC_NO_CREATE_ON_MODIFY</td>
<td style="height: 23px;">&nbsp;false</td>
<td style="height: 23px;">Determine whether the user creation sjould fail, if a user already exists. For more information please refer to note <a href="https://launchpad.support.sap.com/#/notes/2940838">2940838</a></td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;SAPC_RFC_TRACE_ENABLED</td>
<td style="height: 23px;">&nbsp;false</td>
<td style="height: 23px;">Enable RFC trace as described in note <a href="https://launchpad.support.sap.com/#/notes/1642374">1642374</a> without the need to check out the package</td>
</tr>
</tbody>
</table>  

### 5.2.6 Repository Jobs for SAP AS ABAP  
In the following section the repository type jobs are described in the order that they are supposed to be executed. All jobs exist for both SAP AS ABAP repository types (only the name differs whereby “AS ABAP” is replaced by “BusinessSuite” for the Business Suite connector).  
* _SAPC AS ABAP - Connection Test_: This job will check the connection to the system to be connected.  
* _SAPC AS ABAP - Read Help Values GLOBAL_: This job will load attribute value help information from the system and add them to the global attribute value help information in the database. This could be for example valid values for salutation like Mr.  
* _SAPC AS ABAP - Read Help Values SYSTEM SPECIFIC_: This job will load attribute value help information from the system and add them to the system specific attribute value help information in the database.  
* _SAPC AS ABAP – Initial Load_: This job synchronizes the information between the system to be connected and SAP IDM. Additionally, it will create system specific attributes and objects.
* _SAPC AS ABAP - Read Authorization Details_: This job reads additional information about ABAP authorization objects like the relation between single roles and composite roles.  
* _SAPC AS ABAP - Last Logon & Creation_: This job will read the following additional user information:  
  *  Last logon time of users.
  *  Creation date of users.
  *  Modify date and last modifying user of users.
  *  User lock due to too many failed logon attempts.  
  ![Leuchte](https://user-images.githubusercontent.com/92148547/158804957-44b201ea-f2d8-4c78-baae-723f0dd7ce7b.png)  
  Especially the user lock information are important to be synchronized as they are required to be known to SAP IDM for the user unlock and password reset scenario.  

* _SAPC AS ABAP – Update Job_: This job will read updated information from the SAP AS ABAP system to SAP IDM. This can be roles and profiles but also changes on the identities. Using the repository constant _SAPC_LOAD_SKIP_CHANGES_FROM_BE_ it can be defined whether changes on the identities should be synchronized back from the connected SAP AS ABAP system to SAP IDM or not. If not only master data like added and deleted privileges and value help data will be synchronized.    
* _SAPC AS ABAP – Reconciliation Report_: This job compares the data between SAP IDM and the given backend system and creates an HTML based report showing the differences.    
* _SAPC AS ABAP – Reset Delta_: This job resets the SAP IDM internal delta key information for the given backend system. It might be required after job failures occurred (for further information see chapter 5.1.3 - UpdateLoadJob).  

It is recommended to execute the jobs from the administration interface (http(s)://[host]:[port]/idm/admin) as described in the following:  
1. Select the tab _System Configuration_.  
2. Assure the item _Repositories_ are selected in the left pane.
3. Select the repository job, which should be to be executed from the table in the upper middle section.
4. Select the tab _Jobs_ from the lower middle section.
5. Select the job you want to execute and click on the button Run now.
6. Check the job log after the job has been executed. Use the _Details_ button to see the messages in the log after selecting it from the table in the lower middle section.  
![Bild Seite 41](https://user-images.githubusercontent.com/92148547/158807079-29ad20d8-5c87-4991-abd0-d8bb6e3a6a8a.png)  
**Figure 12 - Execute Repository Job in Admin UI**  

* ![Leuchte](https://user-images.githubusercontent.com/92148547/158807150-446d6db2-dcfe-47e9-80aa-9ecf278946ff.png)  
When executing the job _SAPC AS ABAP - Read Authorization Details_ it might happen that you receive error messages such as “Referenced value does not exist”. This is typically caused by inconsistent entries in the SAP AS ABAP system. Such inconsistencies have to be manually corrected in the backend system. More details and a description how to fix the issue can be found in SAP note 2108838.  

### 5.2.7 Post Load Configuration Steps
#### Manual Configuration of System Specific Attributes
The following steps are required to be performed manually:   
Changing of attribute SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository]:   
* Navigate to your Identity Store → _Identity Store Schema_ → _Attributes_ and open attribute _SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository]_.
* Choose the _Presentation_ tab. 
* Select the _Hide input_ checkbox and save the changes.  

![Bild Seite 42](https://user-images.githubusercontent.com/92148547/158819078-2dbc48b3-7ed6-4e1b-b3a4-be606a5cc7ab.png)  
**Figure 13 - Hide Encrypted Password**  

Changing of attribute SAPC_IDEN_REP_USER_CATEGORY_[repository]:    
* Navigate to your Identity Store → Identity Store Schema → Attributes and open attribute SAPC_IDEN_REP_USER_CATEGORY_[repository].
* Choose the _Presentation_ tab.  
* Change the presentation type to _MultiSelect_ and save the changes  



![Bild Seite 43](https://user-images.githubusercontent.com/92148547/158821646-70e31b1a-36f9-4f0f-a172-5e99bf6fb61d.png)  
**Figure 14 - Set Presentation Type MultiSelect**  


The following jobs should be scheduled to run on a frequent basis:  
* _SAPC AS ABAP – Update Job_: Depending on what changes are to be synchronized it is recommended to run the job every time there is changes in authorization objects expected (for example after role transport). If changes made to identities on the ABAP system itself need to be synchronized to SAP IDM, it is recommended to run the job more frequent (for example every night).   
* _SAPC AS ABAP - Read Authorization Details_: It is recommended to be executed after every run of the update job.   
* _SAPC AS ABAP - Last Logon / Creation_: Due to the importance of the synchronization of the lock state and its relatively low system load, it is recommended to run this job also during business hours (for example. every 2 hours).

It is mandatory to schedule those jobs for every repository. Follow the instructions:  
1. Open the IDM _Administration and Monitoring Interface_ on http(s)://[host]:[port]/idm/admin.
2. Go to tab _System Configuration_.
3. In the left hand pane select _Repositories_ and select the repository to schedule the job for from the upper table.
4. In the lower section of the page select the tabs _Jobs_ and chose the job to be scheduled.
5. Select a scheduling rule from the _Schedule Rule_ drop down menu that is set to On _Demand_ by default.
6. Save the setting and repeat it for other jobs and repositories.

![Bild Seite 44-1](https://user-images.githubusercontent.com/92148547/158825355-4d8deb4b-6342-460f-adc2-f1389a3c6026.jpg)  
**Figure 15 - Scheduling of Repository**  

## 5.3 Connecting an SAP AS Java System
### 5.3.1 General Information

The connectivity to an SAP AS Java system is based on the standard SAP Provisioning Framework containing specific enhancements. For the general usage of the SAP Provisioning Framework, you can refer to the standard documentation that describes the architecture, technical overview, and detailed configuration of SAP Provisioning Framework here:  
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/f9/0d3de3dc0f47c6bbcc17c4e83f27f7/content.htm   
  
The subsequent sections in this guide contains detailed information about settings specific to this solution package. When going through these steps, the reader is assumed to be familiar with the standard SAP Provisioning Framework.   
Please make yourself familiar with the restrictions that apply to all connectors and to SAP AS Java connector only.   
Restrictions that Apply to All Connectors: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e5/4b384d2cc14813891fb687bbe3d587/content.htm   
Restrictions for SAP AS Java System Connectors: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e1/8645dd31a44bdd95b0148cab621415/content.htm    

### 5.2.3 Preparation Steps  
To connect to an AS Java system, you need a technical user that is used to establish the connection. This technical user should only have the necessary authorizations in the back-end system. As of AS Java Release 6.40, the appropriate authorizations are provided with the UME action _UME.Spml_Write_Action_. There is also an action called _UME.Spml_Read_Action_ for read-only access. Prior to Release 6.40, the action to use is _MANAGE_ALL_COMPANIES_.  

#### Procedure  
Creating the service user:   
1. In the UME (User Management Engine) of the AS Java, create a new role. Select _Role_ → _Create Role_.
2. Select a name for your new role (for example, **Z_IDM_CONNECT**).
3. Go to the _Assigned Actions_ tab.
4. Search for *spml*.
5. Select _Spml_Write_Action_ and _Spml_Read_Action_, and choose _Add_.
6. Choose _Save_.
7. In the UME, create a new user. Select _User_ → _Create User_.
8. Enter a name, password, and e-mail address.
9. Set the _Security Policy_ to _Technical User_.
10. Go to the _Assigned Roles_ tab and assign your role that you created in step 2.
11. Choose _Save_.   

### 5.3.3 Creating the SAP AS Java Repository  
Before connecting an SAP AS Java system to SAP Identity Management, the notes and remarks on the official help page regarding creation of repositories should be considered. This information can be found here:   
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/9d/a17e94cf624066a5958322c07139a6/content.htm    

#### Procedure
1. In the _Administration and Monitoring_ interface for Identity Management (http(s)://[host]:[port]/idm/admin) open the tab _System Configuration_.
2. Make sure _Repositories_ is selected in the left hand pane of the screen.
3. Click the _Create_ button in the second level navigation and chose _Create New Repository_ from the pop up menu.   
![Bild Seite 45-1](https://user-images.githubusercontent.com/101656115/158847421-b21a55d8-9637-4ae9-b901-5d4eb316d8e1.png)   
**Figure 16 - Create SAP AS Java Repository**  
4. Select _SAPC_ASJavaDB_ from the selection menu in the popup window. Enter a name and a description for the repository to be created.    
![Figure 17](https://user-images.githubusercontent.com/101656115/159265421-561b3a0c-a079-4c0c-a1ce-50b2b32dbaa7.png)    
**Figure 17 - Define SAP AS Java Repository**  
5. Click _OK_.
6. Select the repository created by you in the upper table and set the connection information in the table in the bottom of the page. Necessary information that is required to be maintained is described here (sections about repository constants):      
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/f5/b72224836b41d19a70d99adf498cac/content.htm    
7. Maintain additional (RDS specific) information as described in the table below:     
<table>
<tbody>
<tr>
<td>&nbsp;Name</td>
<td>Current Value</td>
<td>Description</td>
</tr>
<tr>
<td>&nbsp;MX_REQ_PRIV_NOMASTER_TASK</td>
<td>SAPC No Master Process</td>
<td>Process that will be called if the account privilege is missing on an identity. The default process will assign the missing account privilege automatically and thus trigger the creation of the user after an assignment has been added. Remove the process if that is not wanted.</td>
</tr>
<tr>
<td>&nbsp;SAPC_REP_PRODUCTIVE</td>
<td>&nbsp;[TRUE (Checkbox - True)]</td>
<td>Enable if repository should be active in the system (for instance to be displayed in forms: <em>Reset Password, Enable/Disable Identity</em>)</td>
</tr>
<tr>
<td>&nbsp;SAPC_REP_DISPLAYNAME</td>
<td>&nbsp;</td>
<td>Display name of the repository, used in user interfaces for end users.</td>
</tr>
<tr>
<td>&nbsp;SAPC_LOAD_FILTER_*</td>
<td>&nbsp;</td>
<td>
<p>Those constants can be used to filter objects to be read. If for example only Z_* roles should be read a filter value for SAPC_LOAD_FILTER_ROLE would be &ldquo;where uniquename like 'Z_%'&rdquo;<br /> Can also be used like blacklist, if for examples test users shall not be loaded the filter value for SAPC_LOAD_FILTER_USER would be &ldquo;where logonuid not like 'TMP_%' or logonuid not like 'Z_TEST%'&rdquo;&nbsp;&nbsp;</p>
<p>&nbsp;</p>
<p>!!!<br />Depending on your database type and the way you loaded your data into SAP IDM please be aware of lowercase / uppercase during filtering and adapt your filter accordingly.&nbsp;&nbsp;</p>
<p>!!!</p>
</td>
</tr>
<tr>
<td>&nbsp;SAPC_LOAD_SKIP_CHANGES_FROM_BE</td>
<td>&nbsp;TRUE</td>
<td>This flag is used to control whether the update load job is loading changes on user from the connected systems (false). If it is true (default), only roles, profiles and additional user information will be read from the SAP AS Java system. If it is false, also changes on attributes and role or profile assignments will by synchronized back into SAP IDM.</td>
</tr>
</tbody>
</table>  

### 5.3.4 Repository Jobs for SAP AS Java   
In the following section the repository type jobs are described in the order that they are supposed to be executed.  
* _SAPC AS Java (Database) - Connection Test_: This job will check the connection to the system to be connected.  
* _SAPC AS Java (Database) – Initial Load_: This job synchronizes the information between the system to be connected and SAP IDM. Additionally it will create system specific attributes and objects.  
* _SAPC AS Java (Database) – Update Job_: This job will read updated information from the SAP AS Java system to SAP IDM. This can be roles and groups but also changes on the identities. Using the repository constant _SAPC_LOAD_SKIP_CHANGES_FROM_BE_ it can be defined whether changes on the identities should be synchronized back from the connected SAP AS Java system to SAP IDM.  
* _SAPC AS Java (Database) – Reconciliation Report_: This job compares the data in SAP IDM and the given backend system and creates an HTML based report showing the differences.  
* _SAPC AS Java (Database) – Reset Delta_: This job resets the SAP IDM internal delta key information for the given backend system. It might be required after job failures occurred (for further information see chapter 5.1.3 - UpdateLoadJob).  

It is recommended to execute the jobs from the administration interface (http(s)://[host]:[port]/idm/admin) as described in the following:  
1. Select the tab _System Configuration_.
2. Assure the item _Repositories_ is selected in the left pane.
3. Select the repository the job is to be executed for from the table in the upper middle section.
4. Select the tab _Jobs_ from the lower middle section.
5. Select the job you want to execute and click on the button Run now
6. Check the job log after the job has been executed. Use the _Details_ button to see the messages in the log after selecting it from the table in the lower middle section.   
![Bild Seite 47](https://user-images.githubusercontent.com/101656115/158850583-92d64c47-1b1b-45bf-a7d7-e2f4c160a275.png)   
**Figure 18 - Execute Repository Job in Admin UI**  

### 5.3.5 Post Load Configuration Steps   
#### Manual Configuration of System Specific Attributes  
The following steps are required to be performed manually:  
Changing of attribute SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository]:   
* Navigate to your Identity Store → _Identity Store Schema_ → _Attributes_ and open attribute SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository].  
* Choose the _Presentation_ tab.  
* Select the _Hide input_ checkbox and save the changes.     
![Bild Seite 48-1](https://user-images.githubusercontent.com/101656115/158851335-02e8d068-7469-4520-abe2-45f0dffdcbf8.png)   
**Figure 19 - Hide Encrypted Password**  

The following jobs should be scheduled to run on a frequent basis:  
* _SAPC AS Java (Database) – Update Job_     

It is mandatory to schedule those jobs for every repository. Follow the instructions:  

1. Open the IDM _Administration and Monitoring Interfac_e on http(s)://[host]:[port]/idm/admin.
2. Go to tab _System Configuration_.
3. In the left hand pane select _Repositories_ and select the repository to schedule the job for from the upper table. 
4. In the lower section of the page select the tabs _Jobs_ and chose the job to be scheduled.
5. Select a scheduling rule from the _Schedule Rule_ drop down menu that is set to _On Demand_ by default.
6. Save the setting and repeat it for other jobs and repositories.   

![Bild Seite 49](https://user-images.githubusercontent.com/101656115/158962570-be9f8d6c-b054-47e7-9617-ab20f60df7f2.png)   
**Figure 20 - Scheduling of Repository Job**


## 5.4 Connecting an SAP HANA System
### 5.4.1 General Information  
The connectivity to an SAP HANA system is based on the standard SAP Provisioning Framework containing specific enhancements. For the general usage of the SAP Provisioning Framework, you can refer to the standard documentation that describes the architecture, technical overview, and detailed configuration of SAP Provisioning Framework here:  
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/93/831fcc0ff044c78a0ad718ac9472be/content.htm?frameset=/en/f9/0d3de3dc0f47c6bbcc17c4e83f27f7/frameset.htm   
   
The subsequent sections in this guide contain detailed information about settings specific to this solution package. When going through these steps, the reader is assumed to be familiar with the standard SAP Provisioning Framework.    
Please make yourself familiar with the restrictions that apply to all connectors and to SAP HANA connector only.    
Restrictions that Apply to All Connectors: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e5/4b384d2cc14813891fb687bbe3d587/content.htm    
Restrictions for SAP HANA System Connectors:     
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/d1/ce4aa1928d4942b901dc2ba27261a7/content.htm    


### 5.4.2 Preparation Steps
To be able to connect to the SAP HANA system a specific database driver is needed to be installed on the machine(s) where the SAP IDM dispatcher(s) is/are running.       
**Procedure**      
Adding JDBC Driver in Identity Management Dispatcher Classpath:         
1. Download the latest available version of _ngdbc.jar_ file for HANA JDBC driver. It is delivered as part of the SAP HANA client at SAP Service Marketplace.    
2. Copy it to the system where the dispatcher(s) is/are running, for example in the Identity Center Java subfolder.    
3. Navigate to the folder “…\Identity Center\Service-Scripts” and open the [dispatcher_name].prop file(s) for all dispatchers.    
4. In the section DSECLASSPATH add the path to HANA JDBC driver ngdbc.jar file. For example:      
DSECLASSPATH=%DSE_HOME%/Java/DSE.jar:%DSE_HOME%/Java:%DSE_HOME%/Java/sapjco.jar:%DSE_HOME%/Java/sapjco3.jar:%DSE_HOME%/Java/ngdbc.jar    
5. Restart your dispatcher(s).     

To connect to an SAP HANA system, you need a technical user that is used to establish the connection. This technical user should only have the necessary authorizations in the back-end system as required for your use case.  

* ![Leuchte](https://user-images.githubusercontent.com/101656115/158963594-cea62417-0eb5-4a1a-8118-4939f6baf3a6.png)  
It is recommended to use HANA roles for provisioning of user assignments instead of assigning HANA privileges directly.  

* ![Leuchte](https://user-images.githubusercontent.com/101656115/158963594-cea62417-0eb5-4a1a-8118-4939f6baf3a6.png)   
_HANA Catalog Roles_ are also called _HANA Runtime Roles_ in the SAP IDM documentation. _HANA Repository Roles_ are also called _HANA Designtime_ Roles in the SAP IDM documentation. The main difference for provisioning of user assignments between those objects in SAP IDM is the value of attribute _MX_HANA_ROLE_TYPE_ (taken from _CREATOR_ column in SAP HANA):   
  *  **_SYS_REPO**: HANA Designtime Role; grantor during provisioning of the assignment done by the SAP IDM connector is _SYS_REPO     
  *  **Any other value**: HANA Catalog Role; grantor during provisioning of the assignment is the connection user entered in the SAP HANA repository in SAP IDM     
  
* ![Leuchte](https://user-images.githubusercontent.com/101656115/158963594-cea62417-0eb5-4a1a-8118-4939f6baf3a6.png)   
If you need to provision assignments to HANA System Privileges you have to enhance the permissions of the technical connection user. This user needs to be assigned to each HANA System Privilege that should be used and must have the flag “_Grantable to other users and roles_” enabled.   

More details can be found in this chapter of the official SAP IDM 8.0 documentation:   
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e7/5973d32b174ed7a2107dd5c680d1fb/content.htm   

**Procedure**   

Creating the service user:   
1. Open the SAP HANA Studio with a user who has the privileges for the SQL command below.
2. Run the following SQL commands (example):     
CREATE USER [name of technical user] PASSWORD [password];   
ALTER USER [name of technical user] DISABLE PASSWORD LIFETIME;    
GRANT MONITORING TO [name of technical user];    
GRANT ROLE ADMIN TO [name of technical user];    
GRANT USER ADMIN TO [name of technical user];    
GRANT EXECUTE ON GRANT_ACTIVATED_ROLE TO [name of technical user];    
GRANT EXECUTE ON REVOKE_ACTIVATED_ROLE TO [name of technical user];    
GRANT EXECUTE ON GRANT_APPLICATION_PRIVILEGE TO [name of technical user];    
GRANT EXECUTE ON REVOKE_APPLICATION_PRIVILEGE TO [name of technical user];    

### 5.4.3 Creating the SAP HANA Repository  
Before connecting an SAP HANA system to SAP Identity Management, the notes and remarks on the official help page regarding creation of repositories should be considered. This information can be found here:   
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/9d/a17e94cf624066a5958322c07139a6/content.htm?frameset=/en/e1/312e41e4a34f09a43924c49ca30ea6/frameset.htm    
**Procedure**   
1. In the _Administration and Monitoring_ interface for Identity Management (http(s)://[host]:[port]/idm/admin) open the tab _System Configuration_.
2. Make sure _Repositories_ is selected in the left hand pane of the screen.
3. Click the _Create_ button in the second level navigation and chose _Create New Repository_ from the pop up menu.   

![Bild Seite 51-1](https://user-images.githubusercontent.com/101656115/158965047-05112b5f-377a-4aed-b665-d08e03e3e0fe.png)  
**Figure 21 - Create SAP HANA Repository**  

4. Select _SAPC_SAPHANA_ from the selection menu in the popup window. Enter a name (length limitation of 6 characters when using Oracle as database) and a description for the repository to be created.  


![Figure 22](https://user-images.githubusercontent.com/101656115/159266258-7689e154-7b18-4c05-ac81-2d083fa0831f.png)      
**Figure 22 - Define SAP HANA Repository**  

5. Click _OK_.  
6. Select the repository created by you in the upper table and set the connection information in the table in the bottom of the page. Necessary information that are required to be maintained are described here (sections about repository constants):       
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/04/7fbe4916174a25b59e694d00555760/content.htm?frameset=/en/f5/b72224836b41d19a70d99adf498cac/frameset.htm     


* ![Ausrufezeichen](https://user-images.githubusercontent.com/101656115/158965343-929396f9-4f8e-4f39-aced-4629c70c8692.png)  
Please make sure to enter the user name (in SAP IDM configuration) to be used for the connection to the SAP HANA system in the same syntax (such as lower and uppercase) as created in the SAP HANA system.   

7. Maintain additional (RDS specific) information as described in the table below:  

<table>
<tbody>
<tr>
<td>&nbsp;Name</td>
<td>Current Value</td>
<td>Description</td>
</tr>
<tr>
<td>&nbsp;MX_REQ_PRIV_NOMASTER_TASK</td>
<td>SAPC No Master Process</td>
<td>Process that will be called if the account privilege is missing on an identity. The default process will assign the missing account privilege automatically and thus trigger the creation of the user after an assignment has been added. Remove the process if that is not wanted.</td>
</tr>
<tr>
<td>&nbsp;SAPC_REP_PRODUCTIVE</td>
<td>&nbsp;True [Checkbox]</td>
<td>Enable if repository should be active in the system (for instance to be displayed in forms: <em>Reset Password, Enable/Disable Identity</em>)</td>
</tr>
<tr>
<td>&nbsp;SAPC_REP_DISPLAYNAME</td>
<td>&nbsp;</td>
<td>Display name of the repository, used in user interfaces for end users.</td>
</tr>
<tr>
<td>&nbsp;SAPC_LOAD_FILTER_*</td>
<td>&nbsp;</td>
<td>Those constants can be used to filter objects to be read. If for example only Z_* SAP HANA roles should be read a filter value for SAPC_LOAD_FILTER_HANAROLE would be &ldquo;where ROLE_NAME like 'Z_%'&rdquo;<br /> Can also be used like blacklist, if for examples test users shall not be loaded the filter value for SAPC_LOAD_FILTER_USERS would be &ldquo;where USER_NAME not like 'TMP_%' or USER_NAME not like 'Z_TEST%'&rdquo; It is also possible to filter SAP HANA application and system privileges by using SAPC_LOAD_FILTER_APPPRIV or SAPC_LOAD_FILTER_SYSTEMPRIV.</td>
</tr>
<tr>
<td>&nbsp;SAPC_LOAD_SKIP_CHANGES_FROM_BE</td>
<td>&nbsp;True [Checkbox]</td>
<td>This flag is used to control whether the update load job is loading changes on user from the connected systems (false). If it is true (default), only roles, profiles and additional user information will be read from the SAP AS Java system. If it is false, also changes on attributes and role or profile assignments will by synchronized back into SAP IDM.</td>
</tr>
</tbody>
</table>    

### 5.4.4 Repository Jobs for SAP HANA   
In the following section the repository type jobs are described in the order that they are supposed to be executed.     
* _SAPC HANA - Connection Test_: This job will check the connection to the system to be connected.  
* _SAPC HANA – Initial Load_: This job synchronizes the information between the system to be connected and SAP IDM. Additionally it will create system specific attributes and objects.  
* _SAPC HANA – Update Job_: This job will read updated information from the SAP HANA system to SAP IDM. This can be roles, system privileges and application privileges but also changes on the identities. Using the repository constant _SAPC_LOAD_SKIP_CHANGES_FROM_BE_ it can be defined whether changes on the identities should be synchronized back from the connected SAP HANA system to SAP IDM.  
* _SAPC HANA – Reconciliation Report_: This job compares the data in SAP IDM and the given backend system and creates an HTML based report showing the differences.  
* _SAPC HANA – Reset Delta_: This job resets the SAP IDM internal delta key information for the given backend system.  

* ![Leuchte](https://user-images.githubusercontent.com/101656115/158966499-700d180c-1b74-4978-bdee-8846bc81c908.png)  
The handling of the filters by using the repository constants _SAPC_LOAD_FILTER_*_ in jobs _SAPC HANA – Initial Load_ and _SAPC HANA – Update Job_ is different to the same jobs for SAP AS ABAP, SAP AS JAVA and Microsoft  ADS. The HANA jobs consider the filters already during the reading of all data from the backend system (as part of the SOURCE SQL statements of the jobs).   

* ![Leuchte](https://user-images.githubusercontent.com/101656115/158966499-700d180c-1b74-4978-bdee-8846bc81c908.png)  
Please be aware of the fact that certain HANA user parameters are treated as special user parameters and synchronized with the respective SAP IDM attributes directly (such as E-Mail being synchronized with _MX_MAIL_PRIMARY_). All other HANA user parameters are synchronized to the global and / or system specific attributes for HANA user parameters (attributes MX_USER_PARAMS_ and _SAPC_IDEN_REP_HANA_PARAMETERS_[repname]).  

### 5.4.5 Post Load Configuration Steps  
#### Manual Configuration of System Specific Attributes   

The following steps are required to be performed manually:   
Changing of attribute _SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository]:    
* Navigate to your Identity Store → _Identity Store Schema_ → _Attributes_ and open attribute _SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository]_.  
* Choose the _Presentation_ tab.  
* Select the _Hide input_ checkbox and save the changes.   
 
![Bild Seite 53](https://user-images.githubusercontent.com/101656115/158968072-71c1fcab-b6bb-4294-a9a6-0297e351efbc.png)  
**Figure 23 - Hide Encrypted Password**

The following jobs should be scheduled to run on a frequent basis:  
* _SAPC HANA– Update Job_: Depending on what changes are to be synchronized it is recommended to run the job every time there is changes in authorization objects expected (for example after role transport). If changes made to identities on the HANA system itself need to be synchronized to SAP IDM, it is recommended to run the job more frequent (for example every night).   

It is mandatory to schedule those jobs for every repository. Follow the instructions:   
1. Open the IDM Administration and Monitoring Interface on _http(s)://[host]:[port]/idm/admin_.  
2. Go to tab _System Configuration_.  
3. In the left hand pane select _Repositories_ and select the repository to schedule the job for from the upper table.   
4. In the lower section of the page select the tabs _Jobs_ and chose the job to be scheduled.  
5. Select a scheduling rule from the _Schedule Rule_ drop down menu that is set to _On Demand_ by default.  
6. Save the setting and repeat it for other jobs and repositories.   

![Bild Seite 54](https://user-images.githubusercontent.com/101656115/158971807-f6a91000-64f0-4158-903f-9241a5ba9e3d.png)   
**Figure 24 - Scheduling of Repository Job**  

## 5.5 Connecting an SAP SuccessFactors System   
### 5.5.1 General Information    
The connectivity to a SuccessFactors system is based on the standard SAP Provisioning Framework containing specific enhancements. For the general usage of the SAP Provisioning Framework, you can refer to the standard documentation that describes the architecture, technical overview, and detailed configuration of SAP Provisioning Framework here:    
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/bc/7c98740824425494df38ec8a428e97/content.htm?frameset=/en/93/831fcc0ff044c78a0ad718ac9472be/frameset.htm     
 
The subsequent sections in this guide contain detailed information about settings specific to this solution package. When going through these steps, the reader is assumed to be familiar with the standard SAP Provisioning Framework.    
Please make yourself familiar with the restrictions that apply to all connectors and to SuccessFactors connector only.    
Restrictions that Apply to All Connectors: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e5/4b384d2cc14813891fb687bbe3d587/content.htm    
Restrictions for SuccessFactors System Connectors:     
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e4/0b642f525947c79bd5c3bb3b40750b/content.htm     

The whole configuration for the SuccessFactors connector is based in the standard SAP IDM functionality and documentation. Therefore no additional documentation is provided within this document.    

## 5.6 Connecting Microsoft Active Directory / LDS  
### 5.6.1 General Information  

The connectivity to the Microsoft Active Directory / LDS system is based on the standard SAP Provisioning Framework containing specific enhancements. For the general usage of the SAP Provisioning Framework, you can refer to the standard documentation that describes the architecture, technical overview, and detailed configuration of SAP Provisioning Framework here:     
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/84/40dc9e770340ca870b5a0986ecb25b/content.htm    
   
The subsequent sections in this guide contain detailed information about settings specific to this solution package. When going through these steps, the reader is assumed to be familiar with the standard SAP Provisioning Framework.    
Please make yourself familiar with the restrictions that apply to all connectors and to LDAP connector only.    
Restrictions that Apply to All Connectors: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e5/4b384d2cc14813891fb687bbe3d587/content.htm   
Restrictions for LDAP Connectors:   
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/d2/9616b7ce014d249aff3d99f8edfedf/content.htm   


Usage of GUID to provision data:   
* The SAP IDM standard product is using the dn (distinguishedName) of a given object (user or group) to uniquely identify it in the Active Directory or LDS  
  *  This has one major disadvantage: if the object is moved within the Active Directory or LDS it cannot be identified and provisioned by SAP IDM anymore  
* The IDM RDS package connector for Active Directory and LDS supports the usage of the GUID (which remains the same for the whole lifetime of an object)  
* Example:    
  *  dn: cn=IDM_TEST02,OU=Users,DC=sectest,DC=mycompany,DC=com  
  *  GUID: 91390352-3e4b-4d2c-a263-743484e60709
      *  For provisioning based on the LDAP protocol the GUID has to be put within brackets ([91390352-3e4b-4d2c-a263-743484e60709])  

### 5.6.2 Preparation Steps   
Before you can connect a Microsoft Active Directory / LDS system to SAP Identity Management, you need a service user with administrative access to the Active Directory / LDS that is used to establish the connection.    

### 5.6.3 Creating the AD / LDS Repository   
Before connecting a Microsoft Active Directory / LDS system to SAP Identity Management, the notes and remarks on the official help page regarding creation of repositories should be considered. This information can be found here:     
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/9d/a17e94cf624066a5958322c07139a6/content.htm      

### Procedure    
1. In the _Administration and Monitoring_ interface for Identity Management (http(s)://[host]:[port]/idm/admin) open the tab _System Configuration_.
2. Make sure _Repositories_ is selected in the left hand pane of the screen.
3. Click the _Create_ button in the second level navigation and chose _Create New Repository_ from the pop up menu.  

![Bild Seite 56-1](https://user-images.githubusercontent.com/101656115/158973555-792a7246-d83b-4538-bcb2-ad02357d5500.png)  
**Figure 25 - Create Microsoft Active Directory Repository**   

4. Select _SAPC_ActiveDirectory_ from the selection menu in the popup window. Enter a name and a description for the repository to be created.    

![Bild Seite 56-2](https://user-images.githubusercontent.com/101656115/158973702-aaff9a37-418d-4e1e-959e-d1526c08fe80.png)  
**Figure 26 -Define Microsoft Active Directory Repository**   

5. Click _OK_.  
6. Select the repository created by you in the upper table and set the connection information in the table in the bottom of the page. Necessary information that is required to be maintained is described here (sections about repository constants):    
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/d8/032660e11849978a2ba2675b5dd719/content.htm.    
7. Maintain additional (RDS specific) information as described in the table below:


<table>
<tbody>
<tr>
<td>&nbsp;Name</td>
<td>Current Value</td>
<td>Description</td>
</tr>
<tr>
<td>&nbsp;MX_REQ_PRIV_NOMASTER_TASK</td>
<td>&nbsp;SAPC No Master Process</td>
<td>Process that will be called if the account privilege is missing on an identity. The default process will assign the missing account privilege automatically and thus trigger the creation of the user after an&nbsp;assignment has been added. Remove the process if that is not wanted.</td>
</tr>
<tr>
<td>&nbsp;SAPC_REP_PRODUCTIVE</td>
<td>&nbsp;True [Checkbox]</td>
<td>&nbsp;Enable if repository should be active in the system (for instance to be displayed in forms: <em>Reset Password, Enable/Disable Identity</em>)</td>
</tr>
<tr>
<td>&nbsp;SAPC_REP_DISPLAYNAME</td>
<td>&nbsp;</td>
<td>&nbsp;Display name of the repository, used in user interfaces for end users.</td>
</tr>
<tr>
<td>&nbsp;SAPC_LOAD_FILTER_*</td>
<td>&nbsp;</td>
<td>
<p>Those constants can be used to filter objects to be read. If for example only Z* groups should be read a filter value for SAPC_LOAD_FILTER_GROUP would be &ldquo;where cn like 'Z%'&rdquo;<br /> Can also be used like blacklist, if for examples TMP* users shall not be loaded the filter value for SAPC_LOAD_FILTER_USER would be &ldquo;where userid not like 'TMP%'&rdquo;&nbsp;&nbsp;</p>
<p>&nbsp;</p>
<p>!!!</p>
<p>Depending on your database type and the way you loaded your data into SAP IDM please be aware of lowercase / uppercase during filtering and adapt your filter accordingly.&nbsp;&nbsp;</p>
<p>!!!</p>
</td>
</tr>
<tr>
<td>&nbsp;SAPC_LOAD_SKIP_CHANGES_FROM_BE</td>
<td>&nbsp;TRUE</td>
<td>This flag is used to control whether the update load job is loading changes on user from the connected systems (false). If it is true (default), only roles, profiles and additional user information will be read from the SAP AS ABAP system. If it is false, also changes on attributes and role or profile assignments will by synchronized back into SAP IDM.</td>
</tr>
<tr>
<td>&nbsp;SAPC_CN_NAMING_CONVENTION</td>
<td>&nbsp;%MX_FIRSTNAME% %MX_LASTNAME%</td>
<td>This constant determines the naming convention of the user CN. Possible values could be: 1. %MSKEYVALUE%; 2. %MX_FIRSTNAME% %MX_LASTNAME%; 3. %MX_LASTNAME%, %MX_FIRSTNAME%.</td>
</tr>
<tr>
<td>&nbsp;SAPC_REPOSITORY_SUB_TYPE</td>
<td>&nbsp;AD</td>
<td>Determine the repository sub-type. AD for Microsoft Active Directory, LDS for Microsoft Lightweight Directory Services.</td>
</tr>
</tbody>
</table>  

### 5.6.4 Repository Jobs for AD / LDS  

In the following section the repository type jobs are described in the order that they are supposed to be executed.   
* _SAPC LDAP (ADS) – Connection Test_: This job will check the connection to the system to be connected.  
* _SAPC LDAP (ADS) – Initial Load_: This job synchronizes the information between the system to be connected and SAP IDM. Additionally, it will create system specific attributes and objects. It is using the repository constant _SAPC_REPOSITORY_SUB_TYPE_ to distinguish between Microsoft Active Directory (AD) and Lightweight Directory Services (LDS). Default value is Microsoft Active Directory (AD).   
* _SAPC LDAP (ADS) – Update Job_: This job will read updated information from the Microsoft Active Directory / LDS system to SAP IDM. This can be groups but also changes on the identities. Using the repository constant _SAPC_LOAD_SKIP_CHANGES_FROM_BE_ it can be defined whether changes on the identities should be synchronized back from the connected system to SAP IDM or not.  
* _SAPC LDAP (ADS) – Reconciliation Report_: This job compares the data between SAP IDM and the given backend system and creates an HTML based report showing the differences.  
* _SAPC LDAP (ADS) – Reset Delta_: This job resets the SAP IDM internal delta key information for the given backend system. It might be required after job failures occurred (for further information see chapter 5.1.3 - UpdateLoadJob).  

It is recommended to execute the jobs from the administration interface (http(s)://[host]:[port]/idm/admin) as described in the following:    
1. Select the tab _System Configuration_.  
2. Assure the item _Repositories_ is selected in the left pane.
3. Select the repository the job is to be executed for from the table in the upper middle section.
4. Select the tab _Jobs_ from the lower middle section.
5. Select the job you want to execute and click on the button Run now.
6. Check the job log after the job has been executed. Use the _Details_ button to see the messages in the log after selecting it from the table in the lower middle section.   

![Bild Seite 58](https://user-images.githubusercontent.com/101656115/158976237-7155a280-c80b-4da1-8479-87bda8ba7321.png)  
**Figure 27 - Execute Repository Job in Admin UI**   

### 5.6.5 Post Load Configuration Steps   
#### Manual Configuration of System Specific Attributes   
The following steps are required to be performed manually:

Changing of attribute SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository]:  
* Navigate to your Identity Store → _Identity Store Schema_ → _Attributes_ and open attribute SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository].  
* Choose the _Presentation_ tab.  
* Select the _Hide input_ checkbox and save the changes.  

![Bild Seite 59](https://user-images.githubusercontent.com/101656115/158981076-bb34c63e-4255-41fb-b3a4-7d4914f6b8e6.png)   
**Figure 28 - Hide Encrypted Password**  

The following jobs should be scheduled to run on a frequent basis:  
* _SAPC LDAP (ADS) – Update Job_: Depending on what changes are to be synchronized it is recommended to run the job every time there is changes to groups. If changes made to identities on the LDAP system itself need to be synchronized to SAP IDM, it is recommended to run the job more frequent (for example every night).  

It is mandatory to schedule those jobs for every repository. Follow the instructions:
1. Open the _IDM Administration and Monitoring Interface_ on http(s)://[host]:[port]/idm/admin.
2. Go to tab _System Configuration_.
3. In the left hand pane select _Repositories_ and select the repository to schedule the job for from the upper table. 
4. In the lower section of the page select the tabs _Jobs_ and chose the job to be scheduled.
5. Select a scheduling rule from the _Schedule Rule_ drop down menu that is set to _On Demand_ by default.
6. Save the setting and repeat it for other jobs and repositories   

![Bild Seite 60](https://user-images.githubusercontent.com/101656115/158992316-c44b9d8f-3daa-4388-9e49-b452849c31e1.png)  
**Figure 29 - Scheduling of Repository Job**  

## 5.7	Post System Connection Steps
### 5.7.1 UI Forms for System Specific Attributes  

System specific attributes are created by the initial load jobs for the different repository types. Thus, system specific attributes only exist after a system got connected to IdM and the Initial Load Job has been executed successfully. In order to make system specific attributes visible and allow modifications to those that can be changed, a manual configuration of the according UI forms is required. The RDS configuration package _com.sap.rds.idm.forms.systemspecific_ contains templates for those forms that should be used.   

* ![Leuchte](https://user-images.githubusercontent.com/101656115/158992520-08ec8a04-6ca0-48cd-840d-0a4dfcecd70f.png)  
It is necessary to check out that package in order to modify the configuration of it. Thus it is recommended to import the package _com.sap.rds.idm.forms.systemspecific_ as a new package in the folder where the packages owned by the customer are stored.   

![Bild Seite 60-2](https://user-images.githubusercontent.com/101656115/158992675-20a8ba18-71f5-427c-9121-39d18a5c3510.png)  
**Figure 30 - Import as new package**   
* ![Leuchte](https://user-images.githubusercontent.com/101656115/158992520-08ec8a04-6ca0-48cd-840d-0a4dfcecd70f.png)   
In most cases the connected systems to an SAP IDM system vary between the different environments; the same systems should usually not be connected to multiple SAP IDM systems. This means that the system specific attributes are different between the environments. Therefore it is usually not useful to transport the system specific forms but required to maintain them on every environment directly as a customer package (by importing the template on every SAP IDM system directly).  


The next configuration steps are necessary to enable the system-specific Web enabled tasks for the new repository. These configurations steps must be executed for each repository.   
1. Open the form _SAPC Display Identity - System Specific Data_ of the imported package _com.sap.rds.idm.forms.systemspecific_ (the name might be different in the system if the package was imported as a new custom package as recommended above).  
2. Add the system specific attributes to the UI form as shown in the example screenshot below.
3. Move the attributes up towards the section for system specific attributes of the attribute group, as shown in the example screenshot below and tag the _Read Only_ flag.  

* ![Leuchte](https://user-images.githubusercontent.com/101656115/158992520-08ec8a04-6ca0-48cd-840d-0a4dfcecd70f.png)   
A value help function of Eclipse Studio allows to find the right attributes. After typing sapc_iden_rep_ the keyboard combination Ctrl+Space will provide a list of attributes to use.  

![Bild Seite 62](https://user-images.githubusercontent.com/101656115/158993274-21873537-7aaa-4bd4-9567-e8bd72da9cf3.png)   


![Bild Seite 63](https://user-images.githubusercontent.com/101656115/158993290-5de9c673-9f87-494d-b520-b95dfdf7ba88.png)   



Repeat the same steps for the form _SAPC Change Identity – System Specific Data_. But for this form the _Read Only_ flag needs to be un-tagged for those system specific attributes that are supposed to be maintainable by user administrators.   

**Reading value help data for system-specific attributes from an SAP AS ABAP back-end system:**   
* Certain system-specific attributes are using value help data in the Web UI so that the user can select from a list of allowed, predefined values. This value help data needs to be filled initially. If the job _SAPC AS ABAP - Read System Specific AttrValueHelp_ has not been executed yet, please do so as described in RepositoryJobsABAP.   

**Configuring a set of system-specific attributes to use value help data:**   
* Some system-specific attributes should be set to use only allowed values from the value help table.  
1. Navigate to your _Identity Store_ → _Identity Store Schema_ → _Attributes_.
2. For the attributes below, go to the _Attribute values_ tab and configure the use of value help data.
3. Select the _Value help_ radio button and enter **mxi_AttrValueHelp** in the _Table name_ field for all attributes.  
4. Be sure to always select the _Language dependent_ flag.    

<table>
<tbody>
<tr>
<td>&nbsp;Attribute Name</td>
<td>Values ID</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_USER_CATEGORY_&lt;rep&gt;</td>
<td>&nbsp;SAPC_IDEN_REP_USER_CATEGORY_&lt;rep&gt;</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_ADMIN_UNIT_&lt;rep&gt;</td>
<td>&nbsp;SAPC_IDEN_REP_USER_CATEGORY_&lt;rep&gt;</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_LICENSE_TYPE_&lt;rep&gt;</td>
<td>&nbsp;SAPC_IDEN_REP_LICENSE_TYPE_&lt;rep&gt;</td>
</tr>
</tbody>
</table>  

* ![Ausrufezeichen](https://user-images.githubusercontent.com/101656115/158994097-901a5418-cf7a-4322-90b5-1710dd52cc4f.png)  
The following attributes are already part of the job _SAPC AS ABAP - Read System Specific AttrValueHelp_, but caused by technical limitations, they cannot be loaded automatically by default. Nevertheless, it is possible to set up custom value help data for these attributes and use the value help with your custom value help data. The job _SAPC – Read AttrValueHelp_ of the package _com.sap.rds.idm.system.administration_ can be used to upload a set of data for those (see UploadAttributeValueHelpData). The attributes are:  
  *  SAPC_IDEN_REP_START_MENU_%$rep.$NAME%  
  *  SAPC_IDEN_REP_PARAMETER_%$rep.$NAME%


## 5.8 Removing a Backend System  

If you need to remove a backend system from the SAP IDM configuration you have to perform the following steps. Some of the deletion steps will be executed by a job; other steps have to be executed manually. Please make sure you execute the steps in the described order.   
#### Procedure  
1. In the Administration and Monitoring interface for Identity Management (http(s)://[host]:[port]/idm/admin) open the tab _System Configuration_.
2. Make sure _Packages_ is selected in the left hand pane of the screen.
3. Enter _com.sap.rds.idm.system.administration_ in the filter field and click on Go.
4. In the lower section of the page select the tab _Constants_.
5. Go to constant _SAPC_REMOVE_REPOSITORY_NAME_ and enter the repository name that you want to remove.
6. Now select the tab _Jobs_.
7. Select job _SAPC - Removal of Repository_ from the table shown in the left panel of the lower section, check that the dispatcher settings for the job are fine and run the job by clicking _Run Now _from the information section. 
8. Afterwards perform the following steps manually: 
   * a.) Delete System Specific Attributes
     * Go to your Identity Store Schema within Eclipse
     * Click on _Attributes_   

![Bild Seite 65-1](https://user-images.githubusercontent.com/101656115/158995727-3117e3a1-286e-4b24-88dc-71762f3b36d6.png)  
**Figure 31 - Attribute of Identity Store Schema**  

* Filter for your specific name of the backend system (example CRM102_01)

![Bild Seite 65-2](https://user-images.githubusercontent.com/101656115/158995874-9234cf5d-4f3d-4e89-87a0-e97a3a56af64.png)  
**Figure 32 - Filtering of Attributes in Identity Store Schema**  

* Delete the respective attribute manually   

* b.) Delete System Specific Database Tables  
  *  Delete the system specific database tables manually on your database; this usually requires involvement of your DBA (database administrator)  
  *  An overview about the respective system specific database tables is provided in the table below.


<table>
<tbody>
<tr>
<td>&nbsp;Backend System Type</td>
<td>Table Name</td>
<td>Comments</td>
</tr>
<tr>
<td>SAP AS ABAP</td>
<td>
<p>&nbsp;sapc_%$REP.$NAME%_AGR_1252</p>
<p>sapc_%$REP.$NAME%_AGR_AGRS</p>
<p>sapc_%$REP.$NAME%_AGR_DEFINE</p>
<p>sapc_%$REP.$NAME%_company</p>
<p>sapc_%$REP.$NAME%_profile</p>
<p>sapc_%$REP.$NAME%_profileAssign</p>
<p>sapc_%$REP.$NAME%_role</p>
<p>sapc_%$REP.$NAME%_roleAssign</p>
<p>sapc_%$REP.$NAME%_TSAD2</p>
<p>sapc_%$REP.$NAME%_TSAD2T</p>
<p>sapc_%$REP.$NAME%_TSAD3</p>
<p>sapc_%$REP.$NAME%_TSAD3T</p>
<p>sapc_%$REP.$NAME%_TSAD4</p>
<p>sapc_%$REP.$NAME%_TSAD5</p>
<p>sapc_%$REP.$NAME%_TSAD5T</p>
<p>sapc_%$REP.$NAME%_TSP03</p>
<p>sapc_%$REP.$NAME%_TUTYPNOW</p>
<p>sapc_%$REP.$NAME%_user</p>
<p>sapc_%$REP.$NAME%_userGroups</p>
<p>sapc_%$REP.$NAME%_userParameter</p>
<p>sapc_%$REP.$NAME%_usgrp</p>
<p>sapc_%$REP.$NAME%_usgrpt</p>
<p>sapc_%$REP.$NAME%_USHIST</p>
<p>sapc_%$REP.$NAME%_USR02</p>
<p>sapc_recon_%$REP.$NAME%_*</p>
</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>SAP AS JAVA</td>
<td>&nbsp;
<p>sapc_%$REP.$NAME%_user</p>
<p>sapc_%$REP.$NAME%_role</p>
<p>sapc_%$REP.$NAME%_group</p>
<p>sapc_%$REP.$NAME%_roleAssign</p>
<p>sapc_%$REP.$NAME%_groupAssign</p>
<p>sapc_%$REP.$NAME%_check</p>
sapc_recon_%$REP.$NAME%_*</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>SAP AS HANA</td>
<td>&nbsp;
<p>sapc_%$REP.$NAME%_check</p>
<p>sapc_%$REP.$NAME%_features</p>
<p>sapc_%$REP.$NAME%_users</p>
<p>sapc_%$REP.$NAME%_roles</p>
<p>sapc_%$REP.$NAME%_applprivs</p>
<p>sapc_%$REP.$NAME%_systemprivileges</p>
<p>sapc_%$REP.$NAME%_usersroles</p>
<p>sapc_%$REP.$NAME%_userssystemprivs</p>
<p>sapc_%$REP.$NAME%_usersappprivs</p>
<p>sapc_%$REP.$NAME%_usersParams</p>
<p>sapc_%$REP.$NAME%_samlproviders</p>
<p>sapc_%$REP.$NAME%_usersSaml</p>
<p>sapc_%$REP.$NAME%_usersX509</p>
<p>sapc_recon_%$REP.$NAME%_*</p>
</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>MS Active Directory / LDS</td>
<td>&nbsp;
<p>sapc_%$REP.$NAME%_check</p>
<p>sapc_%$REP.$NAME%_entryParents</p>
<p>sapc_%$REP.$NAME%_group</p>
<p>sapc_%$REP.$NAME%_groupAssign</p>
<p>sapc_%$REP.$NAME%_user</p>
<p>sapc_%$REP.$NAME%_check</p>
<p>sapc_%$REP.$NAME%_entryParents</p>
<p>sapc_%$REP.$NAME%_group</p>
<p>sapc_%$REP.$NAME%_groupAssign</p>
<p>sapc_%$REP.$NAME%_user</p>
sapc_recon_%$REP.$NAME%_*</td>
<td>&nbsp;</td>
</tr>
</tbody>
</table>   






## 5.9 Connecting an SAP AS Java System
### 5.9.1 General Information

The connectivity to an SAP SCIM Connector is based on the standard SAP Provisioning Framework containing specific enhancements. For the general usage of the SAP Provisioning Framework, you can refer to the standard documentation that describes the architecture, technical overview, and detailed configuration of SAP Provisioning Framework here:  
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/f9/0d3de3dc0f47c6bbcc17c4e83f27f7/content.htm   
  
The subsequent sections in this guide contains detailed information about settings specific to this solution package. When going through these steps, the reader is assumed to be familiar with the standard SAP Provisioning Framework.   
Please make yourself familiar with the restrictions that apply to all connectors and to SAP AS Java connector only.   
Restrictions that Apply to All Connectors: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e5/4b384d2cc14813891fb687bbe3d587/content.htm   
Restrictions for SAP AS Java System Connectors: http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e1/8645dd31a44bdd95b0148cab621415/content.htm    

### 5.9.3 Preparation Steps  
To connect to an AS Java system, you need a technical user that is used to establish the connection. This technical user should only have the necessary authorizations in the back-end system. As of AS Java Release 6.40, the appropriate authorizations are provided with the UME action _UME.Spml_Write_Action_. There is also an action called _UME.Spml_Read_Action_ for read-only access. Prior to Release 6.40, the action to use is _MANAGE_ALL_COMPANIES_.  

#### Procedure  
Creating the service user:   
1. In the UME (User Management Engine) of the AS Java, create a new role. Select _Role_ → _Create Role_.
2. Select a name for your new role (for example, **Z_IDM_CONNECT**).
3. Go to the _Assigned Actions_ tab.
4. Search for *spml*.
5. Select _Spml_Write_Action_ and _Spml_Read_Action_, and choose _Add_.
6. Choose _Save_.
7. In the UME, create a new user. Select _User_ → _Create User_.
8. Enter a name, password, and e-mail address.
9. Set the _Security Policy_ to _Technical User_.
10. Go to the _Assigned Roles_ tab and assign your role that you created in step 2.
11. Choose _Save_.   

### 5.9.3 Creating the SAP AS Java Repository  
Before connecting an SAP AS Java system to SAP Identity Management, the notes and remarks on the official help page regarding creation of repositories should be considered. This information can be found here:   
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/9d/a17e94cf624066a5958322c07139a6/content.htm    

#### Procedure
1. In the _Administration and Monitoring_ interface for Identity Management (http(s)://[host]:[port]/idm/admin) open the tab _System Configuration_.
2. Make sure _Repositories_ is selected in the left hand pane of the screen.
3. Click the _Create_ button in the second level navigation and chose _Create New Repository_ from the pop up menu.   
![Bild Seite 45-1](https://user-images.githubusercontent.com/101656115/158847421-b21a55d8-9637-4ae9-b901-5d4eb316d8e1.png)   
**Figure 16 - Create SAP AS Java Repository**  
4. Select _SAPC_ASJavaDB_ from the selection menu in the popup window. Enter a name and a description for the repository to be created.    
![Figure 17](https://user-images.githubusercontent.com/101656115/159265421-561b3a0c-a079-4c0c-a1ce-50b2b32dbaa7.png)    
**Figure 17 - Define SAP AS Java Repository**  
5. Click _OK_.
6. Select the repository created by you in the upper table and set the connection information in the table in the bottom of the page. Necessary information that is required to be maintained is described here (sections about repository constants):      
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/f5/b72224836b41d19a70d99adf498cac/content.htm    
7. Maintain additional (RDS specific) information as described in the table below:     
<table>
<tbody>
<tr>
<td>&nbsp;Name</td>
<td>Current Value</td>
<td>Description</td>
</tr>
<tr>
<td>&nbsp;MX_REQ_PRIV_NOMASTER_TASK</td>
<td>SAPC No Master Process</td>
<td>Process that will be called if the account privilege is missing on an identity. The default process will assign the missing account privilege automatically and thus trigger the creation of the user after an assignment has been added. Remove the process if that is not wanted.</td>
</tr>
<tr>
<td>&nbsp;SAPC_REP_PRODUCTIVE</td>
<td>&nbsp;[TRUE (Checkbox - True)]</td>
<td>Enable if repository should be active in the system (for instance to be displayed in forms: <em>Reset Password, Enable/Disable Identity</em>)</td>
</tr>
<tr>
<td>&nbsp;SAPC_REP_DISPLAYNAME</td>
<td>&nbsp;</td>
<td>Display name of the repository, used in user interfaces for end users.</td>
</tr>
<tr>
<td>&nbsp;SAPC_LOAD_FILTER_*</td>
<td>&nbsp;</td>
<td>
<p>Those constants can be used to filter objects to be read. If for example only Z_* roles should be read a filter value for SAPC_LOAD_FILTER_ROLE would be &ldquo;where uniquename like 'Z_%'&rdquo;<br /> Can also be used like blacklist, if for examples test users shall not be loaded the filter value for SAPC_LOAD_FILTER_USER would be &ldquo;where logonuid not like 'TMP_%' or logonuid not like 'Z_TEST%'&rdquo;&nbsp;&nbsp;</p>
<p>&nbsp;</p>
<p>!!!<br />Depending on your database type and the way you loaded your data into SAP IDM please be aware of lowercase / uppercase during filtering and adapt your filter accordingly.&nbsp;&nbsp;</p>
<p>!!!</p>
</td>
</tr>
<tr>
<td>&nbsp;SAPC_LOAD_SKIP_CHANGES_FROM_BE</td>
<td>&nbsp;TRUE</td>
<td>This flag is used to control whether the update load job is loading changes on user from the connected systems (false). If it is true (default), only roles, profiles and additional user information will be read from the SAP AS Java system. If it is false, also changes on attributes and role or profile assignments will by synchronized back into SAP IDM.</td>
</tr>
</tbody>
</table>  

### 5.9.4 Repository Jobs for SAP AS Java   
In the following section the repository type jobs are described in the order that they are supposed to be executed.  
* _SAPC AS Java (Database) - Connection Test_: This job will check the connection to the system to be connected.  
* _SAPC AS Java (Database) – Initial Load_: This job synchronizes the information between the system to be connected and SAP IDM. Additionally it will create system specific attributes and objects.  
* _SAPC AS Java (Database) – Update Job_: This job will read updated information from the SAP AS Java system to SAP IDM. This can be roles and groups but also changes on the identities. Using the repository constant _SAPC_LOAD_SKIP_CHANGES_FROM_BE_ it can be defined whether changes on the identities should be synchronized back from the connected SAP AS Java system to SAP IDM.  
* _SAPC AS Java (Database) – Reconciliation Report_: This job compares the data in SAP IDM and the given backend system and creates an HTML based report showing the differences.  
* _SAPC AS Java (Database) – Reset Delta_: This job resets the SAP IDM internal delta key information for the given backend system. It might be required after job failures occurred (for further information see chapter 5.1.3 - UpdateLoadJob).  

It is recommended to execute the jobs from the administration interface (http(s)://[host]:[port]/idm/admin) as described in the following:  
1. Select the tab _System Configuration_.
2. Assure the item _Repositories_ is selected in the left pane.
3. Select the repository the job is to be executed for from the table in the upper middle section.
4. Select the tab _Jobs_ from the lower middle section.
5. Select the job you want to execute and click on the button Run now
6. Check the job log after the job has been executed. Use the _Details_ button to see the messages in the log after selecting it from the table in the lower middle section.   
![Bild Seite 47](https://user-images.githubusercontent.com/101656115/158850583-92d64c47-1b1b-45bf-a7d7-e2f4c160a275.png)   
**Figure 18 - Execute Repository Job in Admin UI**  

### 5.9.5 Post Load Configuration Steps   
#### Manual Configuration of System Specific Attributes  
The following steps are required to be performed manually:  
Changing of attribute SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository]:   
* Navigate to your Identity Store → _Identity Store Schema_ → _Attributes_ and open attribute SAPC_IDEN_REP_ENCRYPTED_PASSWORD_[repository].  
* Choose the _Presentation_ tab.  
* Select the _Hide input_ checkbox and save the changes.     
![Bild Seite 48-1](https://user-images.githubusercontent.com/101656115/158851335-02e8d068-7469-4520-abe2-45f0dffdcbf8.png)   
**Figure 19 - Hide Encrypted Password**  

The following jobs should be scheduled to run on a frequent basis:  
* _SAPC AS Java (Database) – Update Job_     

It is mandatory to schedule those jobs for every repository. Follow the instructions:  

1. Open the IDM _Administration and Monitoring Interfac_e on http(s)://[host]:[port]/idm/admin.
2. Go to tab _System Configuration_.
3. In the left hand pane select _Repositories_ and select the repository to schedule the job for from the upper table. 
4. In the lower section of the page select the tabs _Jobs_ and chose the job to be scheduled.
5. Select a scheduling rule from the _Schedule Rule_ drop down menu that is set to _On Demand_ by default.
6. Save the setting and repeat it for other jobs and repositories.   

![Bild Seite 49](https://user-images.githubusercontent.com/101656115/158962570-be9f8d6c-b054-47e7-9617-ab20f60df7f2.png)   
**Figure 20 - Scheduling of Repository Job**








***



***

# 6 Approval Configuration  
Details about the handling of approval workflows of the SAP IDM product can be found at:    
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/aa/8d53c32c224b0e8fb0d8ad028cf629/frameset.htm   

## 6.1 Approval Workflows of IDM RDS Package  
The following default approval workflows are available as part of the IDM RDS Package (contained in package _com.sap.rds.idm.approval_):   
* 1 step – Manager Approval
* 2 step – Manager and Role Approver Approval 
* 2 step – Manager and Role Member Approval
* 3 step – Manager and Role Approver and Role Member Approval    

The role approver scenario is typically used for cases where you have responsible persons configured (owner of the role or privilege in SAP IDM) that should approve the assignments.   
The role member scenario can be used in a flexible way for use cases such as:    
* All members of the security or compliance department  
* Certain special members of the IT department

The role member scenario is limited to one dedicated role that has to be configured in package constant _SAPC_APPROVAL_ROLE_.    
Each approval step has a default escalation route defined.   
The IDM RDS approval workflows are using the standard IDM mail templates for approval related E-Mails.   

## 6.2 Required Master Data for Approval Workflows
In the table below you can find an overview about the required SAP IDM master data for each approval step:   
<table>
<tbody>
<tr>
<td>&nbsp;Approval Step</td>
<td>Master Data</td>
</tr>
<tr>
<td>&nbsp;Manager Approval</td>
<td>All users that are maintained as manager (attribute <em>MX_MANAGER</em>) of the respective user</td>
</tr>
<tr>
<td>&nbsp;Role Approver Approval</td>
<td>All users that are configured as approvers (attribute <em>MX_APPROVERS</em>) of the respective privilege or role</td>
</tr>
<tr>
<td>&nbsp;Role Member Approval</td>
<td>All user members assigned to the role which is configured in package constant <em>SAPC_APPROVAL_ROLE</em></td>
</tr>
<tr>
<td>&nbsp;Escalation Approval for each above step</td>
<td>All user members assigned to role <em>SAPC_IDM_ESCALATION_APPROVERS</em></td>
</tr>
</tbody>
</table>   

## 6.3 Enable Approval Workflow   
To enable the approval workflow for a given privilege or business role you have to perform the following steps:     
* Start the form _Modify Privilege Details_ or _Modify Business Role_
* Go to tab Member Events
* Depending on your use case set the validate tasks according to your requirements   
  *  To find the RDS workflow tasks you can search for “_approval_”
  *  Validate Add Task
  *  Validate Remove Task
  *  Validate Modify Validity Task   

![Bild Seite 70-1](https://user-images.githubusercontent.com/101656115/159006444-717cea36-7ef5-4a41-9c8f-a787b446ea40.png)  
* By saving your changes the respective privilege or business role is enabled for the workflow  

You can also activate the workflow on repository level so that it is inherited to all privileges of this repository. To do so please follow the steps:   
* In the Administration and Monitoring interface for Identity Management (http(s)://[host]:[port]/idm/admin) open the tab _System Configuration_.  
* Make sure _Repositories_ is selected in the left hand pane of the screen.   
* Select your repository   
* Make sure that the tab _Constants_ is enabled and maintain the following repository constants based on your requirements:   
  *  To find the correct process you can search for “_approval_”
  *  MX_VALIDATE_ADD_TASK  
  *  MX_VALIDATE_DEL_TASK
  *  MX_VALIDATE_MOD_VALIDITY_TASK

![Bild Seite 70-2](https://user-images.githubusercontent.com/101656115/159006930-ae3de1ea-1a53-4c5c-a73a-e0f7a0a13d24.png)    
More complex settings can be done based on custom jobs depending on the special requirements.  

## 6.4 Configuration of Approval Steps  
If needed you can configure the respective approval steps based on your requirements. Configurable options are based on the standard IDM approval task settings. More details can be found in the standard documentation:    
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/20/01b506b8a64188adcbaa8b8087264d/frameset.htm    
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/e8/9a447e443348f4a8a46191c26753ff/content.htm    



***



***


# 7 Further Configuration Details  
## 7.1 Script sapc_localStandardScriptsContainer   
Mainly caused by product limitations in the early version(s) of SAP IDM 8.0 it was necessary to collect certain SAP standard scripts in one container script to enable the IDM RDS delivery.   

In the below table you can find an overview about the scripts contained in this container script.   

<table>
<tbody>
<tr>
<td>&nbsp;Script</td>
<td>Package / Connector</td>
<td>Comments</td>
</tr>
<tr>
<td>&nbsp;sap_abap_checkAcademicTitleValue</td>
<td>&nbsp;ABAP</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_abap_checkAdminValue</td>
<td>&nbsp;ABAP</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_abap_checkGroupValue</td>
<td>&nbsp;ABAP</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_abap_checkNull</td>
<td>&nbsp;ABAP</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_abap_checkPrefixValue</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_abap_checkPrinterValue</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_abap_checkSalutationValue</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_abap_checkSupplementValue</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_abap_skipExistingValueHelpEntry</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_setRequiredPrivilege</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_getRepositoryType</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_getPrivilegeType</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_abap_generateSelectValidityStatement</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_getAccountPrivilegesWithDelimiter</td>
<td>ABAP&nbsp;</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_bs_stopMsSqlPass</td>
<td>BusinessSuite</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_bs_stopOraclePass</td>
<td>BusinessSuite</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_asj_getLocaleLanguage</td>
<td>AS Java</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;sap_asj_getLocaleVariant</td>
<td>AS Java</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_asj_checkSPMLValidDate</td>
<td>AS Java</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_ad_checkTable</td>
<td>AD</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_ad_cleanMemberOf</td>
<td>AD</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_removeMemberOfNotPartOfStartingPointGroups</td>
<td>AD</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_findPrimaryDeltaObject</td>
<td>General</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_findPrimaryDeltaObject</td>
<td>General</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_core_getDatabasePrefix</td>
<td>General</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>sap_noop</td>
<td>General</td>
<td>&nbsp;</td>
</tr>
</tbody>
</table>   

In case the respective SAP standard script is changed and will be updated by a patch it is necessary to check and update the same script within _sapc_localStandardScriptsContainer_ as well.   

## 7.2 Configuration of System Specific Attributes  
By default delivery the IDM RDS package is configured to have system specific attributes that depend on values and attribute events of global attributes.  
This means once the global attribute value is changed in SAP IDM the respective system specific attributes are updated as well.  
The list of supported attributes is configured in package constant _SAPC_SYSTEM_SPECIFIC_ATTRIBUTES_ of package _com.sap.rds.idm.core_. The default value of this constant is:   
* MX_VALIDFROM;MX_VALIDTO;MX_ENCRYPTED_PASSWORD;MX_PASSWORD_DISABLED       

The list of supported repositories for the eventing of the respective global attributes is configured in package constant _SAPC_REPOSITORY_TYPES_SUPPORTING_SYSTEM_SPECIFIC_ATTRIBUTES_ of package _com.sap.rds.idm.core_. The default value of this constant is:     
* ABAP;JAVA;LDAP;SAP_IN_MEMORY_DB  

By changing the respective values you can limit the eventing for certain attributes and / or repositories.   

## 7.3 Presentation Types for Attributes  
If you want to change the presentation type of an attribute automatically be the system (as part of job or task) you can use the stored procedure mxi_schema_attr_ns. This procedure supports the following presentation types to be set.     

<table style="width: 138px;">
<tbody>
<tr>
<td style="width: 100.96px;">&nbsp;ID</td>
<td style="width: 34.04px;">Name</td>
</tr>
<tr>
<td style="width: 100.96px;">1</td>
<td style="width: 34.04px;">Single Line</td>
</tr>
<tr>
<td style="width: 100.96px;">2&nbsp;</td>
<td style="width: 34.04px;">MulitLine</td>
</tr>
<tr>
<td style="width: 100.96px;">3&nbsp;</td>
<td style="width: 34.04px;">SingleSelect</td>
</tr>
<tr>
<td style="width: 100.96px;">4&nbsp;</td>
<td style="width: 34.04px;">MultiSelect</td>
</tr>
<tr>
<td style="width: 100.96px;">5&nbsp;</td>
<td style="width: 34.04px;">Boolean</td>
</tr>
<tr>
<td style="width: 100.96px;">8&nbsp;</td>
<td style="width: 34.04px;">Referral</td>
</tr>
<tr>
<td style="width: 100.96px;">9&nbsp;</td>
<td style="width: 34.04px;">File</td>
</tr>
<tr>
<td style="width: 100.96px;">10&nbsp;</td>
<td style="width: 34.04px;">&nbsp;Lookup</td>
</tr>
<tr>
<td style="width: 100.96px;">12</td>
<td style="width: 34.04px;">Radio Button</td>
</tr>
<tr>
<td style="width: 100.96px;">13</td>
<td style="width: 34.04px;">Date</td>
</tr>
<tr>
<td style="width: 100.96px;">15</td>
<td style="width: 34.04px;">Mail</td>
</tr>
<tr>
<td style="width: 100.96px;">16</td>
<td style="width: 34.04px;">ObjectValueHelp</td>
</tr>
<tr>
<td style="width: 100.96px;">17</td>
<td style="width: 34.04px;">AutoContexts</td>
</tr>
</tbody>
</table>   

## 7.4 Attribute Value Help for Attribute
#### SAPC_ROLE_CATEGORY_SYS_LANDSCAPE  

The attribute SAPC_ROLE_CATEGORY_SYS_LANDSCAPE is used in the forms SAPC Create Business Role and SAPC Modify Business Role and allows you to map a business role to one or several landscapes (such as DEV, QA, PROD).    
If needed you have to manually adapt the list of legal attribute values for this attribute in the SAP IDM schema.   

![Bild Seite 74-1](https://user-images.githubusercontent.com/101656115/159010723-d2393afa-f846-4f72-aa91-04194b932ec4.png)  



***



***


# 8 Mass Administration Jobs 
In comparison to previous RDS versions, the approach of mass administration jobs has been changed.     
The major change is, that the jobs are not executed from the administration UI (_/idm/admin_) anymore, but from the manage UI (_/idm_) as a request (entry type _SAPC Request_). The user creating the request in the UI is stored inside the request as well as the uploaded file. This adds transparency to the performed operations, as the information who made the upload is stored not only on the request object but also on the changed objects itself.    
Furthermore, the execution status and further status information is stored on the request objects (described in detail in the sections below). This assures that a job cannot be executed in parallel which prevents unpredictable and unwanted side effects and allows the user to troubleshoot job execution errors directly from the request object.    

## 8.1 The Request Object   
The following information are stored inside the request object:   
* Requestor (who has started the mass operation). This information is also used to store user information on the changed objects  
* Upload / Download File of the mass operation, allowing auditing of mass operations   
* Job state and state information (who started the request, when was the job started and when did it finish)   
* Information about the job (ID/GUID)

### 8.1.1 Attributes SAPC_REQ_STATE & STATE_INFO  
In order to make the state and important messages visible in the UI, the new attributes _SAPC_REQ_STATE_ and _SAPC_REQ_STATE_INFO_ are holding informations about the execution status, which are:    
* PREPROCESSING (the state when the process is preparing the job execution, before the job is actually running)  
* RUNNING  
* IDLE  
* ERROR    

While the status information will show messages like who started the request when, when did the job execution actually start and finish as well as error messages if the job run into errors (Set by new pass in the jobs Set _Job State Finished_).  


![Bild Seite 75](https://user-images.githubusercontent.com/101656115/159012024-5d8923e8-685f-4d73-bcba-f461266354bd.png)   
**Figure 33 - Mass Administration Request State**

### 8.1.2 Error Mail Template SAPC_MASS_JOB_ERROR

Since the user does not get direct feedback about whether a job is running or not when creating a request object in UI, the only way to notify a user in case the job could not be executed because it is running already is to notify the user by mail. The according mail template created for that case is _SAPC_MASS_JOB_ERROR_.  


![8 1 2](https://user-images.githubusercontent.com/101656115/159459357-07b66e97-e3c0-419e-a76c-ccc845d3ef23.png)    

### 8.1.3 The Process / Workflow   
1. Users are creating a request object in UI
2. Process will check
    *  a.) Job to be existent
    *  b.) Job to be not in state running
3. If check was negative, an error mail will be send, if not the request will be set to state preprocessing before it finally will execute the job (uRunJob()).
4. The request state will be set to RUNNING.
5. A new pass _Set Job State Finished_ has been added to the end of every job and will set the job state at the end of a job execution. If for example the job runs into an error, the job will determine the according request object by the job GUID and store the error messages on that request object, to make it visible in UI.   

![Bild Seite 76-2](https://user-images.githubusercontent.com/101656115/159013316-886600ca-302a-4c1f-9762-fd5b0881c04c.png)  
**Figure 34 - Mass Administration Process Flow**  

![Bild Seite 77-1](https://user-images.githubusercontent.com/101656115/159013455-a5a028ca-d0f3-4723-9684-cf2763db8064.png)  
**Figure 35 - The Mass Administration Request Objekt**

## 8.2 Setting Up a Custom Mass Administration Job

Customers can utilize the mass administration logic of IdM Business Extensions for upload jobs as well as for download jobs. The following sequence shows the procedure with an example job called Upload Identities:   
1. Creation of the Job inside the customer package.   
    *  a.) Add following scripts to the job (in addition to the scripts required by the jobs logic)   
<table>
<tbody>
<tr>
<td>&nbsp;Source Package</td>
<td>Script Name</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;com.sap.rds.idm.core</td>
<td>&nbsp;sapc_core_script_functions</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;com.sap.rds.idm.core</td>
<td>&nbsp;sapc_core_getNolock</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;com.sap.rds.idm.core</td>
<td>&nbsp;sapc_getJobVar</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;com.sap.rds.idm.mass.administration</td>
<td>&nbsp;sapc_setInitialJobConstants</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;com.sap.rds.idm.mass.administration</td>
<td>&nbsp;sapc_getRequestMSKEY</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;com.sap.rds.idm.mass.administration</td>
<td>&nbsp;sapc_setJobState</td>
<td>&nbsp;</td>
</tr>
<tr>
<td>&nbsp;com.sap.rds.idm.mass.administration</td>
<td>&nbsp;sapc_setFileAttributeContentForRequest</td>
<td>*</td>
</tr>
<tr>
<td>&nbsp;com.sap.rds.idm.core</td>
<td>&nbsp;sapc_getMskeyvalueFromMSKEY</td>
<td>*&nbsp;</td>
</tr>
</tbody>
</table>  
* only required for download jobs (jobs where data from IDM DB is downloaded)   

![Bild Seite 77-2](https://user-images.githubusercontent.com/101656115/159015591-ff6f7647-0f9e-4417-a987-c592802f4303.png)  
**Figure 36 - Scipts for Custom Mass Administration Job**  
  * b.) The file name will be taken from the request object. In the pass where you read the file has to be of value $FUNCTION.sapc_getJobVar(SAPC_REQ_TRIGGER_MASS_CHANGE_FILE_PATH)$$ as shown in the screenshot below:

![Bild Seite 78-1](https://user-images.githubusercontent.com/101656115/159015858-d71e8b78-daf7-4967-972e-68c861b6eea8.png)   
**Figure 37 - File Name for Custom Mass Administration Job**

  * c.) Copy the first and the last pass from one of the existing mass administration jobs from the IdM Business Extensions Package into the same position of the custom job:   

![Bild Seite 78-2](https://user-images.githubusercontent.com/101656115/159016238-f02982fb-69dd-4a51-a3c7-db79aa7a4c6b.png)  
**Figure 38 - Pass Set Job State of Custom Mass Administration Job**

2. Upload a new entry for the value help of attribute _Activity_ of entry type _SAPC Request_.
  * a.) Prepare a file for the upload of the new value.  
The first line is:  
ValId;ValKey;ValLocale;ValText  
The second line is:   
SAPC_REQ_TRIGGER_MASS_CHANGE_ACTIVITY;[GUID of custom Job];;[DisplayName of custom Job]   
  * b.) Perform an upload of the file prepared in the previous step, using the _SAPC Request_ as shown in the screenshot below

![Bild Seite 78-3](https://user-images.githubusercontent.com/101656115/159016979-216cb107-23e5-4b11-9523-20d98cac541f.png)  
**Figure 39 - Upload Value Help for Custom Mass Administration Job**   

  * c.) Check the request object, for the upload executed in step b and wait until it is in state IDLE.   

![Bild Seite 79-1](https://user-images.githubusercontent.com/101656115/159017934-87055e6f-520d-4d1a-b771-a33c85c5a376.png)   
**Figure 40 - Request of Creation of a Custom Mass Administration Job**

3. The created mass administration activity can be tested by creating a SAPC Request Object and selecting the job created above.     
![Bild Seite 79-2](https://user-images.githubusercontent.com/101656115/159018163-2d45c2f3-a89e-4de2-b8ff-782d8bbc573c.png)  
**Figure 41 - Test Custom Mass Administration Job**   


![Bild Seite 79-3](https://user-images.githubusercontent.com/101656115/159018308-144946e2-4a3f-48b1-b0ec-8a1d5493a781.png)   
**Figure 42 - Check Result of Custom Mass Administration Job**



***




***


# 9 Rule Engine  
The rule engine provides functionality to create as many ready to use dynamic groups by csv file upload at one time as required by business.  

**The upload file contains**   
* A group identifier,
* A set of rules (without a limitation on the number of rules per dynamic group),
* The business roles and privileges that are supposed to be assigned to the users matching the defined rules.

## 9.1 Initialization of the Rule Engine   
In order to use the rule engine, it is required to perform the following steps    

### 9.1.1 Package import
Import the package com.sap.rds.idm.rule.engine.v#.#.idmpck into the IdM system.   

### 9.1.2 Configuration   
Execute the job _SAPC Initialize Rule Engine_ of package _com.sap.idm.rds.rule.engine_ in order to get the rule upload job available as mass administration job.   

![Bild Seite 80-1](https://user-images.githubusercontent.com/101656115/159019200-1f680869-7ba0-4625-8c33-ab899b96f75e.png)  


### 9.1.3 The upload file   
The upload file consists of 5 attributes, separated by semicolon. Those are:   
* **RULEID**: the name of the rule, which will later be part of the name of the dynamic group and the according group role, for example COSTCENTER:002231   
* **CONDITION**: a pipe separated list of conditions of format [attrname]=[attrvalue], e.g. MX_COSTCENTER=002231| MX_FS_EMPLOYMENT_STATUS_ID=3  
For negative conditions an ! can be used as in !MX_DISABLED or !MX_FIRSTNAME=Frank
* **ROLENAME**: a pipe separated list of MSKEYVALUES of roles that should be assigned to the users matching the conditions; those will be member of the role generated for the dynamic group
* **PRIVNAME**: a pipe separated list of MSKEYVALUES of privileges that should be assigned to the users matching the conditions; those will be member of the role generated for the dynamic group
* **OWNERMSKEYVALUE**: The MSKEYVALUE of the future owner of the dynamic group; if no MSKEYVALUE is provided, the person performing the rule file upload will become the owner  

An example file is delivered as part of the template files coming with the IDM Business Extensions Service.   


### 9.1.4 Execution of Rule Upload  
In order to upload the rule file, execute a mass administration job as described in the previous section and select the job _SAPC Rule Engine – Upload Rules_.   

![Bild Seite 81](https://user-images.githubusercontent.com/101656115/159020449-2eff436b-fd09-4127-9df2-ef87a544a618.png)    


***




***


# 10 Transport   
Details about the transport of SAP IDM configurations from the DEVELOPMENT system to the CONSOLIDATION system and finally to the PRODUCTION system can be found in the standard documentation:      
http://help.sap.com/saphelp_nwidmic_80/helpdata/en/6a/4a929e683b496fbadd0307d8a6286b/content.htm?frameset=/en/d2/322e5c6b784e8ca315a8d7cbc1bc5d/frameset.htm     

## 10.1 Considerations Regarding System Specific Attributes
The IDM RDS package provides functionality for system specific attribute values. Those attribute values are stored in specific attributes (for each connected backend system) that are typically different between the different SAP IDM landscapes or systems.   
When you want to export your Identity Store schema and import it into another SAP IDM system you have to consider the system specific attributes. If those attributes differ between the SAP IDM systems you should perform a manual cleanup / correction of the SAP IDM export file(s) and remove all the attributes that should not be part of the export / import process. The main reason for this manual interaction is that currently it is not possible to limit the export to certain attributes only.   
It is recommended to import the package _com.sap.rds.idm.forms.systemspecific_ directly into each SAP IDM system. This package is usually not transported but directly imported. After the import you perform a manual configuration of the required attributes per each landscape.   


***



***


# 11 Appendix
## 11.1 Overview of System Specific Attributes  
### 11.1.1 System Specific Attributes for SAP AS ABAP  
<table>
<tbody>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;Attribute</td>
<td style="height: 23px;">Description</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">&nbsp;ACCOUNT%$rep$NAME%</td>
<td style="height: 23px;">Account Attribute</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_ENCRYPTED_PASSWORD_%$rep$NAME%</td>
<td style="height: 23px;">Encrypted Password</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_PASSWORD_DISABLED_%$rep$NAME%</td>
<td style="height: 23px;">Password Disabled Status</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_VALIDFROM_%$rep$NAME%</td>
<td style="height: 23px;">Valid From</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_VALIDTO_%$rep$NAME%</td>
<td style="height: 23px;">Valid To</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_DISABLED_%$rep$NAME%</td>
<td style="height: 23px;">Disabled Status</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LOCKED_WRONG_LOGON_%$rep$NAME%</td>
<td style="height: 23px;">Locked by Wrong Logon Attempts</td>
</tr>
<tr style="height: 23.5px;">
<td style="height: 23.5px;">SAPC_IDEN_REP_ADMIN_UNIT_%$rep$NAME%</td>
<td style="height: 23.5px;">User Group</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LASTMODDATE_%$rep$NAME%</td>
<td style="height: 23px;">Last Modification Date</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LASTMODTIME_%$rep$NAME%</td>
<td style="height: 23px;">Last Modification Time</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LASTMODIFIER_%$rep$NAME%</td>
<td style="height: 23px;">Last Modifier</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LASTLOGON_DATETIME_%$rep$NAME%</td>
<td style="height: 23px;">Last Logon Date &amp; Time</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_CREATED_BY_%$rep$NAME%</td>
<td style="height: 23px;">Created By</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_CREATION_DATE_%$rep$NAME%</td>
<td style="height: 23px;">Creation Date</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LICENSE_TYPE_%$rep$NAME%</td>
<td style="height: 23px;">License Type</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LICENSE_COUNTRY_SURCHARGE_%$rep$NAME%</td>
<td style="height: 23px;">License Country Surcharge</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LICENSE_SPEC_VERS_%$rep$NAME%</td>
<td style="height: 23px;">License Special Version</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LICENSE_SAPSYSTEM_%$rep$NAME%</td>
<td style="height: 23px;">License Chargeable user in SAP System</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LICENSE_CLIENT_%$rep$NAME%</td>
<td style="height: 23px;">License Client</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_LICENSE_NAME_%$rep$NAME%</td>
<td style="height: 23px;">License Name</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_START_MENU_%$rep$NAME%</td>
<td style="height: 23px;">Start Menu</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_USER_CATEGORY_%$rep$NAME%</td>
<td style="height: 23px;">User Group (multi-value)</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_PARAMETER_%$rep$NAME%</td>
<td style="height: 23px;">User Parameter</td>
</tr>
<tr style="height: 23px;">
<td style="height: 23px;">SAPC_IDEN_REP_PRINTERSETTINGS_SPLD_%$rep$NAME%</td>
<td style="height: 23px;">Printer Settings</td>
</tr>
</tbody>
</table>  

### 11.1.2 System Specific Attributes for SAP AS Java  

<table>
<tbody>
<tr>
<td>&nbsp;Attribute</td>
<td>Description</td>
</tr>
<tr>
<td>&nbsp;ACCOUNT%$rep$NAME%</td>
<td>Account Attribute</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_ENCRYPTED_PASSWORD_%$rep$NAME%</td>
<td>Encrypted Password</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_PASSWORD_DISABLED_%$rep$NAME%</td>
<td>Password Disabled Status</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_VALIDFROM_%$rep$NAME%</td>
<td>Valid From&nbsp;</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_VALIDTO_%$rep$NAME%</td>
<td>Valid To</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_DISABLED_%$rep$NAME%</td>
<td>Disabled Status</td>
</tr>
</tbody>
</table>  

### 11.13 System Specific Attributes for SAP HANA   
<table>
<tbody>
<tr>
<td>&nbsp;Attribute</td>
<td>Description</td>
</tr>
<tr>
<td>&nbsp;ACCOUNT%$rep$NAME%</td>
<td>Account Attribute</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_ENCRYPTED_PASSWORD_%$rep$NAME%</td>
<td>Encrypted Password</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_PASSWORD_DISABLED_%$rep$NAME%</td>
<td>Password Disabled Status</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_VALIDFROM_%$rep$NAME%</td>
<td>Valid From&nbsp;</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_VALIDTO_%$rep$NAME%</td>
<td>Valid To</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_DISABLED_%$rep$NAME%</td>
<td>Disabled Status</td>
</tr>
<tr>
<td>SAPC_IDEN_REP_HANA_PARAMETERS_%$rep.$NAME%</td>
<td>HANA Parameters</td>
</tr>
</tbody>
</table>  

### 11.1.4 System Specific Attributes for AD / LDS
<table>
<tbody>
<tr>
<td>&nbsp;Attribute</td>
<td>Description</td>
</tr>
<tr>
<td>&nbsp;ACCOUNT%$rep$NAME%</td>
<td>Account Attribute</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_ENCRYPTED_PASSWORD_%$rep$NAME%</td>
<td>Encrypted Password</td>
</tr>
<tr>
<td>SAPC_IDEN_REP_PASSWORD_NOTREQUIRED_%$rep$NAME%</td>
<td>Password Disabled Status</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_VALIDFROM_%$rep$NAME%</td>
<td>Valid From&nbsp;</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_VALIDTO_%$rep$NAME%</td>
<td>Valid To</td>
</tr>
<tr>
<td>&nbsp;SAPC_IDEN_REP_DISABLED_%$rep$NAME%</td>
<td>Disabled Status</td>
</tr>
</tbody>
</table>   

