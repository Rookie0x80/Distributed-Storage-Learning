# 分布式存储快速入门指南

## 概述

本指南旨在帮助刚接触分布式存储的开发者快速了解 Ceph 和 GlusterFS，并能够进行简单的部署和测试。

## 环境准备

### 硬件要求

#### 最低配置
- **CPU**: 4核心
- **内存**: 8GB
- **存储**: 100GB
- **网络**: 千兆网卡

#### 推荐配置
- **CPU**: 8核心
- **内存**: 16GB
- **存储**: 500GB SSD
- **网络**: 万兆网卡

### 软件要求

#### 操作系统
- Ubuntu 20.04 LTS 或更高版本
- CentOS 8 或更高版本
- RHEL 8 或更高版本

#### 依赖软件
- Python 3.6+
- SSH 服务
- NTP 服务

## Ceph 快速入门

### 1. 环境准备

#### 1.1 系统配置
```bash
# 更新系统
sudo apt update && sudo apt upgrade -y

# 安装依赖
sudo apt install -y python3-pip python3-dev

# 配置 NTP
sudo apt install -y ntp
sudo systemctl start ntp
sudo systemctl enable ntp
```

#### 1.2 网络配置
```bash
# 配置主机名
sudo hostnamectl set-hostname ceph-node1

# 配置 /etc/hosts
echo "192.168.1.10 ceph-node1" | sudo tee -a /etc/hosts
echo "192.168.1.11 ceph-node2" | sudo tee -a /etc/hosts
echo "192.168.1.12 ceph-node3" | sudo tee -a /etc/hosts
```

#### 1.3 SSH 配置
```bash
# 生成 SSH 密钥
ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa

# 复制公钥到其他节点
ssh-copy-id ceph-node2
ssh-copy-id ceph-node3
```

### 2. 安装 Ceph

#### 2.1 添加 Ceph 源
```bash
# 添加 Ceph 源
wget -q -O- 'https://download.ceph.com/keys/release.asc' | sudo apt-key add -
echo deb https://download.ceph.com/debian-16.2.0/ $(lsb_release -sc) main | sudo tee /etc/apt/sources.list.d/ceph.list

# 更新包列表
sudo apt update
```

#### 2.2 安装 Ceph 部署工具
```bash
# 安装 ceph-deploy
sudo apt install -y ceph-deploy
```

### 3. 部署 Ceph 集群

#### 3.1 创建部署目录
```bash
mkdir ~/ceph-deploy
cd ~/ceph-deploy
```

#### 3.2 初始化集群
```bash
# 创建新集群
ceph-deploy new ceph-node1

# 编辑配置文件
cat >> ceph.conf << EOF
public_network = 192.168.1.0/24
cluster_network = 192.168.1.0/24
osd_pool_default_size = 2
osd_pool_default_min_size = 1
EOF
```

#### 3.3 安装 Ceph 软件包
```bash
# 在所有节点上安装 Ceph
ceph-deploy install ceph-node1 ceph-node2 ceph-node3
```

#### 3.4 初始化 Monitor
```bash
# 初始化 Monitor
ceph-deploy mon create-initial

# 复制配置文件到所有节点
ceph-deploy admin ceph-node1 ceph-node2 ceph-node3
```

#### 3.5 部署 Manager
```bash
# 部署 Manager
ceph-deploy mgr create ceph-node1
```

#### 3.6 部署 OSD
```bash
# 部署 OSD (假设有 /dev/sdb 磁盘)
ceph-deploy osd create ceph-node1:/dev/sdb
ceph-deploy osd create ceph-node2:/dev/sdb
ceph-deploy osd create ceph-node3:/dev/sdb
```

### 4. 验证集群

#### 4.1 检查集群状态
```bash
# 检查集群健康状态
ceph health

# 查看集群状态
ceph status

# 查看 OSD 树
ceph osd tree
```

#### 4.2 创建测试池
```bash
# 创建测试池
ceph osd pool create test-pool 32

# 查看池信息
ceph osd pool ls
```

## GlusterFS 快速入门

### 1. 环境准备

#### 1.1 系统配置
```bash
# 更新系统
sudo apt update && sudo apt upgrade -y

# 安装依赖
sudo apt install -y software-properties-common
```

#### 1.2 网络配置
```bash
# 配置主机名
sudo hostnamectl set-hostname gluster-node1

# 配置 /etc/hosts
echo "192.168.1.20 gluster-node1" | sudo tee -a /etc/hosts
echo "192.168.1.21 gluster-node2" | sudo tee -a /etc/hosts
echo "192.168.1.22 gluster-node3" | sudo tee -a /etc/hosts
```

### 2. 安装 GlusterFS

#### 2.1 添加 GlusterFS 源
```bash
# 添加 GlusterFS 源
sudo add-apt-repository ppa:gluster/glusterfs-9

# 更新包列表
sudo apt update
```

#### 2.2 安装 GlusterFS
```bash
# 安装 GlusterFS 服务器和客户端
sudo apt install -y glusterfs-server glusterfs-client
```

### 3. 部署 GlusterFS 集群

#### 3.1 启动服务
```bash
# 启动 glusterd 服务
sudo systemctl start glusterd
sudo systemctl enable glusterd

# 检查服务状态
sudo systemctl status glusterd
```

#### 3.2 创建集群
```bash
# 添加节点到集群
gluster peer probe gluster-node2
gluster peer probe gluster-node3

# 查看集群状态
gluster peer status
```

#### 3.3 创建存储目录
```bash
# 创建存储目录
sudo mkdir -p /data/brick1

# 设置权限
sudo chown -R glusterfs:glusterfs /data/brick1
```

#### 3.4 创建卷
```bash
# 创建复制卷
gluster volume create vol1 replica 2 \
  gluster-node1:/data/brick1 \
  gluster-node2:/data/brick1

# 启动卷
gluster volume start vol1

# 查看卷信息
gluster volume info vol1
```

### 4. 挂载和使用

#### 4.1 挂载文件系统
```bash
# 创建挂载点
sudo mkdir -p /mnt/glusterfs

# 挂载文件系统
sudo mount -t glusterfs gluster-node1:/vol1 /mnt/glusterfs

# 设置开机自动挂载
echo "gluster-node1:/vol1 /mnt/glusterfs glusterfs defaults,_netdev 0 0" | sudo tee -a /etc/fstab
```

#### 4.2 测试文件系统
```bash
# 创建测试文件
echo "Hello GlusterFS!" > /mnt/glusterfs/test.txt

# 查看文件
cat /mnt/glusterfs/test.txt

# 检查文件是否复制到其他节点
ls -la /data/brick1/
```

## 性能测试

### 1. Ceph 性能测试

#### 1.1 块设备测试
```bash
# 创建 RBD 池
ceph osd pool create rbd 32
ceph osd pool application enable rbd rbd

# 初始化 RBD 池
rbd pool init rbd

# 创建 RBD 镜像
rbd create --size 10G test-image

# 映射 RBD 镜像
sudo rbd map test-image

# 格式化并挂载
sudo mkfs.ext4 /dev/rbd0
sudo mkdir -p /mnt/rbd
sudo mount /dev/rbd0 /mnt/rbd

# 性能测试
dd if=/dev/zero of=/mnt/rbd/testfile bs=1M count=1000
```

#### 1.2 对象存储测试
```bash
# 安装 radosgw
sudo apt install -y radosgw

# 创建 radosgw 用户
sudo radosgw-admin user create --uid=testuser --display-name="Test User"
```

### 2. GlusterFS 性能测试

#### 2.1 文件系统测试
```bash
# 创建测试目录
mkdir -p /mnt/glusterfs/test

# 小文件测试
for i in {1..1000}; do
  echo "Test file $i" > /mnt/glusterfs/test/file$i.txt
done

# 大文件测试
dd if=/dev/zero of=/mnt/glusterfs/test/bigfile bs=1M count=1000

# 读取测试
time cat /mnt/glusterfs/test/bigfile > /dev/null
```

## 监控和维护

### 1. Ceph 监控

#### 1.1 基本监控命令
```bash
# 查看集群状态
ceph status

# 查看 OSD 状态
ceph osd status

# 查看池状态
ceph df

# 查看监控状态
ceph mon status
```

#### 1.2 启用 Dashboard
```bash
# 启用 Dashboard
ceph mgr module enable dashboard

# 创建 Dashboard 用户
ceph dashboard ac-user-create admin administrator -i -

# 查看 Dashboard 访问信息
ceph mgr services
```

### 2. GlusterFS 监控

#### 2.1 基本监控命令
```bash
# 查看集群状态
gluster peer status

# 查看卷状态
gluster volume status

# 查看卷信息
gluster volume info

# 查看卷统计信息
gluster volume stats vol1
```

#### 2.2 日志查看
```bash
# 查看 glusterd 日志
tail -f /var/log/glusterfs/glusterd.log

# 查看卷日志
tail -f /var/log/glusterfs/vol1.log
```

## 故障排查

### 1. 常见问题

#### 1.1 Ceph 常见问题
- **Monitor 无法启动**: 检查网络连接和配置文件
- **OSD 无法启动**: 检查磁盘状态和权限
- **集群不健康**: 检查副本数量和网络连接

#### 1.2 GlusterFS 常见问题
- **节点无法连接**: 检查网络和防火墙设置
- **卷无法启动**: 检查存储目录和权限
- **数据不同步**: 检查网络连接和节点状态

### 2. 故障排查步骤

1. **检查网络连接**
2. **检查服务状态**
3. **查看日志文件**
4. **检查磁盘空间**
5. **检查权限设置**

## 总结

通过本指南，你应该能够：

1. **理解分布式存储的基本概念**
2. **部署简单的 Ceph 集群**
3. **部署简单的 GlusterFS 集群**
4. **进行基本的性能测试**
5. **进行基本的监控和维护**

建议在实际生产环境中：

1. **仔细规划网络架构**
2. **选择合适的硬件配置**
3. **制定详细的运维计划**
4. **建立监控和告警机制**
5. **定期进行备份和测试**

分布式存储是一个复杂的系统，需要不断学习和实践。建议从简单的测试环境开始，逐步积累经验。

## 相关文档

- [Ceph 详细介绍](../01-基础概念/ceph-introduction.md)
- [GlusterFS 详细介绍](../01-基础概念/glusterfs-introduction.md)
- [Ceph vs GlusterFS 对比](../02-对比分析/comparison.md)
- [存储读写流程详解](../04-技术深度/storage-workflow.md)
- [数据一致性保证机制](../04-技术深度/data-consistency.md)
- [生产环境最佳实践](../05-最佳实践/best-practices.md)
