## UUID
1. [Description](#Description)  
2. [Installation](#Installation)  
3. [API calls using package](#API-calls-using-package)  
4. [Code Snippet](#Code-Snippet)
5. [Database Insertion](#Database-Insertion)
6. [Reference](#Reference)

# UUID 

## Description
A universal unique identifier (UUID) is a standard of generating identifiers, standardized by the Open Software Foundation (OSF).

The intent of UUIDs is to be able to generate unique identifiers in a distributed system 
UUID is meant for generating UUIDs from truly-random or pseudo-random unique numbers. 
## Installation

npm install uuid

## Usage in our project
In order to generate the random number unique value and pass to the URL of forget password
## API Calls using package

 /users/forgot  Here we are generating unique random number by using UUID API
 
 /users/reset/:token(GET) Generated token is passed as a parameter request to the forgot mail 
 /users/reset/:token(POST) The same UUID is sent to update the password to corresponding user
 

 ## Code Snippet
 
 ### /users/forget
  
                        const token = uuidv4();
                            console.log(token);
                            let mailOptions = 
							

###/users/reset/:token(GET) Use token and send to URL of mail
###/users/reset/:token(POST)  Use the generated token to keep get details of the user and update password


## Database Insertion
Insert into the token table generated token and 4 digit user id
## Reference
More information can be obtained from https://www.npmjs.com/package/uuid
