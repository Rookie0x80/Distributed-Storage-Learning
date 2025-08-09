# Ceph PG (Placement Group) 详解

## 什么是 Placement Group？

**PG (Placement Group)**，中文叫"放置组"，是 Ceph 存储系统中的一个核心概念。如果把 Ceph 比作一个大图书馆，那么：

- **对象 (Objects)** = 书籍
- **OSD** = 书架
- **PG** = 书籍分类系统（如文学类、科技类等）

### 🤔 为什么需要 PG？

想象一下没有 PG 的情况：

**问题场景**：假设你有 100 万个对象和 1000 个 OSD

- **直接映射**：每个对象直接对应到具体的 OSD
  - ❌ 需要维护 100 万条映射关系
  - ❌ 任何 OSD 变化都要更新大量映射
  - ❌ 元数据量巨大，内存消耗严重

**PG 解决方案**：引入中间层

- ✅ 100 万个对象 → 4096 个 PG
- ✅ 4096 个 PG → 1000 个 OSD
- ✅ 只需维护相对少量的映射关系

## PG 的核心作用

### 🎯 1. 简化对象到 OSD 的映射

```
对象 → PG → OSD Set

例如：
photo123.jpg → PG 2.5a → [OSD.3, OSD.7, OSD.12]
video456.mp4 → PG 2.5a → [OSD.3, OSD.7, OSD.12]
doc789.pdf   → PG 2.1b → [OSD.1, OSD.5, OSD.9]
```

### 🔄 2. 批量管理对象

**单个对象管理 vs PG 批量管理**：

- **传统方式**：一个个处理对象的复制、恢复、迁移
- **PG 方式**：以 PG 为单位批量处理，效率更高

### ⚖️ 3. 负载均衡

PG 将对象均匀分布到不同的 OSD 上：

```
Pool: mypool (4096 PGs, 3 replicas)
每个 OSD 期望管理的 PG 数量 ≈ (4096 × 3) / 1000 = 12-13 个
```

## PG 的生命周期

### 🚀 PG 创建过程

1. **Pool 创建**：用户创建存储池
   ```bash
   ceph osd pool create mypool 4096 4096
   ```

2. **PG 分配**：系统为每个 PG 分配 PG ID
   ```
   Pool ID: 2
   PG IDs: 2.0, 2.1, 2.2, ..., 2.fff (十六进制)
   ```

3. **OSD 映射**：CRUSH 算法决定每个 PG 存储在哪些 OSD 上
   ```
   PG 2.5a → Primary: OSD.3, Replicas: [OSD.7, OSD.12]
   ```

### 📊 PG 状态详解

PG 在运行过程中会处于不同状态：

#### ✅ 正常状态

- **active+clean**：PG 正常工作，所有副本都可用且数据一致

#### 🔄 恢复状态

- **active+recovering**：PG 正在恢复缺失的对象
- **active+backfilling**：PG 正在向新 OSD 复制数据
- **active+remapped**：PG 临时映射到其他 OSD

#### ⚠️ 异常状态

- **down**：PG 无法提供服务
- **incomplete**：PG 缺少必要的副本无法完成操作
- **stale**：PG 的状态信息过期

### 🔧 PG 状态转换图

```
创建 → activating → active+clean
  ↓         ↓           ↓
down ← → peering ← → active+recovering
  ↓         ↓           ↓
incomplete ← → stale ← → active+backfilling
```

## PG 数量计算

### 📐 计算公式

```
PG 数量 = (目标 PG 总数) / (副本数 + 纠删码块数)
```

### 🎯 最佳实践

**推荐每个 OSD 管理的 PG 数量**：

- **轻负载**：50-100 个 PG/OSD
- **中等负载**：100-200 个 PG/OSD  
- **重负载**：200-300 个 PG/OSD

**计算示例**：

```
集群配置：
- OSD 数量：100
- 副本数：3
- 目标：每个 OSD 管理 150 个 PG

计算过程：
总 PG 数 = 100 × 150 = 15,000
池 PG 数 = 15,000 / 3 = 5,000

实际设置：
建议设置为 2 的幂次：4096 或 8192
```

### ⚡ PG 数量对性能的影响

**PG 过少**：

- ❌ 负载分布不均
- ❌ 单个 PG 过大，恢复时间长
- ❌ 无法充分利用并行性

**PG 过多**：

- ❌ 内存消耗增加
- ❌ CPU 开销增大
- ❌ 网络通信复杂

**合适数量**：

- ✅ 负载均衡
- ✅ 合理的恢复时间
- ✅ 资源利用率高

## PG 映射机制

### 🗺️ 从对象到 PG

**步骤 1：计算对象哈希**
```bash
object_hash = hash("photo123.jpg")
# 结果：0x5a3f2b1c
```

**步骤 2：计算 PG ID**
```bash
pg_mask = (1 << pg_num_bits) - 1  # PG 数量对应的掩码
pg_id = object_hash & pg_mask
# 如果 PG 数量为 4096 (2^12)，mask = 0xfff
# pg_id = 0x5a3f2b1c & 0xfff = 0xb1c
```

**步骤 3：完整 PG 标识**
```bash
full_pg_id = pool_id.pg_id
# 例如：2.b1c
```

### 🎯 从 PG 到 OSD

**使用 CRUSH 算法**：
```bash
osd_set = CRUSH(pg_id, cluster_map, crush_rule)
# 例如：PG 2.b1c → [OSD.3, OSD.7, OSD.12]
```

## PG 分裂 (PG Splitting)

### 🌱 什么是 PG 分裂？

当存储池的 PG 数量需要增加时，现有的 PG 会分裂成多个更小的 PG。

### 🔄 分裂过程

**示例**：将 PG 数量从 1024 增加到 2048

```
分裂前：
PG 2.100 包含对象 [obj1, obj2, obj3, obj4]

分裂后：
PG 2.100 包含对象 [obj1, obj3]  # 哈希值对新掩码 = 0x100
PG 2.500 包含对象 [obj2, obj4]  # 哈希值对新掩码 = 0x500
```

### ⚡ 分裂的影响

**优势**：

- 📈 更好的负载分布
- 🔄 更快的恢复速度
- 📊 更细粒度的管理

**注意事项**：

- 🕐 分裂过程中性能临时下降
- 💾 需要额外的 I/O 进行数据重新分布
- 🧮 内存使用增加

## PG 的一致性保证

### 🔐 Primary-Replica 模型

每个 PG 有一个主 OSD 和多个副本 OSD：

```
PG 2.5a 的副本分布：
- Primary OSD: OSD.3   (负责协调所有读写操作)
- Replica 1: OSD.7     (接收并执行写操作)
- Replica 2: OSD.12    (接收并执行写操作)
```

### 📝 写操作流程

1. **客户端请求**：写请求发送到 Primary OSD
2. **副本写入**：Primary 同时向所有 Replica 发送写请求
3. **确认机制**：等待所有副本确认后才返回成功
4. **一致性保证**：确保所有副本的数据一致

```
Client → Primary OSD.3 → [OSD.7, OSD.12]
  ↑                           ↓
  ← ← ← ← ← ACK ← ← ← ← ← ← ← ← ←
```

### 📖 读操作流程

- **正常情况**：只从 Primary OSD 读取
- **Primary 故障**：自动从可用的 Replica 读取

## PG 故障恢复

### 🚨 故障检测

**OSD 故障检测**：

- **心跳机制**：OSD 之间定期发送心跳
- **超时判断**：超过阈值时间未收到心跳则认为故障
- **故障上报**：向 Monitor 报告故障信息

### 🔄 恢复过程

**1. 重新选举 Primary**

```
故障前：PG 2.5a → Primary: OSD.3, Replicas: [OSD.7, OSD.12]
OSD.3 故障 ❌
故障后：PG 2.5a → Primary: OSD.7, Replicas: [OSD.12]
```

**2. 数据恢复**

```bash
# 创建新副本
PG 2.5a → Primary: OSD.7, Replicas: [OSD.12, OSD.15]
           ↓
        复制数据到 OSD.15
```

**3. 恢复类型**

- **Recovery**：恢复少量缺失的对象
- **Backfill**：完整复制 PG 的所有数据

### ⚡ 恢复优化

**并发控制**：
```bash
# 限制同时恢复的 PG 数量
osd_max_backfills = 2
osd_recovery_max_active = 5
```

**带宽限制**：
```bash
# 限制恢复占用的带宽
osd_recovery_max_single_start = 1
osd_recovery_sleep = 0.1  # 恢复操作间的休眠时间
```

## PG 监控和调优

### 📊 关键监控指标

**1. PG 状态分布**
```bash
ceph pg stat
# 输出：2048 pgs: 2048 active+clean; 1.2 TiB data
```

**2. PG 分布均匀度**
```bash
ceph osd df
# 查看每个 OSD 的 PG 数量分布
```

**3. 恢复进度**
```bash
ceph -w
# 实时监控恢复状态
```

### 🎯 性能调优

**1. PG 数量优化**

```bash
# 查看当前 PG 数量
ceph osd pool get mypool pg_num

# 增加 PG 数量（必须是 2 的幂次）
ceph osd pool set mypool pg_num 8192
ceph osd pool set mypool pgp_num 8192
```

**2. 恢复速度调优**

```bash
# 提高恢复优先级
ceph tell osd.* config set osd_recovery_sleep 0

# 增加恢复并发度
ceph tell osd.* config set osd_max_backfills 4
```

**3. 负载均衡优化**

```bash
# 自动重新平衡
ceph osd reweight-by-utilization 110

# 手动调整权重
ceph osd reweight osd.1 0.9
```

## 常见问题和解决方案

### ❓ PG 长期处于非 clean 状态

**问题现象**：
```bash
ceph pg stat
# 1024 pgs: 800 active+clean, 224 active+recovering
```

**排查步骤**：

1. **检查 OSD 状态**
```bash
ceph osd stat
ceph osd tree
```

2. **查看具体 PG 状态**
```bash
ceph pg dump | grep -v active+clean
```

3. **分析恢复瓶颈**
```bash
ceph pg 2.5a query  # 查看具体 PG 的详细状态
```

**解决方案**：

- 🔧 调整恢复参数
- 🖥️ 修复故障 OSD
- ⚖️ 重新平衡负载

### ❓ PG 分布不均

**问题现象**：某些 OSD 的 PG 数量明显多于其他 OSD

**解决方案**：

1. **检查 CRUSH 权重**
```bash
ceph osd tree
```

2. **调整权重**
```bash
ceph osd reweight osd.1 0.8  # 降低权重
```

3. **重新平衡**
```bash
ceph osd reweight-by-utilization 105
```

### ❓ PG 数量规划错误

**问题**：初始 PG 数量设置过少或过多

**解决方案**：

**增加 PG 数量**：
```bash
# 逐步增加，避免一次增加太多
ceph osd pool set mypool pg_num 2048
# 等待分裂完成后再设置 pgp_num
ceph osd pool set mypool pgp_num 2048
```

**减少 PG 数量**：
```bash
# Ceph 通常不支持减少 PG 数量
# 建议重建存储池或使用新的存储池
```

## 最佳实践建议

### 🎯 设计阶段

1. **合理规划 PG 数量**

   - 预估集群最终规模
   - 按照每个 OSD 100-200 个 PG 计算
   - 选择 2 的幂次作为 PG 数量

2. **考虑故障域**

   - 确保副本分布在不同故障域
   - 合理设置 CRUSH 规则
   - 考虑网络拓扑影响

### 🔧 运维阶段

1. **监控关键指标**

   - PG 状态分布
   - 恢复进度
   - 负载均衡情况

2. **优化恢复性能**

   - 根据业务需求调整恢复参数
   - 避免恢复高峰期影响业务
   - 监控网络和磁盘 I/O

3. **定期检查**

   - 检查 PG 分布均匀度
   - 验证数据一致性
   - 更新 CRUSH 映射

## 总结

PG (Placement Group) 是 Ceph 存储系统的核心抽象，它解决了以下关键问题：

### 🎯 核心价值

1. **简化管理**：将海量对象组织成可管理的单元
2. **提高性能**：实现高效的并行操作和负载均衡
3. **保证可靠性**：提供故障检测和自动恢复机制
4. **支持扩展**：支持集群动态扩展和 PG 分裂

### 📈 实践意义

- **架构设计**：理解 PG 有助于设计高效的存储架构
- **性能调优**：正确配置 PG 参数可以显著提升性能
- **故障处理**：了解 PG 状态有助于快速诊断和解决问题
- **容量规划**：合理的 PG 规划是集群扩展的基础

掌握 PG 的概念和机制，是深入理解和有效运维 Ceph 集群的关键。

## 相关文档

- [Ceph CRUSH 算法深度解析](05-ceph-crush-algorithm.md)
- [RADOS 核心引擎详解](07-ceph-rados-core.md)
- [Ceph 强一致性机制详解](03-ceph-consistency-mechanism.md)
- [分布式存储基础理论](../01-基础概念/01-distributed-storage-theory.md)
