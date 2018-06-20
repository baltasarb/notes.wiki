* Requests
* Responses
* Methods
* Headers
* [Visual Studio Code Rest Client](#visual-studio-code-rest-client)

<b>Resources</b> : [RFC](https://tools.ietf.org/html/rfc7231#page-6)

## Requests
<b>Resources</b> : [Tutorials Point](https://www.tutorialspoint.com/http/http_requests.htm)

<b>Structure</b> :
```
Method Path Version of the Protocol
Headers
Empty Line
Body
```
`Method` defines the type of request to be performed on the resource indetified by the URI specified by the path. It can be one of the following :  
* Get
* Post
* Put
* Delete
* Patch
* Options
* Head

`Path` is the URI, it identifies the resource on which the request should be applied. 
`Headers` can be zero or more.  
The `Empty Line` signals the end of the headers.  
`Body` is optional.

## Methods  

* Get
* [Post](#post)
* Delete
* [Put](#put)
* [Idempotency and Safety](#idempotency-and-safety)

## Post

<b>Descritpion</b> :  
The HTTP POST method sends data to the server. The type of the body of the request is indicated by the Content-Type header.
The POST method is used to create data on the server.

<b>Differences between PUT and POST</b> :  

* Intent difference:  
The target resource in a POST request is intended to handle the enclosed representation according to the resource's own semantics, whereas the enclosed representation in a PUT request is defined as replacing the state of the target resource.
* Indempotency :  
Calling PUT once or several times successively has the same effect (that is no side effect), where successive identical POST may have additional effects, like passing an order several times.




### Delete

`Idempotency` :  

Although delete is considered `idempotent` there is one caveat. The data deleted will be always removed from the server, but in subsequent calls, the response might be a 404 (Not Found) instead of a 200 (OK) or 204 (No Content) since the resource will no longer be present in the server.

### Put

<b>Response Codes</b> : 
* 200 (OK), 204 (No Content) - If the target resource does have a current representation and that representation is successfully modified in accordance with the state of the enclosed representation.  
* 201 (Created) - If the target resource does not have a current representation and the PUT successfully creates one.
* 409 (Conflict) - When a PUT representation is inconsistent with the target resource, the origin server SHOULD either make them consistent, by transforming the representation or changing the resource configuration, or respond with an appropriate error message containing sufficient information to explain why the representation is unsuitable.
* 415 (Unsupported Media Type) - Specific to constraints on Content-Type values.

When a PUT
   representation is inconsistent with the target resource, the origin
   server SHOULD either make them consistent, by transforming the
   representation or changing the resource configuration, or respond
   with an appropriate error message containing sufficient information
   to explain why the representation is unsuitable.  The 409 (Conflict)
   or 415 (Unsupported Media Type) status codes are suggested, with the
   latter being specific to constraints on Content-Type values.

### Idempotency and Safety

`Idempotency` :

`Safety` : 

| Method | Idempotent | Safe |
|--|--|--|
|OPTIONS|yes|yes|
|GET|yes|yes|  
|HEAD|yes|yes|
|PUT|yes|no|
|POST|no|no|
|DELETE|yes|no|
|PATCH|no|no| 

# Responses

<b>Resources</b> : [Tutorials Point](https://www.tutorialspoint.com/http/http_responses.htm), [RFC](https://tools.ietf.org/html/rfc2616#page-39)

```
HTTP-Version Status-Code Reason-Phrase  
Headers

An empty line (i.e., a line with nothing preceding the CRLF) 
indicating the end of the header fields

Optionally a message-body
```
`Status-codes`:

* 1xx: Informational - Request received, continuing process.

* 2xx: Success - The action was successfully received,
understood, and accepted.

* 3xx: Redirection - Further action must be taken in order to
complete the request.

* 4xx: Client Error - The request contains bad syntax or cannot
be fulfilled.

* 5xx: Server Error - The server failed to fulfill an apparently
valid request.

<b>Complete list of status codes</b> :  

|Code|Reason|
|-----|-----|
|"100"|Continue|
| "101"|Switching Protocols|
| "200"|OK|
| "201"|Created|
| "202"|Accepted|
| "203"|Non-Authoritative Information|
| "204"|No Content|
| "205"|Reset Content|
| "206"|Partial Content|
| "300"|Multiple Choices|
| "301"|Moved Permanently|
| "302"|Found|
| "303"|See Other|
| "304"|Not Modified|
| "305"|Use Proxy|
| "307"|Temporary Redirect|
| "400"|Bad Request|
| "401"|Unauthorized|
| "402"|Payment Required|
| "403"|Forbidden|
| "404"|Not Found|
| "405"|Method Not Allowed|
| "406"|Not Acceptable|
| "407"|Proxy Authentication Required|
| "408"|Request Time-out|
| "409"|Conflict|
| "410"|Gone|
| "411"|Length Required|
| "412"|Precondition Failed|
| "413"|Request Entity Too Large|
| "414"|Request-URI Too Large|
| "415"|Unsupported Media Type|
| "416"|Requested range not satisfiable|
| "417"|Expectation Failed|
| "500"|Internal Server Error|
| "501"|Not Implemented|
| "502"|Bad Gateway|
| "503"|Service Unavailable|
| "504"|Gateway Time-out|
| "505"|HTTP Version not supported|

`Note`: The reason phrases listed here are only recommendations -- they may be replaced by local equivalents without affecting the protocol.  

# Headers  
* [Link](#link)

## Link
The Link: header in HTTP allows the server to point an interested client to another resource containing metadata about the requested resource.It allows for the metadata to be given without actually touching the resource in question, even if it is a movie or a photograph. Typical uses of the linked metadata file may be to express:

* A map of different language, content-type and version-specific URIs.
* Licensing, such as Creative Commons.
* Information about how to edit the file.
* Policy information about appropriate use and/or distribution of the data.

## Visual Studio Code Rest Client

The file should be saved with the http extension: fileName.http.  
Select text and press Ctrl + Alt + R or press the send request button to execute a request.  
  
### VSGet  
Get request with basic authentication  
```json
GET http://localhost:8080/user
Content-Type: aplication/json
Accept: application/json
Authorization: Basic YmFsdGFzYXJiOjEyMw==
```
### VSPost

Post Json
```json
POST http://host/path
Content-Type: application/json
Accept: application/json

{
    "field1": "f1",
    "field2": "f2"
}
```

