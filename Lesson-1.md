# Lesson 1: Send to Queue Is an Anti-Pattern.

RabbitMQ is a powerful system and has many impressive features that make it as popular as it is. Typically, people find that they can push messages onto a queue, the message gets delivered - mission accomplished. What many often overlooked is that passing the message through a message broker is where you find the real power of RabbitMQ.

## Brokers
So, What is a Message Broker? RabbitMQ. On the RabbitMQ site, they describe it as "...the most widely deployed open source message broker". Coming from the redis world where we push messages into a queue - you can easily miss this detail.  The broker is the part that receives the message, examines it and determines where it should go.  It is *exchanges*, *route bindings* and your code that will move the message onto the right queue. The intelligence you can build into the routes and bindings is where we find some of the most significant value of RabbitMQ.

## Routing
Routing in RabbitMQ is done via bindings and bindings have a lot of options to create an intelligent RabbitMQ setup.  

Think about routing in this way: If you were to mail 100 people invitations to Zach's LA Bachler Pad for a party, you'd have to write 100 and mail each one to each postal address. However, with routing, you could use something like email and write an invitation once and send it once. The email system will make a copy of it and send it to all 100 party goers.

RabbitMQ bindings have the capability to work like email - they can send *multiple copies* of a single message to *multiple queues*. Routing allows for system efficiency only needing to send a message once.

## Send to Queue is an Anti-Pattern
So, you may have already guessed this but generally speaking, sending anything in RabbitMQ directly to a queue is an anti-pattern. Yes, it is built into the protocol and the libraries, and it's convenient to be sure. That still doesn't mean you should do it.

When you are a message producer, you only care about sending a message to the right exchange with the right routing key. When you are a consumer, you can care about a message's destination - or the queue to which you subscribe. A message may be sent to the same exchange, with the same routing key, every day, thousands of times per day. But, that doesn't mean it will arrive in the same queue every time.

As message consumers come online and go offline, they can create new queues and bindings and remove old queues and bindings. This perspective of message producers and consumers informs the nature of queues: postal boxes that can change when they need to.

## Queuing Is Dynamic
The dynamic nature of queues and bindings means that you are likely to cause problems by having a message producer assume a specific queue is always there. Sending a message directly to a queue means you might be sending it in to the void, with no queue for it to arrive at. When you do this, you lose messages or get errors thrown. Either way, it's not good.

There is a place in RabbitMQ system design where "send to queue" has it's place. It's there for a reason, and I will add that to an upcoming lesson. But, for the vast majority of use cases, you should avoid using send to queue in favor of publishing messages to exchanges.

Don't be afraid to create or destroy queues as needed - just don't plan on them always being there.