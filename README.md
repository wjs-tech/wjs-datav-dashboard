# wjs-echarts-cookbook

> 多年数据可视化积累 · ECharts 配置菜谱与实战笔记

[![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![ECharts](https://img.shields.io/badge/ECharts-5.5.1-AA344D?logo=apacheecharts&logoColor=white)](https://echarts.apache.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES5+-F7DF1E?logo=javascript&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Maintenance](https://img.shields.io/badge/Maintained-2018--2026-blue.svg)](https://github.com/wjs-tech/wjs-echarts-cookbook)

将多年数据可视化大屏开发积累的 ECharts 配置经验进行开源沉淀，包含**可复用的图表配置模板**、**两套主题方案**、**大屏/移动端布局骨架**、**实战技巧笔记**四大模块，从基础图表到进阶交互，覆盖 ECharts 开发的常见场景。

[📖 在线展示 & 配置速查](https://wjs-tech.github.io/wjs-echarts-cookbook/)

---

## ✨ 特性

- **四大模块** - 图表模板 + 主题方案 + 布局骨架 + 技巧笔记，覆盖 ECharts 开发全场景
- **配置可复用** - 每个图表都是独立 HTML，复制 option 即可直接用于项目
- **双主题方案** - 深蓝科技风（大屏专用）+ 明亮商务风（后台/报表），一套配色覆盖全图表
- **布局骨架** - 大屏三栏布局 + 移动端响应式布局，快速起步
- **实战笔记** - 7 篇踩坑沉淀，从响应式适配到封装思路，含真实问题与解决方案
- **详细注释** - 每个配置项都有"为什么这样配"的说明，而非堆砌参数
- **纯原生实现** - 不依赖任何框架，HTML + CSS + JS + ECharts CDN，开箱即用

---

## 📦 四大模块

### 📊 图表配置模板（charts/）

可复用的图表配置模板，每个文件含完整 option + 代码面板 + 配置说明。

| 序号 | 图表类型 | 文件 | 说明 |
|------|----------|------|------|
| 1 | 基础折线图 | [charts/line/basic-line.html](charts/line/basic-line.html) | 坐标轴、提示框、数据标签入门 |
| 2 | 平滑面积图 | [charts/line/smooth-area.html](charts/line/smooth-area.html) | 平滑曲线 + 渐变面积 + 光晕 |
| 3 | 多线对比图 | [charts/line/multi-line.html](charts/line/multi-line.html) | 同期双线对比，实线 vs 虚线 |
| 4 | 堆叠面积图 | [charts/line/stacked-area.html](charts/line/stacked-area.html) | 多终端访问量堆叠趋势 |
| 5 | 基础柱状图 | [charts/bar/basic-bar.html](charts/bar/basic-bar.html) | 圆角柱子 + 顶部数据标签 |
| 6 | 渐变柱状图 | [charts/bar/gradient-bar.html](charts/bar/gradient-bar.html) | 垂直渐变 + 多色方案 |
| 7 | 横向排行榜 | [charts/bar/horizontal-bar.html](charts/bar/horizontal-bar.html) | 排行榜/TOP N 专用 |
| 8 | 堆叠柱状图 | [charts/bar/stacked-bar.html](charts/bar/stacked-bar.html) | 各渠道季度销售堆叠对比 |
| 9 | 基础饼图 | [charts/pie/basic-pie.html](charts/pie/basic-pie.html) | 图例 + 引导标签 + 百分比 |
| 10 | 环形图 | [charts/pie/donut.html](charts/pie/donut.html) | 悬停高亮 + 间隔边框 |
| 11 | 南丁格尔玫瑰图 | [charts/pie/rose.html](charts/pie/rose.html) | 半径模式，视觉冲击力强 |
| 12 | 仪表盘 | [charts/gauge/basic-gauge.html](charts/gauge/basic-gauge.html) | 多色区间 + 指针 + KPI 场景 |
| 13 | 基础雷达图 | [charts/radar/basic-radar.html](charts/radar/basic-radar.html) | 多维指标 + 双系列对比 |
| 14 | 多维雷达对比 | [charts/radar/multi-radar.html](charts/radar/multi-radar.html) | 3 团队 × 6 维度能力评估 |
| 15 | 散点图 | [charts/scatter/basic-scatter.html](charts/scatter/basic-scatter.html) | 用户行为分布 + markLine |
| 16 | 漏斗图 | [charts/funnel/basic-funnel.html](charts/funnel/basic-funnel.html) | 电商转化漏斗分析 |
| 17 | 词云图 | [charts/wordcloud/basic-wordcloud.html](charts/wordcloud/basic-wordcloud.html) | 热门搜索关键词分布 |
| 18 | 中国地图热力 | [charts/map/china-map.html](charts/map/china-map.html) | 全国销售分布 + visualMap |

### 🎨 主题方案（themes/）

两套从实际项目提炼的 ECharts 主题，一套配色覆盖全图表类型。

| 主题 | 文件 | 适用场景 | 配色方案 |
|------|------|----------|----------|
| 深蓝科技风 | [themes/dark-tech.html](themes/dark-tech.html) | 数据大屏、监控中心、指挥调度 | 霓虹青紫绿橙粉黄 |
| 明亮商务风 | [themes/light-business.html](themes/light-business.html) | SaaS 后台、CRM、ERP、运营报表 | Ant Design 色板 |

### 🏗️ 布局骨架（layouts/）

可复用的大屏/移动端布局模板，含 KPI 卡片 + 图表组合。

| 布局 | 文件 | 说明 |
|------|------|------|
| 大屏三栏布局 | [layouts/dashboard-layout.html](layouts/dashboard-layout.html) | 标题栏 + KPI 卡片行 + 三栏 5 图表 |
| 移动端响应式 | [layouts/mobile-layout.html](layouts/mobile-layout.html) | Mobile First + 媒体查询断点 |

### 📝 技巧笔记（tricks/）

实战踩坑沉淀，每篇含真实问题、解决方案、最佳实践。

| 序号 | 笔记 | 文件 | 核心内容 |
|------|------|------|----------|
| 1 | 响应式适配 | [tricks/resize.html](tricks/resize.html) | scale 缩放、resize、rem 适配 |
| 2 | 性能优化 | [tricks/performance.html](tricks/performance.html) | 降采样、增量渲染、动画控制 |
| 3 | 标签防遮挡 | [tricks/label.html](tricks/label.html) | 饼图避让、柱状截断、轴标签旋转 |
| 4 | 交互技巧 | [tricks/interaction.html](tricks/interaction.html) | tooltip、emphasis、dataZoom、联动 |
| 5 | 配色指南 | [tricks/color.html](tricks/color.html) | 双主题配色、渐变、色盲友好 |
| 6 | 封装思路 | [tricks/encapsulation.html](tricks/encapsulation.html) | 主题/组件/业务图表分层封装 |
| 7 | 踩坑汇总 | [tricks/pitfalls.html](tricks/pitfalls.html) | 12 个高频坑与解决方案 |

---

## 📂 目录结构

```
wjs-echarts-cookbook/
├── index.html                  # 导航首页
├── charts/                     # 图表配置模板
│   ├── line/                   # 折线图（4 个）
│   │   ├── basic-line.html
│   │   ├── smooth-area.html
│   │   ├── multi-line.html
│   │   └── stacked-area.html
│   ├── bar/                    # 柱状图（4 个）
│   │   ├── basic-bar.html
│   │   ├── gradient-bar.html
│   │   ├── horizontal-bar.html
│   │   └── stacked-bar.html
│   ├── pie/                    # 饼图（3 个）
│   │   ├── basic-pie.html
│   │   ├── donut.html
│   │   └── rose.html
│   ├── gauge/                  # 仪表盘（1 个）
│   │   └── basic-gauge.html
│   ├── radar/                  # 雷达图（2 个）
│   │   ├── basic-radar.html
│   │   └── multi-radar.html
│   ├── scatter/                # 散点图（1 个）
│   │   └── basic-scatter.html
│   ├── funnel/                 # 漏斗图（1 个）
│   │   └── basic-funnel.html
│   ├── wordcloud/              # 词云图（1 个）
│   │   └── basic-wordcloud.html
│   └── map/                    # 地图（1 个）
│       └── china-map.html
├── themes/                     # 主题方案
│   ├── dark-tech.html          # 深蓝科技风（大屏）
│   └── light-business.html     # 明亮商务风（后台）
├── layouts/                    # 布局骨架
│   ├── dashboard-layout.html   # 大屏三栏布局
│   └── mobile-layout.html      # 移动端响应式
├── tricks/                     # 技巧笔记（7 篇）
│   ├── resize.html
│   ├── performance.html
│   ├── label.html
│   ├── interaction.html
│   ├── color.html
│   ├── encapsulation.html
│   └── pitfalls.html
├── LICENSE                     # MIT 开源协议
└── README.md                   # 项目说明
```

---

## 🚀 快速开始

### 在线预览

直接访问 [GitHub Pages](https://wjs-tech.github.io/wjs-echarts-cookbook/) 查看所有图表效果。

### 本地运行

纯静态站点，无需安装依赖，直接用浏览器打开 `index.html` 即可。

或启动本地服务器（推荐 Node.js 方案）：

```bash
# Node.js（推荐）
npx http-server -p 8080
# 或
npx serve -l 8080
```

### 复用配置

每个图表页面都含"查看配置"按钮，点击展开完整 option 代码，直接复制到你的项目中：

```javascript
// 1. 引入 ECharts
<script src="https://cdn.jsdelivr.net/npm/echarts@5.5.1/dist/echarts.min.js"></script>

// 2. 复制 cookbook 中的 option
var option = {
  tooltip: { trigger: 'axis' },
  xAxis: { type: 'category', data: ['1月','2月','3月'] },
  yAxis: { type: 'value' },
  series: [{ type: 'line', smooth: true, data: [100, 200, 150] }]
};

// 3. 初始化图表
var chart = echarts.init(document.getElementById('chart'));
chart.setOption(option);
```

---

## 🎨 配色方案

### 深蓝科技风（大屏专用）

| 颜色 | 色值 | 用途 |
|------|------|------|
| 霓虹青 | #00d4ff | 主色 |
| 科技紫 | #b46cff | 辅色 |
| 荧光绿 | #00ff9d | 成功/正向 |
| 警示橙 | #ff9500 | 警告/高亮 |
| 数据粉 | #ff5e9c | 区分色 |
| 高亮黄 | #ffd93d | 强调 |

### 明亮商务风（后台/报表）

| 颜色 | 色值 | 用途 |
|------|------|------|
| 主蓝 | #1890ff | 主色（Ant Design Blue） |
| 成功绿 | #52c41a | 正向数据 |
| 警告黄 | #faad14 | 警告 |
| 危险红 | #f5222d | 负向/危险 |
| 紫色 | #722ed1 | 区分色 |
| 青色 | #13c2c2 | 辅助色 |

---

## 🛠️ 技术栈

- HTML5 / CSS3 / 原生 JavaScript（ES5 兼容）
- ECharts 5.5.1（CDN 引入）
- echarts-wordcloud 2.1.0（词云扩展）
- 无构建工具，纯静态站点

---

## 📄 License

[MIT](LICENSE) © wjs 2018-2026
