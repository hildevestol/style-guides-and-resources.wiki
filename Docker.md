# Access docker shell

- `docker exec -it <id> bash`

## Docker Compose

### RabbitMQ example

```yaml
version: '3.4'
services:
  rabbitmq:
    image: rabbitmq:3.5.4
    ports:
      - "5672:5672"
```

### Access bash

- `docker exec -it <id> bash` (id found by ´docker ps`
