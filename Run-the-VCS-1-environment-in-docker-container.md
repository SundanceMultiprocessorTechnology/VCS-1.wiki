# Abstract
Software developers sometimes do not have the target platforms available (e.g. the VCS-1). Nevertheless, several tools are available for emulating the environment and enable developers to deploy the system. The procedure for creating the environment and compiling two of the most commonly used libraries (opencv and librealsense) in the VCS-1.

# Requirements
## Dependencies:
* Ubuntu 18.04 LTS running on the host machine

# Documentation
* [Install docker and Ubuntu 18.04 container](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)
* [Run ARM docker containers on x86 architecture](https://ownyourbits.com/2018/06/27/running-and-building-arm-docker-containers-in-x86/)
* [docker command reference](https://docs.docker.com/engine/reference/commandline/cli/)

# Software
* Ubuntu 18.04 LTS x86_64

# Hardware
* Host PC with at least 8 cores and 16 GB of memory

# Procedure
1. Download the VCS-1 container 
```
$ wget https://files.sundance.solutions/Shared/armv7_vcs-1.tar.xz
$ xz -d armv7_vcs-1.tar.xz
```
2. check if your user is in the docker group
```
$ cat /etc/group | grep docker
```
One should see something like `docker:x:999:pedro` if your user is the docker group. In this example one can see that the user pedro is in the group. Goto step 4 if your user is in the group, otherwise goto step 3.

3. Add the user to the docker group
```
$ sudo addgroup ${USER} docker
```
check that your user is now in the docker group
```
$ cat /etc/group | grep docker
```
and apply the settings without having to logout
```
$ su - ${USER}
```
4. Load the container
```
$ docker load --input armv7_vcs-1.tar
```
5. Run the docker container
```
$ docker run -v /usr/bin/qemu-arm-static:/usr/bin/qemu-arm-static --rm -it armv7/vcs-1:rs-ocv-comp
```
6. goto the compiled repositories
```
$ su - ubuntu
```
> password: temppwd
```
$ cd /media/usb1/repositories
$ ls
$ cd <target_library>/build
```

[Return home](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Home)