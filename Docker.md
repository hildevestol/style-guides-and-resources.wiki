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

#### Manage rabbitMQ inside docker containser

##### Enter bash of RabbitMQ container

- `docker ps` => to find id for container
- `docker exec -it <id> bash`

##### Manage queues

- `rabbitmqctl list_queues` => lists all queues
- `rabbitmqctl purge_queue queue_name`
- **RESET EVERY QUEUE** IMPORTANT NOTE: This will delete all users and config.
  - `rabbitmqctl stop_app`
  - `rabbitmqctl reset`
  - `rabbitmqctl start_app`

### Mongodb example

```yaml
version: '3.4'
services:
  mongodb:
    image: mongo:latest
    ports:
      - "27017:27017"

```

### Access bash

- `docker exec -it <id> bash` (id found by `docker ps`)

