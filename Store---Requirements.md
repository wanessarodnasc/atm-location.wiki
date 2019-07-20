This solution was created to attendees the following requirements: 
 
Create a Java web application based on the standard servlet specification. The web application should provide a CRUD REST API to create a list of ING ATMs in a given Dutch city and return a well-formed JSON response. 
 
The web application should invoke an external service to gather a super set of the data: https://www.ing.nl/api/locator/atms/ 
 
You will notice that JSON data provided by this service is well-formed but contains some non valid brackets in beginning which you will need to exclude before unmarshalling. 
 
Use Spring Boot and Maven. If you do not have experience in these frameworks, please feel free to use an alternative. 
 