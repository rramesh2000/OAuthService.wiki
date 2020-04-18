## OAuth 2.0 flows  

Protocol Flow (https://tools.ietf.org/html/rfc6749#page-6)

     +--------+                               +---------------+
     |        |--(A)- Authorization Request ->|   Resource    |
     |        |                               |     Owner     |
     |        |<-(B)-- Authorization Grant ---|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(C)-- Authorization Grant -->| Authorization |
     | Client |                               |     Server    |
     |        |<-(D)----- Access Token -------|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(E)----- Access Token ------>|    Resource   |
     |        |                               |     Server    |
     |        |<-(F)--- Protected Resource ---|               |
     +--------+                               +---------------+


   ### Register User   
	  
  (A)  	The client requests authorization from the resource owner.  The
        authorization request can be made directly to the resource owner
        (as shown), or preferably indirectly via the authorization
        server as an intermediary.   

		Usage: (POST) {host}/api/register    
		Description: Using this API you can register new users. This API accepts a username and password then returns a full User.  


   (B)  The client receives an authorization grant, which is a
        credential representing the resource owner's authorization,
        expressed using one of four grant types defined in this
        specification or using an extension grant type.  The
        authorization grant type depends on the method used by the
        client to request authorization and the types supported by the
        authorization server.

	### Login User   
		
   (C)  The client requests an access token by authenticating with the
        authorization server and presenting the authorization grant.
				
        Usage : (POST) {host}/api/token  
        Description: Using this API with a username and password in the request you can get an access token and refresh token.  
        ** Access tokens are short lived between 5 - 10 mins while refresh tokens are long lived 1 to 2 weeks. 
        ** The idea is you use the refresh token to retrieve new access tokens periodically (E.g. every 15 mins).  

	### Verify Token:   
		
   (D)  The authorization server authenticates the client and validates
        the authorization grant, and if valid, issues an access token.
 
		Usage : (POST) {host}/api/token/verify  
		Description: Using this API you can verify if a token is still valid.  
		
		
	## Other flows 

  
 ### Refresh Token   (https://tools.ietf.org/html/rfc6749#page-6)
 
 +--------+                                           +---------------+
  |        |--(A)------- Authorization Grant --------->|               |
  |        |                                           |               |
  |        |<-(B)----------- Access Token -------------|               |
  |        |               & Refresh Token             |               |
  |        |                                           |               |
  |        |                            +----------+   |               |
  |        |--(C)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(D)- Protected Resource --| Resource |   | Authorization |
  | Client |                            |  Server  |   |     Server    |
  |        |--(E)---- Access Token ---->|          |   |               |
  |        |                            |          |   |               |
  |        |<-(F)- Invalid Token Error -|          |   |               |
  |        |                            +----------+   |               |
  |        |                                           |               |
  |        |--(G)----------- Refresh Token ----------->|               |
  |        |                                           |               |
  |        |<-(H)----------- Access Token -------------|               |
  +--------+           & Optional Refresh Token        +---------------+
 
 
 Usage : (POST) {host}/api/token/refresh   
 Description: Using this API you can provide an existing refresh token and retrieve a new refresh token and access token.  
 Only one Refresh Token is issued per user at any given time.   
  
 ### Revocation   
 Usage : (POST) {host}/api/revoke 
 Description:  You can revoke the refresh token at any time which will invalidate the accesstokens.   
  
 ###  This is also available as a docker container https://registry.hub.docker.com/rramesh1000
  
 ## Extending   
 
 Access token:  are generated using the JWT standard by default. This can be swapped with other token specifications by implementing the ITokenService interface. See here https://wesleyhill.co.uk/p/alternatives-to-jwt-tokens/ for alternative formats to JWT. 
 
 Authorization: is not implemented in this repo, to allow consumers of the code to integrate with other system or extend as required.   
 
 Data persistence: This implementation uses MSSQL to persist data by default. The data persistence technology can be switched to any alternative by implementing the IDBService interface.
 
 Encryption: This implementation uses SHA 1 and RNG crypto standards for hashing and encryption. These can be replaced by implementing the IEncryptionService interface.