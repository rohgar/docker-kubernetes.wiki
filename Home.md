## Basics

On a system, if a application/software needs hardware resources (disk/memory/etc), it makes a `system call` to the `kernel` which does the actual interaction with the hardware.

Different applications have different dependencies, so **Linux** uses 2 concepts:
1. `Namespacing`: To isolate resources per process (or groups of processes). Eg. different applications/processes might need different version of the same dependency. So these processes would be in different namespaces with its own right version of the dependency.
2. `Control Groups (cgroups)`: Limit amount of memory resources used per process.

This allows creation of `images` and `containers`. 
![](https://github.com/rohgar/docker-kubernetes/blob/master/media/images/images_container.png)

An **image** is a snapshot of the system w.r.t. a particular process or processes, a **container** is execution of that snapshot. Thus a `container` is an instance of an `image`.

Since namespacing and control groups are a feature of the Linux OS, Mac and Windows docker installations come with a Linux virtual machine which sits on top of the OS, and the docker runs on this virtual Linux. Shows up as `OS/Arch: linux/amd64` in the `docker version` call.

![](https://github.com/rohgar/docker-kubernetes/blob/master/media/images/mac_win_os.png)

## Docker commands
```bash
docker create <imageName>           # create a container from an image
docker start <containerId>          # start a container (use `-a` to attach to it or get its output)
docker run <imageName>              # create a container from an image and start it
docker run <imageName> <cmd>        # override start command
docker stop <containerId>           # stop a container (gracefully - SIGSTOP)
docker kill <containerId>           # stop a container (hard stop - SIGKILL)
docker exec -it <containerId> <cmd> # execute a command inside container
docker run -it <containerId> <cmd>  # create a container from an image and start it and execute a command inside it
# the -i connects user input to the running containers STDIN
# -t makes it look nicer, else we only see minimal output/err.
# using run with -it as compared to exec, the only drawback is that we won't be able to run the container with a command and then exec into it i.e. we will have to execute that command manually when we run with -it

docker images                       # list all images
docker ps -a                        # list all containers
docker ps                           # list all running containers

docker rmi <imageName>              # delete an image
docker rm <containerName>           # delete a container
docker system prune                 # removes all container/images/cache

docker logs <containerId>           # get logs from a container

ctrl + d                            # exit from inside running container 
ctrl + p + q                        # exit from inside running container but keep it runnign 
```

Any process has 3 channels in linux: 
* `STDIN`: for accepting input
* `STDOUT`: for returning output
* `STDERR`: for returning errors


## Creating Docker Images

A `Dockerfile` is a text file that defines a docker image using a set of instructions. The Docker client reads and passes on to the Docker server which generates an image on the definition.

Sample Dockerfile to create a redis server:
```
FROM alpine
RUN apk add --update redis
CMD ["redis-server"]
```
To build an image from this Docker file:
```
docker build .     # build a docker image from a Dockerfile in the same directory
```
