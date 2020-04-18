## About OAuth Service  
 
 OAuth Service is an open source OAuth 2.0 service prototype written in .Net Core v3. This is written and maintained by 
 Ritesh Ramesh. The aim of this project is to allow .Net developers and architects to use as a prototype for in house 
 implementations of OAuth services. Contributions suggestions and ideas are all welcome please see contributions section 
 to actively contribute.

 You can use this service to secure REST API resources, SOAP based web service and web applications.   
 
 ## Architecture
 
 This .Net core service is built on clean architecture principles. Thanks to this video by Jason Taylor on [Clean   Architecture with ASP.NET Core 3.0 - Jason Taylor - NDC Sydney 2019](https://www.youtube.com/watch?v=5OtUm1BLmG0)  
 
 ## Specifications 
 
 JWT token supports the following algorithms HS256, HS384, HS512, RS256
 
 ### Authentication and Validation
 
 The validation and authentication uses the chain of responsibility pattern so you can add any number of handlers to extend the token validation process. 
 Currently it supports a signature validation handler and a revocation handler.
 
 ### JWT token 
 
 You can use any other type of token by implementing the ITokenService interface.  
 
 ### Error handling 
 
 Invalid User Error indicates that the user credentials are invalid.   
 Invalid Token Error indicates that the token is invalid.  
 
 ## Installation
 
 Install the required .NET Core SDK  
 Install Git  
 Install Docker 
 
 ## Usage
 
 All API's are exposed via a Swagger documentation tool at this endpoint {host}/swagger/index.html.  
 Also in the source code is a test folder that contains Postman environment and collection files that you can use with Postman.
 

 
 ## Contributing
 Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

 Please make sure to update tests as appropriate.
 
 ## License
[MIT](https://choosealicense.com/licenses/mit/)
