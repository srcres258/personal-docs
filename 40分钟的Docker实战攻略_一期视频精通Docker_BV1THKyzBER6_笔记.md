# Docker 实战完全指南

## 目录

- [一、核心概念](#一核心概念)
- [二、安装 Docker](#二安装-docker)
- [三、配置镜像站（解决网络问题）](#三配置镜像站解决网络问题)
- [四、下载与管理镜像](#四下载与管理镜像)
- [五、创建与运行容器（docker run）](#五创建与运行容器docker-run)
- [六、进入容器内部调试](#六进入容器内部调试)
- [七、Docker 网络](#七docker-网络)
- [八、Docker Compose 容器编排](#八docker-compose-容器编排)
- [九、Dockerfile 构建镜像](#九dockerfile-构建镜像)

---

## 一、核心概念

### 1.1 什么是 Docker

Docker 是目前最成熟高效的软件部署技术，使用**容器化技术**为应用程序封装独立的运行环境。每个运行环境就是一个**容器**，运行容器的计算机被称为**宿主机**。

### 1.2 Docker 容器 vs 虚拟机

| 特性 | Docker 容器 | 虚拟机 |
|------|------------|--------|
| 系统内核 | 多容器共用同一个系统内核 | 每个虚拟机包含完整的操作系统内核 |
| 资源占用 | 更轻、更小 | 较重、占用资源多 |
| 启动速度 | 秒级启动 | 分钟级启动 |

### 1.3 核心概念

#### 镜像（Image）

- 镜像是容器的模板
- 类比：镜像就像**软件安装包**
- 可以把镜像分享给其他人使用

#### 容器（Container）

- 容器是使用镜像创建出来的运行实例
- 类比：容器就像**安装出来的软件**
- 可以从一个镜像创建多个容器

#### 仓库（Registry）

- 用来存放和分享镜像的地方
- Docker 官方仓库：**Docker Hub** (https://hub.docker.com)

#### 镜像命名规则

```
registry/namespace/repository:tag
```

**示例解析：**

```
docker.io/library/nginx:latest
```

| 组成部分 | 含义 |
|---------|------|
| `docker.io` | Docker 仓库的注册表地址（Registry） |
| `library` | 命名空间，官方仓库的命名空间 |
| `nginx` | 镜像名称（Repository） |
| `latest` | 标签名，表示版本号 |

**简化规则：**
- 官方仓库地址 `docker.io` 可以省略
- 官方命名空间 `library` 可以省略
- 标签名 `latest` 可以省略

```
# 完整写法
docker pull docker.io/library/nginx:latest

# 简化写法
docker pull nginx
```

---

## 二、安装 Docker

### 2.1 Linux 系统安装

Docker 官方安装脚本地址：https://get.docker.com

**安装步骤：**

```bash
# 步骤1：下载并执行安装脚本
curl -fsSL https://get.docker.com -o get-docker.sh && sudo sh get-docker.sh

# 步骤4：添加当前用户到 docker 用户组（避免每次使用 sudo）
sudo usermod -aG docker $USER

# 重新登录后生效，或执行以下命令立即生效
newgrp docker
```

> **注意**：如果 Linux 用户不是 root 用户，需要在所有 docker 命令前加 `sudo`

### 2.2 Windows 系统安装

**前置条件：**

1. 启用 **Windows Subsystem for Linux (WSL)**
2. 启用 **虚拟机平台 (Virtual Machine Platform)**

**启用 Windows 功能：**

1. 任务栏搜索 → 启用或关闭 Windows 功能
2. 勾选：
   - ✓ 虚拟机平台 (Virtual Machine Platform)
   - ✓ 适用于 Linux 的 Windows 子系统 (WSL)

3. 重启电脑

**安装 WSL：**

```powershell
# 搜索 CMD → 右键 → 以管理员身份运行

# 设置 WSL 默认版本为 2
wsl --set-default-version 2

# 安装 WSL（国内网络建议加上 --proxy-http 和 --proxy-https 参数减少下载失败）
wsl --update
```

**安装 Docker Desktop：**

- 下载地址：https://www.docker.com/products/docker-desktop/
- 根据 CPU 架构选择对应安装包（一般 Windows 是 AMD64）
- 一路点击下一步完成安装
- 自定义安装目录使用命令行方式：

```powershell
start /w "" "Docker Desktop Installer.exe" install --accept-license --backend=hyper-v --installation-dir="D:\Docker"
```

> **注意**：Windows 上使用 Docker Desktop 时，软件需要保持运行状态

**验证安装：**

```powershell
docker --version
```

### 2.3 Mac 系统安装

1. 访问 Docker Desktop 下载页面
2. 根据芯片类型选择：
   - Apple Silicon (M1/M2/M3)：选择 **Apple Silicon** 版本
   - Intel 芯片：选择 **Intel** 版本
3. 下载后双击安装包，按提示完成安装

---

## 三、配置镜像站（解决网络问题）

### 3.1 问题背景

国内网络访问 Docker Hub 速度慢或无法访问，需要配置镜像加速器。

> ⚠️ **弹幕提示**：截止2025年8月，国内大部分镜像站已经关闭。

### 3.2 Linux 系统配置

```bash
# 编辑 Docker 配置文件
sudo vi /etc/docker/daemon.json

# 添加镜像站配置
{
  "registry-mirrors": ["https://docker.1ms.run"]
}

# 保存退出
# ESC → :wq!

# 重启 Docker 服务使配置生效
sudo systemctl restart docker
```

### 3.3 Windows/Mac 系统配置

1. 打开 Docker Desktop
2. 设置 (Settings) → Docker Engine
3. 修改配置文件，添加镜像站：

```json
{
  "registry-mirrors": ["https://docker.1ms.run"]
}
```

4. 点击 **Apply & Restart**

### 3.4 验证配置

```bash
docker pull nginx
```

---

## 四、下载与管理镜像

### 4.1 pull 命令详解

```bash
# 基本语法
docker pull [OPTIONS] NAME[:TAG]

# 下载最新版本的 nginx
docker pull nginx

# 下载指定版本
docker pull nginx:1.28.0

# 拉取特定 CPU 架构的镜像
docker pull --platform=linux/arm64 nginx
```

### 4.2 常用镜像管理命令

```bash
# 列出所有本地镜像
docker images
# 或
docker image ls

# 删除镜像（需要先停止并删除使用该镜像的容器）
docker rmi nginx
docker rmi <IMAGE_ID>

# 强制删除正在使用的镜像
docker rmi -f nginx
```

### 4.3 Docker Hub 使用

**搜索镜像：**

1. 访问 https://hub.docker.com
2. 搜索想要的镜像
3. 查看官方镜像标识：**Docker Official Images**

**注意 CPU 架构兼容性：**

| 平台 | CPU 架构 | 兼容性 |
|------|---------|--------|
| 普通服务器/PC | amd64 (x86_64) | 大部分镜像 |
| 树莓派、香橙派 | arm64 / arm/v7 | 需确认镜像支持 |
| Mac (Apple Silicon) | arm64 | 可通过 QEMU 模拟兼容部分 amd64 镜像 |

---

## 五、创建与运行容器（docker run）

`docker run` 是本期视频最重要的命令，用于从镜像创建并运行容器。

### 5.1 基本语法

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

> **注意**：`docker pull` 步骤可以省略，`docker run` 会自动检查本地镜像，不存在时自动拉取。

### 5.2 前台运行 vs 后台运行

```bash
# 前台运行（会阻塞终端，持续输出日志）
docker run nginx

# 后台运行（分离模式，不阻塞终端）
docker run -d nginx
```

### 5.3 重要参数详解

#### `-d` — 后台运行（Detached Mode）

```bash
docker run -d nginx
```

#### `-p` — 端口映射

**作用**：将宿主机端口与容器端口进行绑定，实现从宿主机访问容器内的服务。

**语法**：`-p 宿主机端口:容器端口`

**顺序**：先外后内（宿主机 → 容器）

```bash
# 将宿主机的 80 端口映射到容器的 80 端口
docker run -d -p 80:80 nginx

# 多端口映射
docker run -d -p 8080:80 -p 8443:443 nginx
```

**为什么需要端口映射？**

- 默认情况下，容器网络与宿主机网络是隔离的
- 宿主机无法直接访问容器内部网络
- 通过端口映射，将容器端口绑定到宿主机端口，实现访问

#### `-v` — 目录挂载

**作用**：将宿主机目录与容器目录进行绑定，实现数据持久化。

**语法**：`-v 宿主机目录:容器目录`

```bash
# 绑定挂载示例
docker run -d -p 80:80 -v /data/nginx/html:/usr/share/nginx/html nginx
```

**挂载卷的两种方式：**

| 类型 | 说明 | 特点 |
|------|------|------|
| **绑定挂载** | 直接指定宿主机路径 | 宿主机目录会覆盖容器目录（若为空则容器内容为空） |
| **命名卷挂载** | 使用 Docker 自动创建的卷 | 首次使用会自动同步容器目录内容到卷中 |

**命名卷操作：**

```bash
# 创建命名卷
docker volume create nginx_html

# 使用命名卷
docker run -d -p 80:80 -v nginx_html:/usr/share/nginx/html nginx

# 查看卷信息
docker volume inspect nginx_html

# 列出所有卷
docker volume list

# 删除卷
docker volume remove nginx_html

# 删除未使用的所有卷
docker volume prune
```

#### `-e` — 环境变量

```bash
# 设置数据库账号密码
docker run -d -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=pass \
  mongo
```

> **提示**：具体支持哪些环境变量，可前往 Docker Hub 查看对应镜像的文档说明。

#### `--name` — 自定义容器名

```bash
docker run -d --name my_nginx -p 80:80 nginx
```

> **注意**：容器名在整个宿主机上必须唯一

#### `-it` — 交互模式

**作用**：进入容器内部，获得交互式命令行环境。

```bash
docker run -it nginx /bin/bash
```

#### `--rm` — 容器停止时自动删除

```bash
# 临时进入容器调试，用完即删
docker run -it --rm alpine /bin/sh
```

#### `--restart` — 重启策略

| 策略 | 说明 |
|------|------|
| `no` | 默认值，不自动重启 |
| `always` | 容器停止后立即重启（包括崩溃、断电等所有情况） |
| `on-failure` | 仅在非正常退出时重启 |
| `unless-stopped` | 除非手动停止，否则自动重启 |

```bash
# 生产环境推荐：手动停止的容器不会自动重启
docker run -d --restart unless-stopped -p 80:80 nginx
```

### 5.4 容器管理命令

```bash
# 查看运行中的容器
docker ps

# 查看所有容器（包括已停止的）
docker ps -a

# 停止容器
docker stop <CONTAINER_ID or NAME>

# 启动已停止的容器
docker start <CONTAINER_ID or NAME>

# 重启容器
docker restart <CONTAINER_ID or NAME>

# 删除容器（运行中的容器需加 -f 强制删除）
docker rm <CONTAINER_ID or NAME>
docker rm -f <CONTAINER_ID or NAME>

# 查看容器详细信息
docker inspect <CONTAINER_ID or NAME>
```

> **提示**：短 ID 和长 ID 功能相同，Docker 会自动匹配。

### 5.5 组合示例

```bash
# 创建 nginx 容器，后台运行，端口映射，目录挂载
docker run -d \
  --name my_website \
  -p 80:80 \
  -v /data/website:/usr/share/nginx/html \
  --restart unless-stopped \
  nginx
```

---

## 六、进入容器内部调试

### 6.1 在容器内执行命令

```bash
# 在指定容器内执行命令
docker exec <CONTAINER_ID or NAME> <COMMAND>

# 示例：查看容器内的进程
docker exec my_nginx ps aux

# 示例：查看容器内的网络接口
docker exec my_nginx ip addr show
```

### 6.2 进入交互式容器

```bash
# 获得容器内的 bash shell
docker exec -it <CONTAINER_ID or NAME> /bin/bash

# 如果容器没有 bash，可以使用 sh
docker exec -it <CONTAINER_ID or NAME> /bin/sh
```

### 6.3 实战：在容器内修改文件

```bash
# 启动一个 nginx 容器
docker run -d --name test_nginx -p 80:80 nginx

# 进入容器
docker exec -it test_nginx /bin/bash

# 切换到网页目录
cd /usr/share/nginx/html

# 查看文件
ls -la

# 修改网页文件（如果 vi 命令不存在，需先安装）
apt update && apt install -y vim

# 编辑网页
vim index.html

# 退出容器
exit
```

### 6.4 Docker 技术原理

**Cgroup（Control Groups）：**
- 限制和隔离进程的资源使用
- 可设定 CPU、内存、网络带宽等资源上限

**Namespace（命名空间）：**
- 隔离进程的资源视图
- 容器只能看到自己内部的进程、网络、文件系统
- 看不到宿主机的资源

**结论**：Docker 容器本质上是宿主机的**特殊进程**，但在容器内部看起来像一个独立的操作系统。

---

## 七、Docker 网络

### 7.1 网络模式总览

```bash
docker network ls
```

| 模式 | 说明 |
|------|------|
| **bridge** | 默认模式，容器连接到此网络，各自有独立 IP |
| **host** | 容器共享宿主机网络栈，无需端口映射 |
| **none** | 容器无网络连接 |
| **自定义网络** | 用户创建的子网，支持 DNS 名称解析 |

### 7.2 Bridge 模式（默认）

- 所有容器默认连接到 `bridge` 网络
- 容器分配独立 IP（通常是 `172.17.x.x`）
- 同网络内容器可通过 IP 互相访问
- 容器网络与宿主机网络隔离

### 7.3 创建自定义子网

**优势**：
- 同一个子网的容器可用**容器名**互相访问（内置 DNS 解析）
- 更好的网络隔离和管理

```bash
# 创建子网
docker network create my_network

# 在指定网络创建容器
docker run -d --name mongodb --network my_network mongo

# 将已有容器连接到网络
docker run -d --name mongoexpress --network my_network \
  -e ME_CONFIG_MONGODB_SERVER=mongodb \
  -p 8081:8081 \
  mongo-express
```

**验证网络连通性：**

```bash
# 进入容器测试网络
docker exec -it mongoexpress /bin/sh

# 使用容器名 ping（无需知道 IP）
ping mongodb

# 查看容器 IP
ping mongodb -c 1
```

### 7.4 Host 模式

**特点**：
- 容器直接使用宿主机网络
- 无需 `-p` 端口映射，容器服务直接绑定宿主机端口
- 容器内看到的 IP 与宿主机一致

```bash
# 使用 host 模式启动
docker run -d --name nginx_host --network host nginx

# 直接访问，无需端口映射
# 浏览器访问：服务器IP:80
```

### 7.5 None 模式

容器完全无网络连接，适用于完全隔离的场景。

### 7.6 网络管理命令

```bash
# 创建网络
docker network create <NETWORK_NAME>

# 删除网络
docker network rm <NETWORK_NAME>

# 查看网络详情
docker network inspect <NETWORK_NAME>

# 断开容器与网络的连接
docker network disconnect <NETWORK_NAME> <CONTAINER_NAME>

# 将容器连接到网络
docker network connect <NETWORK_NAME> <CONTAINER_NAME>
```

---

## 八、Docker Compose 容器编排

### 8.1 为什么需要 Docker Compose

**痛点**：
- 多容器应用（前端、后端、数据库）需要多次执行 `docker run`
- 需要手动管理网络配置
- 容器间依赖关系复杂，难以管理

**解决方案**：Docker Compose 使用 YAML 文件定义和管理多容器应用。

### 8.2 docker run 与 docker-compose 对照

| docker run 参数 | docker-compose 字段 |
|----------------|-------------------|
| `--name` | `container_name` |
| `IMAGE` | `image` |
| `-e KEY=VALUE` | `environment` |
| `-v HOST:CONTAINER` | `volumes` |
| `-p 80:80` | `ports` |
| `--network` | 自动创建（同一 compose 文件内） |

### 8.3 docker-compose.yml 示例

```yaml
version: "3.8"

services:
  mongodb:
    image: mongo
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: pass
    networks:
      - app_network

  mongo-express:
    image: mongo-express
    environment:
      ME_CONFIG_MONGODB_SERVER: mongodb
    ports:
      - "8081:8081"
    depends_on:
      - mongodb
    networks:
      - app_network

networks:
  app_network:
    driver: bridge
```

### 8.4 常用命令

```bash
# 在后台启动所有服务
docker-compose up -d

# 停止并删除所有容器、网络
docker-compose down

# 只停止不删除
docker-compose stop

# 启动已停止的容器
docker-compose start

# 查看日志（滚动）
docker-compose logs -f

# 查看服务状态
docker-compose ps

# 重新构建并启动
docker-compose up -d --build
```

> **提示**：使用 AI 可以直接将 `docker run` 命令转换为 `docker-compose.yml` 文件。

### 8.5 depends_on 启动顺序

```yaml
services:
  backend:
    depends_on:
      - db
      - redis
```

`depends_on` 确保服务启动顺序：先启动 `db` 和 `redis`，再启动 `backend`。

---

## 九、Dockerfile 构建镜像

### 9.1 什么是 Dockerfile

- Dockerfile 是构建镜像的"图纸"
- 描述了镜像如何从基础镜像一步步构建而来
- 类比：
  - 镜像 = 模具
  - 容器 = 用模具做出来的糕点
  - **Dockerfile = 制作模具的图纸**

### 9.2 常用指令

| 指令 | 说明 |
|------|------|
| `FROM` | 指定基础镜像（必须放在第一行） |
| `WORKDIR` | 设置工作目录 |
| `COPY` | 复制文件到镜像 |
| `RUN` | 在镜像构建时执行命令 |
| `EXPOSE` | 声明端口（仅作提示） |
| `CMD` | 容器启动时的默认命令 |
| `ENTRYPOINT` | 入口点（优先级更高，不易被覆盖） |
| `ENV` | 设置环境变量 |

### 9.3 Dockerfile 示例

**项目文件结构：**

```
project/
├── app.py
├── requirements.txt
└── Dockerfile
```

**app.py：**

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello World"}
```

**requirements.txt：**

```
fastapi
uvicorn
```

**Dockerfile：**

```dockerfile
# 基础镜像（选择自带 Python 的镜像）
FROM python:3.13-slim

# 设置工作目录
WORKDIR /app

# 复制项目文件
COPY requirements.txt .
COPY app.py .

# 安装依赖
RUN pip install --no-cache-dir -r requirements.txt

# 声明端口
EXPOSE 8000

# 启动命令（使用数组形式）
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 9.4 构建与运行

```bash
# 构建镜像
docker build -t myapp:1.0 .

# 运行容器
docker run -d -p 8000:8000 myapp:1.0

# 测试
curl http://localhost:8000
```

### 9.5 推送镜像到 Docker Hub

```bash
# 登录 Docker Hub
docker login

# 重新标记镜像（添加用户名）
docker tag myapp:1.0 <USERNAME>/myapp:1.0

# 推送镜像
docker push <USERNAME>/myapp:1.0
```

**镜像地址解析：**

```
<USERNAME>/myapp:1.0
├── <USERNAME>   → 命名空间（用户名）
├── myapp        → 仓库名
└── 1.0          → 标签/版本
```

---

## 附录：命令速查表

### 镜像操作

```bash
docker pull <IMAGE>              # 拉取镜像
docker images                    # 列出本地镜像
docker rmi <IMAGE>               # 删除镜像
docker build -t <NAME> .         # 构建镜像
docker tag <OLD> <NEW>           # 标记镜像
docker push <IMAGE>              # 推送镜像
```

### 容器操作

```bash
docker run [OPTIONS] <IMAGE>     # 创建并运行容器
docker ps                        # 查看运行中的容器
docker ps -a                     # 查看所有容器
docker start <CONTAINER>         # 启动容器
docker stop <CONTAINER>          # 停止容器
docker restart <CONTAINER>       # 重启容器
docker rm <CONTAINER>            # 删除容器
docker exec -it <CONTAINER> /bin/bash  # 进入容器
docker logs -f <CONTAINER>       # 查看日志
docker inspect <CONTAINER>       # 查看容器详情
```

### 网络操作

```bash
docker network ls                # 列出网络
docker network create <NAME>     # 创建网络
docker network rm <NAME>         # 删除网络
```

### 卷操作

```bash
docker volume create <NAME>      # 创建卷
docker volume ls                 # 列出卷
docker volume rm <NAME>          # 删除卷
docker volume prune              # 清理未使用的卷
```

### Compose 操作

```bash
docker-compose up -d             # 启动服务
docker-compose down              # 停止并删除服务
docker-compose stop              # 停止服务
docker-compose start             # 启动服务
docker-compose logs -f           # 查看日志
```

---

## 弹幕精选（有价值的信息）

- **"镜像容易死，截止2025年8月，国内大部分镜像站都已经关闭"** — 配置镜像站前需确认可用性
- **"类比理解"** — 镜像是类，容器是实例；镜像像软件安装包，容器像安装后的软件
- **"前宿主，后容器"** — 端口映射 `-p 宿主机端口:容器端口` 的顺序记忆法
- **"AI时代了，知道功能就行了，不用背命令"** — 可以让 AI 帮忙生成命令或转换格式
- **"Docker Desktop 在 WSL2 中的存储位置不是在普通的 /var/lib/docker 路径下"** — 已知的特殊行为