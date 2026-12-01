# 洪城消费罗盘 · Hongcheng Consumption Compass

[![Live Demo](https://img.shields.io/badge/Demo-%E5%9C%A8%E7%BA%BF%E4%BD%93%E9%AA%8C-2F6BFF?style=flat-square)](https://a872k423.github.io/Hongcheng-Consumer-Compass/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![AMap JSAPI](https://img.shields.io/badge/AMap-JS%20API%202.0-1677ff)](https://lbs.amap.com/)

> 用高德真实 POI 与核验价格，把一座城市的「贵与便宜」画成一张可交互的气泡地图。

![洪城消费罗盘总览](screenshots/overview.png)

## 在线体验

**https://a872k423.github.io/Hongcheng-Consumer-Compass/**

## 问题

同一座南昌，奶茶 3 元与火锅人均 120 元并存，价差可达 40 倍。
学生、新市民、银发群体出门消费前最想知道：「这一片花多少钱、哪里更实惠」——但市面上没有按预算筛选的答案。

## 它做什么

把全市 12.49 万条消费场所记录落到 **500m × 500m 网格**，用 878 家核验门店的真实人均价做锚点，渲染成一张「颜色越浅越平价」的气泡地图，并识别平价供给缺口。

| 指标 | 数值 |
|---|---|
| 消费场所记录 | 124,900 条 |
| 覆盖网格 | 3,977 个（500m） |
| 核验品牌 / 门店 | 9 个 / 938 家 |
| 有真实价格门店 | 878 家（人均 3–120 元） |
| 落格渲染 | 877 家 |
| A 类缺口网格（高需求低供给） | 61 个 |
| B 类零平价盲区 | 319 个 |

## 核心功能

- **价格气泡地图**：颜色越浅越平价，点击网格看价格档分布
- **预算滑块**：按「每月生活费」实时筛出吃得起的片区
- **缺口热区**：红色呼吸灯标注「餐饮密集却买不到平价」的社区网格，可直接下发街道核查
- **商圈分析卡**：八一广场 / 红谷滩万达 / 南昌万象城，对比消费记录、供给强度与餐饮结构
- **推荐结论**：需求体量 × 供给强度，输出新店选址建议

## 技术栈

- 单文件 HTML（无构建、无后端、零依赖安装）
- 高德地图 JS API 2.0 + Loca 数据可视化
- 数据以常量数组内嵌，打开即用

## 数据口径与局限

- **记录数口径**，未逐条主体归并（同一门店多 POI 会重复计数）
- 坐标系 **GCJ-02**；时效 **T-2**（滞后两期）
- 价格档位为「锚点校准 + 档位外推」，**推断值不冒充真值**
- 供给强度 = 餐饮门店数 / 每百家餐饮记录
- 商圈按网格中心距 1km 近似归集
- 结论仅用于学习与作品展示，不代表官方统计

## 本地运行

高德 JS API 的 Key 按域名校验，**双击打开（file://）一定失败**（没有 Referer）。

```bash
cd D:/
python -m http.server 8000
```

然后访问 http://127.0.0.1:8000/ ，并把 `127.0.0.1` 加入高德 Key 的域名白名单。

## 目录结构

```
.
├── index.html              # 全部逻辑与数据（单文件）
├── screenshots/            # 运行截图
├── docs/methodology.md     # 数据口径与分析方法
├── LICENSE                 # MIT
└── README.md
```

## 方法论

数据来源、指标定义、可复现步骤见 [docs/methodology.md](docs/methodology.md)。

## License

[MIT](LICENSE) © 2026 金扬帆
