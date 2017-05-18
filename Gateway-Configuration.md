
## Requirements

Tree Gateway uses a Redis database to store its configurations and to manage all nodes of a tree-gateway cluster.

So, if don't have a [redis](https://redis.io/) database already running, install a new one before continue.

For [docker](https://www.docker.com/) users, the easiest way to have a simple standalone redis running is just execute:

```sh
$ docker run -p 6379:6379 -d --name redis redis:3.0.7-alpine
```

## Installation

```sh
$ npm install tree-gateway -g
```
Or, for docker users:

```sh
$ docker run --name tree-gateway -p 8000:8000 --link redis:redis -d tree-gateway
```
