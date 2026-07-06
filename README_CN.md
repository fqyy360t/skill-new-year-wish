# 🧧 新年祈福墙

<p align="center">
  <img src="preview.png" alt="预览" width="800">
</p>

<p align="center">
  <strong>基于 Three.js 的 CSS3D 粒子祈福墙，支持多种布局与互动功能</strong>
</p>

<p align="center">
  <a href="README.md">English Documentation</a> · <a href="https://waytoagi.feishu.cn/wiki/TO1bwpDa4iHhqRktkREceXipnJs">📖 配套教程文章</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat&logo=three.js&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
</p>

---

## ✨ 功能特性

- **多种布局** — 表格、球体、螺旋、网格四种布局无缝切换
- **自动动画** — 每 20 秒自动切换布局，伴随相机缩放效果
- **彩纸飘落** — 动态彩纸飘落，营造节日氛围
- **图片点击放大** — 点击任意头像可弹窗放大查看
- **抽签求运势** — 基于 SVG 的抽签功能，随机签文展示
- **祝福上墙** — 用户可提交祝福语并上传自定义图片
- **跑马灯** — 顶部滚动祝福语展示
- **响应式设计** — 适配不同屏幕尺寸

## 🚀 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/your-username/new-year-wish.git
cd new-year-wish
```

### 2. 打开页面

直接在浏览器中打开 `assets/index.html` 即可：

```
assets/index.html
```

### 3. 部署

将 `assets/` 目录部署到任意静态托管服务：

```bash
# GitHub Pages — 推送到 gh-pages 分支即可
# Netlify / Vercel — 将构建输出目录设为 "assets"
```

## 🎮 使用说明

### 布局切换

点击底部按钮（默认隐藏）切换布局：

- **TABLE** — 表格布局
- **SPHERE** — 球体布局
- **HELIX** — 螺旋布局
- **GRID** — 网格布局

### 抽签功能

点击 **「马踏祥云求签」** 求签，点击 **「再求一签」** 重新抽签。

### 祝福上墙

点击 **「祝福上墙」**，输入祝福语，可选择上传图片，提交即可。

## 🛠️ 自定义

### 修改标题

编辑 `index.html` 中的 `<title>` 标签：

```html
<title>新年祈福-红包墙🎉🎉🎉</title>
```

### 调整粒子数量

修改 `index.html` 中的 `total` 变量：

```js
const total = 100; // 修改此数值
```

### 替换头像

替换 `assets/pic/` 目录下的图片，或修改 `imageList` 数组：

```js
const imageList = [];
for (let i = 1; i <= 16; i++) {
    imageList.push(`pic/00${i.toString().padStart(2, '0')}.jpg`);
}
```

### 自定义签文

编辑 `index.html` 中的 `fortunes` 数组：

```js
const fortunes = [
    {
        title: '事业运势',
        content: '在此输入签文内容...',
        level: '上上签'  // 上上签 / 上签 / 中上签
    },
    // 添加更多...
];
```

### 彩纸数量

```js
const confetti_num = 100; // 建议不超过 100 以保证性能
```

## 📁 项目结构

```
new-year-wish/
├── assets/
│   ├── index.html            # 主页面
│   ├── main.css              # 主样式
│   ├── sahua.css             # 彩纸样式
│   ├── three.module.js       # Three.js 核心库
│   ├── CSS3DRenderer.js      # CSS3D 渲染器
│   ├── OrbitControls.js      # 轨道控制器
│   ├── TrackballControls.js  # 轨迹球控制器
│   ├── tween.module.min.js   # 动画库
│   ├── fortune.svg           # 签文 SVG
│   ├── pic/                  # 头像图片（0001.jpg – 0016.jpg）
│   └── bg/                   # 背景图片
├── scripts/                  # 工具脚本
├── references/               # 参考文档
├── SKILL.md                  # 技能说明
├── README.md                 # English Documentation
└── README_CN.md              # 中文文档（本文件）
```

## 📸 截图

<p align="center">
  <img src="sphere-layout.png" alt="球体布局" width="400">
  <img src="grid-layout.png" alt="网格布局" width="400">
</p>
<p align="center">
  <img src="fortune-modal-screenshot.png" alt="抽签弹窗" width="400">
  <img src="fortune-modal-screenshot-2.png" alt="抽签弹窗 2" width="400">
</p>

## 🌐 浏览器兼容性

| 浏览器 | 支持情况 |
|---|---|
| Chrome 80+ | ✅ 完全支持 |
| Firefox 75+ | ✅ 完全支持 |
| Safari 13+ | ✅ 完全支持 |
| Edge 80+ | ✅ 完全支持 |

> 需要浏览器支持 WebGL 和 CSS3 3D 变换。

## 📦 依赖

| 库 | 说明 |
|---|---|
| [Three.js](https://threejs.org/) | 3D 渲染引擎 |
| [Tween.js](https://github.com/tweenjs/tween.js) | 补间动画 |
| [CSS3DRenderer](https://threejs.org/) | CSS3D 渲染 |
| [OrbitControls](https://threejs.org/) | 相机轨道控制 |
| [TrackballControls](https://threejs.org/) | 轨迹球控制 |

所有依赖已内置在 `assets/` 目录中，无需安装。

## 📄 许可证

本项目基于 [MIT 许可证](LICENSE) 开源。

---

<p align="center">
  🧧 新年快乐！🧧
</p>
