## Index
1. [Description](#Description)  
2. [API Calls](#API)  
3. [Data Base Details](#Tables)  
4. [User Manual](#Manual)  
5. [Packages Used](#Packages)

## Description

This page enables the user to reset the password

## API


This API call will enable the user to reset the password. Upon entering valid registered email id the API will call the mailing logic to end a mail to the user for password reset

The mail is generated from  noreplygatormeetup@gmail.com email id to the user . Upon clicking the URL in the mail the API calls  reset/:token   API
##### Endpoint
   /users/forgot 
##### Method
    POST  
###### Fields  
|Key          | Description           | Type       | Required |
|---          | -----------           | :---:      | :------: |
| email       | Email Id of user      | String     | Yes      | 
| password    | User's password       | String     | Yes      | 
##### Response
Status codes: `200,400,501`  
Example:  
`code: 200 OK`   


## Tables
Table Name: `users`  
#### Table structure  
|Key          | Description                          | Type     | Required |
|---          | -----------                          | :---:    | :------: |
| name  | Password  | Encryped Password   | Yes      | 
| email | Email ID of the user          | String   | Yes      | 







## Manual
 
1. Input a valid registerd `Email Id` .
2. Click on <kbd> Forgot Password Link </kbd> Button
3. Go to the Email
4. Click on the URL
5. Enter new Password
6. Re Login in the website.

## Packages Used
#### Nodemailer is a module for Node.js applications to allow easy as cake email sending.


The API provides following feautures

•A single module with zero dependencies – code is easily auditable, as there are no dark corners<br/>
•Heavy focus on security, no-one likes RCE vulnerabilities<br/>
•Unicode support to use any characters, including emoji 💪<br/>
•Windows support – you can install it with npm on Windows just like any other module, there are no compiled dependencies. <br/>Use it hassle free from Azure or from your Windows box<br/>
•Use HTML content, as well as plain text alternative<br/>
•Add Attachments to messages<br/>


## Installation
##### npm install nodemailer --save



More information can be obtained from https://nodemailer.com/about/

Note Here the Nodemailer is being configured with Gmail . The subject line, body, content and attachments are also sent .