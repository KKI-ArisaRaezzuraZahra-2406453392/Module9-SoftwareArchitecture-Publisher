# Publisher Module 9

## Understanding publisher and message broker
1. How much data your publisher program will send to the message broker in one run? 
> As described in the tutorial, the application is designed to send exactly five events to the message broker. The `main.rs` file within the publisher's source code contains five distinct calls to the `p.publish_event` function. Each of these calls creates a `UserCreatedEventMessage` containing a unique `user_id` and a corresponding `user_name` string. These events are sent to the "user_created" topic on the RabbitMQ broker. Once the program is executed using the `cargo run` command, these five messages are dispatched asynchronously. Consequently, the subscriber program, if running, will receive and process these five specific messages from the broker.

2. The url of: "amqp://guest:guest@localhost:5672" is the same as in the subscriber program, what does it mean? 
> The fact that both the publisher and subscriber programs use the identical URL "amqp://guest:guest@localhost:5672" signifies that they are connecting to the exact same message broker instance to communicate. In this setup, the message broker acts as a central hub where the publisher sends data to it, and the subscriber consumes data from it. The "amqp" prefix specifies the Advanced Message Queuing Protocol being used for the connection. The "guest:guest" portion indicates that both programs are authenticating with the default username and password provided by the RabbitMQ server. "localhost" tells the programs that the broker is running on the same machine (the local host), and "5672" is the standard port where RabbitMQ listens for AMQP traffic. Because they share this identical connection string, they are successfully linked to the same event channel, allowing the subscriber to react to the specific events published by the publisher.


## Running RabbitMQ as message broker
![Initialize RabbitMQ](./assets/RabbitMQInit.jpeg)

## Sending and processing event
> When the publisher is run, it immediately creates five specific data packets called "events." These events then got send across the network to the RabbitMQ message broker. Because the subscriber is already connected and listening, it instantly receive these events arriving at the broker, pulls them in, and prints the confirmation messages to the console. This demonstrates how information can be passed between two completely separate programs using a middleman. 

![Running Subscriber and Publisher](./assets/TerminalProcessEvent.png)

## Monitoring chart based on publisher
> Every time the publisher is runned, a sharp spike appears on the Message Rates chart. This spike happen because the publisher is programmed to send all five events in a very fast burst before turning itself off. Since the data are send all at once, the broker registers a sudden influx of traffic. The chart jumps from zero to a higher value to represent these incoming packets, and then drops back down once the program finishes its execution.

![Chart After Running Publisher](./assets/ChartMonitoring1.png)