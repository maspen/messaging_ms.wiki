Set of Spring Boot microservices communicating over RabbitMQ.
I'm adapting [Jairo Diaz's post](https://www.linkedin.com/pulse/microservices-rabbitmq-docker-jairo-diaz)

Basic layout:
![](https://github.com/maspen/messaging_ms/blob/master/diagram.png)

The next steps are:

1. Dockerize each microservice so that it can be started as a stand-along Docker image
2. figure out how to configure each image/container as it starts up (right now, queue names, for example, are hand-coded)
3. start working on resilience
4. change the "message" from a String to something more meaningful
5. beat on it to see what breaks
6. refine each type of queue & exchange