* [General advantages and disadvantages of hypermedia](#general-advantages-and-disadvantages-of-hypermedia)
* [HAL](#hal)
* [HAL-FORMS](#hal-forms)
* [Siren](#siren)
* [Collection+JSON](#collection-+-json)
* [JSON LD](#json-ld)
* [JSON API](#json-api)
* [Problem+JSON](#problem-+-json)

## General Advantages and disadvantages of hypermedia

### Advantages  
* Response sizes are reduced (on average?).
* Responses follow some type of norm called media type.
* Allows transitioning between resources by following the links provided by each resource, discoverability.
* The nature of hypermedia allows for dinamic applications, for instance, a link might appear on a response but not in another, the client can act accordingly.
* More flexibility. New features can be added and made available immediatly to users and certain aspects of the API like changing resources or requiring additional GET parameters can be changed without breaking backwards compatibility (If implemented correctly by the user).  
* Mantains business logic in one place.
* Increases discoverability of api resources.
* Actions (methods) that a resource supports are known dinamically, instead of having 

### Disadvantages
* Hypermedia is built in a way that requires more requests to get the data. On a poor connection that migh be problematic. It can be considered an advantage aswell if you know exaclty what you are looking for, requiring you to get only the data you need and no more than that. 


## HAL  

<b>Resources</b> : [IETF Draft](https://tools.ietf.org/html/draft-kelly-json-hal-08)  
<b>Media type</b> : `application/hal+json`  
<b>Strengths</b> : 
* Dynamic and nestable.
* Easy to read and implement.
* URL templating.
* Inclusion of documentation.
* Supports JSON and XML.  

<b>Weaknesses</b> :  
* JSON and XML are architecturaly different.

<b>Reserved properties</b> : [ `_links` , `_embedded` , link objects , link object key , link object url , `templated` , `deprecation` , `name` , `profile` , `title` , `hreflang` ]  
<b>Mandatory properties</b> :  
  * `href` inside link objects. 

<b>HAL document example </b>: 
```
GET /orders HTTP/1.1
   Host: example.org
   Accept: application/hal+json

   HTTP/1.1 200 OK
   Content-Type: application/hal+json

   {
     "_links": {
       "self": { 
           "href": "/orders" //REQUIRED
        },
       "next": { 
           "href": "/orders?page=2" //REQUIRED
        },
       "find": { 
           "href": "/orders{?id}", //REQUIRED
           "templated": true 
        }
     },
     "_embedded": {
       "orders": [{
           "_links": {
                "self": { 
                    "href": "/orders/123" //REQUIRED
                },
                "basket": { 
                    "href": "/baskets/98712" //REQUIRED
                    },
                "customer": {
                    "href": "/customers/7809" //REQUIRED
                }
           },
           "total": 30.00,
           "currency": "USD",
           "status": "shipped",
         },{
           "_links": {
                "self": { 
                    "href": "/orders/124" //REQUIRED
                },
                "basket": { 
                    "href": "/baskets/97213" //REQUIRED
                },
                "customer": { 
                    "href": "/customers/12369" //REQUIRED
                }
           },
           "total": 20.00,
           "currency": "USD",
           "status": "processing"
       }]
     },
     "currentlyProcessing": 14,
     "shippedToday": 20
   }
```

A resource object like this represents a resource and has two reserved properties, `_links` and `_embedded`. All properties are optional except the `href` property inside a link object like self or next. CurrentlyProcessing and shippedToday reprent the resource object's state. The links tell us the next, self and find URIs. Each of them allows the document user to transverse the application.  
The `_embedded` property "is an object whose property names are link relation types and values are either a Resource Object or an array of Resource Objects wich may be a full, partial, or inconsistent version of the representation served from the target URI".  

[Back to the top](#hypermedia)
## HAL-FORMS

<b> Resources </b> : [The HAL-FORMS Media Type](https://rwcbook.github.io/hal-forms/)  
<b>Media type</b> : `application/prs.hal-forms+json`  
<b>Description</b> : The HAL-FORMS media type is a JSON document that contains information on the HTTP method, message content-type, and parameters to use when making a templated request to a HAL server. This media type can be used to provide dynamic state transition descriptions at runtime.  
<b>Properties</b> : [ `_links` , link object , link object key , link object url , `_templates` , template object , template key , `title` , `method` , `contentType` , `properties` , property object , `name` , `prompt` , `readOnly` , `regex` , `required` , `templated` , `value` ]  
<b>Mandatory properties</b> :  
  * Link object key and url. In this link object self is the key, and href the url associated to the key :   
  ```
  "self" : {
      "href" : "http://api.example.org/rels/create"
   }
  ```
  * Template key and `method`.
  * Property `name` in a property.

<b>HAL-FORMS document example </b>:  
``` 
{
  "_links" : {
     "linkKey" : {//REQUIRED
      "href" : "http://api.example.org/rels/create"//REQUIRED
    }
 },
  "_templates" : {
    "templateKey" : {//REQUIRED
      "title" : "Create",
      "method" : "post",//REQUIRED
      "contentType" : "application/JSON",
      "properties" : [
        {
            "name" : "title", //REQUIRED
            "required" : true, "value" : "",
            "prompt" : "Title", "regex" : "",
            "templated" : false
        }   
      ]
    }
  }
}
```
`_link`:  
Contains any links associated with the HAL-FORMS document.  
`_templates`:  
Contains a collection of template objects.
Describes the available state transition details including the HTTP method, message content-type, and arguments for the transition.  

[Back to the top](#hypermedia)

## Siren 
<b> Resources </b> : [Kevin Swiber - Siren](https://github.com/kevinswiber/siren)  
<b>Media type </b> :  `application/vnd.siren+json`   
<b>Description</b> : Siren is a hypermedia specification for representing entities. As HTML is used for visually representing documents on a Web site, Siren is a specification for presenting entities via a Web API. Siren offers structures to communicate information about entities, actions for executing state transitions, and links for client navigation.  
<b>Strengths</b> : 
* More verbose.
* Query templating.  
* Incorporates actions.  

<b>Weaknesses</b> :  
* Lacks documentation.  
* More complex and difficult to implement.  

<b>Properties</b> : [ entity , `class` , `properties` , property , property key , property value , `entities` , sub-entities , `class` , `rel` , `href` , `type` , `title` , `actions` , action , `name` , `class` , `method` , `href` , `title` , `type` , `fields` , `name` , `class` , `type` , `value` , `title` , `links` , link , `class` , `rel` , `href` , `type` , `title` ]  
<b>Mandatory properties</b> :  
  * `rel` in each entity and link
  * `href` in each action and link. If a sub-entity is not embedded then `href` is mandatory in it too.  

<b>Siren Document Example</b>:
```
{
  "class": [ "order" ],
  "properties": { 
      "orderNumber": 42, 
      "itemCount": 3,
      "status": "pending"
  },
  "entities": [
    { 
      "class": [ "items", "collection" ], 
      "rel": [ "http://x.io/rels/order-items" ], //REQUIRED
      "href": "http://api.x.io/orders/42/items" //REQUIRED
    },
    {
      "class": [ "info", "customer" ],
      "rel": [ "http://x.io/rels/customer" ], //REQUIRED
      "properties": { 
        "customerId": "pj123",
        "name": "Peter Joseph"
      },
      "links": [
        { 
            "rel": [ "self" ], //REQUIRED
            "href": "http://api.x.io/customers/pj123" //REQUIRED
        }
      ]
    }
  ],
  "actions": [
    {
      "name": "add-item", //REQUIRED
      "title": "Add Item",
      "method": "POST",
      "href": "http://api.x.io/orders/42/items", //REQUIRED
      "type": "application/x-www-form-urlencoded",
      "fields": [
        { 
            "name": "orderNumber", //REQUIRED
            "type": "hidden", 
            "value": "42" 
        },       
        { 
            "name": "quantity", //REQUIRED
            "type": "number" 
        }
      ]
    }
  ],
  "links": [
    { 
        "rel": [ "self" ], //REQUIRED
        "href": "http://api.x.io/orders/42" 
    },
    { 
        "rel": [ "previous" ], //REQUIRED
         "href": "http://api.x.io/orders/41" 
    },
    { 
        "rel": [ "next" ], //REQUIRED
         "href": "http://api.x.io/orders/43" 
    }
  ]
}
```
Entities  
A collection of related sub-entities. If a sub-entity contains an href value, it should be treated as an embedded link. Clients may choose to optimistically load embedded links. If no href value exists, the sub-entity is an embedded entity representation that contains all the characteristics of a typical entity. One difference is that a sub-entity must contain a rel attribute to describe its relationship to the parent entity.

[Back to the top](#hypermedia)

## Collection+JSON  
<b>Resources</b> : [Collection+JSON - Hypermedia Type](http://amundsen.com/media-types/collection/)  
<b>Media type</b> : `application/vnd.collection+json`  

<b>Strengths</b> : 
* Strong choice for collections.  
* Templated queries.  
* Recognized as a standard.  

<b>Weaknesses</b> :  
* JSON only.  
* Lack of identifier for documentation.  
* More complex and difficult to implement. 

<b>Properties</b> :  
<b>Required properties</b> :  

<b>Example of Collection+JSON document</b> :
```
{ "collection" :
  {
    "version" : "1.0",
    "href" : "http://example.org/friends/",
    
    "links" : [
      {"rel" : "feed", "href" : "http://example.org/friends/rss"}
    ],
    
    "items" : [
      {
        "href" : "http://example.org/friends/jdoe",
        "data" : [
          {"name" : "full-name", "value" : "J. Doe", "prompt" : "Full Name"},
          {"name" : "email", "value" : "jdoe@example.org", "prompt" : "Email"}
        ],
        "links" : [
          {"rel" : "blog", "href" : "http://examples.org/blogs/jdoe", "prompt" : "Blog"},
          {"rel" : "avatar", "href" : "http://examples.org/images/jdoe", "prompt" : "Avatar", "render" : "image"}
        ]
      },
      
      {
        "href" : "http://example.org/friends/msmith",
        "data" : [
          {"name" : "full-name", "value" : "M. Smith", "prompt" : "Full Name"},
          {"name" : "email", "value" : "msmith@example.org", "prompt" : "Email"}
        ],
        "links" : [
          {"rel" : "blog", "href" : "http://examples.org/blogs/msmith", "prompt" : "Blog"},
          {"rel" : "avatar", "href" : "http://examples.org/images/msmith", "prompt" : "Avatar", "render" : "image"}
        ]
      },
      
      {
        "href" : "http://example.org/friends/rwilliams",
        "data" : [
          {"name" : "full-name", "value" : "R. Williams", "prompt" : "Full Name"},
          {"name" : "email", "value" : "rwilliams@example.org", "prompt" : "Email"}
        ],
        "links" : [
          {"rel" : "blog", "href" : "http://examples.org/blogs/rwilliams", "prompt" : "Blog"},
          {"rel" : "avatar", "href" : "http://examples.org/images/rwilliams", "prompt" : "Avatar", "render" : "image"}
        ]
      }      
    ],
    
    "queries" : [
      {"rel" : "search", "href" : "http://example.org/friends/search", "prompt" : "Search",
        "data" : [
          {"name" : "search", "value" : ""}
        ]
      }
    ],
    
    "template" : {
      "data" : [
        {"name" : "full-name", "value" : "", "prompt" : "Full Name"},
        {"name" : "email", "value" : "", "prompt" : "Email"},
        {"name" : "blog", "value" : "", "prompt" : "Blog"},
        {"name" : "avatar", "value" : "", "prompt" : "Avatar"}
        
      ]
    }
  } 
}
```
Query templates :  

Consist of a data array associated with an href property. The queries array supports query templates.
For query templates, the name/value pairs of the data array set are appended to the URI found in the href property associated with the queries array (with a question-mark ["?"] as separator) and this new URI is sent to the processing agent.

```
// query template sample
{
  "queries" :
  [
    {
      "href" : "http://example.org/search",
      "rel" : "search",
      "prompt" : "Enter search string",
      "data" :
      [
        {"name" : "search", "value" : ""}
      ]
    }
  ]
}
```
If the user supplied "JSON" for the value property, the user agent would construct the following URI:

`http://example.org/search?search=JSON`

[Back to the top](#hypermedia)

## JSON LD  

<b>Strengths</b> : 
* Strong format for data linking.  
* Used across multiple formats.  

<b>Weaknesses</b> :  
* JSON only.  
* Lack of identifier for documentation.  
* More complex and difficult to implement and interpret.  

https://JSON-ld.org/spec/latest/json-ld/#basic-concepts  
[Back to the top](#hypermedia)

## JSON API

<b>Resources</b> : [JSON API](http://jsonapi.org/)  
<b>Media type</b> : `application/vnd.api+json`

## Problem+JSON  

Status code is optional in the body of the response.
```
HTTP/1.1 403 Forbidden
Content-Type: application/problem+JSON
Content-Language: en

{
    "type": "http://example.com/probs/out-of-credit",
    "title": "You do not have enough credit.",
    "detail": "Your current balance is 30, but that costs 50.",
    "instance": "http://example.net/account/12345/msgs/abc",
    "balance": 30,
    "accounts": ["http://example.net/account/12345", "http://example.net/account/67890"]
}
```
[Back to the top](#hypermedia)
