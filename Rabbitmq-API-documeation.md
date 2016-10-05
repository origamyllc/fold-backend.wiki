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
for each exchange the following fields are to be defined 

`````js
* **id** id for the created exchange
* **name** name of the exchange
* **options** options for the exchange
`````
 
* **queues**: the queuses to be created 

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