**项目地址**：GitHub - https://github.com/dotsg/sgwebapp**一句话介绍**：在 macOS 上将任意网页一秒转化为真正的 0 顶栏原生极简 App，拥有 100% 对齐系统的毛玻璃与连续圆角，支持从 Chrome 一键导入登录态，且轻量至 100KB。

Omarchy（一台十年前的Surface Pro 3，和我换不完的系统）里面内嵌有“Web App”，体验非常好，我第一次体验到了真正“**系统边框、无顶栏**”的web app，体验如同真的原生的应用。

我目前日常使用的是mac，就一直无法获得这样的体验；感谢AI编程，现在只要我想，就可以有。

介绍项目之前，我要先吐槽。。。

# Mac 上 Web App 的“三大门派”与三大槽点

为了把网页当 App 用，Mac 用户长久以来忍受着三种方案的折磨：

## 1. 鸡肋派：Chrome PWA

Chrome 提供了“安装此网站为应用”的功能。但它的槽点显而易见：

![Image](https://mmbiz.qpic.cn/sz_mmbiz_png/yVwYcibHCQbX9SSO7TYprjSqSIadIWvWSTiaouLCnQPoR5iaOGA59zMFEw1WLh5LwdobZF36yp58G1MJYb6BpRictPv6ibOvY411RYj88zwc5RFo/640?wx_fmt=png&from=appmsg#imgIndex=0)

**永远甩不掉的 28px 灰顶栏**：它依然固执地顶着一整根窗口标题栏，挂着红黄绿三颗交通灯。所谓的“独立窗口”，不过是一个被阉割了地址栏的 Chrome 窗口。

**歧视非 PWA 站点**：网站作者没写 manifest.json？不好意思，Chrome 连“安装”按钮都懒得给你露出来。你想把一个论坛、监控面板或者个人博客常驻桌面？先去改人家网站源码吧。

## 2. 内存黑洞派：Electron / Pake

“既然浏览器靠不住，那我打包一个总行了吧？”于是你打开了 Nativefier 或 Electron：

**每个 App 都自备一个 200MB 的 Chromium + Node.js**。你装了 5 个小工具，1GB 磁盘空间就没了；跑起来之后，MacBook 珍贵的统一内存被这些 Chromium 实例蚕食殆尽。

冷启动慢得像在跑大型 IDE。

## 3. 半生不熟派：Safari “添加到程序坞”（Web App）

macOS Sonoma 终于推出了系统级的“添加到程序坞”，初看令人惊艳，但用几天你就会崩溃：

**登录态完全隔离，重登地狱**：WebKit 为每个创建的 Web App 分配了绝对隔离的数据沙盒。这意味着你平时在 Safari 里登录好的 Google、GitHub、公司 SSO，在这里统统失效。每一个小 App，你都得拿出手机扫码、收验证码重新登录一遍。

**不可定制的封闭黑盒**：无法灵活定制窗口边距、无法自适应注入样式、无法脚本化批量管理。

更绝望的是 macOS 系统底层的技术死穴：在 Linux 上，窗口管理器只需要通知合成器（Compositor）“不要给这个窗口绘制装饰边框”，就能瞬间得到一个纯粹的无边框窗口；**但在 macOS 上，红黄绿交通灯是由 AppKit 在浏览器进程自己的窗口表面内部绘制的！**除非你关闭 SIP（系统完整性保护）去注入进程，否则在 Chrome 引擎下，你**这辈子都别想扒掉那三颗交通灯。**

![Image](https://mmbiz.qpic.cn/mmbiz_png/yVwYcibHCQbUn3MT3fhvsKhV9ICCdVSFo9lrJqCcibU5AUOJibuiaaaicDGQadPuCDgVJRwgDC0e4Orb6RibnQWDUQiauhdzRIRL7lRk9s61RdibrbE/640?wx_fmt=png&from=appmsg#imgIndex=1)

# 逼疯强迫症的“macOS 混乱圆角”

如果你不仅是个效率控，还是个视觉强迫症，那么 Mac 窗口的圆角和边框绝对会让你怀疑人生：

![Image](https://mmbiz.qpic.cn/sz_mmbiz_png/yVwYcibHCQbXZ4bsM3v7mhibb2SLZ0MbVZAoBeV0MPkk8yZLukYlBNiavh7gyicWDmpXMZOqINVmEa1ibNVqibFbX530XzwtC80DD1H5KkbueTmAY/640?wx_fmt=png&from=appmsg#imgIndex=2)

## 1. 从圆弧到 Squircle 的审美断层

苹果早在 macOS Big Sur 和 iOS 13 就正式确立了全生态的数学美学——**连续超椭圆（.continuousSquircle / G2 曲率连续）**。传统的圆角（.circular）是直线直接硬拼圆弧，在几何接缝处曲率突变（G1 连续），肉眼能明显感知到“角变生硬”的张力；而 Squircle 的曲率从直线段开始就是渐进递增的，极其丝滑。

但现实中的生态呢？

Electron 窗口在粗暴地裁正圆角；

某些跨平台工具窗口甚至带着尖角或模糊的锯齿；

即便同是苹果自家的系统 App，窗口圆角在历史版本更迭中也一直在 10pt、16pt、20pt、26pt 之间摇摆。

## 2. “双重边框”的灾难（尤其在非 Retina 屏上）

sgwebapp在做像素级还原时，发现了一个极其反直觉的底层事实：

>

**macOS 原生窗口在浅色模式（Light Mode）下，根本没有画任何内侧深色描边！**

像 Finder、系统设置等系统原生窗口，其边界轮廓是**100% 依靠 WindowServer 窗口合成器渲染的全局物理投影（Drop Shadow）**自然界定的。

然而，市面上绝大多数自定义边框工具，都会自作聪明地在窗口图层上手工画一圈半透明灰色描边（比如 rgba(0,0,0,0.18)）。结果就是：**外层是系统阴影的最内圈边缘，内层紧贴着人造描边，形成了灾难性的“双重厚黑边”**！特别是在 1x 的非 Retina 屏幕上，系统无法绘制 0.5pt 亚像素，强行抗锯齿后，整条边框显得又粗、又糊、又脏。

# 三、解法：sgwebapp 的工程执念

受够了这一切之后，我决定自己动手，写一个真正属于 macOS 的现代化 Web App 基础设施：**sgwebapp**。

没有 Electron，没有运行时依赖，核心是一个仅**~100KB 的原生 Swift 编译执行体**。``

![Image](https://mmbiz.qpic.cn/sz_mmbiz_png/yVwYcibHCQbUuGmvicAgqj9Ytger9vJ4k08S0ibksgwVEmPXM9yL4Klj9E02QS3j7SFoFLiarG6gEDjxAOazFWNiaBKUOMAavicJEMqibfscl90WOc/640?wx_fmt=png&from=appmsg#imgIndex=3)

## 经过sgwebapp打包的谷歌地图webapp

## 1. 真正的“0 顶栏 + 0 交通灯”沉浸体验

默认使用原生 Cocoa / WebKit 引擎，借助无边框图层裁剪，彻底消灭标题栏与交通灯。顶部留有隐形的拖拽热区，配合窗口随意拖动，视野里除了网页内容没有任何视觉噪音。

## 2. 100% 对齐系统现代美学

**26.0 pt G2 连续圆角**：通过底层 CoreAnimation 的 cornerCurve = .continuous，实现与 macOS 原生系统级窗口完全一致的超椭圆。

**8.0 pt 毛玻璃内边距**：内容卡片四周自然留白，透出底层 NSVisualEffectView 随壁纸实时流动的细腻毛玻璃质感。

**告别脏黑边**：浅色模式下完美隐退描边，让位于原生 WindowServer 投影；深色模式下自动亮起精致的 0.18 alpha 微光外轮廓。

**窗口位置与尺寸记忆**：挂载 NSWindow.setFrameAutosaveName，即便拔插外接显示器也能优雅记忆与防出界重置。

## 3. 解决登录态痛点：双引擎与一键 Cookie 导入

在“无标题栏”与“共享 Chrome 会话”不可兼得的技术约束下，sgwebapp 给出了极其务实的工程解法：

-

```
sgwebapp import-cookies
```

在后台安全解密 Chrome 的本地 Cookie 数据库，一键将目标域名的登录态直接灌入原生 App，告别反复扫码验证码。

**跨 App SSO 共享**：在 Google、GitHub 等公共登录域登录一次，名下所有 sgwebapp 应用自动同步，无需二次认证。

**双引擎随心选**：如果你需要 Widevine DRM 流媒体（Spotify/Netflix）或强依赖 Chrome 扩展，直接加 --engine chrome，一秒切回 Chrome 驱动。

## 4. 完整的真实桌面级交互

目标网页的高清图标？内置管道抓取 apple-touch-icon，利用原生 sips 与 iconutil 自动压制为包含 10 级分辨率的 Retina .icns 原生图标包；

完美入驻**Spotlight (Cmd+Space)**、**Launchpad**与**Dock**。

# 最后

在桌面开发越来越沉重、随处套壳 Electron 的今天，很多原本极度轻巧的需求被硬生生塞进了几百兆的运行时里。

sgwebapp 是一次小小的逆行：用原生的 Swift、原生的 WebKit、原生的 AppKit 视效，去对抗臃肿与妥协，把真正干净、快速、合乎视觉规范的 Web 体验带回 Mac 桌面。

如果你也对现有的各种套壳工具心存芥蒂，不妨试一试：

-
-
-
-

```
git clone https://github.com/dotsg/sgwebapp.gitcd sgwebapp && make build && sudo make install./bin/sgwebapp install "Google Maps" "https://www.google.com/maps"
```

欢迎在 GitHub 上提交你的 issue 与 PR，一起把 Mac 上的 Web App 体验打磨到极致。
