# Manage containers and volumes

```
# info
$ docker system df          # Show docker disk usage, including space reclaimable by pruning
$ docker ps                 # Shows running containers
$ docker ps -a              # Shows running and stopped containers
$ docker stats --all        # Shows a running list of containers

# clean up
$ docker container prune    # Remove all stopped containers
$ docker volume prune       # Remove all unused volumes
$ docker image prune        # Remove unused images
$ docker system prune       # Removes all stopped containers, networks not used by at least one container, all dangling images, all build cache

# Complete cleanup?
$ docker system prune -a -f --volumes   # Removes absolutely everything? -a => Remove all unused images not just dangling ones, -f => Do not prompt for confirmation, --volumes => Prune volumnes
```

# Access docker shell

- `docker exec -it <id> bash`

## Docker Compose

### Cheat sheet

- Just detach without exiting: `ctrl + z`. Nice to use if you forgot to add `-d` on `docker-compose up`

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

