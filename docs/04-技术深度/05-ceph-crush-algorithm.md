# Ceph CRUSH 算法深度解析

## 什么是 CRUSH 算法？

**CRUSH** (Controlled Replication Under Scalable Hashing) 是 Ceph 存储系统的核心数据分布算法。它解决了一个关键问题：**在一个包含成百上千台服务器的集群中，如何智能地决定每个数据块应该存储在哪些服务器上？**

### 🎯 CRUSH 要解决的核心问题

想象你有 1000 台服务器和 100 万个文件需要存储：

- **传统方法**：使用一个中央索引表记录每个文件存在哪台服务器上
  - ❌ 索引表成为性能瓶颈
  - ❌ 索引表单点故障风险
  - ❌ 难以扩展

- **CRUSH 方法**：使用算法实时计算数据位置
  - ✅ 无需中央索引表
  - ✅ 任何节点都能独立计算数据位置
  - ✅ 易于扩展和故障处理

## CRUSH 算法核心原理

### 🏗️ 分层存储架构

CRUSH 将存储设备组织成一个层次结构，就像公司的组织架构：

```
数据中心 (Datacenter)
├── 机架1 (Rack)
│   ├── 服务器A (Host)
│   │   ├── OSD.1 (磁盘)
│   │   └── OSD.2 (磁盘)
│   └── 服务器B (Host)
│       ├── OSD.3 (磁盘)
│       └── OSD.4 (磁盘)
└── 机架2 (Rack)
    ├── 服务器C (Host)
    │   ├── OSD.5 (磁盘)
    │   └── OSD.6 (磁盘)
    └── 服务器D (Host)
        ├── OSD.7 (磁盘)
        └── OSD.8 (磁盘)
```

### 🎲 伪随机分布策略

CRUSH 使用哈希函数实现伪随机分布：

1. **输入**：对象ID + 集群状态
2. **处理**：通过哈希函数计算
3. **输出**：目标 OSD 列表

```
Object "photo123.jpg" + ClusterMap 
    ↓ (CRUSH Hash)
OSD List: [OSD.3, OSD.7, OSD.12]
```

### ⚖️ 权重分配机制

每个存储设备都有权重值，影响数据分布：

- **大容量磁盘**：权重 = 4.0（4TB）
- **小容量磁盘**：权重 = 1.0（1TB）
- **SSD**：权重 = 2.0（2TB，但性能更好）

权重越大，分配到的数据越多。

## 故障域 (Failure Domain) 概念

### 🛡️ 什么是故障域？

故障域是指可能同时发生故障的设备集合。CRUSH 确保数据副本不会都存储在同一个故障域中。

### 📊 故障域层次

1. **OSD 故障域**：单个磁盘故障
2. **主机故障域**：整台服务器故障
3. **机架故障域**：整个机架断电
4. **数据中心故障域**：整个数据中心故障

### 🎯 故障域策略示例

假设我们要存储 3 个数据副本：

**安全策略**：
- 副本1：机架A的服务器1
- 副本2：机架B的服务器3  
- 副本3：机架C的服务器5

**不安全策略**：
- 副本1：机架A的服务器1
- 副本2：机架A的服务器2  ❌ 同一机架
- 副本3：机架A的服务器3  ❌ 同一机架

## CRUSH 规则 (CRUSH Rules)

### 📋 规则定义

CRUSH 规则定义了数据应该如何分布。每种存储池可以有不同的规则：

```bash
# 示例：副本规则
rule replicated_rule {
    id 0
    type replicated
    min_size 1
    max_size 10
    step take default          # 从根节点开始
    step chooseleaf firstn 0 type host  # 选择不同主机
    step emit                  # 输出结果
}

# 示例：纠删码规则  
rule erasure_rule {
    id 1
    type erasure
    min_size 3
    max_size 6
    step set_chooseleaf_tries 5
    step take default
    step chooseleaf indep 0 type host
    step emit
}
```

### 🔧 规则参数说明

- **take**：选择起始节点
- **choose/chooseleaf**：选择子节点
- **firstn vs indep**：选择策略
  - `firstn`：适用于副本池
  - `indep`：适用于纠删码池
- **emit**：输出最终选择

## CRUSH 算法工作流程

### 🔄 完整计算流程

1. **输入准备**
   ```
   输入：Object ID = "user_data_123"
   输入：PG ID = 2.5a (计算得出)
   输入：CRUSH Map (集群拓扑)
   输入：CRUSH Rule (分布规则)
   ```

2. **哈希计算**
   ```
   PG Hash = hash(PG ID) = 0x5a3f2b1c
   ```

3. **层次选择**
   ```
   Step 1: take default (选择根节点)
   Step 2: choose 3 rack (选择3个机架)
   Step 3: chooseleaf 1 host (每个机架选1台主机)
   Step 4: chooseleaf 1 osd (每台主机选1个OSD)
   ```

4. **结果输出**
   ```
   最终选择：[OSD.3, OSD.7, OSD.12]
   ```

### ⚡ 性能特点

- **计算复杂度**：O(log n)，其中 n 是设备数量
- **计算速度**：微秒级别
- **确定性**：相同输入总是产生相同输出
- **分布性**：任何节点都能进行计算

## 集群变化时的数据迁移

### 📈 扩容场景

当添加新 OSD 时：

**添加前**：
```
数据分布：[OSD.1, OSD.2, OSD.3] → 33.3% 每个
```

**添加 OSD.4 后**：
```
重新计算：[OSD.1, OSD.2, OSD.3, OSD.4] → 25% 每个
需要迁移：约 25% 的数据需要重新分布
```

### 📉 故障场景

当 OSD.2 故障时：

**故障前**：
```
主副本：OSD.2 ❌
备副本：OSD.5, OSD.8 ✅
```

**CRUSH 重新计算**：
```
新的主副本：OSD.1 (重新选择)
保持备副本：OSD.5, OSD.8
```

### 🔄 迁移最小化

CRUSH 的设计目标是最小化数据迁移：

- **理想情况**：添加 n 个设备，只迁移 1/n 的数据
- **实际情况**：由于权重和故障域限制，可能略高于理想值
- **优化策略**：通过调整权重和规则减少迁移

## CRUSH Map 结构详解

### 📊 设备列表 (Device List)

```bash
# device {id} {name}
device 0 osd.0 class hdd
device 1 osd.1 class hdd  
device 2 osd.2 class ssd
device 3 osd.3 class ssd
```

### 🌳 层次结构 (Hierarchy)

```bash
# type {type-id} {type-name}
type 0 osd
type 1 host
type 2 chassis  
type 3 rack
type 4 row
type 5 pdu
type 6 pod
type 7 room
type 8 datacenter
type 9 zone
type 10 region
type 11 root

# 具体层次定义
host node1 {
    id -2
    alg straw2
    hash 0
    item osd.0 weight 1.00
    item osd.1 weight 1.00
}

rack rack1 {
    id -3
    alg straw2
    hash 0
    item node1 weight 2.00
    item node2 weight 2.00
}
```

### 🎯 选择算法

- **uniform**：所有子项权重相同
- **list**：按顺序选择
- **tree**：二叉树结构
- **straw**：随机选择，考虑权重
- **straw2**：改进版 straw，更好的分布

## 实际应用案例

### 🏢 企业级部署示例

**场景**：3个数据中心，每个中心2个机架，每个机架4台服务器

```bash
# CRUSH Map 配置
root enterprise {
    item dc1 weight 100.00
    item dc2 weight 100.00  
    item dc3 weight 100.00
}

datacenter dc1 {
    item rack1 weight 50.00
    item rack2 weight 50.00
}

rack rack1 {
    item host1 weight 12.50
    item host2 weight 12.50
    item host3 weight 12.50
    item host4 weight 12.50
}
```

**业务规则**：

- **热数据**：3副本，分布在不同数据中心
- **冷数据**：纠删码 4+2，分布在同一数据中心
- **SSD池**：高性能数据，仅使用 SSD

### 📱 云存储服务示例

**场景**：多租户云存储，需要地理分布

```bash
# 地理分布规则
rule geographical_rule {
    step take root
    step choose 3 datacenter    # 选择3个数据中心
    step chooseleaf 1 host      # 每个中心选1台主机
    step emit
}

# 性能优化规则
rule ssd_rule {
    step take ssd-root          # 仅从SSD节点开始
    step chooseleaf firstn 3 host
    step emit
}
```

## 性能调优建议

### ⚡ 优化策略

1. **权重调整**
   - 根据实际容量设置权重
   - 考虑设备性能差异
   - 定期重新平衡

2. **故障域设计**
   - 合理设置故障域层次
   - 平衡安全性和性能
   - 考虑网络拓扑

3. **规则优化**
   - 使用合适的选择算法
   - 减少不必要的计算步骤
   - 定期review规则有效性

### 📊 监控指标

- **PG分布均匀度**：每个OSD的PG数量差异
- **数据迁移量**：集群变化时的迁移数据量
- **计算延迟**：CRUSH计算的响应时间
- **故障恢复时间**：故障发生到数据恢复的时间

## 常见问题和解决方案

### ❓ 数据分布不均

**问题**：某些 OSD 存储了过多数据

**原因**：

- 权重设置不当
- 设备容量差异较大
- CRUSH规则设计问题

**解决方案**：
```bash
# 调整权重
ceph osd reweight osd.1 0.8

# 重新平衡
ceph osd reweight-by-utilization 110

# 修改 CRUSH Map
ceph osd getcrushmap -o crushmap
crushtool -d crushmap -o crushmap.txt
# 编辑 crushmap.txt
crushtool -c crushmap.txt -o new_crushmap
ceph osd setcrushmap -i new_crushmap
```

### ❓ 频繁数据迁移

**问题**：集群经常进行不必要的数据迁移

**原因**：

- CRUSH规则过于敏感
- 权重频繁变动
- 故障检测误报

**解决方案**：

- 设置更稳定的权重策略
- 调整故障检测参数
- 使用更合适的选择算法

### ❓ 故障恢复慢

**问题**：OSD故障后恢复时间过长

**原因**：

- 数据副本分布过于集中
- 网络带宽限制
- 故障域设计不当

**解决方案**：

- 优化故障域设计
- 增加网络带宽
- 调整恢复并发度

## 总结

CRUSH 算法是 Ceph 的核心创新，它通过以下特性实现了大规模分布式存储：

### 🎯 核心优势

1. **去中心化**：无需中央索引，任何节点都能计算数据位置
2. **可扩展性**：轻松支持数千台服务器的集群
3. **故障容错**：智能的故障域管理，确保数据安全
4. **负载均衡**：基于权重的智能数据分布
5. **最小迁移**：集群变化时最小化数据移动

### 📈 应用价值

- **企业存储**：满足大规模数据存储需求
- **云服务**：支持多租户、地理分布
- **大数据**：为 Hadoop、Spark 等提供高性能存储
- **容器化**：为 Kubernetes 提供持久化存储

理解 CRUSH 算法有助于更好地设计和优化 Ceph 集群，充分发挥分布式存储的优势。

## 相关文档

- [PG (Placement Group) 详解](06-ceph-placement-group.md)
- [RADOS 核心引擎详解](07-ceph-rados-core.md)
- [Ceph 强一致性机制详解](03-ceph-consistency-mechanism.md)
- [分布式存储基础理论](../01-基础概念/01-distributed-storage-theory.md)