# 眉眼如黛 · Transmission Mobile UI

> “见见之时，见非是见，见犹离见，见不能及。”

一个专为手机打造的 Transmission 远程管理 WebUI，采用黛青水墨配色，追求极致的简洁与沉静。

**单文件、零依赖，替换即用。**

---

## 特性

- 📱 **手机优先** — 竖屏触摸操作优化，大卡片、大按钮、自适应安全区域
- 🎨 **眉眼如黛配色** — 深青灰基底 + 黛青高亮 + 古铜金点缀，温润沉静
- 🧘 **主界面零按钮** — 种子卡片只展示状态，所有操作沉入详情浮层
- 📊 **全功能详情页** — 进度、速度、分享率、节点列表、Tracker 状态（含做种/下载人数）
- 🔒 **节点列表固定排序** — IPv6 优先显示，刷新不跳位
- 📡 **Tracker 做种人数** — PT 用户友好，一眼看到每个 Tracker 的做种/下载量
- ⚡ **实时刷新** — 主界面每 2 秒更新，详情页每 5 秒刷新
- 📈 **版本号 & 统计** — 顶部显示 Transmission/x.x.x，点击弹出总上传/总下载/运行时长
- 🪶 **纯单文件** — 一个 index.html 即可，无需构建，零依赖

---

## 快速开始

### 方式一：Termux 本地部署（推荐）

```bash
git clone https://github.com/shanmm/transmission-mobile-ui.git
export TRANSMISSION_WEB_HOME=/data/data/com.termux/files/home/transmission-mobile-ui
```

可将环境变量写入 .bashrc 永久生效：

```bash
echo 'export TRANSMISSION_WEB_HOME=/data/data/com.termux/files/home/transmission-mobile-ui' >> ~/.bashrc
```

### 方式二：Linux / NAS / Docker

```bash
wget https://raw.githubusercontent.com/shanmm/transmission-mobile-ui/main/index.html
export TRANSMISSION_WEB_HOME=/path/to/dir
```

### 方式三：直接替换官方 WebUI

将 index.html 放入 Transmission 的 web 目录下，替换原有的 index.html 即可。

---

## 兼容性

- Transmission 3.x / 4.x
- Android Chrome / Edge / Iceraven
- iOS Safari
- 任何支持 Transmission RPC 的环境

---

## 灵感与鸣谢

- 配色灵感源自中国传统水墨画中的「黛青」
- Transmission RPC 协议参考 [transmission/transmission](https://github.com/transmission/transmission)

---

## 许可

MIT License
