## Requirements

Tree Gateway uses a Redis database to store it's configurations and to manage all nodes of it's cluster.

So, if you don't have a [redis](https://redis.io/) database already running, install it before going further.

For [docker](https://www.docker.com/) users, the easiest way to have a simple standalone redis is just running the following command:

```sh
$ docker run -p 6379:6379 -d --name redis redis:3.0.7-alpine
```

## Installation

```sh
$ npm install tree-gateway -g
```
After this, you can run the gateway using the following command:

```sh
$ treeGateway -c ./tree-gateway.json
```
The ```./tree-gateway.json``` file is the server config file that you must provide according to [tree-gateway Config File](./tree-gateway-Config-File) syntax.


Or, for docker users:

```sh
$ docker run --name tree-gateway -p 8000:8000 --link redis:redis -d tree-gateway
```
Now, you can go to [Configuration](./Gateway-Configuration) step.