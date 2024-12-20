# 概述
BeiDouMS支持通过Docker来进行部署，相关的内容都放在~~BeiDou-Server/gms-server/docker~~目录下：

**迁移至 [BeiDou-docker](https://github.com/BeiDouMS/BeiDou-docker)**

* Dockerfile - 用于构建BeiDouMS服务端
* Dockerfile-ui - 用于构建BeiDouMS网页端
* docker-compose.yml - 用于管理BeiDouMS相关容器以及数据库
* application.yml - 游戏服务器的相关配置 **_（请不要与resources目录下的配置文件混淆）_**

# 先决条件
已安装 Docker && Docker compose
* [如何安装Docker](https://docs.docker.com/engine/install/)
* [如何安装Docker-compose](https://docs.docker.com/compose/install/)

你可以通过上述官方教程查询如何在各个不同的操作系统进行安装。

除此之外，BeiDouMS还提供了一个基于 _Ubuntu 18.04_ 进行部署的详细示例教程。

# 在 Ubuntu 上运行 BeiDouMS

> [!Important]
> 如果你在部署过程中遇到了网络连接失败的相关问题，请自行查阅解决

> [!Important]
> 警告:如在公网环境部署，请务必修改数据库的链接密码并配置防火墙策略，同时关闭resources/application.yml中Swagger相关配置。否则存在黑客攻击风险!
## 步骤 1: 安装 Docker


```bash
# 更新现有包列表
sudo apt update

# 安装Git
sudo apt install git

# 切换到home目录
cd /home 

# 创建一个存放BeiDouMS项目的目录
sudo mkdir BeiDouMS

# 切换到BeiDoumMS目录
cd BeiDouMS

# 拉取BeiDouMS项目源码
sudo git pull https://github.com/BeiDouMS/BeiDou-Server

# 切换到BeiDouMS/gms-server/docker目录
cd gms-server/docker

# 安装必要的包以允许 apt 使用 HTTPS
sudo apt install apt-transport-https ca-certificates curl software-properties-common

# 添加 Docker 的官方 GPG 密钥
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

# 设置 Docker 的稳定版库
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# 再次更新包列表
sudo apt update

# 安装 Docker CE
sudo apt install docker-ce

# 验证安装结果
sudo docker version
sudo docker compose version
```
## 步骤 2: 启动 Docker
``` bash
# 启动 Docker
sudo systemctl start docker

# 设置 Docker 开机自启
sudo systemctl enable docker
```
## 步骤 3: 编译 Docker 镜像
``` bash
# 确保自己在gms-server/docker目录下
# 编译 Docker 镜像
sudo docker compose create

# 列出所有docker容器
sudo docker ps -a
```
## 步骤 4: 运行 Docker 容器
最后，使用以下命令运行北斗项目：
``` bash
# 确保自己在gms-server/docker目录下
# 启动数据库
sudo docker start database
# 启动服务端
sudo docker start beidou-server
# 启动后台管理web
sudo docker start beidou-ui