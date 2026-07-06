---
name: new-year-wish
description: 一个美观的 CSS3D 粒子墙效果，用于新年祈福和祝福展示。支持多种布局切换（表格、球体、螺旋、网格）和自动动画效果，带有彩纸飘落动画。可用于创建新年主题的互动页面，展示祝福、头像或其他内容。
---

# 新年祈福技能

一个基于 Three.js 的 CSS3D 粒子墙效果，专门用于新年祈福和祝福展示。

## 功能特性

- **多种布局效果**：支持表格、球体、螺旋、网格四种布局切换
- **自动动画**：20秒自动切换布局，相机自动缩放
- **彩纸飘落**：动态彩纸飘落效果，增加节日氛围
- **异步加载**：模拟头像和名称的异步加载效果
- **响应式设计**：适配不同屏幕尺寸

## 使用方法

### 基本使用

将 `assets/` 目录下的所有文件部署到网页服务器，直接访问 `index.html` 即可。

### 自定义内容

1. **修改标题**：编辑 `index.html` 第 5 行的 `<title>` 标签
2. **替换头像**：修改 `index.html` 第 355 行的图片 URL
3. **修改昵称**：修改 `index.html` 第 351 行的 `name.innerHTML`
4. **调整数量**：修改 `index.html` 第 40 行的 `total` 变量（粒子总数）

### 部署说明

- 可以直接在本地打开 `index.html` 文件查看效果
- 建议部署到静态网页服务器（如 Nginx、Apache 或 GitHub Pages）
- 确保所有依赖文件（Three.js 相关库）都正确加载

## 文件结构

```
new-year-wish/
├── assets/              # 静态资源
│   ├── index.html       # 主页面
│   ├── main.css         # 主样式
│   ├── sahua.css        # 雪花和彩纸样式
│   ├── three.module.js  # Three.js 核心库
│   ├── CSS3DRenderer.js # CSS3D 渲染器
│   ├── OrbitControls.js # 轨道控制器
│   ├── TrackballControls.js # 轨迹球控制器
│   └── tween.module.min.js # 动画库
├── scripts/             # 脚本（可选）
├── references/          # 参考文档（可选）
└── SKILL.md            # 技能说明文档
```

## 浏览器兼容性

- 支持现代浏览器（Chrome、Firefox、Safari、Edge）
- 需要支持 WebGL 和 CSS3 3D 变换
- 建议使用最新版本的浏览器以获得最佳效果
