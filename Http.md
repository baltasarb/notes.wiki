# HTTP

* [Visual Studio Code Rest Client](#visual-studio-code-rest-client)

## Visual Studio Code Rest Client

* Get
* [Post](#post)
* Delete
* Put

Select text and press Ctrl + Alt + R to execute a request.

### Post
```json
POST http://localhost:8080/signup
Content-Type: application/json
Accept: application/json

{
    "identifier": "sample",
    "givenName": "Brito",
    "familyName": "Baltasar",
    "password":"123"
}
```

