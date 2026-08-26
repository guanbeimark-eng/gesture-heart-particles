# Gesture Heart Particles

一个独立部署的移动端 WebGL 粒子互动页面：粒子可以在 3D 爱心、土星和空间爆炸三种形态之间平滑切换，并支持 MediaPipe Hands 手势控制与触摸降级操作。

## 在线访问

- 正式网页：<https://guanbeimark-eng.github.io/gesture-heart-particles/>
- GitHub 仓库：<https://github.com/guanbeimark-eng/gesture-heart-particles>
- HTTPS：已由 GitHub Pages 强制启用

![正式网页二维码](assets/gesture-heart-particles-qr.png)

二维码编码内容就是正式网页地址。扫码或点击链接即可打开，不需要下载 HTML 文件。首次进入需要点击“点击进入”；只有用户主动允许摄像头权限后，手势控制才会启动。拒绝权限时仍可点击画面切换形态。

## 锁定的手势映射

识别优先级和模式编号是项目硬约束，后续修改不得混淆：

| 优先级 | 手势 | 判定 | 模式 | 结果 |
|---:|---|---|---:|---|
| 1 | 张开手掌 ✋ | 四根手指至少 3 根伸直 | `2` | 粒子爆炸 / 散开 |
| 2 | 握拳 ✊ | 四根手指全部收拢，`pinch > 0.38` | `1` | 3D 土星 |
| 3 | 手指爱心 🫰 | `pinch < 0.48`，且中指、无名指、小指收拢 | `0` | 旋转的 3D 爱心 |

同一手势需要连续稳定识别 4 帧才会切换模式。普通捏合不应直接等同于比心。

## 已实现功能

- 原生 WebGL 粒子渲染，不依赖前端框架。
- 旋转的 3D 爱心、带星环的土星、粒子爆炸三种形态。
- 独立的粉色下落粒子；爱心模式下持续形成滴落效果。
- 移动端自适应粒子数量：核心粒子约 9,500、下落粒子约 1,400；桌面端分别约 19,000 和 2,800。
- 移动端 DPR 上限 1.35，桌面端 DPR 上限 2，用于控制性能开销。
- 前置摄像头优先，并提供四组逐级放宽的 `getUserMedia()` 请求参数。
- MediaPipe Hands 单手识别，`modelComplexity: 0`。
- MediaPipe 主脚本使用 jsDelivr，并以 unpkg 作为脚本加载备用源。
- 摄像头权限拒绝、摄像头被占用和一般启动失败的状态提示。
- iPhone Safari / 微信所需的 `playsinline` 与 `webkit-playsinline`。
- 微信或浏览器从后台返回后尝试恢复 `video.play()`。
- 摄像头或 AI 不可用时，点击画面仍可在爱心、土星、爆炸之间循环。
- GitHub Pages `main` 分支根目录部署，公开 HTTPS 访问。

## 项目结构

```text
gesture-heart-particles/
├── .nojekyll
├── index.html
├── README.md
├── AGENTS.md
├── CHANGELOG.md
├── assets/
│   ├── gesture-heart-particles-qr.png
│   └── gesture-heart-particles-qr.svg
└── docs/
    ├── PROJECT_CONTEXT.md
    └── QA_AND_RELEASE.md
```

`index.html` 是完整应用，包含 HTML、CSS、WebGL/GLSL 和 JavaScript。`.nojekyll` 用于避免 GitHub Pages 的 Jekyll 处理影响静态文件。

## GitHub Pages 设置

仓库设置必须保持：

```text
Settings → Pages
Source: Deploy from a branch
Branch: main
Folder: / (root)
HTTPS: enabled
```

推送到 `main` 后，GitHub Pages 会自动重新构建。发布完成后应同时验证 Actions、Pages 状态和正式 URL 的 HTTP 200。

## 隐私与网络说明

- 摄像头画面在浏览器中交给 MediaPipe 处理；当前应用没有自建后端，也没有应用级上传接口。
- 页面会从 jsDelivr 或 unpkg 加载 MediaPipe 脚本和模型资源，因此不是完全离线页面。
- 仓库是 Public；不要提交密钥、访问令牌、客户隐私数据、本机绝对路径或内部日志。

## 已知限制

- MediaPipe `hands.js` 有 jsDelivr / unpkg 脚本备用加载，但 `locateFile()` 的模型与 WASM 资源当前仍固定到 jsDelivr；完整多 CDN 资源回退尚未实现。
- 当前有 8 秒视频就绪超时、`readyState` 检查和回前台播放恢复，但没有完整的“持续停帧看门狗 + 自动重新申请摄像头”机制。
- 自动化测试覆盖了微信 iPhone User-Agent、手机视口、权限拒绝和模拟摄像头；真实 iPhone/微信/X5 的机型级兼容仍需实机确认。
- 当前只识别一只手，不包含双手合拢式 🫶 识别；这里的“比心”是单手拇指与食指形成的手指爱心 🫰。
- 当前版本没有背景音乐、姓名、祝福语、日期或客户配置系统。

## 客户定制扩展建议

在需要多客户版本时，不要覆盖同一页面。可以新增独立目录：

```text
demo/index.html
customer001/index.html
customer002/index.html
```

对应地址分别为：

```text
https://guanbeimark-eng.github.io/gesture-heart-particles/demo/
https://guanbeimark-eng.github.io/gesture-heart-particles/customer001/
https://guanbeimark-eng.github.io/gesture-heart-particles/customer002/
```

每个客户可以独立配置姓名、祝福语、日期、背景音乐、爱心颜色、页面标题和二维码。商业化后可再绑定短域名，但必须保留 HTTPS 才能请求摄像头。

## 维护文档

- [项目完整上下文](docs/PROJECT_CONTEXT.md)
- [验证与发布记录](docs/QA_AND_RELEASE.md)
- [变更记录](CHANGELOG.md)
- [后续编码代理规则](AGENTS.md)

