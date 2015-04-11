Name
====

***Docker***简易教程

Table of Contents
=================

* [Name](#name)
* [Synopsis](#synopsis)
* [Docker images](#docker-images)
* [Docker container](#docker-container)
* [Technology](#technology)
* [Version](#version)
* [Search images](#search-images)
* [Download container](#download-container)
* [Hello world](#hello-world)
* [Install things](#install-things)
* [Save changes](#save-changes)
* [Run image](#run-image)
* [Check container](#check-container)
* [Push image](#push-image)
* [Storage](#storage)

Synopsis
========

**Docker**是一个为开发者和系统管理员开发、发布和运行应用而准备的平台。当你发布代码的时候，**Docker**让你能够快速地把组件组装成应用并消除组件间可能的摩擦。Docker让你能够快速地获取已测试过的代码并部署到产品中。

**Docker**的组成:

* **Docker引擎** 是一个结合了工作流的虚拟化技术的容器，它用来建立和装配你的应用。
* **Docker Hub** 是`docker.io`建立的用来共享和管理你的应用栈的SAAS服务。它是通过网络搭建的`Docker镜像`的数据存储，`Docker镜像`的数据存储中心称为`Docker注册仓库(Docker registries)`，它可以是公有的，也可以是私有的，公有的`Docker registies`就是**Docker Hub**。

**Docker**的好处:

* 快速部署应用
* 服务的发布和伸缩更容易，因为*docker容器*几乎可以在任意平台上运行，而且*docker容器*也可以很容易地启用和停止
* 可以获取更多有效真实的服务器资源，因为*docker容器*不需要`虚拟化管理程序(hypervisor)`

**Docker引擎**由两部分组成:

* ***守护进程*** 一个管理所有容器的服务器进程
* ***客户端*** 用于远程控制守护进程

Docker images
=============

一个**Docker镜像**是一个**只读**的模板。你可以定制你自己的修正过的镜像，也可以下载别人的镜像。镜像用于创建**Docker容器**。`Docker镜像`是`Docker`中的*构造(build)*组件。

每一个镜像由一系列的层组成，`Docker`利用`union file systems`把这些层组合到一个单独的镜像中。这些层就是`Docker`如此轻量级的原因之一，比如当你更改了一个镜像，你的改动通常只是某一个层，你只需要把这个层发布就可以了。

当你需要建立一个新的镜像时，`Docker`会读取`Dockerfile`中的指令来创建镜像。

[Back to TOC](#table-of-contents)

Docker container
================

**Docker容器**类似于一个目录，一个*Docker容器*包含了一个程序运行所需要的所有东西。每一个*Docker容器*要通过一个*Docker镜像*来创建。*Docker容器*可以被运行、启动、停止、移动和删除。每一个容器都是被隔离的安全应用平台，**Docker容器**是`Docker`中的可运行的组件。

关于你的应用和`Docker`的关系，你可以这样理解:

* 你可以创建一个已包含了你的应用的镜像;
* 你也可以创建一个容器来运行你的应用;

一个`Docker容器`由一个操作系统、用户添加的文件和元数据组成。镜像告诉`Docker`该容器中持有什么东西，当该容器启动的时候运行哪一个进程以及其他的配置数据。由于镜像是只读的，当`Docker`通过一个镜像运行容器时，它会往镜像的最顶层加一个读写层，这样你的应用就可以在其中运行了。

当你运行`docker run -i -t ubuntu /bin/bash`时到底发生了什么呢?

    1. `载入镜像`: Docker检查主机上是否有ubuntu这个镜像，如果没有就从Docker Hub下载，如果该镜像已经存在了，Docker就把它用于新的容器;
    2. `创建新容器`
    3. `分配一个文件系统并挂接一个读写层`: 该容器在文件系统中被创建并且一个读写层会被添加到容器中;
    4. `分配一个网络/桥接口`
    5. `设置一个IP地址`
    6. `执行你制定的进程`
    7. `捕获并提供应用的输出`

关于`docker run`的解释，该命令表示通过某个镜像启动一个容器，`-t`表示在你的新容器中赋一个伪tty或终端，`-i`允许你通过抓取容器中的`STDIN`和容器进行交互。`docker run -d`还可以让容器在后台运行守护进程。

[Back to TOC](#table-of-contents)

Technology
==========

* **namespace** 当你运行一个容器时，Docker就为那个容器创建了一系列的命名空间。命名空间提供了一个把层隔离开来的办法：每个容器的各指令只运行在它自己的命名空间中，越届就会失效。`Docker`中使用的某些命名空间：
    * `pid`: 用于进程隔离
    * `net`: 用于管理网络接口
    * `ipc`: 用于管理IPC(InterProcess Communication)资源的访问
    * `mnt`: 用于管理挂接点
    * `uts`: 用于隔离内核和版本标识符(UTS: Unix Timesharing System)
* **组控制**又称为`cgroups`或`control groups`。隔离运行中的应用的一个关键就是限制它们使用只使用属于自己的资源。`组控制`允许`Docker`把可用的硬件资源共享给容器，同时也可以对容器设置限制和约束。比如对某个专门的容器设置内存限制。
* **统一文件系统**又称为`Union file systems`或`UnionFS`，是被`Docker`创建的层操作的文件系统，因为它，这些层轻量而快速。`Docker`用统一文件系统为容器提供建立(building)块。`Docker`可以使用几种**统一文件系统**：AUFS, btrfs, vfs还有DeviceMapper。
* **容器格式**`Docker`把这些组件组合到一个包裹器中，这个包裹器我们称之为`container format`。默认的`容器格式`被称为`libcontainer`。`Docker`也支持用[LXC](https://linuxcontainers.org)来作为传统的Linux容器。在将来，`Docker`或许会支持其它的容器格式，比如`BSD的Jails`或`Solaris的Zones`。

[Back to TOC](#table-of-contents)

Version
=======

查看Docker的版本号:

```shell
    docker version
```

[Back to TOC](#table-of-contents)

Search images
=============

容器的镜像位于**Docker Hub Registry**中，它是一个基于云的应用集合。查找镜像:

```shell
    docker search
```

[Back to TOC](#table-of-contents)

Download container
==================

可以把**Docker Hub Registry**中的容器镜像下载下来，下载的时候名字通过`<username>/<repository>`指定。

```shell
    docker pull
```

[Back to TOC](#table-of-contents)

Hello world
===========

可以把**容器**想象为**盒子**中的进程。这个盒子中包含了进程需要的所有东西，所以它有文件系统，系统库和shell等，但是它们默认都不会运行。你可以通过在`盒子`中运行一个进程来启动一个`容器`。

```shell
    docker run learn/tutorial echo "hello, world"
```

`docker run`就表示运行一个容器。`learn/tutorial`是运行容器时所指定的镜像。当你指定某个镜像时，如果该镜像不存在，`Docker`就会从`Docker Hub`下载它。当容器中的进程执行完毕，该容器就会停止。

`docker run -d`表示以守护进程运行一个容器。比如：

```shell
    docker run -d ubuntu /bin/sh -c "while true; do echo world; sleep 1; done"
```

当容器运行时，如果你没有为你的容器指定名字，`Docker`会自动为你的容器命名，比如`insame_babbage`。容器名有什么用呢？比如它可以用在`docker logs`命令中查看容器的输出，把它传给`docker stop`又可以停止对应的容器(如果容器成功停止，`docker stop`会返回被停止容器的名字)。

[Back to TOC](#table-of-contents)

Install things
==============

在容器中可以像操作系统那样安装工具。比如在基于ubuntu的容器中安装`ping`:

```shell
    docker run learn/tutorial apt-get install -y ping
```

[Back to TOC](#table-of-contents)

Save changes
============

如果你对某个容器做了某些修改，你可以保存这些修改。这样以后继续运行该`容器`的时候, 你可以从当前修改的这个状态继续运行。在Docker中，保存容器的状态叫`commit`。commit的意思就是保存老镜像和新状态之间的不同之处。

保存时先用`docker ps -l`找到你创建的容器的ID，然后用`commit`为你的容器指定一个名字(learn/ping)并把它提交到仓库(repository)中。

```shell
    docker commit 698 learn/ping
```

`docker ps`会列出运行中的容器，当使用`docker commit`命令时，你无需输入整个容器的ID，你只需要输入容器ID中的前三或前四位字符就可以了。

[Back to TOC](#table-of-contents)

Run image
=========

你的镜像可以在任意安装了Docker的主机上运行了。比如运行命令:

```shell
    docker run learn/ping ping google.com
```

[Back to TOC](#table-of-contents)

Check container
===============

`docker ps`命令可以列出所有正在**运行中**的容器。使用命令`docker inspect`可以列出关于某个容器的有用信息。

```shell
    docker inspect efe
```

当使用`docker inspect`时，你无需输入整个容器的ID，你只需要输入容器ID中的前三或前四位字符就可以了。

[Back to TOC](#table-of-contents)

Push image
==========

为了能把你的镜像能与其他人分享，你可以把你的镜像上传(push)到**Docker Hub Registry**。`docker images`能显示当前有哪些镜像在你的主机上。`docker push`只能把镜像推到你自己的命名空间(也就是你的登录名)中。

```shell
    docker push learn/ping
```

[Back to TOC](#table-of-contents)

Storage
=======

