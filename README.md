# 🧧 New Year Wish Wall

<p align="center">
  <img src="preview.png" alt="Preview" width="800">
</p>

<p align="center">
  <strong>A stunning CSS3D particle wall for New Year blessings and celebrations</strong>
</p>

<p align="center">
  <a href="README_CN.md">中文文档</a> · <a href="https://waytoagi.feishu.cn/wiki/TO1bwpDa4iHhqRktkREceXipnJs">📖 Tutorial Article / 教程文章</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat&logo=three.js&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
</p>

---

## ✨ Features

- **Multiple Layouts** — Table, Sphere, Helix, Grid with seamless animated transitions
- **Auto Animation** — Layout switches every 20s with smooth camera zoom
- **Confetti Effect** — Dynamic confetti particles for a festive atmosphere
- **Image Click to Zoom** — Click any avatar to view in a fullscreen modal
- **Fortune Drawing** — SVG-based fortune slip with random results
- **Wish Wall** — Users can submit blessings with custom images
- **Marquee** — Scrolling blessing text across the top
- **Responsive** — Adapts to different screen sizes

## 🚀 Quick Start

### 1. Clone

```bash
git clone https://github.com/your-username/new-year-wish.git
cd new-year-wish
```

### 2. Open

Simply open `assets/index.html` in your browser:

```
assets/index.html
```

### 3. Deploy

Deploy the `assets/` directory to any static hosting service:

```bash
# GitHub Pages — push to gh-pages branch
# Netlify / Vercel — set build output directory to "assets"
```

## 🎮 Usage

### Layout Switching

Click the buttons at the bottom (hidden by default) to switch layouts:

- **TABLE** — Grid table layout
- **SPHERE** — 3D sphere formation
- **HELIX** — Spiral helix formation
- **GRID** — 3D stacked grid

### Fortune Drawing

Click **"马踏祥云求签"** to draw a fortune slip. Click **"再求一签"** to draw again.

### Submit a Wish

Click **"祝福上墙"**, enter your blessing text, optionally upload an image, and submit.

## 🛠️ Customization

### Change Title

Edit the `<title>` tag in `index.html`:

```html
<title>新年祈福-红包墙🎉🎉🎉</title>
```

### Adjust Particle Count

Modify the `total` variable in `index.html`:

```js
const total = 100; // Change this number
```

### Replace Avatars

Replace images in `assets/pic/` or update the `imageList` array:

```js
const imageList = [];
for (let i = 1; i <= 16; i++) {
    imageList.push(`pic/00${i.toString().padStart(2, '0')}.jpg`);
}
```

### Customize Fortunes

Edit the `fortunes` array in `index.html`:

```js
const fortunes = [
    {
        title: 'Career',
        content: 'Your fortune text here...',
        level: '上上签'
    },
    // Add more...
];
```

### Confetti Quantity

```js
const confetti_num = 100; // Keep ≤ 100 for performance
```

## 📁 Project Structure

```
new-year-wish/
├── assets/
│   ├── index.html            # Main page
│   ├── main.css              # Main styles
│   ├── sahua.css             # Confetti styles
│   ├── three.module.js       # Three.js core
│   ├── CSS3DRenderer.js      # CSS3D renderer
│   ├── OrbitControls.js      # Orbit controls
│   ├── TrackballControls.js  # Trackball controls
│   ├── tween.module.min.js   # Animation library
│   ├── fortune.svg           # Fortune slip SVG
│   ├── pic/                  # Avatar images (0001.jpg – 0016.jpg)
│   └── bg/                   # Background images
├── scripts/                  # Utility scripts
├── references/               # Reference docs
├── SKILL.md                  # Skill description
├── README.md                 # English documentation (this file)
└── README_CN.md              # 中文文档
```

## 📸 Screenshots

<p align="center">
  <img src="sphere-layout.png" alt="Sphere Layout" width="400">
  <img src="grid-layout.png" alt="Grid Layout" width="400">
</p>
<p align="center">
  <img src="fortune-modal-screenshot.png" alt="Fortune Modal" width="400">
  <img src="fortune-modal-screenshot-2.png" alt="Fortune Modal 2" width="400">
</p>

## 🌐 Browser Compatibility

| Browser | Support |
|---|---|
| Chrome 80+ | ✅ Full |
| Firefox 75+ | ✅ Full |
| Safari 13+ | ✅ Full |
| Edge 80+ | ✅ Full |

> Requires WebGL and CSS3 3D Transform support.

## 📦 Dependencies

| Library | Description |
|---|---|
| [Three.js](https://threejs.org/) | 3D rendering engine |
| [Tween.js](https://github.com/tweenjs/tween.js) | Animation tweening |
| [CSS3DRenderer](https://threejs.org/) | CSS3D rendering |
| [OrbitControls](https://threejs.org/) | Camera orbit control |
| [TrackballControls](https://threejs.org/) | Trackball control |

All dependencies are bundled in `assets/` — no npm install required.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
  🧧 Happy Chinese New Year! 🧧
</p>
