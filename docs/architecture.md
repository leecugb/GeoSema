# 核心框架与缺陷定位

## 1. 确定性主链

```text
MapGIS WT/WL/WP + SLIB
  → mapgis2shp L0、原生图形参数与忠实渲染
  → 原生视觉/属性/空间关系解析
  → 自支持标定与专家规则核验
  → 不可变 DecisionRecord / DecisionStore
  → 图幅 codebook（codes + decision_products）
  → GeoSciML GML + Lite
  → verify / source quality / epoch / render
```

转换阶段不得重新标定。它只消费 codebook 的 `decision_products` 和受控码级产品。渲染和镜像核验也不能
另建语义通道。

## 2. 组件职责

| 组件 | 职责 | 不得承担 |
|---|---|---|
| mapgis2shp | 原生二进制、五类图形库、图形参数、原生渲染 | 地质类型最终判定 |
| calibrate.graphics / visual_semantics | 线形、子图和视觉形态解析 | 以码频替代几何 |
| calibrate.gzbd / gzeeb / auxchain / lineaux | 段级接触与断层证据、组合和自支持核验 | 未决回填、删除反证 |
| decisions.py | 不可变逐要素 DecisionRecord 和证据哈希 | 转换时重新判读 |
| codebook.py | 已决子集 MLE、逐要素产品、条件继承、回退分账 | 把继承写回直接记录或 MLE |
| convert | GML/Lite 装配和受控词映射 | 用 L1 旧标签否决 codebook |
| verify / quality / epoch | 结构验收、源质量候选与 confirmed 分账、哈希绑定 | 把工程通过称为地质准确率 |
| render | GeoSciML 语义渲染和镜像核验 | 为像素相似抹除矛盾 |

## 3. 权限顺序

1. 显式逐要素人工裁定按既定权威处理，证据引用必须可追溯。
2. 原生视觉和合格直接证据形成段级 DecisionRecord；名称、码级先验和其他证据用于核验、补充或登记冲突。
3. 只有 resolved、语义非空、有 evidence_refs、无开放 review/conflict 且来源合格的记录进入 MLE。
4. 缺失或未决段可在转换产品中继承唯一合格 codebook 语义；继承保留 product_basis、样本数、冲突和 decision_hash。
5. 继承结果不回填 DecisionRecord，不进入 MLE，不冒充本段直接证据已决。

## 4. 缺陷定位矩阵

| 症状 | 优先检查 |
|---|---|
| 原生线形显示错误 | mapgis2shp SLIB 载荷、offset索引、真实周期、变体选择、截断和渲染分支 |
| 线形正确但 `graphic_status=not_evaluated` | 图幅 visual_semantics 配置、SLIB 路径、库哈希和视觉通道开关 |
| 视觉已 resolved 但直接语义为空 | 通用未决分支是否抢先、宿主资格、专属线形硬门槛、自支持拦截 |
| 直接记录正确但 GML 不同 | codebook `decision_products`、产品依据、继承资格、映射和转换快照 |
| 段级方向与码级方向冲突 | 是否存在方向自由的父类裁定；禁止用 MLE 多数方向覆盖段级证据 |
| 检测到 tension 但冲突清单缺失 | 标定阶段是否跳过“分歧未裁定/先验建议”记录；检查源质量账 |
| 渲染与语义不一致 | 样式生成、方向抑制、镜像过滤和渲染分支，不修改原生线形掩盖问题 |
| 双根结果不同 | 环境根、旧产物回退、时间戳、字典/集合顺序、缓存和进程内全局配置 |

## 5. 评价边界

- operational：resolved 覆盖率、回退数量、人工介入率、产品计数、性能。
- engineering：结构验收、原生哈希、双根重放、GML/Lite、渲染、回归。
- independent geological evaluation：冻结规则的独立图幅、独立金标准、同案例比较器。

三类结果不得混称。开发可见图幅的修复和重放只能支持前两类。
