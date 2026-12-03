---
title: Docker 应用和原理
description: 使用容器化技术搭建微服务
published: true
date: 2023-03-08T02:25:48.438Z
tags: docker
editor: markdown
dateCreated: 2020-12-10T17:21:10.697Z
---

[English](/technology/saas/docker.md) · **中文**

# Docker 应用

## 什么是 Docker

Docker 是一个可以用作[开发和发布应用、部署应用的开源平台](https://docs.docker.com/get-started/docker-overview/)[^1]，你可以用它运行服务或者一段程序脚本，并且可以将运行的环境依赖封装为镜像保存起来便于你下次运行。

它还能为你隔离多个服务，比如你运行了一个搭建在 Ubuntu 操作系统之上的 Nginx 服务器，或是一个 CentOS 系统安装了 Python 环境并运行了 Flask 服务，你都可以将它们分别打包为不同的镜像，并作为独立的服务运行在同一个宿主机上。

下文沿着一个 Node.js 服务看清四件事。镜像装入程序和用户空间文件，Docker 用这些文件启动进程成为容器，持久卷另外保存数据，发布端口则给客户端提供入口。Linux 容器共用运行引擎的机器的内核。macOS 上的 Docker Desktop 把 Linux 容器放在一台 Linux 虚拟机中运行。 [Docker 概述](https://docs.docker.com/get-started/docker-overview/) · [Docker Desktop 网络](https://docs.docker.com/desktop/features/networking/)

## 安装

为了更快地理解 Docker 的用途和功能，我们先完成安装流程，Docker 支持多平台的安装[^2]。

鉴于容器多用于服务化环境，我们这里选择 Linux - Ubuntu 作为安装 Docker 的操作系统，其他 Linux 发行版环境可以[参考官网自行选择](https://docs.docker.com/engine/install/#server)[^3]。

先确认操作系统和准备使用的引擎。macOS 的 Docker Desktop 管理本机的 Linux 引擎。Ubuntu 上使用当前的 Docker Engine 安装指南，里面说明了支持的系统版本和架构、冲突软件包，以及只为该软件源配置的签名密钥。安装会改变主机上的软件包和服务状态。 [Ubuntu 安装指南](https://docs.docker.com/engine/install/ubuntu/)

### 安装前的工作

现在按相应平台的指南安装。下方保留早期 Ubuntu 笔记的包配置和签名指纹实录。

<details>
<summary>原 Ubuntu 软件包与签名密钥记录</summary>

1. 更新 `apt` 索引源并安装前提依赖。
```bash
$ apt-get update

$ apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
```

2. 添加 Docker 的官方 GPG 密钥。
```bash
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
验证指纹密钥是否正确，通过下面的命令搜索 `9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88` 是否匹配。
```bash
$ apt-key fingerprint 0EBFCD88

pub   rsa4096 2017-02-22 [SCEA]
      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
sub   rsa4096 2017-02-22 [S]
```

3. 设置源
```bash
$ add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```

</details>

### 安装 Docker

当前安装按上面链接中的平台步骤执行。下面保留原包列表。
```bash
$ apt-get update
$ apt-get install docker-ce docker-ce-cli containerd.io
```

### 确认版本

先用 `docker context show` 看 CLI 选择了哪个上下文，再用 `docker version` 查看版本。引擎答复时会返回 Server 版本。只有 Client 信息时，应查该上下文实际指向的引擎。下面是原笔记中的 CLI 输出。 [Docker contexts](https://docs.docker.com/engine/manage-resources/contexts/) · [Docker version](https://docs.docker.com/reference/cli/docker/version/)

```bash
docker context show
docker version
```

```bash
$ docker --version
Docker version 19.03.13, build 4484c46d9d
```

## 概念

Docker 安装完毕，在开始使用之前，需要分别认识几个角色，大致从结构[^4]上了解这个工具。

### Docker Engine

Docker 采用客户端 - 服务端架构设计，这表示它会实现一个命令行客户端（**CLI**），我们大部分时间都是通过这个 CLI 发送网络请求（**RESTful API**）和 Docker 的后台进程（**docker daemon**）交互。客户端、API 和服务端程序构成在一起被统称为 Docker Engine[^5]。

提供官方 Docker Engine 的结构图。

![engine-components-flow.png](/technology/saas/docker/engine-components-flow.png)

你会留意到，上图中还进一步细化了 **image**、**container**、**data volumes** 和 **network** 这些概念。

如果你之前使用过虚拟机，那么大体做过把一个虚拟机镜像（一个 iso 格式的文件）从某处下载到本机（Host），然后载入到 VMware 这样的虚拟机工具中运行。其实在这个流程中，你已经和好几个不同职能的构件打了交道，比如虚拟网卡、虚拟存储等，上面的这些概念在 Docker 中也同样存在。

### Docker 的架构

我们可以从使用流程上理解 Docker 的架构。

与虚拟机相似，试想下，如果你需要一个 Ubuntu 的操作系统环境，那么你就需要获取到镜像（**image**），那么首先你需要从某处下载这个镜像，这个某处在 Docker 生态中就是 **Registry**（一个私有或共有的镜像存储中心服务，存储着官方和社区贡献的基于不同操作系统、不同环境依赖的镜像）。

接下来你需要运行这个镜像，在虚拟机中这很好理解，VMware 会从 iso 压缩包中安装相应的系统然后运行，接着你会进入到该系统的可视化界面。但是在 Docker 中，这个运行流程变得更加纯粹和单一，你可能只是运行了一个后台程序（而不是多个），Docker 将这种运行中的状态称之为容器（**container**），也就是一个镜像的实例。

<img src="/technology/saas/docker/architecture.svg" alt="architecture.svg" width="90%">

上图中的 `docker pull` 和 `docker run` 对应从 Registry 下载镜像和通过镜像运行对应操作系统环境这两个步骤，`docker build` 制作镜像的命令，我们在镜像小节可以学习到细节。

## 简单使用

下面我们使用 Docker 命令行客户端做一些基本的操作。

### 运行容器

1. 首先从一个名为 `ubuntu` 的镜像开始运行容器。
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
`docker run` 是 Docker 的主要运行容器命令，`-i` 参数会进入交互式命令行模式，STDIN 会保持开启状态，监听用户的进一步指令，`-t` 参数会使 Docker 分配一个 pseudo-TTY 给用户，配合容器内的 `/bin/bash` 使用。

未写标签时，`ubuntu` 展开为 `docker.io/library/ubuntu:latest`。引擎可以使用本地已有内容。仓库中的同一个标签以后可能指向不同的字节。容器执行 `/bin/bash` 后，提示符属于容器内的进程。原回执中的 digest 表示那一次实际拉取的镜像。

2. 查看已经下载到本地的镜像。
重新启动一个新的 Terminal，我们可以通过下面的命令查看已经下载到本地的 `ubuntu:latest` 镜像。
```bash
$ docker image ls

REPOSITORY                                      TAG                 IMAGE ID            CREATED             SIZE
ubuntu                                          latest              f643c72bc252        2 weeks ago         72.9MB
```

3. 查看已经运行的容器。
在列表里用名称或容器 ID 找到这个实例。默认主机名可以取短 ID，也可以单独设置主机名。
```bash
$ docker ps --all

CONTAINER ID        IMAGE                                 COMMAND                  CREATED             STATUS                     PORTS                                                                                            NAMES
7cc2d9f71570        ubuntu                                "/bin/bash"              3 seconds ago       Up 2 seconds
```
注意，这个时候我们容器的状态是 `Up`，如果此时我们从第一个 Terminal 中退出，那么命令提示符会切换回宿主机的 Shell，因为交互中断，容器也会进入到 `Exited` 状态。

### 其他有用的指令

对于运行中的容器，你还可以使用下面的基本指令。

- 停止运行的容器。
  ```
  $ docker container stop <container_name|container_id>
  ```
  
- 移除停止的容器
  ```
  $ docker container rm <container_name|container_id>
  ```
  注意一般容器操作都需要先停止才能删除，如果你想直接删除，可以使用 `docker container rm -f <container_name|container_id>` 强制移除。
  
- 对运行中的容器额外下发命令
  比如单独创建一个交互式 `bash` Shell 到某个运行中的容器。
  ```
  $ docker exec -it <container_name|container_id> bash
  ```
  `docker exec` 传进去的变量供新进程及它的后代使用。已经运行的服务仍用启动时的环境。
  ```
  $ docker exec -it -e VAR=1 <container_name|container_id> bash
  ```

### 容器和虚拟机

到目前为止，我们一直在使用虚拟机的概念去理解 Docker，那么这二者的区别[^6]是什么呢？

简而言之，容器技术更加轻量，假设你的宿主机是 Linux，那么不同的容器之间会共享同一个 Linux 系统内核，容器分别运行在独立的进程中，与其他容器和宿主机的执行进程保持隔离。

而虚拟机则是运行了一个完整的操作系统，你可以将之视为一个取得了操作系统所有资源授权的用户拿着宿主机提供的资源实现了独立的操作系统功能，这意味着，你在虚拟机中运行的程序，会使宿主机承担更多的开销。

<img src="/technology/saas/docker/container@2x.png" alt="container@2x.png" width="45%">

## 镜像

上一节我们使用 Docker 运行了基于 Ubuntu 的操作系统环境的容器，并通过 `/bin/bash` 指令在容器中实现了 Ubuntu 命令解释器的交互式体验。

但是这还远远不够，我们在工作中一定会遇到定制化容器的场景，比如一个团队想分别定制基于 Express.js 和 SpringBoot 的容器，那么一个 Ubuntu 系统肯定是不满足要求的，团队成员还需要分别安装 Node.js 和 Java 环境，并做很多业务定制的工作，这样定制容器的镜像就是一个必须要满足的需求了。

### 制作镜像

我们使用 Docker 官方的示例[^7]去演示如何构建自己的镜像，首先通过 Git 获取到官方的示例仓库。

```bash
$ git clone https://github.com/dockersamples/node-bulletin-board
$ cd node-bulletin-board/bulletin-board-app
```

可以看到该目录下存在一个 `Dockerfile` 文件，这个文件描述了如何创建一个新的镜像。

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

我们逐步观察镜像的构成内容。

1. `FROM node:current-slim`
  当前 `Dockerfile` 指定 `node:current-slim` 镜像作为打底镜像，这意味着当前制作的镜像完全基于 `node:current-slim` 镜像做上层定制（这意味着所有人都可以基于一个社区或者官方提供的标准镜像去做上层修改，而不需要自己重新安装一遍基础环境）。

2. `WORKDIR /usr/src/app`
  当前镜像默认所在的目录是 `/usr/src/app`，这表示一旦该镜像运行成为容器，容器会自动进入这个路径中，这样开发者可以在一个自己指定的目录中存放一些配置文件。
  
3. `COPY package.json .`
  拷贝当前宿主机 `/path/to/node-bulletin-board/bulletin-board-app` 目录下的 `package.json` 文件到镜像中的 `/usr/src/app` 下。
  
4. `RUN npm install`
  运行 Node.js 的包管理工具 NPM 安装所有 `package.json` 中指定的 Node.js 项目依赖。
  
5. `EXPOSE 8080`
  在镜像中记录应用预期监听的容器端口。宿主机要访问它，还必须有相应的网络路径，例如下文的端口发布。 [Dockerfile EXPOSE](https://docs.docker.com/reference/dockerfile/#expose)
  
6. `CMD [ "npm", "start" ]`
  指定镜像运行成为容器后的默认命令，我们上一节用 `/bin/bash` 作为进入 `ubuntu:latest` 镜像运行的容器后的指定命令。在这里，我们制作好的镜像运行成为容器后会默认运行 `npm start`，这条命令会寻找 `package.json` 中描述的当前 Node.js 项目启动脚本，查看 `package.json` 中得知具体内容为 `node server.js`。
  
7. `COPY . .`
  该命令会拷贝所有 `/path/to/node-bulletin-board/bulletin-board-app` 下的 Node.js 源码文件到镜像 `/usr/src/app` 中。
  
理解了 `Dockerfile` 的内容后，我们使用下面的命令开始正式构建镜像。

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
如果构建成功，通过 `docker image ls` 可以看到名为 `bulletinboard:1.0` 的镜像出现在列表中。

先用 Docker 宿主机的回环接口做本机冒烟检查。

```bash
docker run --publish 127.0.0.1:8000:8080 --detach --name bb bulletinboard:1.0
```

这条发布规则把 Docker 宿主机的 `http://127.0.0.1:8000` 转到容器的 8080。先用 `docker port bb 8080` 核对映射，再访问本机 URL 确认应用实际返回响应。

`--detach` 表示以后台形式运行，不会像上述 `/bin/bash` 一样交互式地停留在 Terminal 前台等待用户输入。

`--name bb` 表示给创建的容器起名为 `bb`。

最后是创建当前容器所依赖的镜像名，格式是 `<镜像名>:<镜像版本>`。

上述命令运行成功后，一个基于 `node:current-slim` 环境的 Node.js 项目就可以通过宿主机的 8000 端口访问到了。

### 提交镜像到 Docker Hub

自定义的镜像创建成功后，可以通过上传到 Docker Hub 的方式分享，这样其他开发者可以通过 `docker pull` 获取到你的镜像，这有些像开源社区 Github 的运作方式。

首先创建 [Docker Hub 的账号](https://hub.docker.com/signup) 并填写用户的 `Docker ID`，登录后先在本地做使用 `docker tag` 标签化将要上传的镜像（因为 Docker Hub 是以 `<Your Docker ID>/<Repository Name>:<tag>` 的格式识别不同用户名称空间下的镜像）。
```bash
$ docker tag bulletinboard:1.0 <Your Docker ID>/bulletinboard:1.0
```

然后就可以推送到 Docker Hub 了。
```bash
$ docker push <Your Docker ID>/bulletinboard:1.0
```

## 挂载卷

通过上面的步骤你可以做到通过 Docker 构建自定义服务的镜像，并且共享到 Docker Hub。你为团队贡献了一份 Node.js 技术栈的镜像，以后这个服务功能有更新只需要更改项目源码然后重新制作镜像，交付给运维同学写一个 `docker run` 的脚本就可以一键部署，看起来一切似乎都很美好。

但是其他后端的同学看到了这个用法就头疼了，他们照顾的服务不仅有业务服务，还有存储服务，有些稍微复杂的业务场景更使用了缓存和非关系型数据库，如果这些服务可以制作为镜像容器化，那么最关键的数据由谁管理呢？

Docker 提供了 volumes 和 bind mounts 两种方式做服务产生的数据持久化处理，前者有些像外挂式存储（比如你通过移动硬盘连接到某台电脑上拷贝数据，即使后来这台电脑本身出现了问题，移动硬盘中的数据也不会丢失）。后者依赖宿主机的文件目录结构，仅仅做了一层映射（就像你给某个路径做了快捷方式的访问入口）。

volumes 是官方较为推荐的方式[^8]，因为其完全由 Docker 自行管理，不需要额外借助宿主机的文件目录，而且 volumes 在容器间共享，数据迁移备份、还原，远端云存储，数据加密和跨平台处理均有优势。

命名卷可以独立于容器存在，替换后的容器可以继续挂载同一个卷。卷中的内容和容器自己的可写层分开。删除命名卷会删除这份数据。对于 bind mount，数据仍由所选宿主机目录持有。 [Docker 卷](https://docs.docker.com/engine/storage/volumes/)

下图简单地描述了 volumes 和 bind mounts 间的区别。

![types-of-mounts-volume.png](/technology/saas/docker/types-of-mounts-volume.png)

### 使用卷存储

既然 volumes 有如此多的优势，我们先来查看其功能和使用方法。

1. 创建 volumes
  创建 volumes 可以简单指定名称即可，下面创建了一个名为 `my-vol` 的存储卷。
  ```bash
  $ docker volume create my-vol
  ```
  
2. 列出所有的 volumes
  ```bash
  $ docker volume ls

local               my-vol
  ```
  
3. 查看某个 volumes 详细信息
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
  
4. 移除某个 volumes
  ```bash
  $ docker volume rm my-vol
  ```
  
### 配合容器使用卷

正常情况下，我们需要配合容器运行使用挂载卷。

```bash
$ docker run -d \
  --name devtest \
  -v myvol2:/app \
  nginx:latest
```
上面的命令指定镜像为 `nginx:latest`，通过后台形式创建了一个名为 `devtest` 的容器，并且创建名为 `myvol2` 的 volumes 挂载卷，映射到容器中的目录结构为 `/app`。

卷挂到 `/app` 后，容器进程读写的是该卷在这条路径上的内容。按默认行为，空卷挂到镜像原本有文件的路径时，会用那些文件初始化卷。已有内容的卷会遮住镜像原先的文件，卸载后还可以看到镜像原有文件。这个例子只把 `/app` 变成挂载点，应用确实把数据写到这里时，卷才会保存这些数据。 [卷覆盖已有目录的行为](https://docs.docker.com/engine/storage/volumes/#mounting-a-volume-over-existing-data)

### 备份

下面的归档例子拷贝的是可以同时读取的一组文件。对运行中的数据库，要使用它支持的备份机制，或按恢复契约在指定时点停止写入。对持续变化的文件打包，无法据此判定应用状态一致。

一般生产环境下的服务数据会使用独立的备份脚本多点冗余备份，那么在 Docker volumes 中的数据也可以单独打包拷贝出来。

```bash
$ docker run -v /dbdata --name dbstore ubuntu /bin/bash
```
上述命令创建了一个匿名的挂载卷，映射容器 `dbstore` 中 `/dbdata` 路径下所有文件内容，下面我们会针对该目录下的内容做备份。

```bash
$ docker run --rm --volumes-from dbstore -v "$PWD:/backup" ubuntu tar cvf /backup/backup.tar /dbdata
```
上述命令创建了一个新的容器，`--rm` 会在该容器退出后自动删除容器，不会保留为 `Exited` 状态。该容器会从名为 `dbstore` 的容器中共享同一份挂载卷，`--volumes-from` 会使 `dbstore` 容器中的挂载点 `/dbdata` 挂载于新容器的同样路径下。

`-v "$PWD:/backup"` 会把宿主机的当前路径映射到新创建容器中的 `/backup` 目录中，结合最后在新创建容器中的指令 `tar cvf /backup/backup.tar /dbdata` 会将已经共享挂载到当前容器下 `/dbdata` 的数据打包到 `/backup` 目录下并命名为 `backup.tar`，此时因为 `/backup` 已经被映射到宿主机的当前目录下，因此 `/backup/backup.tar` 压缩包从容器中映射到宿主机当前目录下，完成了从 `dbstore` 容器中挂载卷的备份。

### 还原

把 `backup.tar` 还原到新建卷，以便原卷仍可作为对照。解包后，按预期文件名、校验值和所有权比对备份。数据库还应在隔离的应用实例中按其支持的恢复流程打开，并读取一条已知记录。

```bash
$ docker run -v /dbdata --name dbstore2 ubuntu /bin/bash
```
上述命令基于 `ubuntu` 镜像创建了名为 `dbstore2` 的容器，并且将 `dbdata` 映射在新的匿名挂载卷中。

```bash
$ docker run --rm --volumes-from dbstore2 -v "$PWD:/backup" ubuntu bash -c "cd /dbdata && tar xvf /backup/backup.tar --strip-components=1"
```
接着生成一个退出后就会被回收的新容器，该容器共享了 `dbstore2` 的挂载点 `/dbdata`，同时映射宿主机当前路径到容器内的 `/backup` 中，因为映射关系建立，宿主机当前目录下的 `backup.tar` 会直接创建在当前容器中的 `/backup` 下。

最后当前容器执行了 `bash -c "cd /dbdata && tar xvf /backup/backup.tar --strip-components=1"`，该命令 `cd` 到 `/dbdata` 目录下随后解压缩 `/backup/backup.tar` 压缩包中的所有内容，这样原先在宿主机当前目录下的备份文件 `backup.tar` 中的内容就被还原到了当前容器的 `/dbdata` 目录下，又因为当前容器与容器 `dbstore2` 的共享卷关系，当前容器 `/dbdata` 目录下解压缩的全部内容被共享到 `dbstore2` 的 `/dbdata` 目录下。

## 网络

上一节我们通过 volumes 对容器内产生的内容进行持久化，在实际场景中的数据存储环节貌似得到了解决。不过实际服务和数据库在生产环境中通常是部署在不同的容器中，那么让业务服务器（比如 Flask、Express.js）和承载数据库服务的容器通讯就成为了必不可少的功能。

当然 Docker 提供了完善的网络系统用以解决容器间网络通讯问题。

### 网络驱动

Docker 通过几个不同的驱动[^10]管理网络模块。

- bridge
  Bridge 连接同一 Docker 宿主机的容器。用户创建的 bridge 还在成员之间提供名称解析。
  
- host
  Linux 上的 host 模式让容器共享引擎所在主机的网络命名空间。其他隔离仍取决于容器的具体配置。

- overlay
  Overlay 可连接 Swarm 中不同 Docker 宿主机上的任务，参与的主机要加入同一个集群网络控制平面。

- macvlan
  该驱动可以为容器分配 MAC 地址，在网络访问中让容器显示为一台真正的物理设备。

- none
  禁用容器的网络，一般该选项配合自定义网络驱动使用。
  
- Network Plugins[^11]
  可以通过 Docker Hub 或第三方供应平台自行配置容器的网络插件。

### 容器间通讯实践

原实验比较内置的 `bridge` 网络和自定义 bridge。先确认容器实际加入哪个网络。自定义 bridge 的成员可以通过名称查对方的地址。内置默认 bridge 中名称查询失败，单凭这条结果还不能判断对方地址是否可达。查到地址后，再测试应用实际监听的端口。 [Docker bridge 驱动](https://docs.docker.com/engine/network/drivers/bridge/)

下方命令和输出保留原实验记录。IP 是当次分配结果，新环境以自己的 `docker network inspect` 为准。

1. 查看目前已经存在的网络列表
```bash
$ docker network ls

NETWORK ID          NAME                DRIVER              SCOPE
17e324f45964        bridge              bridge              local
6ed54d316334        host                host                local
7092879f2cc8        none                null                local
```

2. 运行两个 `alpine` 容器
```bash
$ docker run -dit --name alpine1 alpine ash

$ docker run -dit --name alpine2 alpine ash
```
Alpine 镜像提供简洁的 Linux 用户空间，包括 `ash` 命令解释器。它的容器使用 Docker 引擎所在机器的内核。

我们使用 `-dit` 的形式运行，会直接把交互式 `ash` 命令解释器等待输入的状态放到后台。

3. 查看有哪些容器连接到了 bridge 网络中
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
上面打印的内容包含了 IP 和网关的信息，我们主要留意 `Containers` 属性的内容，这正是我们刚刚创建的两个基于 `alpine` 镜像的容器实例所分配的 IP 地址。

其中容器 `alpine1` 分配到的地址为 `172.17.0.2`，`alpine2` 分配到的地址为 `172.17.0.3`。

4. 连接到容器中
```bash
$ docker attach alpine1

/ #
```
`attach` 指令可以帮助我们回到后台运行的容器中，注意命令提示符发生变化，表示我们已经处于容器 `alpine1` 中。

接着查看容器内的网络信息。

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

第二块网卡中的 `172.17.0.2` 对应同一次记录中 `docker network inspect bridge` 给出的地址。

5. 测试网络连通
```bash
# ping -c 2 baidu.com

PING google.com (172.217.3.174): 56 data bytes
64 bytes from 172.217.3.174: seq=0 ttl=41 time=9.841 ms
64 bytes from 172.217.3.174: seq=1 ttl=41 time=9.897 ms

--- baidu.com ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 9.841/9.869/9.897 ms
```
原回执的命令和输出标题显示不同的目的地。这段作为历史记录保留。要验证对外访问，应在同一次请求中对照所选主机名、解析结果以及真实的应用响应。

6. 测试容器间连通
```bash
# ping -c 2 alpine2

ping: bad address 'alpine2'
```
`bad address` 表明这一次没有解析出容器名。刚才 inspect 返回两者属于同一默认 bridge。另行用地址直接测试，才能回答这条网络路径是否可达。

7. 创建 bridge 网络
我们先从 `alpine1` 的容器环境中离开，按住 `CTRL`，然后连续输入 `p` 和 `q`，这样容器不会像 `CTRL` + `d` 一样退出，当前的运行状态可以继续保留在后台中。

接着我们开始创建 bridge 网络吧。
```bash
$ docker network create --driver bridge alpine-net
```

创建成功后再次查看网络列表，发现已经自定义的 bridge 网络已经出现了。
```bash
$ docker network ls

NETWORK ID          NAME                DRIVER              SCOPE
e9261a8c9a19        alpine-net          bridge              local
...
```

紧接着查看 `alpine-net` 的细节信息。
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
注意网关信息 `IPAM.Config.Gateway` 为 `172.18.0.1`。

8. 以自定义 bridge 模式运行容器
```bash
$ docker run -dit --name alpine3 --network alpine-net alpine ash

$ docker run -dit --name alpine4 --network alpine-net alpine ash

$ docker run -dit --name alpine5 alpine ash

$ docker run -dit --name alpine6 --network alpine-net alpine ash
```

新创建的容器都已经运行。
```bash
$ docker container ls

CONTAINER ID        IMAGE               COMMAND             CREATED              STATUS              PORTS               NAMES
156849ccd902        alpine              "ash"               41 seconds ago       Up 41 seconds                           alpine6
fa1340b8d83e        alpine              "ash"               51 seconds ago       Up 51 seconds                           alpine5
a535d969081e        alpine              "ash"               About a minute ago   Up About a minute                       alpine4
0a02c449a6e9        alpine              "ash"               About a minute ago   Up About a minute                       alpine3
```

9. 查看 `alpine-net` 信息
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
我们可以看到，`alpine3`、`alpine4` 和 `alpine6` 这三台容器已经都关联到了 `alpine-net` 网络中。

10. 再次测试容器间网络连通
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
自定义网络内几条记录的响应地址能与前面的 inspect 对应，输出标题中的部分名字和命令文字不一致。`alpine5` 名称无法解析，与它未加入该网络的记录一致。跨网络的路由和应用端口需要分别测试。

11. 移除所有容器和自定义的 bridge 网络
```
$ docker container stop alpine1 alpine2 alpine3 alpine4 alpine5 alpine6

$ docker container rm alpine1 alpine2 alpine3 alpine4 alpine5 alpine6

$ docker network rm alpine-net
```

### iptables

Linux 上的 bridge 网络由 Docker 配置防火墙和转发规则，处理容器隔离、地址转换和端口发布。排查时要确定当前引擎使用的防火墙后端，再看流量经过哪些规则。 [Docker 防火墙说明](https://docs.docker.com/engine/network/packet-filtering-firewalls/)

### 安全性

本例的 `EXPOSE 8080` 记录容器里的预期端口，`--publish 127.0.0.1:8000:8080` 才建立本机的转发入口。省略宿主机地址时，默认会发布到宿主机的所有地址。如果数据库只给同一个自定义 bridge 上的应用使用，应用可以直接用数据库容器名和内部端口连接。再发布端口会增加一条从宿主机访问的路径。 [Docker 端口发布](https://docs.docker.com/engine/network/port-publishing/)

在启用 UFW 的 Linux 上，Docker 发布端口用到的转发规则可能绕过 UFW 通常用于主机输入的规则。检查访问范围时，应核对真实的地址绑定、有效的防火墙路径，并从该部署允许的客户端验证。原笔记记载，更改第三方 UFW 集成并重启后，一次从外部访问 8000 的尝试失败。记录保留这个观察。判断另一台主机时，需要核对它自己的发布地址和规则。[^14] [原部署观察](https://github.com/black-pearl-team/wiki/blob/d2be0190be48363ec9525ad422724f479e306d87/zh/technology/saas/docker.md#L744-L781) 当前规则链与防火墙后端应按所运行引擎的官方说明理解。 [Docker 防火墙说明](https://docs.docker.com/engine/network/packet-filtering-firewalls/)

## 编排和配置化

Compose 把一个应用的服务、命名卷和网络写在同一份声明里。例如应用能在项目网络中用服务名连接数据库。启动前可读回渲染后的配置，核对实际会用到的卷和端口。 [Compose 服务](https://docs.docker.com/reference/compose-file/services/)


## 服务集群化

### Docker Swarm

Swarm 管理多台 Docker 节点上的服务。服务声明需要哪些任务，由调度器选择具体运行节点。 [Swarm 服务](https://docs.docker.com/engine/swarm/services/)

### Kubernetes

Kubernetes 的 Deployment 声明 Pod 模板和副本数，由控制器持续维持。Service 给客户端一个稳定的地址，把请求送到所选的 Pod。 [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/)

# 生态能力

## 持续集成

持续集成可以先构建一次镜像，对同一份镜像运行测试，再把镜像内容标识交给发布作业。编译产物与服务部署后的结果分别检查。

<img src="/technology/saas/docker/inner-outer-loop.png" alt="inner-outer-loop.png" width="90%">

## 私有镜像服务

Docker 提供一种可以存储和分发镜像的平台称为 Registry[^15]，该平台本身亦如同容器一样可以以 Docker 的方式运行。

不同于 Docker Hub 的服务形式，Registry 的目的是构建属于适合你自己的**私有**镜像存储功能。

### 构建和使用

在 Docker 宿主机的回环接口启动一个无需登录的 Distribution 服务，演习一次本机推送和拉取。使用新的容器名。 [Distribution 部署指南](https://distribution.github.io/distribution/about/deploying/)

```bash
docker run -d -p 127.0.0.1:5000:5000 --name wiki-registry-demo registry:3
```

上述命令使我们拥有了一个运行在 5000 端口的镜像托管服务，我们接着推送镜像到上面看看。

先从 Docker Hub 拉取 ubuntu 的镜像到本地。

```bash
docker pull ubuntu
```

然后通过 `tag` 指令重命名本地 ubuntu 镜像的名称。

```bash
docker image tag ubuntu localhost:5000/myfirstimage
```
加标签会给同一份本地镜像多一个引用。这里 `localhost:5000` 是仓库服务地址，`myfirstimage` 是仓库名，省略的标签默认为 `latest`。下面的 Ubuntu 简写还会补上 Docker Hub 的默认地址和 `library` 命名空间。[^16]

用 `docker pull ubuntu` 为例理解，其完整的命令为 `docker pull docker.io/library/ubuntu:latest`。

重命名后，可以直接推送到私有镜像服务中。
```bash
docker push localhost:5000/myfirstimage
```

在同一个引擎所在的机器上，用这条完整引用拉取同一镜像。另一台机器需要使用它能解析到的仓库地址和相应网络访问。
```bash
docker pull localhost:5000/myfirstimage
```

### 支持 HTTPS

客户端跨网络访问仓库前，需要能验证服务名和证书链。TLS 可以在 Registry 终止，如下面的 Compose 例子，也可以由受管代理终止再转给内网后端。证书要包含客户端实际用于 push 和 pull 的名字。内部仓库可以使用已受客户端信任的组织 CA。Registry 进程需要读取证书和私钥，将文件从负责续期的来源只读挂入。 [Distribution 部署指南](https://distribution.github.io/distribution/about/deploying/)

### 用户授权

TLS 证明服务身份并保护连接，仓库还要检查谁可以推送或拉取。Distribution 的原生账号密码模式使用 bcrypt 的 htpasswd 文件，应配合 TLS。下面是一个本机 Compose 例子。让 `registry.example.test` 指向回环地址，在 `certs/` 中提供受信且覆盖该名字的证书和私钥。用交互方式生成 `auth/htpasswd`。若是新文件，先建 `auth/` 目录，再运行 `htpasswd -Bc auth/htpasswd reviewer`。仓库读这两个目录，把镜像写到自己的命名卷。 [Distribution 认证说明](https://distribution.github.io/distribution/about/deploying/#native-basic-auth)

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

先用 `docker compose config -q` 校验声明。在指定的本机实验项目中，用 `docker compose up -d` 启动。验证 `https://registry.example.test:5443/v2/` 的证书和响应。在未传凭据时，已经成功建立 TLS 的受保护仓库应发起认证质询。随后用 `docker login registry.example.test:5443` 登录，向这个地址推送并拉取约定的测试标签。另行配置远程客户端时，再比较两端看到的镜像 digest。

### RESTful API

对 `/v2/` 发 GET 可以检查 Distribution API 是否可达。受保护的入口可能在 TLS 和路由都成功时返回认证质询。另做一次推送和拉取，并核对 digest，才能说明镜像存取流程通了。 [Distribution HTTP API](https://distribution.github.io/distribution/spec/api/)

## 图形界面服务

Docker Desktop 可以查看所选引擎的容器、镜像和卷。用对象的确切名称与命令行的观察一一对应。

## 监控

先检查容器状态，再读原服务的日志、内存与 CPU 计数。最终仍要看应用对真实请求的响应是否符合预期。 [Docker 运行指标](https://docs.docker.com/engine/containers/runmetrics/)

# Docker 原理

在上一章接触并使用 Docker 完成了诸如持续集成、服务化部署和私有镜像托管等应用功能后，我们尝试思考下，如果换做我们自己，如何借助 Linux 操作系统的生态能力实现容器呢？

## 资源隔离

Docker 依赖 Linux namespaces[^18] 技术实现了资源隔离，你可以通过 Linux 的手册查看该功能的介绍。

```
$ man namespaces
```

这里的资源可以抽象为我们在使用容器运行服务后依赖的完整操作系统生态供给，例如独立的进程、独立的网卡和独立的挂载点等概念。

不同于宿主机运行的其他进程，容器进程通过 namespaces 实现了独立且隔离的操作系统环境，借助系统调用接口 `clone`，通过参数控制具体隔离的内容，可以从下面几个维度选择需要隔离的资源。

- 主机 UTS（Unix Time-sharing System）
  传参 `CLONE_NEWUTS`，可以隔离主机名和域名
- 进程号 PID（Process ID）
  传参 `CLONE_NEWPID`，可以隔离进程号
- 进程间通讯 IPC（Inter-Process Communication）
  传参 `CLONE_NEWIPC`，可以隔离 System V 信号量、消息队列、共享内存，以及 POSIX 消息队列
- 网络 Network
  传参 `CLONE_NEWNET`，可以隔离网络设备和端口
- 挂载点 Mount
  传参 `CLONE_NEWNS`，可以隔离文件系统的挂载点

参考 [GopherCon UK](https://www.youtube.com/channel/UC9ZNrGdT2aAdrNbX78lbNlQ) 发布的 [ Let's write one in Go from scratch](https://www.youtube.com/watch?v=HPuvDm8IC-4)[^19]，我们可以通过关键逻辑理解 namespaces 具体如何实现基本资源隔离。

### UTS（Unix Time-sharing System）

依赖 Go 实现下方[初步逻辑](https://youtu.be/HPuvDm8IC-4?t=609)，调用系统接口 `clone`，传入参数 `CLONE_NEWUTS` 可以实现主机名的隔离。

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

原 Linux 实验为 shell 创建了新的 UTS 命名空间，在其中更改主机名后，宿主机主机名仍是原值。这条观察只验证一个资源视图。两段 Go 代码演示的是单项内核边界。完整的容器运行时还要配置挂载、用户与 capability、资源限制和其他隔离。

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

在实现进程号隔离之前，我们需要了解 Linux 关于进程的一些信息。

如果你使用过 `ps -ef` 命令查看当前操作系统运行的进程，就会发现下面两个特殊的进程。

```bash
$ ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 22:05 ?        00:00:01 /sbin/init
root         2     0  0 22:05 ?        00:00:00 [kthreadd]
```

其中一个是 PID 为 1 的 `/sbin/init` 进程，该进程会执行系统初始化任务，另一个是协助创建内核线程的 `kthreadd`。

如果你还使用过 `pstree` 指令，就可以看到一个非常形象的进程树打印在终端中，大致长这样。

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
原宿主机的进程树展示 systemd 管理服务，containerd 管理运行容器用的 shim。宿主机仍然可以看见这些进程。进入 PID 命名空间后，初始进程可以呈现另一个 PID，并有自己的可见进程子树。

那么 Docker 是如何实现与宿主机的进程隔离呢？我们对刚才的 Go 代码继续添加 namespaces 中提及的进程隔离所依赖的系统调用接口 `clone` 的 [`CLONE_NEWPID`](https://youtu.be/HPuvDm8IC-4?t=670) 参数，并新增一个 Child 进程方便观察结果。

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
打印 `os.Getpid()` 可以观察子进程如何在新的命名空间中把自己看作 PID 1。这段代码还继承了宿主机的 procfs 挂载。`ps` 读到哪些进程取决于这个 procfs 属于哪个 PID 命名空间。运行时要让容器的 `ps` 看到它自己的进程集合，需要在自己的挂载命名空间内准备相应的 procfs。 [Linux PID 命名空间](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)

### IPC

IPC 命名空间约束 System V 共享内存、信号量和消息队列，以及 POSIX 消息队列的范围。文件路径和网络连接还有自己的资源边界。 [Linux IPC 命名空间](https://man7.org/linux/man-pages/man7/ipc_namespaces.7.html)

### Network

网络命名空间各自持有网卡、地址、路由和端口。将容器接口连到 bridge 是运行时会另外做的工作。这使两个容器可以各自监听 8080，同时拥有不同的访问路径。

### 挂载点

挂载命名空间提供独立的挂载表视图。Bind mount 或命名卷可以有意把容器可写层之外的位置挂进去。应用能怎样使用这条路径，还取决于挂载选项。

## cgroup

控制组可以记账并限制 CPU、内存等资源用量。限制决定进程能消耗多少资源，命名空间决定进程可见的资源视图。 [Docker 资源约束](https://docs.docker.com/engine/containers/resource_constraints/)

## 存储驱动

容器文件系统可以把镜像的只读层和这个容器的可写层合成一个视图。写到卷挂载路径上的数据则归那个卷管理。 [Docker 存储驱动](https://docs.docker.com/engine/storage/drivers/)

### Union FS

OverlayFS 等分层文件系统可以把多层镜像呈现为一棵目录树。修改底层里的文件时，变化进入上层。删除容器时，被舍弃的是它自己的可写层。 [OverlayFS 存储驱动](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/)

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