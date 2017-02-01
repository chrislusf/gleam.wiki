To run Gleam on docker containers is easy.

# Create the docker containers

## Create the docker image
```sh
FROM alpine:latest
MAINTAINER Chris Lu <chris.lu@gmail.com>

ENV LUAJIT_VERSION 2.0.4

RUN apk add --update build-base curl libgcc && \
  wget http://luajit.org/download/LuaJIT-$LUAJIT_VERSION.tar.gz && \
  tar xzf LuaJIT-$LUAJIT_VERSION.tar.gz && \
  cd LuaJIT-$LUAJIT_VERSION && \
  make && \
  make install && \
  cd .. && \
  rm -rf luajit-$LUA_VERSION luajit-$LUA_VERSION.tar.gz && \
  apk del build-base curl && \
  rm -rf /var/cache/apk/*

EXPOSE 45326

VOLUME /data

COPY gleam /usr/bin/
COPY MessagePack.lua /usr/local/share/luajit-$LUAJIT_VERSION/
COPY entrypoint.sh /entrypoint.sh

RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
```
Since we build the image from alpine, the "chrislusf/gleam" image size is only 36.9 MB.

## Compose the containers
After creating docker file for Gleam, we can compose a docker cluster this way. It has one gleam master and 3 gleam agents.

```yaml
version: '2'

services:
  master:
    image: chrislusf/gleam
    command: "master"
  agent_1:
    image: chrislusf/gleam
    command: 'agent --memory=3000 --master=master:45326'
    depends_on: 
     - master
  agent_2:
    image: chrislusf/gleam
    command: 'agent --memory=3000 --master=master:45326'
    depends_on: 
     - master
  agent_3:
    image: chrislusf/gleam
    command: 'agent --memory=3000 --master=master:45326'
    depends_on: 
     - master
```
We are not exposing any port externally. Since the computation will all happen within the cluster.

Each agent is allocated 3000MB memory, and connected to master via the host name "master".

Starting the containers is fast. It took about 2~8 seconds from "docker-compose up" to see the agents all connected to the master. The time variation seems caused by docker network itself.

# Run driver program

To run in the docker cluster, we need to adjust the code to connect to the master.
```go
f.Run(distributed.Option().SetMaster("master:45326"))
```

Here are the commands to run in docker. Here is the related section for "examples/word_count_in_go/Makefile"
```sh
	GOOS=linux go build
	docker cp ./word_count_in_go docker_master_1:.
	# somehow the equal sign is required in "-onDocker=true"
	docker exec docker_master_1 ./word_count_in_go -onDocker=true
```
Because the binary should run on docker's linux instance, it has to be compiled to GOOS=linux.

Then we copy the file into one docker instance. Here I choose "docker_master_1", but it can be any one of the containers.

With the single binary file, we can start to execute it in distributed mode.