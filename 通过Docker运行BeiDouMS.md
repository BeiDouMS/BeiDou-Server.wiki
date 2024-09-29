# 在 Ubuntu 中通过Docker运行BeiDouMS

## 步骤 1: 安装 Docker

测试环境：Ubuntu18.04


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


## 步骤 2: 启动 Docker
``` bash
# 启动 Docker
sudo systemctl start docker
```
``` bash
# 设置 Docker 开机自启
sudo systemctl enable docker
```
## 步骤 3: 编译 Docker 镜像
``` bash
# 编译 Docker 镜像
sudo docker compose create
# 列出所有docker容器
sudo docker ps -a
```
## 步骤 4: 运行 Docker 容器
最后，使用以下命令运行北斗项目：
``` bash
# 启动数据库
sudo docker run database
# 启动服务端
sudo docker run docker-maplestory
# 启动后台管理web
sudo docker run docker-ui