Welcome to the survos wiki!

This repository consists of a set of bundles and demos of those bundles.

To deploy a demo, follow the [Deploy to Dokku] instructions.
# RabbitMQ
```

docker run -d --hostname my-rabbit --name my-rabbit -p 15672:15672 -p 5672:5672 -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=PASS rabbitmq:3-management
```