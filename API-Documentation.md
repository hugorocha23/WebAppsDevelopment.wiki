# API Documentation

### Home route with path "/"

This is the only static route on the API, meaning that its path will never change and representation will only suffer minor changes but won't affect the way the client interacts with the server.
The resource returned by the server uses "application/json-home" media type.
```json
{
    "api":{
        "title":"Checklist Template API",
        "links":{
            "describedBy":"https://github.com/hugorocha23/WebAppsDevelopment/wiki"
        }
    },
    "resources":{
        "/checklist":{
            "href":"/checklist"
        },
        "/checklist-template":{
            "href":"/checklist-template"
        },
        "/create-user":{
            "href":"/register"
        },
        "hints":{
            "allow":[
                "GET",
                "POST"
            ]
        }
    }
}
```

| Resources | Description
|    ---    |     ---    |
| /checklist | With this resources, the methods accepted are GET, to get the collection of checklists of the authenticated user and POST to create a new checklist |
| /checklist-template | With this resources the methods accepted are GET, to get the collection of checklist-templates of the authenticated user and POST to create a new checklist-template |
| /create-user | In this resource only the POST method is accepted, where a new user can be registered and stored by the server, in order to access all the authenticated routes |

## Media-Types

## :warning: **All routes shown below are just examples, to demonstrate resources and its representations, and may not exist in the API.**

### To represent a collection, the media-type used is "application/vnd.collection+json".
Example: HTTP method GET on route "/checklist-template/1/items"
```json
{
  "version": "1.0",
  "href": "/checklist-template/1/items",
  "links": [
    {
      "rel": "/checklist-template/1",
      "href": "template-checklist"
    }
  ],
  "items": [
    {
      "href": "/checklist-template/1/items/1",
      "data": [
        {
          "name": "name",
          "value": "Item 1",
          "prompt": "Item Name"
        }
      ],
      "links": []
    },
    {
      "href": "/checklist-template/1/items/2",
      "data": [
        {
          "name": "name",
          "value": "Item 1",
          "prompt": "Item Name"
        }
      ],
      "links": []
    }
  ],
  "template": {
    "data": [
      {
        "name": "name",
        "value": "",
        "prompt": "Name"
      },
      {
        "name": "description",
        "value": "",
        "prompt": "Description"
      }
    ]
  }
}
```
### To represent a specific item, the media-type used is "application/vnd.siren+json"
Example: HTTP method GET on route "/checklist-template/1"
```json
{
  "class": [
    "item"
  ],
  "properties": {
    "id": 1,
    "checklist_template_id": 1,
    "name": "Item 1",
    "description": "My first item"
  },
  "entities": [
    {
      "nature": [
        "template_items"
      ],
      "rel": [
        "collection"
      ],
      "href": "/checklist-template/1/items"
    },
    {
      "class": [
        "template_checklist"
      ],
      "rel": [
        "parent"
      ],
      "properties": {
        "name": "Item 1",
        "description": "My first item"
      },
      "links": [
        {
          "rel": [
            "self"
          ],
          "href": "/checklist-template/1"
        }
      ]
    }
  ],
  "actions": [],
  "links": [
    {
      "rel": [
        "self"
      ],
      "href": "checklist-template/1/items/1"
    },
    {
      "rel": [
        "next"
      ],
      "href": "checklist-template/1/items/2"
    }
  ]
}
```

### When creating a resource using method POST the response media type used is "text/plain"
Example: HTTP method POST on route "/checklist" returns **"/checklist/{checklist-id}"** which is the link to the newly created resource

### To represent errors, the media type used is "application/problem+json"
Example: HTTP method POST on route "/checklist"
```json
{
    "type": "/errors/invalid-request-arguments",
    "title": "Request contains invalid arguments",
    "detail": "date_to_completion argument is not well formatted according to ISO-8601",
    "instance": "/checklist",
}
```

| Error Types | Description
|     ---     |    ---    |
| /errors/invalid-request-arguments | This problem occurs when the arguments passed by the client to the server, either it being in the body or in the path, are of an invalid type. Right above is an example of this problem.
| /errors/duplicated | This problem occurs when the client requests for a POST of resource that already exists in the server
| about:blank | Indicates that the problem has no more semantics than the HTTP status code as stated on [Problem Details for HTTP APIs](https://tools.ietf.org/html/rfc7807#section-4.2). For example this type is used when the resource requested doesn't exist, then being a [HTTP status code of 404](https://tools.ietf.org/html/rfc7231#section-6.5.4)


## Vocabulary

[Checklist Vocabulary](https://github.com/hugorocha23/WebAppsDevelopment/wiki/Checklist-Vocabulary)

[Checklist Template Vocabulary](https://github.com/hugorocha23/WebAppsDevelopment/wiki/Checklist-Template-Vocabulary)

[Checklist and Template Item Vocabulary](https://github.com/hugorocha23/WebAppsDevelopment/wiki/Checklist-and-Template-Item-Vocabulary)