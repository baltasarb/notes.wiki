* [Web Application Development](#web-application-development)
* [Distributed Systems](#distributed-systems)  

# Web Application Development  

<b>1. When designing an HTTP based interface, what are the advantages on using idempotent methods versus non idempotent methods?</b>

| Method | Idempotent | Safe |
|--|--|--|
|OPTIONS|yes|yes|
|GET|yes|yes|  
|HEAD|yes|yes|
|PUT|yes|no|
|POST|no|no|
|DELETE|yes|no|
|PATCH|no|no| 


* `Put`  

* `Patch`  
  The difference between the PUT and PATCH requests is reflected in the way the server processes the enclosed entity to modify the resource identified by the Request-URI. In a PUT request, the enclosed entity is considered to be a modified version of the resource stored on the origin server, and the client is requesting that the stored version be replaced. With PATCH, however, the enclosed entity contains a set of instructions describing how a resource currently residing on the origin server should be modified to produce a new version. The PATCH method affects the resource identified by the Request-URI, and it also MAY have side effects on other resources; i.e., new resources may be created, or existing ones modified, by the application of a PATCH.  
  Essencialmente um patch diz que instruções devem ser feitas para alterar um determinado recurso, essas instruções podem afectar outros recursos ou criar novos. Desta forma é não idempotente e não safe.

* `Idempotency`: Métodos idempotentes podem ser repetidos que o resultado do pedido é o mesmo:  
  * `get` retorna sempre o mesmo  
  * `put` altera sempre o mesmo por isso o resultado não muda  
* `Non Idempotency`: Pedidos que utilizam métodos não idempotentes têm resultados diferentes ao serem repetidos:    
  * `post` ao ser repetido cria um recurso diferente da segunda vez que for feito por exemplo.

* `Safe`: Métodos `safe` não alteram estado de um recurso, equanto que não safe alteram.

<b>2. When using a media type speciﬁcally designed for error representations, such as problem+json, can the server always respond with a 200 status code, since the error information is contained in the representation?</b>

It can but it definetly should not. Error codes in a response allow for fast interpretation of a response and follow the standard. Although an error code or code information can be attached to body of the message this would require the user to always check the body to determine if the response was actually successfull or not. And even then mistakes could be made since a successful response could be similar to a problem+json one. Of course one could always use content-type to check the type of the answer instead of the code but once again, that is not the standar and would require proper documentation specifying such implementation otherwise most api users would no easily pick of on this implementation detail.  

<b>3. Describe two advantages of hypermedia usage on HTTP APIs.</b>  
* Hypermedia is flexible. It allows resource representation modification or even extensibility without - if used correctly by the client - breaking backwards compatibility.
* High api discoverability. Most of the api information resides in it self. The fact that hypermedia resources link to another resources and can describe actions, embedded resource and more permits api transversing in a dynamic fashion.

<b>4. What does does the Collection+JSON media type deﬁne that isn’t available in the Siren media type?</b>
Query templates.

<b>5. Why can’t the javascript ﬁle that deﬁnes a NPM module be used directly on a browser, via a script element? What are the transformations done by Webpack that enable this usage?</b>

The problem with modules and the browser resides in the fact that the browser doesn't know how to interpret `require()` and as such cannot build a dependency graph or list of the application. Webpack does exactly that, it builds a dependency graph of all the application modules and bundles them up in one or more browser friendly bundle files. These files can be javascript code, css or whatever the code built needs to run effectively.

<b>6. In order to use browser-side routing (e.g. using react-router), how should the server-side routing be conﬁgured?</b>

<b>7. Implement a React component that receives the following properties: an URL, a time interval, and a callback function. This component performs a periodic GET request on the provided URL, using the deﬁned time interval, and presents the last 10 response status codes (or errors) in the DOM, sorted from the most recent to the least recent. If the status code doesn’t represent success (or a response is not received), then the callback function must also be called.</b>

<b>Solution</b> : []()

<b>8. In the OpendID Connect speciﬁcation, what is the speciﬁed way for the Authorization Server (AS) to authenticate the user?</b>  

<b>Resources</b> : [Authorization Server Authenticates User](http://openid.net/specs/openid-connect-core-1_0.html#Authenticates)  

If the request is valid, the Authorization Server attempts to Authenticate the End-User or determines whether the End-User is Authenticated, depending upon the request parameter values used. 

The methods used by the Authorization Server to Authenticate the End-User (e.g. username and password, session cookies, etc.) are beyond the scope of this specification.

The Authorization Server MUST attempt to Authenticate the End-User in the following cases:  

* The End-User is not already Authenticated.
* The Authentication Request contains the prompt parameter with the value login. In this case, the Authorization Server MUST reauthenticate the End-User even if the End-User is already authenticated.

The Authorization Server MUST NOT interact with the End-User in the following case:  

* The Authentication Request contains the prompt parameter with the value none. In this case, the Authorization Server MUST return an error if an End-User is not already Authenticated or could not be silently Authenticated.

<b>9. When using the MITREId Connect server, describe in detail the mechanim used by the Resource Server (RS) to obtain the information associated to an access token, including the structure of this information.</b>  

<b>Resources</b> : [MitreId Github](https://github.com/mitreid-connect/OpenID-Connect-Java-Spring-Server/wiki)