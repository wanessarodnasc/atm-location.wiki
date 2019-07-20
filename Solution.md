The purpose of this API is to provide a information about ATM’s locations.    
 
**Application** 


Stack   | Details
--------- | ------
Java  | Version 8
Spring boot | Version2.1.0
Maven | Vertion 3
Rest Template | 
Gson | Library to convert Json
HazelCast  | Embedded Cache to ditribuited applications
H2  | Embedded database
REST Assured  | Library to help test API
Swagger  | Library to documentation and test API

**B​usiness and implementation**

Process   | Details
--------- | ------
User  |  The API is public, to have access are necessary register with a valid email. The user should send the email and name, the application will send an email with the password to generate the token. 
Schedules  | The application have a schedule process to update the ATM list based on the ING API, this process is scheduled to execute every day at midnight.  When the application is started this list is update as well. 
Update of address  | The hole address are saved as an id because the role id are unique, so will not have the same address with the same type.  
 


 
 
