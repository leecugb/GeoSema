# GeoSema

**为依赖专家视觉判读的 MapGIS 类地质数据解析，提供可审计的视觉语义支持。**

GeoSema 是一个独立项目，面向原生编码、图形、注记与空间关系可能不完整或互相冲突的地质数据。项目将规范、线形、子图、颜色、花纹、注记、空间关系及人工裁定组织为可追溯的视觉语义证据，支持数据解析、专家复核、冲突发现与质量核验。

GeoSciML 转换是下游受控输出，不是 GeoSema 的唯一目的。

## 项目定位

GeoSema 关注的核心不是简单地更换文件格式，而是回答：

- 图面上的线形、子图、颜色、花纹和注记分别表达了什么？
- 属性编码是否与视觉形态、空间关系或相邻对象一致？
- 一个语义结论来自直接观测、规范、原生图幅、算法候选还是人工裁定？
- 未决、冲突、反证和继承是否被如实保留？
- 结果能否被专家复核、复算和追溯？

详细范围见 [视觉语义支持范围](docs/visual-semantic-scope.md)。

## 独立项目与组件

GeoSema 不是其他组件的别名或包装品牌。

| 项目／组件 | 职责 | 仓库 |
|---|---|---|
| **GeoSema** | 独立项目；视觉语义资产、规范学习、证据组织与专家复核 | 本仓库 |
| **GeoSema Atlas** | 规范图例、岩性名称—符号、用户裁定SVG和验收资产 | 本仓库 `atlas/` |
| **mapgis2shp** | MapGIS 原生矢量、WT/WL/WP、SLIB图形库和忠实渲染 | [leecugb/mapgis2shp](https://github.com/leecugb/mapgis2shp) |
| **geosciml4china** | 以 codebook 为唯一纽带执行 GeoSciML 受控转换与验证 | [leecugb/geosciml4china](https://github.com/leecugb/geosciml4china) |

各组件可以独立开发。组件的候选或样式产品不得绕过 GeoSema 的证据边界，也不得建立平行语义通道。

## Atlas 快速入口

以下页面可直接离线打开，无需安装依赖：

- **[Atlas资源索引](atlas/README.md)**
- **[岩性名称与符号映射](atlas/lithology-symbol-mapping/index.html)**：74条映射、5个类别、6组跨类重复符号；附原页PNG、文字层、JSON和CSV。
- **[用户裁定语义SVG](atlas/user-ruled-semantic-svg/index.html)**：25项已确认映射＋1项待确认候选，26个独立SVG。

预览：

- [岩性名称与符号映射预览](atlas/lithology-symbol-mapping/preview.png)
- [用户裁定语义SVG预览](atlas/user-ruled-semantic-svg/preview.png)

## 技术架构

```text
MapGIS 类原生数据 / 规范 / 专家判读
  → 原生视觉、属性、注记与空间关系解析
  → 视觉语义证据与冲突分账
  → 规范、SLIB、真实用法和裁定交叉核验
  → 可复核的视觉语义产品
  → 可选：由 geosciml4china 受控转换为 GeoSciML
```

原生 MapGIS／SLIB 解析由 mapgis2shp 负责；GeoSciML 转换由 geosciml4china 负责。GeoSema 不把几何相似、像素保真或工程通过冒充独立地质准确率。

详见[架构与责任边界](docs/architecture.md)。

## 证据原则

1. 原生编码、图形、注记、空间关系和反证均须保留，不为获得终态而静默删除。
2. 原生观测、算法候选、规范参考、图幅用法和人工裁定分账保存。
3. candidate、pending、confirmed 与继承产品不得混用。
4. 跨类别重复符号不自动合并为同一地质语义。
5. 定制SVG必须明确标注，不冒充SLIB原生等价。
6. 只有符合门槛的证据才能晋级；草稿与待确认项保留原状态。
7. 工程通过、哈希一致和像素保真不是独立地质准确率。

## 当前资源验收

| 资源 | 浏览器检查 | 静态检查 | 边界 |
|---|---:|---:|---|
| 岩性名称—符号映射 | 11项通过 | 12项通过 | 资料标注据GB 958—89，未独立核验标准原文 |
| 用户裁定语义SVG | 5项通过 | 7项通过 | 25项已确认＋1项待确认，未晋级生产语义 |

[Atlas文件哈希清单](atlas/resource_manifest.json) 保存当前资源的SHA-256。

## 仓库范围

本仓库保存 GeoSema 的独立项目说明、公开文档和经筛选的Atlas资源。以下内容不进入公开仓库：

- 原生MapGIS图幅、WT/WL/WP及原生SLIB副本；
- 私有工作区、会话记录和本地凭据；
- 微信目录、本地绝对路径和其他私人目录信息；
- 未明确授权公开的原PDF、专家工作簿或私有裁定资料。

组件源码和各自测试保留在对应组件仓库。GeoSema 的公开资源不得被解释为对用户原生数据进行了公开分发。

## 许可

见 [LICENSE](LICENSE)。第三方组件、规范资料和用户数据仍遵循各自许可与授权边界。
