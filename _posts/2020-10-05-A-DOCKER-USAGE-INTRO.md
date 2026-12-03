---
layout:     post
title:      Docker 日常实践汇总
subtitle:   工作中的经验总结
date:       2020-10-05
author:     pandaychen
header-img:
catalog: true
category:   false
tags:
    - Docker
---

##  0x00    前言

本文系统性地介绍 Docker 的日常使用实践，涵盖镜像构建、容器管理、网络存储、安全加固以及 CRI 工具等内容

####    Docker 架构概览

Docker 采用 Client-Server 架构，核心组件包括：

-   **Docker CLI（客户端）**：用户与 Docker 交互的命令行工具，通过 REST API 与 daemon 通信
-   **Docker Daemon（`dockerd`）**：后台守护进程，负责管理镜像、容器、网络和存储卷等 Docker 对象
-   **containerd**：容器运行时，负责容器的生命周期管理（创建、启动、停止、销毁），`dockerd` 通过 gRPC 调用 containerd
-   **runc**：OCI 规范的参考实现，负责与 Linux 内核交互（namespace/cgroup/seccomp）创建容器进程
-   **Registry**：镜像仓库，Docker Hub 是默认的公共仓库，企业通常部署私有 Registry（Harbor 等）

```mermaid
graph LR
    CLI["Docker CLI"] -->|REST API| Daemon["dockerd"]
    Daemon -->|gRPC| Containerd["containerd"]
    Containerd -->|OCI 规范| Runc["runc"]
    Runc -->|"clone/unshare/pivot_root"| Kernel["Linux Kernel"]
    Daemon -->|push/pull| Registry["Registry(Harbor/Docker Hub)"]
    Kernel --> Container["容器进程"]
```

##  0x01    Dockerfile 最佳实践

####    反面教材：冗长低效的 Dockerfile

作为入门级用户，很有可能写出下面的 Dockerfile：

```dockerfile
FROM centos:7

LABEL maintainer="panda<ringbuffer@126.com>"

ADD requirements.txt /
ADD xxxx.sh    /
ADD xxxx-1.2.3.4.tar.gz /   ## 自动解压
ADD xxxx-master.zip /

WORKDIR /

RUN     export http_proxy=http://xxx.xx.com:8080 && \
        export https_proxy=http://xxx.xx.com:8080 && \
        yum install -y yum-utils        && \
        yum-config-manager --enable epel       && \
        yum -y install unzip zip && \
        unzip xxxx-master.zip && \
        mkdir -p /data/ &&      \
        mkdir -p /data/log/&& \
        yum install -y epel-release && \
        yum install -y yum-utils        && \
        yum -y install python && \
        yum -y install python-pip && \
        pip install --upgrade pip       && \
        yum -y install python-devel mysql-devel && \
        yum install gcc -y && \
        pip install --upgrade pip && \
        pip install -r requirements.txt && \
        cd xxxx-1.2.3.4 && \
        python setup.py install && \
        unzip /xxxx-master.zip && \
        cd /xxxx/ && \
        python setup.py install && \
        pip install cryptography &&\
        export http_proxy= && \
        export https_proxy= && \
        unset http_proxy && \
        unset https_proxy

CMD ["/bin/sh", "-c","cd /xxxx/bin/ && /usr/bin/python xxxxx.py"]
```

上面这个 Dockerfile 的问题：
1.  单个 `RUN` 指令过于冗长，调试困难，任何一步失败整层重建
2.  代理硬编码在 `RUN` 中，应通过 `--build-arg` 或 Docker 代理配置传入
3.  使用 `ADD` 添加 zip 文件但又需要手动 `unzip`（`ADD` 只自动解压 tar，不解压 zip）
4.  基础环境（yum 包、pip 包）和业务代码混在一起，无法利用层缓存
5.  `yum install` 重复执行且未清理 cache（`yum clean all`）

####    docker commit 方式（应急方案，不推荐长期使用）

> **注意**：`docker commit` 创建的镜像存在以下局限性：不可复现（无法从 Dockerfile 重建）、层历史不清晰（`docker history` 只显示一个大层）、难以审计安全问题。仅适用于临时调试或紧急修复场景，正式环境应使用 Dockerfile 构建

```bash
docker pull centos:7    #拉取一个基础镜像
docker run -it --name=bfcentos centos:7    #创建一个交互式容器
docker cp xxx.tar bfcentos:/data/      #上传一些公共包到容器的 /data 目录

# 进入容器手动安装所需软件后退出
docker commit bfcentos bfcentos-python27   #将交互式的容器提交为一个新的镜像
docker tag bfcentos-python27:latest mirrors.xxxx.com/samp/bfcentos-python27:latest
docker push mirrors.xxxx.com/samp/bfcentos-python27:latest
```

通过 `docker commit` 将刚才部署好公共软件 / 包的容器提交为一个新的镜像，然后打上 tag 推送到公司的镜像仓库。这样，下次可以直接使用 `From mirrors.xxxx.com/samp/bfcentos-python27:latest` 构建

基于 commit 后的基础镜像，后续 Dockerfile 可简化为：

```dockerfile
FROM mirrors.xxxx.com/samp/bfcentos-python27:latest

LABEL maintainer="panda<ringbuffer@126.com>"

ADD xxxx-master.zip /

WORKDIR /

RUN unzip /xxxx-master.zip
CMD ["/bin/sh", "-c", "cd /xxxx/bin/ && /usr/bin/python xxxx.py"]
```

####    多阶段构建（Multi-stage Build）

多阶段构建是减小镜像体积的核心手段，将编译环境和运行环境分离。以 Go 项目为例：

```dockerfile
# 阶段 1：编译
FROM golang:1.22-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/server ./cmd/server

# 阶段 2：运行（仅包含二进制和必要文件）
FROM alpine:3.19

RUN apk --no-cache add ca-certificates tzdata
COPY --from=builder /app/server /usr/local/bin/server
COPY --from=builder /app/configs /etc/app/configs

EXPOSE 8080
ENTRYPOINT ["server"]
CMD ["--config", "/etc/app/configs/prod.yaml"]
```

C/C++ 项目类似，编译阶段使用 `gcc`/`cmake` 镜像，运行阶段只拷贝编译产物到精简基础镜像（如 `debian:bookworm-slim` 或 `distroless`）

####    层缓存优化

Docker 按 Dockerfile 指令顺序逐层构建，每层有缓存。一旦某层失效，后续所有层缓存都会失效。优化原则：**将变动频率低的指令放前面，变动频率高的放后面**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# 不常变动：系统依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# 较少变动：Python 依赖（只有 requirements.txt 变化时才重建）
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 频繁变动：业务代码
COPY . .

CMD ["python", "app.py"]
```

####    COPY vs ADD

| 特性 | COPY | ADD |
| :---- | :---- | :---- |
| 复制本地文件 | 支持 | 支持 |
| 自动解压 tar 归档 | 不支持 | 支持（gzip/bzip2/xz） |
| 支持 URL 下载 | 不支持 | 支持（但不推荐，无法利用缓存） |
| 自动解压 zip | 不支持 | **不支持**（常见误区） |

**最佳实践**：优先使用 `COPY`，语义更明确、行为可预测。仅在需要自动解压 tar 归档时使用 `ADD`。对于 URL 下载场景，建议 `RUN curl/wget` + `RUN tar` 组合（可清理下载文件减小层大小）

####    ENTRYPOINT vs CMD

```dockerfile
# exec form（推荐）：直接 execve 执行，PID 1 是目标进程，能正确接收信号
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]

# shell form：通过 /bin/sh -c 包裹，PID 1 是 sh，信号无法传递给子进程
ENTRYPOINT nginx -g "daemon off;"
```

两者组合规则：

| | 无 ENTRYPOINT | ENTRYPOINT exec_entry p1_entry | ENTRYPOINT ["exec_entry", "p1_entry"] |
| :---- | :---- | :---- | :---- |
| **无 CMD** | 错误，无法启动 | /bin/sh -c exec_entry p1_entry | exec_entry p1_entry |
| **CMD ["exec_cmd", "p1_cmd"]** | exec_cmd p1_cmd | /bin/sh -c exec_entry p1_entry | exec_entry p1_entry exec_cmd p1_cmd |
| **CMD exec_cmd p1_cmd** | /bin/sh -c exec_cmd p1_cmd | /bin/sh -c exec_entry p1_entry | exec_entry p1_entry /bin/sh -c exec_cmd p1_cmd |

**最佳实践**：`ENTRYPOINT` 设置固定入口（exec form），`CMD` 提供默认参数，`docker run` 时可覆盖 `CMD` 部分

####    .dockerignore

在构建上下文（build context）发送给 daemon 前过滤掉不需要的文件，减少传输体积和避免泄露敏感信息：

```text
.git
.gitignore
node_modules
*.md
Dockerfile
docker-compose*.yml
.env
.env.*
__pycache__
*.pyc
.vscode
.idea
```

####    ARG vs ENV

| 特性 | ARG | ENV |
| :---- | :---- | :---- |
| 生效阶段 | 仅构建期（`docker build`） | 构建期 + 运行期 |
| `docker run` 可见 | 否 | 是 |
| 使用方式 | `--build-arg KEY=VALUE` | `-e KEY=VALUE` 或 `--env-file` |
| 多阶段构建 | 每个阶段需重新声明 | 每个阶段需重新声明 |
| 安全性 | `docker history` 可见，不要传密钥 | 容器内 `env` 命令可见 |

```dockerfile
# 构建期变量
ARG GO_VERSION=1.22
FROM golang:${GO_VERSION}-alpine

# 运行期变量
ENV APP_ENV=production
ENV LOG_LEVEL=info
```

####    Dockerfile 其他实践要点

1.  每个 `RUN` 结束时清理缓存：`apt-get clean && rm -rf /var/lib/apt/lists/*` 或 `yum clean all && rm -rf /var/cache/yum`
2.  使用非 root 用户运行：`RUN useradd -r appuser && USER appuser`
3.  设置合理的 `HEALTHCHECK`：`HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:8080/health || exit 1`
4.  使用 `LABEL` 标注元数据：`LABEL version="1.0" description="..." org.opencontainers.image.source="..."`
5.  固定基础镜像版本，避免使用 `latest`

##  0x02    镜像管理

####    镜像分层原理

Docker 镜像基于 Union File System（通常是 OverlayFS）实现分层存储。每条 Dockerfile 指令产生一个只读层，容器启动时在最顶层叠加一个可写层（thin writable layer）：

```mermaid
graph BT
    W["可写层(Container Layer)"] --> L3["Layer 3: COPY app /app (只读)"]
    L3 --> L2["Layer 2: RUN pip install ... (只读)"]
    L2 --> L1["Layer 1: RUN apt-get update (只读)"]
    L1 --> Base["Base Layer: debian:bookworm-slim (只读)"]
```

关键特性：
-   **层共享**：多个镜像可共享相同的底层（如同一个 `python:3.12-slim` 基础层），节省磁盘空间
-   **Copy-on-Write（CoW）**：容器修改文件时，先从只读层复制到可写层再修改，原始只读层不变
-   **层不可变**：一旦创建，只读层内容永远不变，这是镜像可复现和可缓存的基础

####    镜像查看与分析

```bash
# 查看镜像元数据（层信息、环境变量、入口点、创建时间等）
docker image inspect <image_name>

# 查看镜像每一层的指令和大小
docker history <image_name>

# 查看更详细的层信息（不截断）
docker history --no-trunc <image_name>

# 查看镜像占用的实际磁盘空间
docker system df -v
```

`docker image inspect` 常用的 `--format` 过滤：

```bash
# 获取镜像的入口点
docker image inspect --format='{{.Config.Entrypoint}}' <image>

# 获取镜像的环境变量
docker image inspect --format='{{json .Config.Env}}' <image>

# 获取镜像的所有层 ID
docker image inspect --format='{{json .RootFS.Layers}}' <image>

# 获取镜像的暴露端口
docker image inspect --format='{{json .Config.ExposedPorts}}' <image>
```

####    镜像清理

```bash
# 删除悬空镜像（无 tag 的中间层镜像）
docker image prune

# 删除所有未被容器使用的镜像
docker image prune -a

# 全面清理：悬空镜像 + 停止的容器 + 未使用的网络 + 构建缓存
docker system prune

# 加上 --volumes 还会清理未使用的卷（慎用）
docker system prune --volumes
```

####    Tag 策略

| 策略 | 示例 | 适用场景 |
| :---- | :---- | :---- |
| 语义化版本 | `myapp:1.2.3` | 正式发布 |
| Git Commit Hash | `myapp:a1b2c3d` | CI/CD 流水线，精确追溯 |
| 日期标签 | `myapp:20240101` | 每日构建 |
| 环境标签 | `myapp:staging`, `myapp:prod` | 环境区分（与版本标签配合） |

**`latest` 的陷阱**：`latest` 不代表「最新版本」，它只是默认 tag 名。`docker pull myapp` 等价于 `docker pull myapp:latest`，但如果从未显式 push 过 `latest` tag，拉取会失败。生产环境务必使用明确版本号

####    Registry 操作

```bash
# 登录私有 registry
docker login mirrors.example.com

# 给镜像打 tag 并推送
docker tag myapp:1.0.0 mirrors.example.com/team/myapp:1.0.0
docker push mirrors.example.com/team/myapp:1.0.0

# 从 registry 拉取
docker pull mirrors.example.com/team/myapp:1.0.0

# 查看远端仓库中的 tag 列表（需要 registry v2 API）
curl -s https://mirrors.example.com/v2/team/myapp/tags/list
```

####    save/load vs export/import

这两组命令容易混淆，区别如下：

| 特性 | `docker save` / `docker load` | `docker export` / `docker import` |
| :---- | :---- | :---- |
| 操作对象 | **镜像** | **容器** |
| 保留内容 | 完整的层信息、元数据、tag | 容器文件系统快照（单层扁平化） |
| 保留历史 | 保留所有层和 `docker history` | 不保留（只有一层） |
| 保留元数据 | 保留 ENV、CMD、ENTRYPOINT 等 | 不保留（需要 import 时手动指定） |
| 典型用途 | 离线传输镜像到无网络环境 | 将运行中容器的文件系统导出备份 |

```bash
# 镜像操作
docker save -o myapp.tar myapp:1.0.0       # 镜像 -> tar
docker load -i myapp.tar                     # tar -> 镜像

# 容器操作
docker export -o container_fs.tar <container> # 容器 -> tar
docker import container_fs.tar myapp:backup   # tar -> 镜像（单层）
```

##  0x03    容器运行时操作

####    容器生命周期

```mermaid
stateDiagram-v2
    [*] --> Created: docker create
    Created --> Running: docker start
    Running --> Paused: docker pause
    Paused --> Running: docker unpause
    Running --> Stopped: docker stop(SIGTERM + SIGKILL)
    Running --> Stopped: docker kill(SIGKILL)
    Stopped --> Running: docker start
    Stopped --> Removed: docker rm
    Created --> Removed: docker rm
    Removed --> [*]
```

常用生命周期命令：

```bash
# 创建但不启动
docker create --name myapp -p 8080:80 nginx:latest

# 创建并启动（等价于 create + start）
docker run -d --name myapp -p 8080:80 nginx:latest

# 停止（先发 SIGTERM，等 10s 后发 SIGKILL）
docker stop myapp
docker stop -t 30 myapp    # 自定义等待时间为 30s

# 强制终止
docker kill myapp
docker kill -s SIGUSR1 myapp   # 发送自定义信号

# 删除已停止的容器
docker rm myapp
docker rm -f myapp    # 强制删除运行中的容器（先 kill 后 rm）

# 批量清理已停止的容器
docker container prune
```

####    资源限制

Docker 通过 Linux cgroup 机制限制容器资源使用，详细的 cgroup 分析可参考 [cgroup 分析笔记](https://pandaychen.github.io/2023/10/06/A-CGROUP-ANALYSIS/)

**CPU 限制**：

```bash
# 限制最多使用 1.5 个 CPU 核心
docker run -d --cpus=1.5 myapp

# CPU 份额（相对权重，默认 1024）
docker run -d --cpu-shares=512 myapp

# 绑定到指定 CPU 核心
docker run -d --cpuset-cpus="0,1" myapp
docker run -d --cpuset-cpus="0-3" myapp
```

**内存限制**：

```bash
# 限制内存上限为 512MB
docker run -d --memory=512m myapp

# 设置内存 + swap 上限（swap 使用量 = memory-swap - memory）
docker run -d --memory=512m --memory-swap=1g myapp

# 禁用 OOM Killer（慎用，可能导致宿主机 hang）
docker run -d --memory=512m --oom-kill-disable myapp

# 内存预留（soft limit，调度参考值）
docker run -d --memory=512m --memory-reservation=256m myapp
```

**IO 限制**：

```bash
# 限制块设备读写速率
docker run -d --device-read-bps /dev/sda:10mb myapp
docker run -d --device-write-bps /dev/sda:10mb myapp

# 限制 IOPS
docker run -d --device-read-iops /dev/sda:1000 myapp

# IO 权重（10-1000，默认 500）
docker run -d --blkio-weight=300 myapp
```

资源限制在宿主机上的 cgroup 映射路径（cgroup v1）：`/sys/fs/cgroup/{cpu,memory,blkio}/docker/<container_id>/`

####    常用调试命令

```bash
# 在运行中的容器内执行命令
docker exec -it myapp /bin/bash
docker exec myapp cat /etc/hosts

# attach 到容器主进程的 stdin/stdout（Ctrl+P Ctrl+Q 可 detach 而不停止容器）
docker attach myapp

# 查看容器日志
docker logs myapp
docker logs -f myapp                 # 持续跟踪
docker logs --since 10m myapp        # 最近 10 分钟
docker logs --tail 100 myapp         # 最后 100 行

# 查看容器内进程
docker top myapp

# 实时资源使用统计
docker stats myapp
docker stats --no-stream             # 只输出一次

# 查看容器详细信息
docker inspect myapp

# 复制文件
docker cp myapp:/var/log/app.log ./app.log   # 容器 -> 宿主机
docker cp ./config.yaml myapp:/etc/app/       # 宿主机 -> 容器

# 查看容器文件系统变更（对比镜像层和容器可写层的差异）
docker diff myapp
```

####    容器重启策略

| 策略 | 含义 |
| :---- | :---- |
| `no` | 默认值，不自动重启 |
| `on-failure[:max-retries]` | 非零退出码时重启，可设最大重试次数 |
| `always` | 始终重启（包括手动 stop 后 daemon 重启也会拉起） |
| `unless-stopped` | 类似 always，但手动 stop 后 daemon 重启不会拉起 |

```bash
docker run -d --restart=on-failure:5 myapp
docker run -d --restart=unless-stopped myapp

# 修改已运行容器的重启策略
docker update --restart=always myapp
```

####    环境变量和配置注入

```bash
# 单个环境变量
docker run -d -e MYSQL_ROOT_PASSWORD=secret myapp

# 从文件批量注入
docker run -d --env-file ./app.env myapp

# app.env 文件格式（每行 KEY=VALUE，# 开头为注释）
# DATABASE_HOST=mysql
# DATABASE_PORT=3306
# LOG_LEVEL=info
```

##  0x04    Docker 网络

####    五种网络模式

| 模式 | 驱动 | 隔离性 | 性能 | 使用场景 |
| :---- | :---- | :---- | :---- | :---- |
| **bridge** | bridge | 容器有独立网络栈 | 一般（经过 NAT） | 默认模式，单机容器通信 |
| **host** | host | 共享宿主机网络栈 | 最高（无 NAT） | 性能敏感场景 |
| **none** | null | 完全隔离 | - | 安全敏感或自定义网络 |
| **overlay** | overlay | 跨主机容器通信 | 一般（VXLAN 封装） | Docker Swarm / 跨主机组网 |
| **macvlan** | macvlan | 容器拥有独立 MAC | 较高（直接桥接） | 需要容器像物理机一样出现在网络中 |

####    bridge 模式详解

bridge 是 Docker 默认的网络模式。Docker 启动时创建 `docker0` 虚拟网桥，每个容器启动时：

1.  创建一对 veth pair（虚拟以太网对）
2.  一端接入容器的 Network Namespace 作为 `eth0`
3.  另一端接入 `docker0` 网桥
4.  容器获得 `172.17.0.0/16` 网段的 IP（默认）
5.  外部访问通过 iptables DNAT 规则做端口映射

```mermaid
graph TB
    subgraph Host["宿主机"]
        docker0["docker0 bridge(172.17.0.1)"]
        iptables["iptables DNAT"]
        eth0_host["eth0(宿主机IP)"]
    end
    subgraph C1["容器 A"]
        eth0_a["eth0(172.17.0.2)"]
    end
    subgraph C2["容器 B"]
        eth0_b["eth0(172.17.0.3)"]
    end
    eth0_a -->|"veth pair"| docker0
    eth0_b -->|"veth pair"| docker0
    docker0 --> iptables
    iptables --> eth0_host
```

```bash
# 端口映射
docker run -d -p 8080:80 nginx           # 宿主机 8080 -> 容器 80
docker run -d -p 127.0.0.1:8080:80 nginx # 仅绑定 localhost
docker run -d -P nginx                    # 自动映射所有 EXPOSE 端口
```

####    自定义网络与 DNS 服务发现

默认 bridge 网络不支持容器名 DNS 解析，自定义网络支持：

```bash
# 创建自定义网络
docker network create --driver bridge --subnet 10.10.0.0/24 mynet

# 使用自定义网络启动容器
docker run -d --name web --network mynet nginx
docker run -d --name api --network mynet myapi

# 在 api 容器内可直接通过容器名访问 web
docker exec api curl http://web:80

# 将已运行的容器连接到网络
docker network connect mynet existing_container

# 断开容器与网络的连接
docker network disconnect mynet existing_container

# 查看网络详情
docker network inspect mynet
```

####    host 模式

```bash
# 容器直接使用宿主机网络栈，无网络隔离，无需端口映射
docker run -d --network host nginx

# 此时 nginx 直接监听宿主机 80 端口
```

适合对网络性能要求极高的场景（如高吞吐代理服务），但牺牲了网络隔离性。macOS/Windows 上 Docker Desktop 的 host 模式行为与 Linux 不同（实际仍在 VM 中）

##  0x05    Docker 存储

####    三种挂载方式

| 类型 | 管理方 | 宿主机路径 | 持久化 | 多容器共享 | 适用场景 |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Volume** | Docker 管理 | `/var/lib/docker/volumes/` | 是 | 是 | 生产环境持久化存储 |
| **Bind Mount** | 用户指定 | 任意宿主机路径 | 是 | 是 | 开发环境代码热加载 |
| **tmpfs** | 内存 | 无（内存中） | 否 | 否 | 敏感数据（密钥）、临时缓存 |

####    Volume 管理

```bash
# 创建命名卷
docker volume create mydata

# 查看卷列表
docker volume ls

# 查看卷详情（挂载点、驱动等）
docker volume inspect mydata

# 使用命名卷
docker run -d -v mydata:/var/lib/mysql mysql:8.0

# 使用匿名卷（Docker 自动生成名称）
docker run -d -v /var/lib/mysql mysql:8.0

# 删除卷
docker volume rm mydata

# 清理未使用的卷
docker volume prune
```

####    Bind Mount

```bash
# 将宿主机目录挂载到容器内
docker run -d -v /home/user/app:/app myapp

# 只读挂载
docker run -d -v /home/user/config:/etc/app/config:ro myapp

# --mount 语法（更明确，推荐）
docker run -d --mount type=bind,source=/home/user/app,target=/app myapp
docker run -d --mount type=bind,source=/home/user/config,target=/etc/app/config,readonly myapp
```

Bind Mount 的注意事项：
-   宿主机路径必须是绝对路径
-   如果宿主机路径不存在，Docker 会自动创建**目录**（即使你期望挂载文件），这是常见的踩坑点
-   容器内的 UID/GID 与宿主机文件权限需要对应，否则可能出现权限问题

####    tmpfs 挂载

```bash
# 将容器的 /tmp 挂载到内存中
docker run -d --tmpfs /tmp myapp

# 指定大小和权限
docker run -d --mount type=tmpfs,destination=/tmp,tmpfs-size=100m,tmpfs-mode=1777 myapp
```

####    存储驱动（overlay2）

Docker 默认使用 `overlay2` 存储驱动。overlay2 将镜像的只读层（`lowerdir`）和容器的可写层（`upperdir`）通过 OverlayFS 联合挂载到 `merged` 目录：

```text
merged (容器看到的文件系统)
  ├── upperdir (容器可写层)
  ├── lowerdir (镜像只读层，可多层叠加)
  └── workdir  (OverlayFS 内部使用)
```

查看容器的存储驱动信息：

```bash
docker inspect --format='{{.GraphDriver.Data}}' <container>
```

##  0x06    Docker 安全

####    Namespace 隔离

Docker 利用 Linux Namespace 实现容器隔离：

| Namespace | 隔离内容 | 系统调用标志 |
| :---- | :---- | :---- |
| PID | 进程 ID | `CLONE_NEWPID` |
| NET | 网络栈（接口、路由、iptables） | `CLONE_NEWNET` |
| MNT | 文件系统挂载点 | `CLONE_NEWNS` |
| UTS | 主机名和域名 | `CLONE_NEWUTS` |
| IPC | 信号量、消息队列、共享内存 | `CLONE_NEWIPC` |
| USER | 用户/组 ID 映射 | `CLONE_NEWUSER` |
| Cgroup | cgroup 根目录视图 | `CLONE_NEWCGROUP` |

####    Capabilities 管理

Linux Capabilities 将传统 root 的权限拆分为细粒度的能力单元，Docker 默认赋予容器一组有限的 Capabilities：

```bash
# 查看容器默认的 Capabilities
docker run --rm alpine cat /proc/1/status | grep Cap

# 添加指定能力
docker run --cap-add NET_ADMIN --cap-add SYS_TIME myapp

# 移除指定能力
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE myapp

# 完全特权模式（拥有宿主机所有权限，危险）
docker run --privileged myapp
```

**最佳实践**：`--cap-drop ALL` 移除所有能力，再按需 `--cap-add` 添加必要的能力，遵循最小权限原则

####    Seccomp

Seccomp（Secure Computing Mode）限制容器能调用的系统调用集合。Docker 默认启用一个 seccomp profile（禁用了约 44 个危险系统调用，如 `reboot`、`mount`、`kexec_load` 等）

```bash
# 使用自定义 seccomp profile
docker run --security-opt seccomp=./custom-seccomp.json myapp

# 禁用 seccomp（不推荐）
docker run --security-opt seccomp=unconfined myapp
```

####    Rootless 模式

Rootless 模式允许以非 root 用户运行 Docker daemon 和容器，即使容器被攻破，攻击者也只能获得普通用户权限：

```bash
# 安装 rootless 模式
dockerd-rootless-setuptool.sh install

# 验证
docker context use rootless
docker info | grep "Root Dir"
```

限制：Rootless 不支持部分功能（如 `--privileged`、某些网络模式、cgroup v1 资源限制等）

####    镜像安全扫描

```bash
# Docker Scout（Docker 官方工具）
docker scout cves myapp:latest
docker scout quickview myapp:latest

# Trivy（开源，推荐）
trivy image myapp:latest
trivy image --severity HIGH,CRITICAL myapp:latest
```

####    其他安全加固

```bash
# 只读文件系统（容器内文件系统不可写）
docker run --read-only myapp

# 配合 tmpfs 使用（允许 /tmp 可写）
docker run --read-only --tmpfs /tmp myapp

# 禁止容器获取新权限
docker run --security-opt no-new-privileges myapp

# 设置 PID 限制（防止 fork 炸弹）
docker run --pids-limit 100 myapp
```

##  0x07    Docker Compose

Docker Compose 用于定义和运行多容器应用，通过 `compose.yml`（或 `docker-compose.yml`）声明式地描述服务、网络和存储

####    核心字段说明

```yaml
services:
  web:
    image: nginx:1.25           # 使用现有镜像
    # build: ./web              # 或从 Dockerfile 构建
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    networks:
      - frontend
    depends_on:
      api:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s

  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    environment:
      - DATABASE_URL=mysql://user:pass@db:3306/mydb
      - REDIS_URL=redis://cache:6379
    networks:
      - frontend
      - backend
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: mydb
      MYSQL_USER: user
      MYSQL_PASSWORD: pass
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - backend
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  cache:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    networks:
      - backend

volumes:
  mysql_data:
  redis_data:

networks:
  frontend:
  backend:
```

####    常用命令

```bash
# 启动所有服务（后台模式）
docker compose up -d

# 查看服务状态
docker compose ps

# 查看日志
docker compose logs
docker compose logs -f api         # 跟踪指定服务

# 进入服务容器
docker compose exec api /bin/bash

# 停止并删除所有容器、网络
docker compose down

# 停止并删除所有容器、网络和卷
docker compose down -v

# 重新构建镜像
docker compose build
docker compose up -d --build       # 构建并启动

# 扩缩容
docker compose up -d --scale api=3

# 查看服务资源使用
docker compose top
```

####    Compose 使用技巧

1.  **环境变量**：Compose 自动加载同目录下的 `.env` 文件，在 `compose.yml` 中使用 `${VAR_NAME}` 引用
2.  **多文件组合**：`docker compose -f compose.yml -f compose.prod.yml up -d`，后者覆盖前者的同名字段
3.  **Profile**：通过 `profiles` 字段按需启动服务（如 debug 工具只在开发环境启动）
4.  **`depends_on` 配合 `healthcheck`**：确保依赖服务真正就绪（而非仅仅启动）后才启动依赖方

##  0x08    Docker 代理配置

Docker 涉及网络的场景有三种，各需独立配置代理

####    1. dockerd 代理（影响 docker pull / docker push）

`docker pull` 由守护进程 `dockerd` 执行，代理需配在 `dockerd` 的 systemd 环境中：

创建配置文件 `/etc/systemd/system/docker.service.d/proxy.conf`：

```bash
mkdir -p /etc/systemd/system/docker.service.d
```

写入以下内容：

```ini
[Service]
Environment="HTTP_PROXY=http://proxy.example.com:8080/"
Environment="HTTPS_PROXY=http://proxy.example.com:8080/"
Environment="NO_PROXY=localhost,127.0.0.1,.example.com,mirrors.example.com"
```

重启生效：

```bash
systemctl daemon-reload
systemctl restart docker

# 验证配置
docker info | grep -i proxy
```

####    2. docker build 代理（影响构建过程中的网络请求）

构建时 `RUN` 指令中的 `apt-get`、`pip install`、`go mod download` 等需要网络的命令，有两种方式设置代理：

方式一：通过 `--build-arg` 传入（推荐，不会写入镜像层）：

```bash
docker build \
  --build-arg HTTP_PROXY=http://proxy.example.com:8080 \
  --build-arg HTTPS_PROXY=http://proxy.example.com:8080 \
  --build-arg NO_PROXY=localhost,127.0.0.1 \
  -t myapp:latest .
```

方式二：在 Dockerfile 中声明 `ARG`（代理信息会出现在 `docker history` 中，但不会持久化到镜像的环境变量）：

```dockerfile
ARG HTTP_PROXY
ARG HTTPS_PROXY
RUN pip install -r requirements.txt
```

Docker 对 `HTTP_PROXY`、`HTTPS_PROXY`、`NO_PROXY` 等有内置支持（predefined ARGs），无需在 Dockerfile 中显式 `ARG` 声明也可通过 `--build-arg` 传入

####    3. 容器运行时代理（影响容器内进程的网络请求）

容器内进程的代理通过 Docker 客户端配置文件 `~/.docker/config.json` 设置，新创建的容器会自动注入这些环境变量：

```json
{
  "proxies": {
    "default": {
      "httpProxy": "http://proxy.example.com:8080",
      "httpsProxy": "http://proxy.example.com:8080",
      "noProxy": "localhost,127.0.0.1,.example.com"
    }
  }
}
```

也可在 `docker run` 时直接指定：

```bash
docker run -d \
  -e HTTP_PROXY=http://proxy.example.com:8080 \
  -e HTTPS_PROXY=http://proxy.example.com:8080 \
  -e NO_PROXY=localhost,127.0.0.1 \
  myapp
```

##  0x09    CRI 实践

本节侧重 CRI 的实际操作，CRI 的架构设计（CRI-shim、containerd/CRI-O/runc 的关系）可参考 [Kubernetes 拾遗](https://pandaychen.github.io/2024/12/30/A-K8S-REVIEW/)

####    为什么需要 CRI

Kubernetes 早期直接依赖 Docker（通过 dockershim），导致 kubelet 与 Docker 深度耦合。从 Kubernetes 1.20 开始弃用 dockershim，1.24 正式移除。CRI（Container Runtime Interface）是 kubelet 与容器运行时之间的 gRPC 接口标准，使 Kubernetes 可以对接任意实现了 CRI 的运行时：

```mermaid
graph LR
    Kubelet["kubelet"] -->|"CRI gRPC"| Containerd["containerd(CRI Plugin)"]
    Kubelet -->|"CRI gRPC"| CRIO["CRI-O"]
    Containerd -->|"OCI 规范"| Runc["runc"]
    CRIO -->|"OCI 规范"| Runc
```

目前主流 CRI 实现：
-   **containerd**：从 Docker 拆分出来的运行时，目前最广泛使用（Docker Desktop、GKE、EKS 等默认运行时）
-   **CRI-O**：Red Hat 主导的轻量级运行时，专为 Kubernetes 设计（OpenShift 默认运行时）

####    crictl 工具

`crictl` 是 CRI 兼容运行时的命令行调试工具，由 [cri-tools](https://github.com/kubernetes-sigs/cri-tools) 项目提供

**安装**：

```bash
# 下载 crictl
VERSION="v1.29.0"
wget https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-$VERSION-linux-amd64.tar.gz
tar zxvf crictl-$VERSION-linux-amd64.tar.gz -C /usr/local/bin
```

**配置**（`/etc/crictl.yaml`）：

```yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
```

不同运行时的 endpoint：
-   containerd：`unix:///run/containerd/containerd.sock`
-   CRI-O：`unix:///var/run/crio/crio.sock`

####    crictl vs docker CLI 命令对照

| 操作 | docker CLI | crictl | 说明 |
| :---- | :---- | :---- | :---- |
| 查看运行中的容器 | `docker ps` | `crictl ps` | crictl 显示的是 CRI 管理的容器 |
| 查看所有容器 | `docker ps -a` | `crictl ps -a` | |
| 查看镜像列表 | `docker images` | `crictl images` | |
| 查看容器详情 | `docker inspect <id>` | `crictl inspect <id>` | crictl 返回的是 CRI ContainerStatus |
| 查看容器日志 | `docker logs <id>` | `crictl logs <id>` | |
| 执行容器命令 | `docker exec -it <id> bash` | `crictl exec -it <id> bash` | |
| 拉取镜像 | `docker pull <image>` | `crictl pull <image>` | |
| 查看镜像详情 | `docker image inspect <image>` | `crictl inspecti <image>` | 注意是 `inspecti` |
| 删除镜像 | `docker rmi <image>` | `crictl rmi <image>` | |
| 启动容器 | `docker start <id>` | `crictl start <id>` | |
| 停止容器 | `docker stop <id>` | `crictl stop <id>` | |
| 删除容器 | `docker rm <id>` | `crictl rm <id>` | |
| 查看资源使用 | `docker stats` | `crictl stats` | |
| **查看 Pod 列表** | **无对应命令** | `crictl pods` | Docker 无 Pod 概念 |
| **查看 Pod 详情** | **无对应命令** | `crictl inspectp <pod_id>` | Docker 无 Pod 概念 |

####    通过 CRI 接口可获取的数据

CRI 定义了两大 gRPC 服务：`RuntimeService` 和 `ImageService`

**RuntimeService（容器和 Pod 管理）**：

| 接口 | 功能 | 可获取的数据 |
| :---- | :---- | :---- |
| `PodSandboxStatus` | 查询 Pod Sandbox 状态 | Pod ID、状态（READY/NOT_READY）、创建时间、网络信息（IP 地址）、Labels、Annotations |
| `ListPodSandbox` | 列出所有 Pod Sandbox | 同上，支持按状态/Label 过滤 |
| `ContainerStatus` | 查询容器状态 | 容器 ID、状态（CREATED/RUNNING/EXITED）、创建/启动时间、退出码、镜像信息、挂载点、日志路径、资源配置 |
| `ListContainers` | 列出所有容器 | 同上，支持按 Pod/状态/Label 过滤 |
| `ContainerStats` | 容器资源使用统计 | CPU 使用量（纳秒）、内存使用量（字节）、可写层磁盘使用量 |
| `ListContainerStats` | 批量获取容器资源统计 | 同上 |
| `ExecSync` | 同步执行容器命令 | stdout、stderr、退出码 |
| `Exec` | 流式执行容器命令 | 返回 URL 用于 WebSocket 连接流式 IO |
| `Attach` | attach 到容器 | 返回 URL 用于 WebSocket 连接 |
| `PortForward` | 端口转发 | 返回 URL 用于 WebSocket 连接 |

**ImageService（镜像管理）**：

| 接口 | 功能 | 可获取的数据 |
| :---- | :---- | :---- |
| `ListImages` | 列出所有镜像 | 镜像 ID、RepoTags、RepoDigests、大小、UID、用户名、pinned 状态 |
| `ImageStatus` | 查询镜像详情 | 同上 + 镜像 spec 信息 |
| `PullImage` | 拉取镜像 | 镜像 ref |
| `RemoveImage` | 删除镜像 | |
| `ImageFsInfo` | 镜像文件系统信息 | 文件系统 UUID、挂载点、已用空间、inode 使用情况 |

####    crictl 实际操作示例

**场景：Pod 状态异常排查**

```bash
# 1. 查看所有 Pod，找到异常 Pod
crictl pods --state NotReady

# 输出示例
# POD ID        CREATED         STATE      NAME                  NAMESPACE    ATTEMPT
# a1b2c3d4e5    2 hours ago     NotReady   myapp-xxx-yyy         default      0

# 2. 查看 Pod 详情（网络信息、Labels 等）
crictl inspectp a1b2c3d4e5

# 3. 查看该 Pod 下的容器
crictl ps -a --pod a1b2c3d4e5

# 输出示例
# CONTAINER ID   IMAGE          CREATED         STATE      NAME     ATTEMPT   POD ID
# f6g7h8i9j0     myapp:1.0      2 hours ago     Exited     myapp    3         a1b2c3d4e5

# 4. 查看容器详情（退出码、原因、资源配置）
crictl inspect f6g7h8i9j0

# 5. 查看容器日志
crictl logs f6g7h8i9j0
crictl logs --tail 50 f6g7h8i9j0

# 6. 如果容器在运行，可以 exec 进去排查
crictl exec -it f6g7h8i9j0 /bin/sh
```

**场景：查看节点上的镜像和存储使用**

```bash
# 查看所有镜像
crictl images

# 查看镜像详情
crictl inspecti docker.io/library/nginx:latest

# 查看镜像存储使用
crictl imagefsinfo

# 清理未使用的镜像
crictl rmi --prune
```

**场景：查看容器资源使用**

```bash
# 查看所有容器的资源使用
crictl stats

# 查看指定容器的资源使用
crictl stats --id f6g7h8i9j0

# 输出包含 CPU（纳秒）、内存（字节）、磁盘使用
```

##  0x0A    参考
-   [Docker 的三种网络代理配置](https://note.qidong.name/2020/05/docker-proxy/)
-   [Dockerfile 最佳实践](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
-   [Docker 官方文档 - Storage](https://docs.docker.com/storage/)
-   [Docker 官方文档 - Networking](https://docs.docker.com/network/)
-   [Docker 官方文档 - Security](https://docs.docker.com/engine/security/)
-   [CRI 接口定义（Kubernetes）](https://github.com/kubernetes/cri-api/blob/master/pkg/apis/runtime/v1/api.proto)
-   [crictl 使用指南](https://kubernetes.io/docs/tasks/debug/debug-cluster/crictl/)
-   [Kubernetes 拾遗 - 容器生态系统](https://pandaychen.github.io/2024/12/30/A-K8S-REVIEW/)
-   [cgroup 分析笔记](https://pandaychen.github.io/2023/10/06/A-CGROUP-ANALYSIS/)
-   [Docker Compose 官方文档](https://docs.docker.com/compose/)
-   [Trivy - 容器镜像扫描](https://github.com/aquasecurity/trivy)
