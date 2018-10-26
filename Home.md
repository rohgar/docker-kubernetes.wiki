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
```dockerfile
FROM alpine
RUN apk add --update redis
CMD ["redis-server"]
```
To build an image from this Docker file we use the `build` command. This generates an output:
```
# docker build .
Sending build context to Docker daemon  50.69kB
Step 1/3 : FROM alpine
 ---> 196d12cf6ab1
Step 2/3 : RUN apk add --update redis
 ---> Running in 444eff838d18
fetch http://dl-cdn.alpinelinux.org/alpine/v3.8/main/x86_64/APKINDEX.tar.gz
fetch http://dl-cdn.alpinelinux.org/alpine/v3.8/community/x86_64/APKINDEX.tar.gz
(1/1) Installing redis (4.0.11-r0)
Executing redis-4.0.11-r0.pre-install
Executing redis-4.0.11-r0.post-install
Executing busybox-1.28.4-r1.trigger
OK: 6 MiB in 14 packages
Removing intermediate container 444eff838d18
 ---> 93570a833790
Step 3/3 : CMD ["redis-server"]
 ---> Running in c34b57caaef6
Removing intermediate container c34b57caaef6
 ---> 8c1907d53860
Successfully built 8c1907d53860
```
As seen, output of each instruction is a separate temporary image, and image that is generated after the final instruction is the final output image. That is the id of the image that is seen in the output of `docker images`

Docker saves these intermediate images in its cache, and whenever the same or any other image is build which has the same sequence of dependencies, it reuses these images to build new images faster.
```
# docker build .
Sending build context to Docker daemon  50.69kB
Step 1/3 : FROM alpine
 ---> 196d12cf6ab1
Step 2/3 : RUN apk add --update redis
 ---> Using cache
 ---> 93570a833790
Step 3/3 : CMD ["redis-server"]
 ---> Using cache
 ---> 8c1907d53860
Successfully built 8c1907d53860
```

#### Docker tags and names:
Docker build command is used with a `-t` flag to tag images. 

Convention for a tag is `<yourid>/<reponame>:<version>`. The id and reponame can be used to run the image. When no tag is specified, the latest image is run.

Eg. 
```bash
docker build . -t garroh/myredisinstance:latest -n myredisimage
# to run the latest version:
docker run garoh/myredisinstance 
# to run a specific version:
docker run garoh/myredisinstance:0.0.1
# to run the latest with a container name to use instead of id
docker run garoh/myredisintance --name myrediscontainer
```

Commands:
```bash
docker build .                                  # build a docker image from a Dockerfile in the same directory
docker build . -t <yourid>/<reponame>:<version> # build with a tag
```

#### We can also create a image from a container:
```bash
docker commit -c 'CMD <startup-command>' <containerId>
```