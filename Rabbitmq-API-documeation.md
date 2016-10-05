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

##Publishing a message to rabbitmq

```js
 {
     "queue_name":"jibreel.queue.tesla",
      "message":{"ding":"dong!"}
 }
```

##subscribing a queue in rabbitmq 

```js

{
      "routing_key":"tesla",
      "queue_name":"jibreel.queue.tesla"
}

```