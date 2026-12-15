<div align="center">

# ovov's homepage

**一个轻量、现代、支持 3D 交互动效的个人主页 / Personal Web**

[![Live Demo](https://img.shields.io/badge/Demo-Online-1497FC?style=flat-square&logo=githubpages&logoColor=white)](https://ovovco.github.io/homepage/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)]()
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)]()
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)]()

[在线预览](https://ovovco.github.io/homepage/) · [功能特性](#-特性) · [快速开始](#-快速开始) · [部署指南](#-部署)

</div>

---

## 📖 简介

`ovov's homepage` 是我的个人网页项目，用于展示个人简介、技术栈、精选项目与联系方式。页面采用极简深色科技风设计，结合 3D WebGL 交互视觉效果，兼顾美观与加载性能，支持纯静态部署。

## ✨ 特性

- **交互式视觉体验**：集成 3D 动态光环与粒子效果，支持鼠标拖拽旋转、缩放与键盘移动交互。
- **轻量零依赖构建**：基于原生前端技术栈，无需复杂打包配置，开箱即用。
- **响应式布局**：自适应桌面端与移动端屏幕尺寸。
- **易于定制**：结构清晰，可快速替换个人头像、项目卡片、社交链接与配色主题。

## 🖼️ 页面预览

> 上传你的实际页面截图到 `assets/preview.png` 即可自动显示。

![Homepage Preview](./assets/preview.png)

## 🛠️ 技术栈

- **前端基础**：HTML5 / CSS3 / JavaScript (ES6+)
- **图形与动效**：Three.js / WebGL / SVG
- **部署托管**：GitHub Pages / Vercel / Cloudflare Pages

## 🚀 快速开始

### 1. 克隆仓库

```bash
git clone [https://github.com/ovovco/homepage.git](https://github.com/ovovco/homepage.git)
cd homepage
```

### 2. 本地运行

直接双击打开 `index.html`，或使用任意本地静态服务器启动（推荐）：

```bash
# 使用 Python
python3 -m http.server 8080

# 或使用 Node.js
npx serve .
```

打开浏览器访问 `http://localhost:8080` 即可预览。

## 📂 项目结构

```text
homepage/
├── index.html          # 主页面入口
├── css/
│   └── style.css       # 样式文件
├── js/
│   └── index.js        # 交互与动画逻辑
├── assets/
│   └── preview.png     # 页面预览图与静态资源
└── README.md           # 项目说明文档
```

## 🌐 部署

本项目为纯静态站点，推荐以下任一方式免费部署：

- **GitHub Pages**：进入仓库 `Settings` → `Pages`，选择 `main` 分支根目录保存，即可通过 `https://ovovco.github.io/homepage/` 访问。
- **Vercel / Cloudflare Pages**：直接导入 `ovovco/homepage` 仓库，无需构建命令，输出目录保持默认根目录即可自动发布。

## 📬 联系方式

- **Website**：[ovovco.github.io/homepage](https://ovovco.github.io/homepage/)
- **GitHub**：[@ovovco](https://github.com/ovovco)
- **Email**：l9@ovov.co

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源，欢迎 Fork 并改造成你自己的个人主页。
