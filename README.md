<div align="center">

# 🌌 Ovov Here! (`homepage`)

**零构建、纯静态单文件驱动的 3D 深空个人主页 · 10 大进阶玩法实验室 · 无尽黑洞 404 视界**

[![Live Demo](https://img.shields.io/badge/Homepage-Online-1497FC?style=flat-square&logo=githubpages&logoColor=white)](https://ovovco.github.io/homepage/)
[![Space Lab](https://img.shields.io/badge/Space_Lab-10_Playable_Modules-F59E0B?style=flat-square&logo=rocket&logoColor=white)](https://ovovco.github.io/homepage/playground.html)
[![404 Black Hole](https://img.shields.io/badge/404-Event_Horizon-F97316?style=flat-square)](https://ovovco.github.io/homepage/404.html)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL_%2F_GLSL-000000?style=flat-square&logo=threedotjs&logoColor=white)]()
[![License](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](LICENSE)

[在线主页](https://ovovco.github.io/homepage/) · [🚀 10 大玩法实验室](https://ovovco.github.io/homepage/playground.html) · [🕳️ 404 无尽黑洞](https://ovovco.github.io/homepage/404.html) · [核心特性](#-核心页面与特性) · [快速部署](#-快速开始与部署)

</div>

---

## 📖 项目简介

`ovovco/homepage` 是一个面向纯静态托管的极客风 3D 交互个人站点合集。项目完全基于原生 **HTML5 + Tailwind CSS + Three.js + 自定义 GLSL 着色器 + Web Audio API** 构建，**无需 Webpack/Vite 打包，也无需外部贴图或音频素材**——从沸腾的太阳光球层、昼夜地球、中国空间站「天宫」到星际黑洞与电子合成器，全部由代码实时或程序化生成，开箱即用。

整个站点由三个无缝联动的页面组成完整世界观：

| 页面文件 | 定位 | 核心亮点 |
| :--- | :--- | :--- |
| **`index.html`** | 3D 深空个人主页 | GPU 变形粒子星云、写实太阳/地球/天宫空间站/黑洞、IPv4/IPv6 双栈遥测、70+ 命令极客 CLI 终端 |
| **`playground.html`** | **Ovov Space Lab** 玩法实验室 | 独立单文件集成 **10 大可交互玩法模块**、9 项持久化成就徽章与科乐美秘籍彩蛋，支持主页一键直达 |
| **`404.html`** | 无尽黑洞视界 404 页 | GLSL 黑洞事件视界与漩涡吸积盘、爱因斯坦引力透镜、无限时空引力井隧道、加速坠落跃迁 |

---

## ✨ 核心页面与特性

### 1. 🌌 3D 交互个人主页 (`index.html`)

* **GPU 粒子变形星云**：支持 4 种 3D 形态平滑重组（`流体光环` / `赛博地球 + 全球飞线` / `无限星核` / `OVOV 立体铭牌`），内置 `极光蓝`、`黑客绿`、`赛博紫` 3 套主题，支持鼠标**排斥波 / 引力场**、双击**超新星爆发**及 `WASD` / 方向键 / `Q` `E` 自由移动核心。
* **电影级写实深空宇宙**：
  * **写实太阳**：GLSL 3D 域扭曲 fBM 实时渲染沸腾米粒对流、黑子、耀斑、临边昏暗效应与放射状日冕。
  * **昼夜地球与月球**：离线程序化生成 $1024 \times 512$ 七大洲地表、海洋高光与全球夜景城市灯光贴图，配合晨昏线晚霞、3D 独立气旋云层与真实月相月球。
  * **中国空间站「天宫」**：沿 $41.5^\circ$ 倾角近地轨道绕地飞行，还原 T 字三舱构型、神舟/天舟飞船、金色柔性太阳翼与频闪航行灯。
  * **远景黑洞与星系**：左下方悬浮星际黑洞，高空点缀三旋臂旋涡星系与周期性深空流星。
* **客户端双栈网络遥测 (`NET TELEMETRY`)**：并行探测访客公网 **IPv4 / IPv6**（支持点击复制与隐私打码），结合 `performance.now()` 实时计算本页访问延迟（RTT）、相邻采样抖动（Jitter）并绘制 24 点迷你波形图。
* **极客 CLI 终端 (`OvovOS 2026.12 LTS`)**：按 `~` 键或点击右上角 `>_ 终端 CLI (~)` 呼出，内置内存虚拟文件系统（VFS）、`|` 管道与 `;`/`&&` 串行、`Tab` 智能补全与 **70+ Linux 常用命令**：
  * 宇宙巡游：`tiangong focus`、`blackhole focus`、`solar focus` / `fast` / `slow` / `reset`
  * 快捷跳转：`lab`（或 `lab 3`、`lab 10` 直达对应玩法模块）、`ping 404`（跳转黑洞 404 页）
  * 趣味整蛊：输入 `rm -rf *`、`dd if=/dev/zero of=/dev/sda` 或 `:(){ :|:& };:` 触发红色警报、HUD 崩塌坠落与 `😜 哈哈，逗你玩呢！` 自动满血复活演出；还内置 `neofetch`、`hack`、`sl`、`disco`、`barrel`、`gravity`、`cowsay`、`coffee` 等彩蛋。

---

### 2. 🚀 Ovov Space Lab · 10 大进阶玩法实验室 (`playground.html`)

从主页右上角点击 **`🚀 玩法实验室`** 或在 CLI 中输入 `lab` 即可进入。支持桌面端左侧分类导航与移动端顶部单手横向切换，并支持 URL Hash 直达分享：

| 编号 | 模块名称 | 分类 | 核心玩法与交互 | 直达路由 |
| :---: | :--- | :--- | :--- | :--- |
| **01** | 🪐 **GitHub 仓库星球** | 活的作品集 | 实时拉取 `@ovovco` 公开仓库生成公转行星（Star 决定大小、语言决定配色，含离线快照兜底） | `#repos` |
| **02** | 🌍 **实时地球 & IP 光柱** | 活的作品集 | 按真实 UTC 时间同步昼夜晨昏线，标注访客 IP 坐标光柱并向 GitHub Edge 发射飞线 | `#earth` |
| **03** | 🚀 **飞船驾驶 & 天宫对接** | 太空游戏 | 第一人称驾驶舱 HUD，飞向右侧对接**中国空间站「天宫」**；靠近左侧黑洞将被吸入并可直达 `404.html` | `#fly` |
| **04** | 🛡️ **保卫地球：拦截 DDoS** | 太空游戏 | 点击/触摸发射高能激光炮，击碎黑洞涌出的 `404` / `DDoS` / `SYN` 异常攻击包 | `#defend` |
| **05** | 🕹️ **终端经典小游戏合集** | 终端游戏 | 四合一内置 **Snake 贪吃蛇**、**2048**、**Geek TypeRacer 代码打字测速**与 **Matrix 字符雨** | `#arcade` |
| **06** | 🎹 **Web Audio 宇宙电子琴** | 听觉感官 | 零音频素材实时合成！键盘 `A–K` 或触控弹奏星际流星、开启深空氛围音、自动旋律及本地音频频谱可视化 | `#synth` |
| **07** | 📱 **陀螺仪裸眼 3D & 摇一摇** | 听觉感官 | 手机陀螺仪 / 鼠标景深视差窗口，摇一摇手机或点击按钮触发超新星震荡波 | `#gyro` |
| **08** | ✋ **隔空手势操控全息台** | 听觉感官 | 本地摄像头帧差质心捕捉（画面仅在本地计算，绝不上传），支持无摄像头手势模拟 | `#gesture` |
| **09** | 🏆 **极客成就徽章墙** | 彩蛋互动 | `LocalStorage` 持久化记录 9 项成就与 Steam 风格弹窗，内置手机可按的科乐美秘籍 `↑↑↓↓←→←→BA` 控制器 | `#achievements` |
| **10** | 🔐 **终端 ARG 黑客寻宝** | 彩蛋互动 | 4 步真实 Linux 命令取证解谜（`ls -la` → `cat` → `base64 -d` → `grep` → `unlock`），通关颁发极客证书 | `#arg` |

---

### 3. 🕳️ 无尽黑洞视界 (`404.html`)

* **6 层 3D 视界渲染**：纯黑事件视界光子环 + 漩涡主吸积盘（含 ISCO 高亮环与相对论多普勒增亮）+ 爱因斯坦引力透镜光环 + 相对论双极喷流 + 无限收缩时空引力井隧道 + 弯曲流光星轨。
* **永无尽头坠落体验**：实时滚动迷失路由、坠落深度（万 km → AU → 光年）、时间膨胀率与 `∞ 永无尽头` 奇点距离；按住空格键或点击「⚡ 加速坠落」可触发 FOV 视场拉伸与镜头微震。
* **三套黑洞光谱**：支持 `星际烈焰 (Gargantua)`、`深空幽蓝 (Sagittarius)` 与 `虚空紫渊 (Singularity)` 丝滑渐变切换。

---

## 📱 全端适配与零白屏架构

* **双引擎零白屏保障**：`index.html` 与 `404.html` 均采用 **3 路 CDN 容灾加载 Three.js r128 + 首帧 2D Canvas 兜底渲染**，即使在网络受限或不支持 WebGL 的环境下也能秒开呈现星空/黑洞动画。
* **移动端深度适配**：全站采用 `100dvh` 与 `env(safe-area-inset-*)` 适配全面屏刘海与手势条；移动端自动降低粒子与星轨规模（如主页粒子从 `9,600` 自动调整为 `5,000`）并限制像素比以保障流畅帧率；遥测卡片在手机端默认折叠为单行摘要条，终端输入框锁定 `16px` 防止 iOS 自动放大。

---

## 🛠️ 技术栈

* **基础框架**：HTML5 / CSS3 / 原生 JavaScript (ES5/ES6 兼容) / Tailwind CSS (CDN)
* **图形渲染**：Three.js (r128) / WebGL / 自定义 GLSL 着色器 / HTML5 Canvas 2D
* **原生 Web API**：Web Audio API / DeviceOrientation & DeviceMotion / MediaDevices (本地光流帧差) / Performance Timing / LocalStorage
* **静态托管**：GitHub Pages / Vercel / Cloudflare Pages

---

## 📂 项目结构

```text
homepage/
├── index.html          # 3D 深空个人主页（粒子星云 + 天体系统 + 双栈遥测 + 极客 CLI）
├── playground.html     # Ovov Space Lab（10 大可玩进阶模块 + 成就系统）
├── 404.html            # 无尽黑洞视界 404 页面
├── assets/             # 可选：存放项目截图等静态资源
└── README.md           # 项目说明文档
```

---

## 🚀 快速开始与部署

### 1. 克隆并在本地预览

```bash
git clone https://github.com/ovovco/homepage.git
cd homepage

# 推荐使用任意本地静态服务器启动（确保页面间跳转与延迟探测正常）
python3 -m http.server 8080
# 或
npx serve .
```

打开浏览器访问 `http://localhost:8080` 即可体验完整站点。

### 2. 一键免费部署

* **GitHub Pages**：将 `index.html`、`playground.html`、`404.html` 推送至仓库根目录，进入 `Settings` → `Pages`，选择 `main` 分支根目录保存，即可通过 `https://ovovco.github.io/homepage/` 访问。
  > 若使用 Jekyll 且需要显式指定 404 路由，可在 `404.html` 首行 `<!DOCTYPE html>` 之前添加：
  > ```yaml
  > ---
  > permalink: /404.html
  > ---
  > ```
* **Vercel / Cloudflare Pages**：直接导入 `ovovco/homepage` 仓库，构建命令留空、输出目录保持根目录 `.` 即可自动发布。

---

## 📬 联系方式

* **Website**：[ovovco.github.io/homepage](https://ovovco.github.io/homepage/)
* **Space Lab**：[ovovco.github.io/homepage/playground.html](https://ovovco.github.io/homepage/playground.html)
* **GitHub**：[@ovovco](https://github.com/ovovco)

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源，欢迎 Star、Fork 并改造成你自己的 3D 极客主页！
