* [Web Application Development](#web-application-development)
* [Distributed Systems](#distributed-systems)  

# Web Application Development  

<b>1. When designing an HTTP based interface, what are the advantages on using idempotent methods versus non idempotent methods?</b>

|Method	  |Idempotent	|Safe  |

OPTIONS	    yes	        yes  
GET	        yes	        yes  
HEAD	    yes	        yes  
PUT	        yes	        no  
POST	    no	        no  
DELETE   	yes	        no  
PATCH	    no	        no  -> nao e idempotente porque pode criar ou alterar estado de vários recursos. 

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

<b>3. Describe two advantages of hypermedia usage on HTTP APIs.</b>

<b>4. What does does the Collection+JSON media type deﬁne that isn’t available in the Siren media type?</b>

<b>5. Why can’t the javascript ﬁle that deﬁnes a NPM module be used directly on a browser, via a script element? What are the transformations done by Webpack that enable this usage?</b>

The browser doesn't support require(), so we use a build tool to transform the above files into a "bundled" file that the browser can execute properly.  

When you bundle a project using webpack, it traverses the imports, constructing a dependency graph of the project and then generates output based on the configuration. Additionally, it's possible to define split points to create separate bundles within the project code itself.

<b>6. In order to use browser-side routing (e.g. using react-router), how should the server-side routing be conﬁgured?</b>

<b>7. Implement a React component that receives the following properties: an URL, a time interval, and a callback function. This component performs a periodic GET request on the provided URL, using the deﬁned time interval, and presents the last 10 response status codes (or errors) in the DOM, sorted from the most recent to the least recent. If the status code doesn’t represent success (or a response is not received), then the callback function must also be called.</b>

<b>8. In the OpendID Connect speciﬁcation, what is the speciﬁed way for the Authorization Server (AS) to authenticate the user?</b>

<b>9. When using the MITREId Connect server, describe in detail the mechanim used by the Resource Server (RS) to obtain the information associated to an access token, including the structure of this information.</b>