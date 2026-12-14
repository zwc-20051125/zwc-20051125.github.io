# 曾文超 · 城乡规划作品集

在线入口：[https://zwc-20051125.github.io/](https://zwc-20051125.github.io/)

一份静态托管的作品集索引，把分散在不同平台的页面收到同一个域名下。纯 HTML / CSS / JS，无构建步骤，无后端依赖。

## 目录结构

```
.
├── index.html              入口页（作品索引，7 条入口）
└── sites/
    ├── portfolio/          城乡规划作品集 · 主站（21 MB，含 90 张图纸与照片）
    ├── portfolio-video/    作品集介绍视频（含 2 分 02 秒 MP4）
    ├── beigang-foraging/   北港岛 · 滩涂赶海（乡村旅游展示页）
    └── gaoshan-sandbox/    高山村 · 实景三维沙盘（Three.js 实时渲染）
```

## 各站点说明

| 入口 | 内容 | 实现要点 |
| --- | --- | --- |
| `sites/portfolio/` | 关于 / 简历 / 作品 / AI 实验 / 联系方式 | 原生 HTML + CSS，深色体系，锚点导航 |
| `sites/portfolio-video/` | 2 分钟介绍视频 + 回链作品集 | `<video>` 本地 MP4，poster 首帧 |
| `sites/beigang-foraging/` | 海口美兰 · 北港岛赶海体验页 | 纯 CSS 渐变与视差，无外部图片依赖 |
| `sites/gaoshan-sandbox/` | 海口桂林洋 · 高山村地形沙盘 | Three.js，卫星影像 + DEM 地形重建，986 栋村落建筑 + 129 栋度假区建筑体块 |

## 设计规范

主站与入口页共用同一套设计令牌，保证视觉同源：

```
底色  #0a0f14     正文  #e4edf5     次要  #9db0c2
冰蓝  #6fd3ff     深冰  #2f9ad1     琥珀  #e8b25a
衬线  Source Han Serif SC / Songti SC
等宽  ui-monospace / Consolas
```

## 维护

```bash
git clone https://github.com/zwc-20051125/zwc-20051125.github.io.git
cd zwc-20051125.github.io
# 修改后
git add -A && git commit -m "update: 说明改动" && git push
```

GitHub Pages 从 `main` 分支根目录发布，推送后约 1 分钟生效。`.nojekyll` 已就位，避免 Jekyll 处理静态资源。

## 关于外链

下列页面寄存于第三方平台，不在本仓库内，点击后离开本站：

- 高山村三维场景 — 腾讯混元 3D 分享页
- 三维模型 — Explorer Global 模型预览
- 用 WorkBuddy 搭建个人作品集网站 — 过程记录

---

中国 · 海南 海口
