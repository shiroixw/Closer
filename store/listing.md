# Closer · 商店上架文案

> **这份文件是上架内容的真相源。** 商店后台的每一栏都从这里抄，不反过来。
>
> 每一条主张都要能在源码里找到对应，与 `docs/privacy.html` 同一套纪律（D38）：改动产品行为时，这份文件跟着改。
> 文案口径与官网一致（D40）：短句、说具体的事，不写口号、不靠破折号撑句子。
>
> 图片不进仓库，由 `npm run promo` 生成到 `store/screenshots/` 与 `store/promo/`；本文只规定顺序与每张配什么话。

---

## 0. 定位

这一栏决定其余每一栏怎么写，所以放在最前面。

**Closer 是「一个装的时候什么都不要、也不搞坏页面的看图器」。**

判断器（`judge()` 的 13 条否决）与让位（`shelled()` / `acted()`）不是两个并列的功能，它们是这句承诺的实现方式：

- 「什么都不要」→ 安装时零 host 权限，`*://*/*` 是可选权限，不点 Allow 就什么都不做（`manifest.json`、`src/background.js`）。
- 「不搞坏页面」→ 拿不准就不开（宪法第二条）；页面自己开了查看器就退场（`src/content/yield.js`）；开→关之后 DOM 逐字节还原（`e4`）。

所以商店页的第一句不是「我们判断得准」，而是**「装完它不会向你要任何东西」**——后者能拍出来、能读出来、能测出来；前者在货架上和任何一个看图器长得一样。

**不要写的**：任何「比别的看图器更准 / 更智能 / 支持更多格式」的对比式卖点（D3 已论证这是必输且无边界的一条路）。

---

## 1. 商品基本信息

| 栏位 | 值 | 上限 / 说明 |
| --- | --- | --- |
| 名称 | `Closer — Click any image to view it full size` | 45 / 45 字符。与 `_locales/*/messages.json` 的 `appName` 同字，改一处必须改另一处 |
| 简短描述（EN） | 见 §2.1 | 132 字符上限 |
| 简短描述（ZH） | 见 §2.2 | 同一栏位，中文按字数计 |
| 类别 | Productivity → Tools | 不用「Photos」，那会把预期引向编辑 |
| 语言 | English、中文（简体） | 与 `_locales` 一致（D29）；两种语言的详细描述都要在后台分别填 |
| 官网 | `https://closer-viewer.vercel.app/` | D40 |
| 隐私政策 | `https://closer-viewer.vercel.app/privacy` | 必填项，D38；`cleanUrls` 后的正式地址，`/privacy.html` 会 308 过去 |
| 支持 / 反馈 | `https://github.com/shiroixw/Closer/issues` | 与隐私政策「联系」一节同一个地址 |

---

## 2. 简短描述

这一栏是搜索结果里唯一可见的一段话，只放得下**一个**主张。选「装完不要权限」，因为它是本产品与同类唯一可验证的差别。

### 2.1 英文

```
Click an image to open it full size, on the page. No site access until you allow it.
```

> 84 字符（上限 132）。第二句是整句的重点：**装完不索取站点权限**。不写「steps aside when a site has its own viewer」——那需要一整句解释，剩余空间装不下，硬塞会变成两个半句。

### 2.2 中文

```
点任意图片，就地按原尺寸打开。装完不索取任何站点权限。
```

> 27 字。

---

## 3. 详细描述

### 3.1 英文

```
Closer opens the image you click at its real size, on the page you're already on.

No new tab, no download folder, no second window. Click a photo in an article and it unfolds out of its own thumbnail; press Esc and you're back where you were, at the same scroll position.

WHAT IT DOES

· Opens the image in place, at its native pixel size, with an animation that starts from the thumbnail you clicked.
· Scroll to zoom, drag to pan, double-click to toggle, 0 to refit, R to rotate, F to flip.
· Press · (or click i) for the image's real numbers: native pixels against the pixels the page drew, aspect ratio, megapixels, format, file size.
· Copy the image (Ctrl/⌘ C) or copy its address (⇧ click). Save the original file (Ctrl/⌘ S) — a GIF stays animated.
· Three backdrops — dark, light, checkerboard — because a transparent PNG is invisible on dark. Press B.
· Works in English and Chinese, following your browser language. There is no language switch to get wrong.

WHAT IT LEAVES ALONE

A page can hold forty images and most of them aren't meant to be opened. Closer skips:

· icons, logos and banners;
· avatars and QR codes;
· images inside links, buttons and clickable cards;
· page backgrounds;
· images a site already opens in its own viewer.

When it isn't sure, it does nothing. A skipped image still opens with right-click, exactly as before.

PERMISSIONS, AND WHY THEY'RE SMALL

Installing Closer grants it nothing over your browsing. It asks for site access once, on its welcome page, with the reason written next to the button — and it works only after you allow it. You can revoke that from the welcome page, the toolbar popup, or chrome://extensions, and it stops immediately.

It does not request the downloads permission. Saving an image is an ordinary download link, the same mechanism a web page uses.

PRIVACY

No account. No server. No analytics, telemetry, crash reporting or remote configuration. It does not read page text, form fields, the clipboard, your history or your cookies.

The only network request it makes is for the image you are already looking at — the same address the page loaded it from — to report its file size and format. That data is measured in memory and thrown away. If the browser already has the image cached, no request is made.

Two settings live in your browser's extension storage and never leave your computer: the backdrop you picked, and the sites where you paused Closer. Uninstalling deletes both.

OPEN SOURCE

MIT licensed. There is no build step: the code that ships is the code that was written, and you can read all 24 files of it. View source on any of them and you get the author's version, not a bundle.

https://github.com/shiroixw/Closer
```

### 3.2 中文

```
点一下网页上的图片，Closer 就在当前页面按它的真实尺寸打开。

不开新标签页，不落下载目录，不弹第二个窗口。点文章里的照片，它从你点的那个缩略图里长出来；按 Esc 关闭，还停在原来看到的位置。

它能做什么

· 就地打开，按原图像素尺寸显示，动画从你点的缩略图开始。
· 滚轮缩放、拖拽平移、双击切换、0 复位、R 旋转、F 翻转。
· 按 ·（或点 i）看这张图的真实数据：原图像素与页面实际画出的尺寸、宽高比、百万像素、格式、文件大小。
· 复制图片（Ctrl/⌘ C）或复制地址（按住 ⇧ 点复制）。保存原文件（Ctrl/⌘ S），GIF 存下来还是动图。
· 三档背板：深色、浅色、棋盘格。透明 PNG 在深色底上根本看不清，所以要这一档。按 B 切换。
· 中英两种界面，跟浏览器语言走。没有语言开关，也就没有设错的可能。

它不碰什么

一个页面上可能有四十张图，大部分并不需要放大看。Closer 会跳过：

· 图标、logo、横幅；
· 头像、二维码；
· 链接、按钮、可点击卡片里的图；
· 网页背景图；
· 网站自己会放大的图。

拿不准的时候它就不打开。被跳过的图，右键仍然可以照常打开，和原来一样。

权限为什么这么小

装完 Closer，它对你的浏览没有任何权限。它只在欢迎页问你一次「允许访问所有网站」，理由写在按钮旁边；你不点允许，它什么都不做。之后可以随时在欢迎页、工具栏弹窗或 chrome://extensions 里撤销，撤销立即生效。

它没有申请「下载」权限。保存图片走的是普通下载链接，和网页自己用的同一个机制。

隐私

没有账号，没有服务器，没有数据统计、遥测、崩溃上报，也不从网上拉取配置。不读网页正文、不读表单内容、不读剪贴板、不读浏览记录、不读 Cookie。

唯一的网络请求是取回你此刻正在看的那张图——就是页面加载它时用的那个地址——用来报出文件大小和格式。这些数据在内存里量一下就丢掉，不会上传。浏览器已经缓存了这张图时，不会发请求。

两项设置存在浏览器的扩展存储里，不会离开你的电脑：你选的背景，和你暂停了 Closer 的网站列表。卸载 Closer 后两项一起删除。

开源

MIT 许可。没有构建步骤：上架的代码就是写出来的代码，全部 24 个文件都能读。对任何一个文件 View source，看到的就是作者写的版本，不是打包产物。

https://github.com/shiroixw/Closer
```

> **两段描述里出现的数字都要能复算**：24 个文件来自 `node tools/pack.mjs --check`；「13 条否决」这类内部数字不上商店页（第九条：不给用户看调试面板）。

---

## 4. 图片物料

全部由 `npm run promo` 生成，尺寸精确等于商店要求，脚本不进仓库、产物也不进仓库。

### 4.1 截图（1280 × 800，每种语言 5 张，顺序不可换）

| # | 文件 | 配文（EN） | 配文（ZH） | 为什么是这个顺序 |
| --- | --- | --- | --- | --- |
| 1 | `01-open.png` | Click any image. See it at its real size. | 点任意一张图，就地看清它 | 首图必须回答「这是什么」，只有「打开后的样子」能回答 |
| 2 | `02-info.png` | Dimensions, ratio, format, file size | 尺寸、比例、格式、体积 | 第二张回答「和别的看图器有什么不同」 |
| 3 | `03-checker.png` | Transparency, visible | 透明背景一眼看见 | 棋盘档是唯一无法被替代的设置项 |
| 4 | `04-popup.png` | On everywhere. Off where you want. | 全站默认开，按站点关 | 第四张才讲权限模型——**它卖的不是「要权限」，而是「按站点关」** |
| 5 | `05-zoom.png` | Scroll to zoom. Drag to pan. | 滚轮缩放，拖拽平移 | 收尾放交互细节 |

> 第 4 张的配文不要写成「需要访问所有网站」。那句话在商店里出现两次（权限警告 + 截图配文）会放大成唯一的印象；截图配文只讲用户能得到的控制权。

### 4.2 宣传图

| 文件 | 尺寸 | 用途 |
| --- | --- | --- |
| `promo/tile-440x280-{en,zh_CN}.png` | 440 × 280 | 搜索结果与分类页的小图 |
| `promo/marquee-1400x560-{en,zh_CN}.png` | 1400 × 560 | 详情页顶部大图 |

---

## 5. 权限理由（后台逐项必填）

后台的「权限理由」不接受「为了更好的体验」，每一项都要写清**具体用它做什么**。以下文字可直接粘贴。

| 权限 | 后台字段 | 英文 | 中文 |
| --- | --- | --- | --- |
| `storage` | storage | Saves two settings on the user's device: the chosen backdrop, and the list of sites where the user paused Closer. Nothing else is stored. | 在用户电脑上保存两项设置：选定的背景，以及用户暂停了 Closer 的网站列表。不保存其他内容。 |
| `scripting` | scripting | Registers the content script that draws the image viewer on the page the user is viewing. Registration happens only after the user grants site access. | 注册内容脚本，在用户正在看的页面上画出查看器。只有用户授予站点访问后才注册。 |
| `activeTab` | activeTab | Lets the toolbar popup show which site the user is currently on, so the Pause button names the right site. It does not read page content. | 让工具栏弹窗显示用户当前所在的网站，使暂停按钮指向正确的站点。不读取页面内容。 |
| `*://*/*`（可选） | Host permission | The extension decides which images are worth opening on any page, so it needs to run on all sites. It is requested optionally, from the welcome page, only after the user clicks Allow — installing grants nothing. It reads image elements and their size/style only; no page text, form values, history or cookies. | 扩展要在任意页面上判断哪张图值得打开，因此需要在所有站点上运行。它是可选权限，只在用户于欢迎页点击「允许」之后才请求——安装时不授予任何权限。它只读取图片元素及其尺寸/样式，不读网页正文、表单内容、浏览记录或 Cookie。 |
| 远程代码 | Remote code | Not used. All code ships inside the extension package; nothing is loaded from the internet. | 不使用。所有代码都在扩展包内，不从网上加载任何内容。 |
| 单一用途 | Single purpose | Opens the image the user clicks at full size, on the page they are already on. | 把用户点击的图片在当前页面按原尺寸打开。 |

> 站点访问的权限文案由 Chrome 决定（「读取和更改您在所有网站上的数据」）。**不要在详情描述里复述这句话**——复述一次等于警告两次。

---

## 6. 隐私实践表单

后台「隐私」标签页的表单按下列答案填。每一项都要与 `docs/privacy.html` 逐条对得上（D38）。

| 问题 | 答案 |
| --- | --- |
| 是否收集个人身份信息（姓名、地址、邮箱、ID） | 否 |
| 是否收集健康信息 | 否 |
| 是否收集财务与支付信息 | 否 |
| 是否收集身份验证信息 | 否 |
| 是否收集个人通讯内容 | 否 |
| 是否收集位置信息 | 否 |
| 是否收集网页浏览记录 | 否 |
| 是否收集用户活动（点击、鼠标位置、滚动） | 否 |
| 是否收集网站内容 | 否 |
| 是否向第三方出售或转让用户数据 | 否 |
| 是否将数据用于与核心功能无关的用途 | 否 |
| 是否将数据用于判定信用度或放贷 | 否 |
| 三项合规声明（不违反计划政策、符合所有适用法律、符合披露要求） | 全部勾选 |

> 唯一需要想清楚的一条是「网站内容」：`judge()` 读的是图片元素的尺寸与祖先链样式，`bytes.js` 取的是用户正在看的那张图的字节。这些都在内存里用完即弃、不上传、不与任何用户关联，因此不属于「收集」。这句话也是隐私政策里「网络请求」一节的原文，两处必须一致。

---

## 7. 给审核者的说明

后台的「审核备注」栏。审核被拒最常见的原因是「权限过大」与「无法验证功能」，所以这一段只回答这两件事。

```
To test:
1. Install. A welcome page opens and asks for site access. Nothing is granted at install time —
   the manifest requests only storage, scripting and activeTab; all-site access is optional.
2. Click "Allow on all sites". A tab that was already open starts working as it is.
3. Open any article with a large photo and click the photo. The viewer opens in place.
   Press Esc to close; the page must be exactly as it was.
4. Press · for the info panel. Ctrl/⌘ C copies, Ctrl/⌘ S saves, B cycles the backdrop.
5. Open chrome://extensions to revoke access; the extension stops immediately.

Why all-site access: the extension decides which images are worth opening on pages it has never
seen, so it has to run everywhere. It is requested optionally and only after an explicit click.
It reads image elements and their computed size/style; it never reads page text, form fields,
history or cookies, and makes no network request other than for the image being viewed.
```

---

## 8. 上架前必须清掉的账

| # | 事项 | 现状 | 谁来做 |
| --- | --- | --- | --- |
| 1 | 开发者账号（$5 注册费、邮箱验证、2FA） | **未确认**（B8） | 作者。没有账号，其余全部工作没有出口 |
| 2 | 手工验收 20 条里剩下的 17 条（`docs/manual-check.md`） | 第 1–3 条已真机走通；剪贴板、下载、真实站点让位、中文 overlay、悬停手感未验 | 作者，约五分钟 |
| 3 | `smoke` / `live` 的「全绿」与 README 的说法不一致 | README 写 83/83，实测 `e4` 37/39、`e8` 22/25。失败的是断言里的 `innerWidth`（滚动条下应取 `documentElement.clientWidth`），不是产品 | 代码；清完再改 README |
| 4 | 隐私政策 URL 可访问 | 地址已定，等官网合并上线 | 作者确认 Vercel 生产环境 |
| 5 | 截图与宣传图 | 由 `npm run promo` 生成，脚本已就绪，未跑过完整一轮 | 作者执行后逐张过目 |

> 第 3 条不是文案问题：**上架页说「机器能验的全绿」而实际不绿，是这个项目最不该有的那种不一致。**

---

## 9. 维护规则

1. 改产品行为 → 先改这份文件，再改商店后台。顺序反过来，后台就成了真相源。
2. 改文案 → 只改这里，不要顺手改 `docs/index.html` 的说法；两者口径相同但读者不同，官网可以长，这里必须短。
3. 新增权限 → 先过 `tools/check-manifest.mjs` 的白名单，再回来加一行理由。白名单外的权限会直接让 `verify` 变红，这是刻意的。
4. 换语言 → `_locales` 加一种，这里加一套；后台的每种语言要分别上传详细描述。
