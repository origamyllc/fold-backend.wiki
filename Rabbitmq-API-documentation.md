##Creating middleware 

the posted body has the below schema and is enforced with joi 

````js
  {
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "exchanges": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer"
          },
          "name": {
            "type": "string"
          },
          "options": {
            "type": "object",
            "properties": {
              "type": {
                "type": "string"
              }
            },
            "required": [
              "type"
            ]
          }
        },
        "required": [
          "id",
          "name",
          "options"
        ]
      }
    },
    "queues": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer"
          },
          "name": {
            "type": "string"
          },
          "options": {
            "type": "object",
            "properties": {}
          },
          "binding": {
            "type": "object",
            "properties": {
              "exchange": {
                "type": "string"
              },
              "key": {
                "type": "string"
              }
            },
            "required": [
              "exchange",
              "key"
            ]
          }
        },
        "required": [
          "id",
          "name",
          "options",
          "binding"
        ]
      }
    }
  },
  "required": [
    "exchanges",
    "queues"
  ]
}
``````
 


##Publishing a message to rabbitmq

```js
 {
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "queue_name": {
      "type": "string"
    },
    "message": {
      "type": "object",
      "properties": {
        "ding": {
          "type": "string"
        }
      },
      "required": [
        "ding"
      ]
    }
  },
  "required": [
    "queue_name",
    "message"
  ]
}
```

##Subscribing to a queue in rabbitmq 

```js

{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "routing_key": {
      "type": "string"
    },
    "queue_name": {
      "type": "string"
    }
  },
  "required": [
    "routing_key",
    "queue_name"
  ]
}

```