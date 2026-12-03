---
title: Docker in Practice and Principle
description: Building microservices with containerization
published: true
date: 2026-09-30T13:35:19.000Z
tags: docker
editor: markdown
dateCreated: 2026-09-30T13:35:19.000Z
---

**English** · [中文](/zh/technology/saas/docker.md)

# Using Docker

## What is Docker

Docker is an [open platform for developing, shipping and deploying applications](https://docs.docker.com/get-started/docker-overview/)[^1]. You can use it to run services or a program script, and it can package the environment a program depends on into an image that you save and run again next time.

It can also keep several services isolated for you. Say you run an Nginx server built on top of Ubuntu, or a CentOS system with a Python environment running a Flask service: you can package each of them into its own image and run them as independent services on the same host.

Follow the Node.js service below through its image, running container, persisted data and network endpoint. An image packages the program and its userspace files. Docker starts a process using those files. Linux containers share the kernel of the machine running the engine. Docker Desktop for macOS runs Linux containers in a Linux virtual machine. [Docker overview](https://docs.docker.com/get-started/docker-overview/) · [Docker Desktop networking](https://docs.docker.com/desktop/features/networking/)

## Installation

To understand what Docker is for and what it can do more quickly, let's get the installation done first; Docker can be installed on many platforms[^2].

Since containers are mostly used in server environments, we pick Linux (Ubuntu) as the operating system to install Docker on here; for other Linux distributions, you can [pick yours on the official site](https://docs.docker.com/engine/install/#server)[^3].

Select the platform first. Docker Desktop manages the local Linux engine on macOS. On Ubuntu, the maintained Docker Engine guide covers supported releases, architecture, conflicting packages and repository-scoped signing keys. Installation changes the host's package and service state. Check which engine a client selects before using it. [Ubuntu installation](https://docs.docker.com/engine/install/ubuntu/)

### Before installing

Use the current installation guide for your platform. The expandable record below preserves the package setup and fingerprint from the older Ubuntu walkthrough.

<details>
<summary>Original Ubuntu package and signing-key record</summary>

1. Update the `apt` package index and install the prerequisites.
```bash
$ apt-get update

$ apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
```

2. Add Docker's official GPG key.
```bash
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
Check that the fingerprint key is right by searching for `9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88` with the command below and seeing whether it matches.
```bash
$ apt-key fingerprint 0EBFCD88

pub   rsa4096 2017-02-22 [SCEA]
      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
sub   rsa4096 2017-02-22 [S]
```

3. Set up the repository
```bash
$ add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```

</details>

### Installing Docker

Follow the platform instructions linked above. This was the original package set.
```bash
$ apt-get update
$ apt-get install docker-ce docker-ce-cli containerd.io
```

### Checking the version

Run `docker context show` and then `docker version`. The first reports the selected context. The second gives client and server versions if the engine answers. If only the client runs, check the endpoint configured for that context. The original CLI reported the version below. [Docker contexts](https://docs.docker.com/engine/manage-resources/contexts/) · [Docker version](https://docs.docker.com/reference/cli/docker/version/)

```bash
docker context show
docker version
```

```bash
$ docker --version
Docker version 19.03.13, build 4484c46d9d
```

## Concepts

With Docker installed, before we start using it we need to get to know a few players, and get a rough picture of the tool's structure[^4].

### Docker Engine

Docker uses a client-server architecture, which means it provides a command-line client (**CLI**); most of the time we talk to Docker's background process (the **docker daemon**) by sending network requests (a **RESTful API**) through this CLI. The client, the API and the server program together are called the Docker Engine[^5].

Here's the official diagram of the Docker Engine.

![engine-components-flow.png](/technology/saas/docker/engine-components-flow.png)

You'll notice the diagram also breaks out the concepts of **image**, **container**, **data volumes** and **network**.

If you've used virtual machines before, you've probably downloaded a VM image (an iso file) from somewhere to your own machine (the Host), then loaded it into a VM tool like VMware and run it. In that process you already dealt with several parts that each have their own job, such as virtual network cards and virtual storage, and the concepts above exist in Docker too.

### Docker's architecture

We can understand Docker's architecture through how it's used.

As with virtual machines, imagine you need an Ubuntu operating system environment. Then you need to get an image (**image**), so first you have to download this image from somewhere. In the Docker ecosystem, that somewhere is the **Registry** (a private or public image storage service that holds images, official and community-contributed, built on different operating systems and different environment dependencies).

Next you need to run this image. With a virtual machine that's easy to understand: VMware installs the system from the iso and runs it, and then you're in that system's graphical interface. In Docker, though, this running process becomes purer and simpler: you may only be running one background program (not many), and Docker calls this running state a container (**container**), that is, an instance of an image.

<img src="/technology/saas/docker/architecture.svg" alt="architecture.svg" width="90%">

In the diagram above, `docker pull` and `docker run` correspond to the two steps of downloading an image from the Registry and running the matching operating system environment from the image; `docker build` is the command for making images, and we'll get into its details in the Images section.

## Basic usage

Next we'll do some basic operations with the Docker command-line client.

### Running a container

1. First, run a container from an image called `ubuntu`.
```bash
$ docker run -i -t ubuntu /bin/bash

Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
da7391352a9b: Pull complete
14428a6d4bcd: Pull complete
2c2d948710f2: Pull complete
Digest: sha256:c95a8e48bf88e9849f3e0f723d9f49fa12c5a00cfc6e60d2bc99d87555295e4c
Status: Downloaded newer image for ubuntu:latest
root@8e4765ca5c0e:/#
```
`docker run` is Docker's main command for running containers. The `-i` flag enters interactive command-line mode and keeps STDIN open to listen for the user's further commands, and the `-t` flag makes Docker allocate a pseudo-TTY for the user, used together with `/bin/bash` inside the container.

Without a tag, `ubuntu` resolves to `docker.io/library/ubuntu:latest`. The engine can reuse a local image, and the registry tag can point at different bytes over time. The new container begins with the indicated Bash command, and the prompt now belongs to that process. This recorded pull shows the digest observed in that run.

2. List the images downloaded locally.
Open a new Terminal, and with the command below we can see the `ubuntu:latest` image that has been downloaded locally.
```bash
$ docker image ls

REPOSITORY                                      TAG                 IMAGE ID            CREATED             SIZE
ubuntu                                          latest              f643c72bc252        2 weeks ago         72.9MB
```

3. List the running containers.
In the container list, use its name or container ID to address that specific instance. Docker's default hostname can be based on the short ID, and an explicit hostname can differ.
```bash
$ docker ps --all

CONTAINER ID        IMAGE                                 COMMAND                  CREATED             STATUS                     PORTS                                                                                            NAMES
7cc2d9f71570        ubuntu                                "/bin/bash"              3 seconds ago       Up 2 seconds
```
Note that at this point our container's status is `Up`. If we now exit from the first Terminal, the command prompt switches back to the host's shell, and because the interaction ends, the container moves to the `Exited` status as well.

### Other useful commands

For running containers, you can also use the basic commands below.

- Stop a running container.
  ```
  $ docker container stop <container_name|container_id>
  ```
  
- Remove a stopped container
  ```
  $ docker container rm <container_name|container_id>
  ```
  Note that containers usually have to be stopped before they can be removed; if you want to remove one directly, you can force it with `docker container rm -f <container_name|container_id>`.
  
- Send extra commands to a running container
  For example, open a separate interactive `bash` shell in a running container.
  ```
  $ docker exec -it <container_name|container_id> bash
  ```
  An extra environment variable passed to `docker exec` belongs to the new process and its descendants. The already-running service continues with its original environment.
  ```
  $ docker exec -it -e VAR=1 <container_name|container_id> bash
  ```

### Containers and virtual machines

So far we've been using the idea of a virtual machine to understand Docker, so what's the difference between the two[^6]?

In short, container technology is more lightweight. Suppose your host is Linux: different containers share the same Linux kernel, and each container runs in its own process, kept isolated from other containers and from the host's processes.

A virtual machine, on the other hand, runs a complete operating system. You can think of it as a user who has been granted all of the operating system's resources, using the resources the host provides to implement an independent operating system. That means programs you run in a virtual machine make the host carry more overhead.

<img src="/technology/saas/docker/container@2x.png" alt="container@2x.png" width="45%">

## Images

In the last section we used Docker to run a container with an Ubuntu-based operating system environment, and with the `/bin/bash` command got an interactive Ubuntu shell inside the container.

But that's far from enough. At work we're sure to run into cases that need customized containers. Say a team wants separate containers based on Express.js and SpringBoot: a plain Ubuntu system certainly won't do, since team members would also have to install the Node.js and Java environments and do a lot of business-specific setup, so customizing the container's image becomes a must.

### Building an image

We use Docker's official example[^7] to show how to build your own image. First, get the official sample repository with Git.

```bash
$ git clone https://github.com/dockersamples/node-bulletin-board
$ cd node-bulletin-board/bulletin-board-app
```

You can see there's a `Dockerfile` in this directory; this file describes how to create a new image.

```docker
$ cat Dockerfile

FROM node:current-slim

WORKDIR /usr/src/app
COPY package.json .
RUN npm install

EXPOSE 8080
CMD [ "npm", "start" ]

COPY . .
```

Let's go through what makes up the image, step by step.

1. `FROM node:current-slim`
  This `Dockerfile` uses the `node:current-slim` image as its base image, which means the image being built is entirely a customization layered on top of `node:current-slim` (so anyone can build on a standard image from the community or the official source, without installing the base environment all over again).

2. `WORKDIR /usr/src/app`
  The image's default working directory is `/usr/src/app`, which means once the image runs as a container, the container automatically goes into this path, so developers can keep some config files in a directory they chose themselves.
  
3. `COPY package.json .`
  Copy the `package.json` file from `/path/to/node-bulletin-board/bulletin-board-app` on the host into `/usr/src/app` in the image.
  
4. `RUN npm install`
  Run NPM, Node.js's package manager, to install all the Node.js project dependencies listed in `package.json`.
  
5. `EXPOSE 8080`
  Document the port the application expects to listen on inside the container. Reachability from the host requires an appropriate network route, such as the published port below. [Dockerfile EXPOSE](https://docs.docker.com/reference/dockerfile/#expose)
  
6. `CMD [ "npm", "start" ]`
  Set the default command for when the image runs as a container. In the last section we used `/bin/bash` as the command after entering the container running the `ubuntu:latest` image. Here, the image we built runs `npm start` by default once it's a container; this command looks for the current Node.js project's start script described in `package.json`, and looking in `package.json` shows that it's `node server.js`.
  
7. `COPY . .`
  This command copies all the Node.js source files under `/path/to/node-bulletin-board/bulletin-board-app` into `/usr/src/app` in the image.
  
Once we understand the contents of the `Dockerfile`, we use the command below to build the image for real.

```bash
$ docker build --tag bulletinboard:1.0 .

Sending build context to Docker daemon  45.57kB
Step 1/7 : FROM node:current-slim
 ---> 9ac9e9f30b2c
Step 2/7 : WORKDIR /usr/src/app
 ---> Running in 266813564f95
Removing intermediate container 266813564f95
 ---> 20d33d49fc42
Step 3/7 : COPY package.json .
 ---> 852ab2e63c38
Step 4/7 : RUN npm install
 ---> Running in d4cfe37404de
...
```
If the build succeeds, `docker image ls` shows an image called `bulletinboard:1.0` in the list.

For a local smoke check, publish the port on the loopback interface of the Docker host.

```bash
docker run --publish 127.0.0.1:8000:8080 --detach --name bb bulletinboard:1.0
```

The publish rule forwards `http://127.0.0.1:8000` on the Docker host to port 8080 in the container. Check the mapping with `docker port bb 8080`, then request that local URL to verify the application responds.

`--detach` means running in the background, rather than staying interactively in the Terminal foreground waiting for user input like the `/bin/bash` above.

`--name bb` names the new container `bb`.

Last comes the name of the image the container depends on, in the format `<image name>:<image version>`.

Once the command above succeeds, a Node.js project based on the `node:current-slim` environment can be reached through port 8000 on the host.

### Pushing an image to Docker Hub

Once your custom image is built, you can share it by uploading it to Docker Hub, so other developers can get your image with `docker pull`; this is a bit like how the open-source community on Github works.

First create a [Docker Hub account](https://hub.docker.com/signup) and fill in your `Docker ID`. After logging in, first use `docker tag` locally to tag the image you're going to upload (because Docker Hub identifies images in different users' namespaces in the format `<Your Docker ID>/<Repository Name>:<tag>`).
```bash
$ docker tag bulletinboard:1.0 <Your Docker ID>/bulletinboard:1.0
```

Then you can push it to Docker Hub.
```bash
$ docker push <Your Docker ID>/bulletinboard:1.0
```

## Volumes

With the steps above you can build images of custom services with Docker and share them on Docker Hub. You've contributed a Node.js-stack image to your team; from now on, when the service gets updated, you only need to change the project source and rebuild the image, and hand it to the ops folks to write a `docker run` script for one-click deployment. Everything looks just fine.

But the other backend folks get a headache when they see this. The services they look after aren't only business services but also storage services, and some slightly more complex business cases also use caches and non-relational databases. If these services can be containerized as images, who manages the most important part, the data?

Docker offers two ways to persist the data services produce: volumes and bind mounts. The former is a bit like external storage (say you plug a portable hard drive into a computer to copy data; even if that computer later has problems, the data on the drive won't be lost). The latter relies on the host's directory structure and only adds a layer of mapping (like making a shortcut to some path).

volumes are what the official docs recommend more[^8], because they're managed entirely by Docker itself, with no need to lean on the host's directories, and volumes are shared between containers, with advantages for data migration, backup, restore, remote cloud storage, data encryption and cross-platform handling.

A named volume can outlive a container and be mounted by a replacement. Its lifetime is separate from the writable container layer. Removing the named volume deletes that stored data. With a bind mount, the selected host directory remains the storage owner. [Docker volumes](https://docs.docker.com/engine/storage/volumes/)

The diagram below briefly describes the difference between volumes and bind mounts.

![types-of-mounts-volume.png](/technology/saas/docker/types-of-mounts-volume.png)

### Using volumes for storage

Since volumes have so many advantages, let's first look at what they do and how to use them.

1. Create volumes
  To create a volume you can simply give it a name; below we create a storage volume called `my-vol`.
  ```bash
  $ docker volume create my-vol
  ```
  
2. List all volumes
  ```bash
  $ docker volume ls

local               my-vol
  ```
  
3. Inspect a volume in detail
  ```bash
  $ docker volume inspect my-vol
[
    {
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/my-vol/_data",
        "Name": "my-vol",
        "Options": {},
        "Scope": "local"
    }
]
  ```
  
4. Remove a volume
  ```bash
  $ docker volume rm my-vol
  ```
  
### Using volumes with containers

Normally, we use volumes together with running containers.

```bash
$ docker run -d \
  --name devtest \
  -v myvol2:/app \
  nginx:latest
```
The command above uses the `nginx:latest` image, creates a container called `devtest` in the background, and creates a volume called `myvol2`, mapped to the `/app` directory in the container.

A named volume mounted at `/app` becomes the filesystem view the process sees at that path. Writes to that path go to the volume. By default, mounting an empty volume over existing image files copies those files into that volume once. Mounting an already populated volume shows those contents, which obscure the original image files while the mount is present. The example's `/app` becomes a mount point. The application would need to use `/app` for it to retain application data. [Docker volume mount behavior](https://docs.docker.com/engine/storage/volumes/#mounting-a-volume-over-existing-data)

### Backup

The following archive example copies a volume whose files are ready to read together. For a live database, use its supported backup method or quiesce writers at the point defined by its recovery contract. A tar archive of changing files has no application-consistency guarantee.

In production, service data is usually backed up redundantly in several places with separate backup scripts, and data in Docker volumes can likewise be packed up and copied out on its own.

```bash
$ docker run -v /dbdata --name dbstore ubuntu /bin/bash
```
The command above creates an anonymous volume mapped to all the files under the `/dbdata` path in the container `dbstore`; next we'll back up the content of this directory.

```bash
$ docker run --rm --volumes-from dbstore -v "$PWD:/backup" ubuntu tar cvf /backup/backup.tar /dbdata
```
The command above creates a new container; `--rm` removes the container automatically after it exits, instead of keeping it in the `Exited` status. This container shares the same volume from the container called `dbstore`: `--volumes-from` mounts the `dbstore` container's mount point `/dbdata` at the same path in the new container.

`-v "$PWD:/backup"` maps the host's current path to the `/backup` directory in the new container. Together with the command run in the new container at the end, `tar cvf /backup/backup.tar /dbdata` packs the data shared into this container's `/dbdata` into the `/backup` directory as `backup.tar`. Because `/backup` is mapped to the host's current directory, the `/backup/backup.tar` archive ends up in the host's current directory, which completes the backup of the volume from the `dbstore` container.

### Restore

Restore `backup.tar` into a newly created volume so the original remains available for comparison. After extraction, compare the expected file names, checksums and ownership with the intended backup. For a database, open the recovered copy in an isolated application instance and read a known record using the application's supported recovery procedure.

```bash
$ docker run -v /dbdata --name dbstore2 ubuntu /bin/bash
```
The command above creates a container called `dbstore2` from the `ubuntu` image, and maps `dbdata` into a new anonymous volume.

```bash
$ docker run --rm --volumes-from dbstore2 -v "$PWD:/backup" ubuntu bash -c "cd /dbdata && tar xvf /backup/backup.tar --strip-components=1"
```
Next, create a new container that's cleaned up once it exits. This container shares `dbstore2`'s mount point `/dbdata` and maps the host's current path to `/backup` in the container; because of that mapping, the `backup.tar` in the host's current directory shows up directly under `/backup` in this container.

Finally, this container runs `bash -c "cd /dbdata && tar xvf /backup/backup.tar --strip-components=1"`, which `cd`s into `/dbdata` and then extracts everything in the `/backup/backup.tar` archive. That way the contents of the backup file `backup.tar`, originally in the host's current directory, are restored into this container's `/dbdata` directory, and because this container shares a volume with the container `dbstore2`, everything extracted into this container's `/dbdata` is shared into `dbstore2`'s `/dbdata` directory.

## Networking

In the last section we used volumes to persist what's produced inside containers, and the data storage part of real scenarios seems solved. But in production the actual service and the database are usually deployed in different containers, so letting the business server (such as Flask or Express.js) talk to the container that hosts the database becomes an essential feature.

Docker, of course, provides a complete networking system for communication between containers.

### Network drivers

Docker manages its networking through several different drivers[^10].

- bridge
  A bridge connects containers on one Docker host. A user-defined bridge also supplies name resolution between its members.
  
- host
  Host mode shares the engine host's network namespace on Linux. Other kinds of isolation depend on the container configuration.

- overlay
  An overlay can connect workloads on different Docker hosts in a Swarm. Participating hosts must share the cluster's network control plane.

- macvlan
  This driver can assign a MAC address to a container, so the container shows up on the network as a real physical device.

- none
  Disables the container's networking; usually used together with a custom network driver.
  
- Network Plugins[^11]
  You can configure network plugins for containers yourself through Docker Hub or third-party providers.

### Container-to-container communication in practice

The original lab compares the built-in `bridge` network with a user-defined bridge. Start by checking which network each container joined. Containers on a user-defined bridge can resolve each other's names. On the built-in default bridge, a failed name lookup alone does not establish whether an IP address is reachable. Test the actual application port after resolving the peer. [Docker bridge driver](https://docs.docker.com/engine/network/drivers/bridge/)

The command/output blocks below are from the original lab. Its assigned addresses are evidence about that run. Use your own `docker network inspect` output for a new run.

1. List the networks that already exist
```bash
$ docker network ls

NETWORK ID          NAME                DRIVER              SCOPE
17e324f45964        bridge              bridge              local
6ed54d316334        host                host                local
7092879f2cc8        none                null                local
```

2. Run two `alpine` containers
```bash
$ docker run -dit --name alpine1 alpine ash

$ docker run -dit --name alpine2 alpine ash
```
The Alpine image packages a small Linux userspace, including the `ash` shell. Its container uses the kernel of the engine host.

Running with `-dit` puts the interactive `ash` shell, waiting for input, straight into the background.

3. See which containers are connected to the bridge network
```bash
$ docker network inspect bridge

[
    {
        "Name": "bridge",
        "Id": "17e324f459648a9baaea32b248d3884da102dde19396c25b30ec800068ce6b10",
        "Created": "2017-06-22T20:27:43.826654485Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": null,
            "Config": [
                {
                    "Subnet": "172.17.0.0/16",
                    "Gateway": "172.17.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Containers": {
            "602dbf1edc81813304b6cf0a647e65333dc6fe6ee6ed572dc0f686a3307c6a2c": {
                "Name": "alpine2",
                "EndpointID": "03b6aafb7ca4d7e531e292901b43719c0e34cc7eef565b38a6bf84acf50f38cd",
                "MacAddress": "02:42:ac:11:00:03",
                "IPv4Address": "172.17.0.3/16",
                "IPv6Address": ""
            },
            "da33b7aa74b0bf3bda3ebd502d404320ca112a268aafe05b4851d1e3312ed168": {
                "Name": "alpine1",
                "EndpointID": "46c044a645d6afc42ddd7857d19e9dcfb89ad790afb5c239a35ac0af5e8a5bc5",
                "MacAddress": "02:42:ac:11:00:02",
                "IPv4Address": "172.17.0.2/16",
                "IPv6Address": ""
            }
        },
        "Options": {
            "com.docker.network.bridge.default_bridge": "true",
            "com.docker.network.bridge.enable_icc": "true",
            "com.docker.network.bridge.enable_ip_masquerade": "true",
            "com.docker.network.bridge.host_binding_ipv4": "0.0.0.0",
            "com.docker.network.bridge.name": "docker0",
            "com.docker.network.driver.mtu": "1500"
        },
        "Labels": {}
    }
]
```
The output above includes IP and gateway information; we mainly care about the `Containers` property, which holds exactly the IP addresses assigned to the two `alpine`-based container instances we just created.

The container `alpine1` got the address `172.17.0.2`, and `alpine2` got `172.17.0.3`.

4. Connect to a container
```bash
$ docker attach alpine1

/ #
```
The `attach` command takes us back into a container running in the background; note that the command prompt changes, meaning we're now inside the container `alpine1`.

Next, look at the network information inside the container.

```bash
# ip addr show

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
27: eth0@if28: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue state UP
    link/ether 02:42:ac:11:00:02 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.2/16 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:acff:fe11:2/64 scope link
       valid_lft forever preferred_lft forever
```

The second interface shows `172.17.0.2`, matching `docker network inspect bridge` in the same transcript.

5. Test network connectivity
```bash
# ping -c 2 baidu.com

PING google.com (172.217.3.174): 56 data bytes
64 bytes from 172.217.3.174: seq=0 ttl=41 time=9.841 ms
64 bytes from 172.217.3.174: seq=1 ttl=41 time=9.897 ms

--- baidu.com ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 9.841/9.869/9.897 ms
```
The recorded command and heading name different destinations. Preserve the output as historical context. To verify outbound access, compare the intended hostname, resolved address and returned application response for the same request.

6. Test connectivity between containers
```bash
# ping -c 2 alpine2

ping: bad address 'alpine2'
```
The `bad address` result means the name was unresolvable in that attempt. The two inspected addresses were on the same default bridge, so a distinct attempt by address would answer the connectivity question.

7. Create a bridge network
First leave the `alpine1` container environment: hold `CTRL` and type `p` then `q`, so the container doesn't exit the way `CTRL` + `d` would, and its running state stays in the background.

Now let's create a bridge network.
```bash
$ docker network create --driver bridge alpine-net
```

After it's created, list the networks again, and the custom bridge network shows up.
```bash
$ docker network ls

NETWORK ID          NAME                DRIVER              SCOPE
e9261a8c9a19        alpine-net          bridge              local
...
```

Right after, look at the details of `alpine-net`.
```bash
$ docker network inspect alpine-net

[
    {
        "Name": "alpine-net",
        "Id": "e9261a8c9a19eabf2bf1488bf5f208b99b1608f330cff585c273d39481c9b0ec",
        "Created": "2017-09-25T21:38:12.620046142Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "172.18.0.0/16",
                    "Gateway": "172.18.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Containers": {},
        "Options": {},
        "Labels": {}
    }
]
```
Note the gateway information `IPAM.Config.Gateway` is `172.18.0.1`.

8. Run containers in custom bridge mode
```bash
$ docker run -dit --name alpine3 --network alpine-net alpine ash

$ docker run -dit --name alpine4 --network alpine-net alpine ash

$ docker run -dit --name alpine5 alpine ash

$ docker run -dit --name alpine6 --network alpine-net alpine ash
```

The new containers are all running.
```bash
$ docker container ls

CONTAINER ID        IMAGE               COMMAND             CREATED              STATUS              PORTS               NAMES
156849ccd902        alpine              "ash"               41 seconds ago       Up 41 seconds                           alpine6
fa1340b8d83e        alpine              "ash"               51 seconds ago       Up 51 seconds                           alpine5
a535d969081e        alpine              "ash"               About a minute ago   Up About a minute                       alpine4
0a02c449a6e9        alpine              "ash"               About a minute ago   Up About a minute                       alpine3
```

9. Look at the `alpine-net` information
```bash
$ docker network inspect alpine-net

[
    {
        "Name": "alpine-net",
        "Id": "e9261a8c9a19eabf2bf1488bf5f208b99b1608f330cff585c273d39481c9b0ec",
        "Created": "2017-09-25T21:38:12.620046142Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "172.18.0.0/16",
                    "Gateway": "172.18.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Containers": {
            "0a02c449a6e9a15113c51ab2681d72749548fb9f78fae4493e3b2e4e74199c4a": {
                "Name": "alpine3",
                "EndpointID": "c83621678eff9628f4e2d52baf82c49f974c36c05cba152db4c131e8e7a64673",
                "MacAddress": "02:42:ac:12:00:02",
                "IPv4Address": "172.18.0.2/16",
                "IPv6Address": ""
            },
            "156849ccd902b812b7d17f05d2d81532ccebe5bf788c9a79de63e12bb92fc621": {
                "Name": "alpine6",
                "EndpointID": "058bc6a5e9272b532ef9a6ea6d7f3db4c37527ae2625d1cd1421580fd0731954",
                "MacAddress": "02:42:ac:12:00:04",
                "IPv4Address": "172.18.0.4/16",
                "IPv6Address": ""
            },
            "a535d969081e003a149be8917631215616d9401edcb4d35d53f00e75ea1db653": {
                "Name": "alpine4",
                "EndpointID": "198f3141ccf2e7dba67bce358d7b71a07c5488e3867d8b7ad55a4c695ebb8740",
                "MacAddress": "02:42:ac:12:00:03",
                "IPv4Address": "172.18.0.3/16",
                "IPv6Address": ""
            }
        },
        "Options": {},
        "Labels": {}
    }
]
```
We can see that the three containers `alpine3`, `alpine4` and `alpine6` are all attached to the `alpine-net` network.

10. Test connectivity between containers again
```bash
$ docker container attach alpine3

# ping -c 2 alpine4

PING alpine2 (172.18.0.3): 56 data bytes
64 bytes from 172.18.0.3: seq=0 ttl=64 time=0.085 ms
64 bytes from 172.18.0.3: seq=1 ttl=64 time=0.090 ms

--- alpine4 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.085/0.087/0.090 ms

# ping -c 2 alpine6

PING alpine4 (172.18.0.4): 56 data bytes
64 bytes from 172.18.0.4: seq=0 ttl=64 time=0.076 ms
64 bytes from 172.18.0.4: seq=1 ttl=64 time=0.091 ms

--- alpine6 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.076/0.083/0.091 ms

# ping -c 2 alpine3

PING alpine1 (172.18.0.2): 56 data bytes
64 bytes from 172.18.0.2: seq=0 ttl=64 time=0.026 ms
64 bytes from 172.18.0.2: seq=1 ttl=64 time=0.054 ms

--- alpine3 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.026/0.040/0.054 ms

# ping -c 2 alpine5

ping: bad address 'alpine5'
```
The inspected addresses agree with the recorded responses for members of `alpine-net`, although some names printed in the copied output disagree with the command text. The failed `alpine5` name lookup is consistent with its missing membership. It does not by itself establish which routes or application ports are reachable.

11. Remove all the containers and the custom bridge network
```
$ docker container stop alpine1 alpine2 alpine3 alpine4 alpine5 alpine6

$ docker container rm alpine1 alpine2 alpine3 alpine4 alpine5 alpine6

$ docker network rm alpine-net
```

### iptables

On Linux bridge networks, Docker configures firewall and forwarding rules for isolation, address translation and published ports. Use the guidance for the engine's configured firewall backend when inspecting how a packet reaches a container. [Docker packet filtering](https://docs.docker.com/engine/network/packet-filtering-firewalls/)

### Security

For the sample web service, `EXPOSE 8080` describes the container-side port and `--publish 127.0.0.1:8000:8080` creates the local forwarding rule. Without an explicit host address, publication normally binds to all host addresses. For a database used only by an application on the same user-defined bridge, configure the application to use the database's container name and its internal port. Publishing that port adds a separate route from the host. [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)

On a Linux host using UFW, Docker's forwarding rules for a published port can take a path that bypasses the rules UFW normally applies to host input. To verify intended access, look at both the actual binding and the effective firewall path, and test from a client permitted for that deployment. The original notes record one observation after changing a third-party UFW integration and restarting: an external attempt to connect to 8000 then failed. A different host needs its own binding and firewall observation.[^14] [Original observation](https://github.com/black-pearl-team/wiki/blob/d2be0190be48363ec9525ad422724f479e306d87/technology/saas/docker.md#L744-L781) The current engine documentation identifies the relevant rule chains and supported firewall backends. [Docker packet filtering](https://docs.docker.com/engine/network/packet-filtering-firewalls/)

## Orchestration and configuration

Compose describes the services, named volumes and networks of one application. For example, a service can address its database by service name on their shared project network. Use the rendered configuration to check the intended bindings before starting the project. [Compose services](https://docs.docker.com/reference/compose-file/services/)


## Clustering services

### Docker Swarm

Swarm runs services across participating Docker nodes. The service describes the desired tasks; the scheduler chooses the nodes that run them. [Swarm services](https://docs.docker.com/engine/swarm/services/)

### Kubernetes

A Kubernetes Deployment declares a pod template and replica count. Its controller works to keep that set running, while a Service gives clients a stable destination over the selected pods. [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)

# The ecosystem

## Continuous integration

A pipeline can build the image once, run tests against that same image and pass its content identity to a release job. Keep the build result and the deployment result separate so a successful build does not stand in for a service test.

<img src="/technology/saas/docker/inner-outer-loop.png" alt="inner-outer-loop.png" width="90%">

## Private image registry

Docker provides a platform for storing and distributing images called Registry[^15], and the platform itself can run the Docker way, as a container.

Unlike the Docker Hub service, the point of Registry is to build **private** image storage of your own.

### Setting it up and using it

Run an unauthenticated Distribution registry on the Docker host's loopback for a local push/pull exercise. Use a fresh container name. [Distribution deployment guide](https://distribution.github.io/distribution/about/deploying/)

```bash
docker run -d -p 127.0.0.1:5000:5000 --name wiki-registry-demo registry:3
```

The command above gives us an image hosting service running on port 5000; next let's push an image to it.

First, pull the ubuntu image from Docker Hub to the local machine.

```bash
docker pull ubuntu
```

Then rename the local ubuntu image with the `tag` command.

```bash
docker image tag ubuntu localhost:5000/myfirstimage
```
Tagging adds another reference to the same local image. Here `localhost:5000` is the destination registry, `myfirstimage` is the repository, and the omitted tag defaults to `latest`. Docker Hub also supplies a default registry and the `library` namespace in the Ubuntu case.[^16]

Take `docker pull ubuntu` as an example: the full command is `docker pull docker.io/library/ubuntu:latest`.

After renaming, you can push it straight to the private registry.
```bash
docker push localhost:5000/myfirstimage
```

From the same engine host, pull the exact reference back. Another machine would use its own resolvable registry address and network access.
```bash
docker pull localhost:5000/myfirstimage
```

### Supporting HTTPS

A client reaching the registry over a network needs to verify the server name and certificate chain. The registry may terminate TLS itself, as in the Compose example below, or an approved proxy may terminate it in front of a private backend. The certificate must cover the name actually used for push and pull. For an internal registry, clients can trust the organization CA. The registry process needs read access to its certificate and private key. Mount those files from their maintained source so rotation has a defined owner. [Distribution deployment guide](https://distribution.github.io/distribution/about/deploying/)

### User authentication

TLS authenticates the endpoint and protects the exchange. The registry also checks who may push or pull. Distribution's basic authentication accepts a bcrypt htpasswd file and should be used with TLS. In this single-host Compose example, point `registry.example.test` at loopback and provide a trusted certificate for that name in `certs/`. Put the bcrypt file in `auth/htpasswd`, created through an interactive password prompt. For a new file, create the `auth/` directory and run `htpasswd -Bc auth/htpasswd reviewer`. The registry reads these two directories and writes images to its named data volume. [Distribution authentication](https://distribution.github.io/distribution/about/deploying/#native-basic-auth)

```yaml
services:
  registry:
    image: registry:3
    ports:
      - "127.0.0.1:5443:5000"
    environment:
      REGISTRY_HTTP_TLS_CERTIFICATE: /run/registry-tls/fullchain.pem
      REGISTRY_HTTP_TLS_KEY: /run/registry-tls/privkey.pem
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_PATH: /run/registry-auth/htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry
    volumes:
      - registry-data:/var/lib/registry
      - type: bind
        source: ./certs
        target: /run/registry-tls
        read_only: true
      - type: bind
        source: ./auth
        target: /run/registry-auth
        read_only: true

volumes:
  registry-data:
```

Validate the declaration with `docker compose config -q`. Use `docker compose up -d` in the intended local test project. The protected endpoint is `https://registry.example.test:5443/v2/`. Check the trusted connection without credentials first. The configured endpoint should challenge an anonymous client. Then use `docker login registry.example.test:5443` and push and pull an agreed test tag under that host name. Compare its digest across clients when enrolling a separate network client.

### RESTful API

A GET request to `/v2/` is the distribution API readiness check. A protected endpoint can answer with an authentication challenge while TLS and routing are already working. Record that check separately from a push/pull and digest verification. [Distribution HTTP API](https://distribution.github.io/distribution/spec/api/)

## GUI services

Docker Desktop can show the containers, images and volumes on its selected engine. Use their exact names to match the view to a command-line observation.

## Monitoring

Start with the container state, then read the original service logs and resource counters. The application response still determines whether the service works. [Docker runtime metrics](https://docs.docker.com/engine/containers/runmetrics/)

# How Docker works

After using Docker in the last chapter for things like continuous integration, service deployment and private image hosting, let's try to think: if it were up to us, how would we build containers on top of what the Linux operating system provides?

## Resource isolation

Docker implements resource isolation with Linux namespaces[^18]; you can read about this feature in the Linux manual.

```
$ man namespaces
```

The resources here can be thought of as the complete operating system environment we depend on once services run in containers, such as separate processes, separate network interfaces and separate mount points.

Unlike the other processes running on the host, container processes get a separate, isolated operating system environment through namespaces. With the `clone` system call, flags control exactly what gets isolated, and the resources to isolate can be chosen along the following dimensions.

- Host UTS (Unix Time-sharing System)
  Pass `CLONE_NEWUTS` to isolate the hostname and domain name
- Process ID PID (Process ID)
  Pass `CLONE_NEWPID` to isolate process IDs
- Inter-process communication IPC (Inter-Process Communication)
  Pass `CLONE_NEWIPC` to separate System V IPC objects and POSIX message queues
- Network
  Pass `CLONE_NEWNET` to isolate network devices and ports
- Mount points (Mount)
  Pass `CLONE_NEWNS` to isolate file system mount points

Following [ Let's write one in Go from scratch](https://www.youtube.com/watch?v=HPuvDm8IC-4)[^19], published by [GopherCon UK](https://www.youtube.com/channel/UC9ZNrGdT2aAdrNbX78lbNlQ), we can understand from the key logic how namespaces actually achieve basic resource isolation.

### UTS (Unix Time-sharing System)

The [first version of the logic](https://youtu.be/HPuvDm8IC-4?t=609) below, written in Go, calls the system interface `clone` with the `CLONE_NEWUTS` flag to isolate the hostname.

```go
package main

import (
    "fmt"
    "os"
    "os/exec"
    "syscall"
)

func main() {
    switch os.Args[1] {
    case "run":
        run()
    default:
        panic("what?")
    }
}

func run() {
    fmt.Printf("running %v\n", os.Args[2:])
    cmd := exec.Command(os.Args[2], os.Args[3:]...)
    cmd.Stdin = os.Stdin
    cmd.Stdout = os.Stdout
    cmd.Stderr = os.Stderr

    cmd.SysProcAttr = &syscall.SysProcAttr{
        Cloneflags: syscall.CLONE_NEWUTS,
    }

    must(cmd.Run())
}

func must(err error) {
    if err != nil {
        panic(err)
    }
}
```

The original Linux experiment created a shell in a new UTS namespace, changed its hostname and left the host hostname alone. That observation tests one resource view. These Go excerpts demonstrate individual kernel boundaries. A container runtime also establishes mounts, user and capability policy, resource limits and other isolation.

```bash
$ go run main.go run /bin/bash
running [/bin/bash]
# hostname
jovi.archer
# hostname foobar
# hostname
foobar
# exit
$ hostname
jovi.archer
```

### PID

Before isolating process IDs, we need to know a few things about processes in Linux.

If you've used the `ps -ef` command to look at the processes running on your system, you'll have noticed the two special processes below.

```bash
$ ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 22:05 ?        00:00:01 /sbin/init
root         2     0  0 22:05 ?        00:00:00 [kthreadd]
```

One is the `/sbin/init` process with PID 1, which runs the system's initialization tasks; the other, `kthreadd`, helps create kernel threads.

If you've also used the `pstree` command, you'll have seen a very vivid process tree printed in the terminal, roughly like this.

```bash
systemd─┬─accounts-daemon─┬─{gdbus}
        │                 └─{gmain}
        ├─acpid
        ├─agetty
        ├─atd
        ├─containerd─┬─containerd-shim─┬─v2ray───7*[{v2ray}]
        │            │                 └─9*[{containerd-shim}]
        │            └─8*[{containerd}]
        ├─cron
        ├─dbus-daemon
        ├─dockerd───7*[{dockerd}]
        ├─2*[iscsid]
        ├─lvmetad
        ├─mdadm
        ├─polkitd─┬─{gdbus}
        │         └─{gmain}
        ├─rsyslogd─┬─{in:imklog}
        │          ├─{in:imuxsock}
        │          └─{rs:main Q:Reg}
        ├─snapd───8*[{snapd}]
        ├─sshd───sshd───bash
        ├─systemd───(sd-pam)
        ├─systemd-journal
        ├─systemd-logind
        ├─systemd-timesyn───{sd-resolve}
        └─systemd-udevd
```
The original host's process tree shows systemd supervising services and containerd supervising runtime shims. The host can see those processes. Inside the PID namespace the initial process can have a different PID, with its own visible process subtree.

So how does Docker isolate processes from the host? We add to the Go code above the [`CLONE_NEWPID`](https://youtu.be/HPuvDm8IC-4?t=670) flag of the `clone` system call, which the process isolation in namespaces relies on, plus a new Child process to make the result easy to see.

```go
package main

import (
    "fmt"
    "os"
    "os/exec"
    "syscall"
)

func main() {
    switch os.Args[1] {
    case "run":
        run()
    case "child":
        child()
    default:
        panic("what?")
    }
}

func run() {
    fmt.Printf("running %v\n", os.Args[2:])
    cmd := exec.Command("/proc/self/exe", append([]string{"child"}, os.Args[2:]...)...)
    cmd.Stdin = os.Stdin
    cmd.Stdout = os.Stdout
    cmd.Stderr = os.Stderr

    cmd.SysProcAttr = &syscall.SysProcAttr{
        Cloneflags: syscall.CLONE_NEWUTS | syscall.CLONE_NEWPID,
    }

    must(cmd.Run())
}

func must(err error) {
    if err != nil {
        panic(err)
    }
}

func child() {
    fmt.Printf("running %v as pid: %d\n", os.Args[2:], os.Getpid())
    cmd := exec.Command(os.Args[2], os.Args[3:]...)
    cmd.Stdin = os.Stdin
    cmd.Stdout = os.Stdout
    cmd.Stderr = os.Stderr
    
    must(cmd.Run())
}
```
The printed `os.Getpid()` demonstrates the child seeing itself as PID 1 in its new namespace. The displayed code inherits the host's procfs mount. A `ps` listing depends on which PID namespace owns the mounted procfs. A runtime that gives the container a namespace-local listing supplies the corresponding procfs in its own mount namespace. [Linux PID namespaces](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)

### IPC

An IPC namespace controls the scope of System V shared memory, semaphores and message queues, and POSIX message queues. Filesystem paths and network connections have their own namespaces and access rules. [Linux IPC namespaces](https://man7.org/linux/man-pages/man7/ipc_namespaces.7.html)

### Network

The network namespace holds interfaces, addresses, routes and port numbers. Connecting a container interface to a bridge is a separate operation performed by the runtime. This is how two containers can each listen on port 8080 and still have different connectivity.

### Mount points

A mount namespace provides a separate view of the mount table. A bind mount or named volume intentionally gives the container access to storage outside its writable layer. Mount flags determine how the container can use that path.

## cgroup

Control groups account for and can limit resource use, for example CPU share and memory. Resource limits affect what the process can consume. Namespaces affect which resources it can see. [Docker resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)

## Storage drivers

A container filesystem can combine read-only image layers with a writable layer for that container. Files written to a volume follow the volume path instead. [Docker storage drivers](https://docs.docker.com/engine/storage/drivers/)

### Union FS

A layered filesystem such as OverlayFS can present several image layers as one tree. When a container changes a file from a lower layer, the write is represented in the upper layer. Removing the container discards that writable layer. [OverlayFS storage driver](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/)

[^1]: [Docker Overview | Docker Documentation](https://docs.docker.com/get-started/docker-overview/)
[^2]: [Get Docker | Docker Documentation](https://docs.docker.com/get-docker/)
[^3]: [Install Docker Engine | Docker Documentation](https://docs.docker.com/engine/install/#server)
[^4]: [Docker overview # Docker architecture | Docker Documentation](https://docs.docker.com/get-started/docker-overview/#docker-architecture)
[^5]: [Docker overview # Docker Engine | Docker Documentation](https://docs.docker.com/get-started/docker-overview/#docker-engine)
[^6]: [Orientation and setup # Containers and virtual machines | Docker Documentation](https://docs.docker.com/get-started/#containers-and-virtual-machines)
[^7]: [Build and run your image | Docker Documentation](https://docs.docker.com/get-started/part2/#set-up)
[^8]: [Use volumes | Docker Documentation](https://docs.docker.com/engine/storage/volumes/)
[^9]: [Use volumes # choose-the--v-or---mount-flag | Docker Documentation](https://docs.docker.com/engine/storage/volumes/#choose-the--v-or---mount-flag)
[^10]: [Networking overview | Docker Documentation](https://docs.docker.com/network/)
[^11]: [Plugins and Services | Docker Documentation](https://docs.docker.com/engine/extend/plugins_services/)
[^12]: [Networking with standalone containers | Docker Documentation](https://docs.docker.com/engine/network/drivers/bridge/)
[^13]: [Docker and iptables | Docker Documentation](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
[^14]: [chaifeng/ufw-docker: To fix the Docker and UFW security flaw without disabling iptables](https://github.com/chaifeng/ufw-docker)
[^15]: [Docker Registry | Docker Documentation](https://distribution.github.io/distribution/)
[^16]: [About Registry | Docker Documentation](https://docs.docker.com/reference/cli/docker/image/tag/)
[^17]: [Deploy a registry server | Docker Documentation](https://distribution.github.io/distribution/about/deploying/)
[^18]: [namespaces(7) - Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html)
[^19]: [Golang UK Conf. 2016 - Liz Rice - What is a container, really? Let's write one in Go from scratch](https://www.youtube.com/watch?v=HPuvDm8IC-4)