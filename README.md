# Lab 7 — CST8915

[Link to Video Demo](https://youtu.be/m0VXx5ke71U)

## Analysis of RabbitMQ configuration problem

Since RabbitMQ is a stateful application, extra configuration is required to
ensure the data in RabbitMQ is managed properly.

When running RabbitMQ without persistent storage, the pod containing RabbitMQ
has all the unread message queue data. Should the pod be deleted or restarted,
all the data will be lost. Also it limits the number of RabbitMQ instances to
just a single one. Without extra configuration, the queues will not share any
data and any part of our application that wants to ask the message queue
service for a message may not get the right message according to the first in
first out principle of the queue.

A solution to the problem of a lack of persistent storage would be to attach a
volume to the instance. When the instance goes down the data on the volume
persists. This allows the data inside the queues to persist through any issues.
For solving the issue of dealing with a distributed network of RabbitMQ
instances, you can use clustering to have multiple instances properly behave
together. The documentation has [more
details](https://www.rabbitmq.com/docs/distributed)

Using Azure service bus would solve our issues. Since it is a fully managed
service, it will take of having a scalable, available message bus. We can trust
Azure has correctly configured their service to have distributed and persistent
message queue service.
