# 眉眼如黛 · Transmission Mobile UI — 开发笔记与已知问题

## 1. 设计美学与视觉协调

### 1.1 “眉眼如黛”主题
- 整体采用**黛青**深色基调（`#0f1717`），高亮使用古铜金（`#c9a96e`）与黛青渐变。无纯白、无刺眼高对比，模拟水墨画透气感。
- 仅依赖 CSS 变量实现主题切换，未来可轻松扩展浅色模式。

### 1.2 卡片与层级
- 种子卡片：圆角 `12px`、轻微边框、顶部进度条，触碰时无明显高亮，仅通过内容变化反馈。
- 详情页节点/Tracker 卡片：使用 `#1b2828` 背景、`#2a3a3a` 边框，与主列表形成微弱对比，营造“第二层深度”。
- 字体层级：标题（`16px`）> 行文本（`13px`）> 说明文字（`11px`），每层差 2~3px，自然引导阅读动线。

### 1.3 布局哲学
- 主界面无任何操作按钮，所有交互通过**短按（详情）、长按（上下文菜单）**完成，视觉极致干净。
- 详情页从顶部导航栏下方滑出，**不遮挡“眉眼如黛”标题**，保留品牌印记。
- 底部输入栏始终固定，包含乌龟限速按钮和添加链接区域，单手操作优化。

---

## 2. 已知浏览器兼容性问题

### 2.1 详情弹出位置不一致（已解决）
**现象**：不同移动浏览器（Edge、Chrome、Iceraven）对固定定位的视口计算不同，导致 `.detail-panel` 有时覆盖标题栏，有时留白。
**解决方案**：
- 抛弃 `bottom:0` + `max-height:85vh` 的半动态方案。
- 改为 `position:fixed; top:48px; left:0; right:0; bottom:0;`，明确从标题栏下方开始，填满剩余空间。
- 添加 `transform: translateY(100%)` 配合 `.show` 的 `translateY(0)` 实现滑动动画，视觉一致。

### 2.2 右键/长按菜单与系统默认行为冲突（已解决）
**现象**：移动端长按种子卡片会弹出系统复制菜单（`user-select` 未完全禁止）或意外选中文字。
**解决方案**：
- 全局添加 `-webkit-touch-callout:none; -webkit-user-select:none; user-select:none`。
- 针对输入框单独恢复 `user-select:text`。
- 监听 `contextmenu` 事件并 `preventDefault()`。

### 2.3 上下滑动列表时误触详情页（已解决）
**现象**：快速滑动种子列表时，手指轻微移动被识别为短按，打开详情。
**解决方案**：在 `touchmove` 中判断垂直位移超过 10px 则设置 `moved=true`，`touchend` 时若 `moved` 为真则不触发 `showDetail`。

### 2.4 长按菜单松手后仍触发详情（已解决）
**现象**：长按定时器触发菜单后，松手仍执行 `touchend` 中的 `showDetail`。
**解决方案**：引入 `longFired` 标志位，长按定时器触发后置为 `true`，`touchend` 中检测到 `longFired` 则不调用 `showDetail`。

---

## 3. 触摸事件处理策略

所有卡片的触摸事件采用手动 `touchstart/touchmove/touchend` 监听，不依赖 `click`，原因：
- 移动端 `click` 有 300ms 延迟（即使使用了 `meta viewport`，部分浏览器仍有残留）。
- 需要区分“轻点”和“长按”，`click` 无法在按下阶段捕获。
- `contextmenu` 仅用于桌面端右键触发长按菜单。

**长按阈值**：600ms。过短容易误触，过长则迟钝。

**事件处理流程**：
1. `touchstart` 记录起始坐标，启动 600ms 定时器。
2. 若 600ms 内移动距离 > 10px，取消定时器，视为滑动。
3. 若 600ms 内未移动，触发长按菜单（`pressCtx`）。
4. `touchend` 时，若定时器仍在（即未触发长按且未移动），执行短按逻辑（打开详情）。

---

## 4. RPC 接口与数据管理

- 使用 Transmission 4.x 官方 RPC 规范，所有字段经验证可用。
- 主列表每 2 秒轮询一次，获取 `id,name,percentDone,rateDownload,rateUpload,totalSize,downloadedEver,uploadedEver,status,errorString,peersConnected,addedDate`。
- 详情页打开后独立 5 秒轮询，获取额外字段 `peers,trackerStats,eta,uploadRatio` 等。
- 标签功能使用 `torrent-set` 的 `labels` 数组，支持中英文逗号分割。
- 限速功能分别操作 `speed-limit-*` 和 `alt-speed-*` 系列字段。

---

## 5. 性能与可维护性

### 5.1 单文件架构
- 所有 HTML/CSS/JS 写在一个文件内，零外部依赖，部署时仅需替换 Transmission 的 `index.html`。
- 代码未压缩但保持极简命名，方便调试和二次开发。

### 5.2 渲染优化
- 使用字符串拼接构建列表与详情 HTML，一次性插入 DOM，避免多次重绘。
- 搜索过滤直接在现有 `torrents` 数组上操作，不重新请求数据。

### 5.3 状态管理
- 全局变量（`sessionId`、`torrents`、`currentFilter`、`detailTimer` 等）暴露在最外层，方便调试时直接访问。
- 主题偏好使用 `localStorage` 持久化。

---

## 6. 待优化/已知局限

1. **大量节点性能**：若 Peer 数量超过 500，DOM 节点较多可能导致滚动轻微卡顿。未来可考虑虚拟滚动或分页加载。
2. **离线状态提示**：Transmission 连接断开时，仅显示加载失败 toast，未给出持续断连提示。可增加状态指示灯。
3. **多语言支持**：目前仅中文，所有文本硬编码在 JS 中。可抽象为 `i18n` 对象。
4. **批量操作**：缺少多选种子进行暂停/删除/设置标签的功能，不适合同时管理大量任务。
5. **PT 特殊字段**：`seedTime`、`activityDate` 等字段未显示，可在详情页“基本信息”卡片中增加。
6. **二维码/分享链接**：未提供复制磁力链接或生成二维码的功能。

---

## 7. 开发小贴士

- 修改颜色时只需调整 CSS 变量 `--bg`、`--accent-text` 等，全局生效。
- 若要添加新标签页，在 `detail-tabs` 中增加按钮，并在 `switchDetailTab` 函数中控制相应 `detail-scroll` 的显隐。
- 长按菜单项扩展：在 `.ctx-menu` 中添加新 `div.ctx-item`，并在 `ctxAction` 中处理对应分支。
- 调整轮询频率：`setInterval(loadTorrents, 2000)` 和 `detailTimer` 中的 `5000` 根据服务器性能调节。

---

*这份笔记伴随“眉眼如黛”而生，愿它如远山淡影，静默而有力。*
