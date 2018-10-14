## Basics

On a system, if a application/software needs hardware resources (disk/memory/etc), it makes a `system call` to the `kernel` which does the actual interaction with the hardware.

Different applications have different dependencies, so **Linux** uses 2 concepts:
1. `Namespacing`: To isolate resources per process (or groups of processes). Eg. different applications/processes might need different version of the same dependency. So these processes would be in different namespaces with its own right version of the dependency.
2. `Control Groups (cgroups)`: Limit amount of memory resources used per process.

This allows creation of `images` and `containers`. 
![](https://github.com/rohgar/docker-kubernetes/blob/master/media/images/images_container.png)

An **image** is a snapshot of the system w.r.t. a particular process or processes, a **container** is execution of that snapshot. Thus a `container` is an instance of an `image`.

Since namespacing and control groups are a feature of the Linux OS, Mac and Windows docker installations come with virtual Linux which sits on top of the OS, and the docker runs on this virtual Linux.

![](https://github.com/rohgar/docker-kubernetes/blob/master/media/images/mac_win_os.png)
