# Hypertext Transfer Protocol

* [Visual Studio Code Rest Client](#visual-studio-code-rest-client)

## Visual Studio Code Rest Client

* [Get](#get)
* [Post](#post)
* Delete
* Put

The file should be saved with the http extension: fileName.http.  
Select text and press Ctrl + Alt + R or press the send request button to execute a request.  
  
### Get  
Get request with basic authentication  
```json
GET http://localhost:8080/user
Content-Type: aplication/json
Accept: application/json
Authorization: Basic YmFsdGFzYXJiOjEyMw==
```
### Post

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

