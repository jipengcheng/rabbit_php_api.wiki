### The queue_declare method takes up the following arguments:

queue name - A name that you want to use for the queue. You can supply anything for this.

passive - A boolean value for specifying whether to check for an existing exchange.

durable - A boolean value for specifying whether the RabbitMQ holds on to a queue when the server crashes.

exclusive - A boolean value for specifying whether the queue is used by only one connection.

auto-delete - A boolean value for specifying whether the queue is deleted when the last subscriber unsubscribes.

### basic_publish

This accepts 3 arguments: the message, the exchange and the name of the queue

### AMQPMessage

This accepts 2 arguments: the data and an array of options. For the array of options we specify the delivery_mode to 2 which means that the message is persistent. 

### exchange_declare

name  type  passive durable auto-delete


`public function exchange_declare(
        $exchange,
        $type,
        $passive = false,
        $durable = false,
        $auto_delete = true,
        $internal = false,
        $nowait = false,
        $arguments = null,
        $ticket = null
    )`



`public function basic_publish(
        $msg,
        $exchange = '',
        $routing_key = '',
        $mandatory = false,
        $immediate = false,
        $ticket = null
    )`


`public function exchange_bind(
        $destination,
        $source,
        $routing_key = '',
        $nowait = false,
        $arguments = null,
        $ticket = null
    )`

`public function queue_declare(
        $queue = '',
        $passive = false,
        $durable = false,
        $exclusive = false,
        $auto_delete = true,
        $nowait = false,
        $arguments = null,
        $ticket = null
    )`