##Creating middleware 

````js
 {
   "exchanges":[{
      "id":1,
      "name":"jibreel.exchange.electric",
      "options":{"type": "topic"}
   }],
   "queues":[{
     "id":2,
     "name":"jibreel.queue.tesla",
     "options":{},
     "binding": {
       "exchange": "jibreel.exchange.electric",
       "key": "tesla"
     }
    },
     {
       "id":3,
       "name":"jibreel.queue.prius",
       "options":{},
       "binding": {
         "exchange": "jibreel.exchange.electric",
         "key": "prius"
       }
     }
   ]
 }

````

* **exchanges**: the exchanges to be created 
* **queues**: the queuses to be created 

the posted body should have the below schema and is enforced with joi 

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
     "queue_name":"jibreel.queue.tesla",
      "message":{"ding":"dong!"}
 }
```

##Subscribing a queue in rabbitmq 

```js

{
      "routing_key":"tesla",
      "queue_name":"jibreel.queue.tesla"
}

```