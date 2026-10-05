# SiteHub 页面加载流程

本页面详细说明 SiteHub 前端页面（`index.html`）从用户打开页面到完全可用的完整过程。所有内容以 SiteHub 仓库中的实际代码为准。

---

## 一、加载流程总览

```
用户打开页面
    ↓
HTML 解析（<head> + <body>）
    ↓
CSS 应用
    ↓
<script> 执行
    ↓
注册两个全局事件监听器（message、keydown）
    ↓
声明变量与函数
    ↓
等待字体加载（最多 2 秒）
    ↓
启动：显示 body + 加载数据 + 启动打字机
    ↓
数据加载完成 → 渲染卡片列表
    ↓
页面完全可用
```

---

## 二、初始状态：body 不可见

SiteHub 的 `body` 带有这条 CSS：

```css
body {
    visibility: hidden;
}
```

**效果**：HTML 解析完成后，body 及其所有子元素**不渲染**，用户看到的是浏览器默认背景（通常是白色）。

**目的**：防止 Unifont 字体加载完成前，页面先用 fallback 字体渲染，然后突然切换，产生视觉闪烁（FOUT，Flash of Unstyled Text）。

---

## 三、`<head>` 中的资源

### 图标（favicon）

```html
<link rel="icon" type="image/png" sizes="16x16" href="./favicon-16.png">
<link rel="icon" type="image/png" sizes="32x32" href="./favicon-32.png">
...
<link rel="icon" type="image/png" sizes="4096x4096" href="./favicon-4096.png">
```

SiteHub 提供了从 16×16 到 4096×4096 共 9 个尺寸的图标。浏览器会根据显示场景（标签页、书签栏、任务栏等）自动选择最合适的尺寸。

### 字体

```css
@font-face {
    font-family: 'Unifont';
    src: local('Unifont'), url('./unifont-17.0.05.woff2') format('woff2');
    font-display: swap;
}
```

**`src` 的加载顺序**：

1. **`local('Unifont')`**：先在用户系统里查找名为 `Unifont` 的已安装字体
2. **`url('./unifont-17.0.05.woff2')`**：找不到就从同目录下载 WOFF2 文件

`local()` 命中时，浏览器同步加载本地字体，**零网络请求，零延迟**。

`local()` 未命中时，从 `./unifont-17.0.05.woff2` 下载。相对路径是相对于 `index.html` 的位置。

**`font-display: swap`**：

- 字体加载期间，用 fallback 字体（这里是 `monospace`）渲染文本
- 字体加载完成后，切换到 Unifont
- 如果字体加载失败，永远用 fallback

**这个属性在 SiteHub 里的作用有限**，因为 body 是 `visibility: hidden`，字体的渲染结果用户根本看不到。它主要影响后续内容的布局计算。

---

## 四、HTML 结构

body 里的元素按顺序：

```html
<div id="redirect-modal">...</div>
<h1>sitehub-个人网站聚合平台</h1>
<div class="text-print-wrapper">
    <p id="text-print">Hello World!</p>
</div>
<div>
    <h4><a href="./quid-pro-quo.html">致那些...</a></h4>
</div>
<ul class="site-list" id="site-list"></ul>
<footer class="footer">...</footer>
<script>...</script>
```

### `#redirect-modal`

跳转页 iframe 的容器。初始状态是 `display: none`，只有用户点击带 `redirect_url` 的卡片时才显示。

### `#text-print`

打字机效果的目标元素。初始内容是 `Hello World!`，但 `typeWriter()` 函数启动后会立即清空它。

**注意**：因为 `body` 是 `visibility: hidden`，用户看不到 `Hello World!`。

### `#site-list`

卡片列表的容器。初始为空。`main()` 函数会把卡片逐个 `appendChild` 进去。

---

## 五、JavaScript 执行顺序

`<script>` 标签在 body 末尾，此时 DOM 已经解析完毕，可以直接操作元素。

### 第一步：注册 `message` 监听

```javascript
window.addEventListener('message', function (event) {
    if (event.data && event.data.type === 'sitehub-redirect-ready') {
        forceRedirect();
    }
});
```

监听来自 iframe 的跳转信号。任何 iframe 里的页面通过 `window.parent.postMessage()` 发来 `{ type: 'sitehub-redirect-ready' }`，就调用 `forceRedirect()`。

只注册一次，全局生效。

### 第二步：注册 `keydown` 监听

```javascript
window.addEventListener('keydown', function (e) {
    if (e.key.toLowerCase() === 'p') {
        if (redirectTimer) {
            forceRedirect();
        }
    }
});
```

监听键盘按下的 P 键。**只有 `redirectTimer` 不为 null（即 iframe 正在显示）时才响应**。

平时按 P 键不会有任何反应。

**注意**：如果用户的焦点在 iframe 内部，这个监听器收不到事件。用户需要先点击 iframe 外部区域。

### 第三步：声明变量

```javascript
var siteList = document.getElementById('site-list');
var BASE_URL = window.location.protocol === 'file:'
    ? 'https://v4.gh-proxy.org/https://github.com/Vingturbo/sitehub/blob/main/'
    : './';

var allSites = [];
var redirectTimer = null;
var redirectTarget = null;
```

**`BASE_URL` 的判断**：

| 打开方式 | `window.location.protocol` | `BASE_URL` |
| :--- | :--- | :--- |
| 本地双击打开 | `file:` | `https://v4.gh-proxy.org/https://github.com/Vingturbo/sitehub/blob/main/` |
| 线上部署 | `https:` | `./` |

**为什么本地用代理地址**：本地打开 `index.html` 时，浏览器的 `file://` 协议不允许 `fetch('./index.txt')`。必须走完整的网络地址。`v4.gh-proxy.org` 是一个 GitHub 文件代理，用来加速 raw.githubusercontent.com 的访问。

**线上为什么用 `./`**：`./` 是相对路径，会请求同域名下的文件。Cloudflare Pages 上，`./index.txt` 就是 `https://web-site-hub.pages.dev/index.txt`。

### 第四步：声明函数

`handleCardClick`、`forceRedirect`、`main`、`showRetry`、`sleep`、`typeWriter`、`start` 都是函数声明，在这个阶段被提升到作用域顶部，但**不执行**。

### 第五步：等待字体加载

```javascript
if (document.fonts && document.fonts.load) {
    document.fonts.load('1em Unifont').then(start).catch(start);
}
setTimeout(start, 2000);
```

两个并行的启动路径：

**路径 A**：`document.fonts.load('1em Unifont')` 返回一个 Promise，字体加载完或加载失败时 resolve。resolve 后调用 `start()`。

**路径 B**：`setTimeout(start, 2000)`，2 秒后无条件调用 `start()`。

`start()` 内部有 `started` 标志，两条路径谁先到，谁生效，另一个被忽略。

**为什么要等字体**：

- 字体加载很快（本地命中或缓存命中）：立即启动，无闪烁
- 字体加载很慢（首次访问，网络慢）：最多等 2 秒，然后启动，用 fallback 字体渲染
- 字体加载失败：Promise 会 reject，`.catch(start)` 也调用 `start()`

**`document.fonts` 兼容性**：现代浏览器全支持。极老的浏览器没有这个 API，`if` 判断跳过，直接走 2 秒兜底。

---

## 六、`start()` 函数

```javascript
var started = false;
function start() {
    if (started) return;
    started = true;
    document.body.style.visibility = 'visible';
    main();
    typeWriter();
}
```

三步：

### 1. 显示 body

```javascript
document.body.style.visibility = 'visible';
```

把之前 `visibility: hidden` 的 body 设为可见。**这是用户第一次看到页面的时刻**。

此时：

- 背景图（`background.webp`）显示
- `<h1>` 显示
- 打字机区域显示 `Hello World!`
- `quid-pro-quo.html` 的链接显示
- 卡片列表还是空的

### 2. 启动 `main()`（异步）

```javascript
main();
```

`main()` 是 `async` 函数，调用后立即返回一个 Promise，不阻塞后续代码。

`main()` 内部做的事：

1. 清空 `#site-list`
2. `fetch` `index.txt`，拿到所有分片前缀
3. 用 `Promise.all` 并发 `fetch` 所有 `data/*.jsonl`
4. 逐行解析 JSONL，存入 `allSites`
5. 遍历 `allSites`，为每个站点创建 `<li>` 并 `appendChild` 到 `#site-list`

### 3. 启动 `typeWriter()`（异步）

```javascript
typeWriter();
```

也是 `async` 函数，调用后立即返回。内部是一个无限循环：

1. `fetch` `say.txt`
2. 按行分割，过滤空行
3. 随机选一行
4. 逐字打印（每字 120ms）
5. 停顿 2 秒
6. 逐字删除（每字 50ms）
7. 回到第 3 步

**如果 `say.txt` 加载失败**：`if (!res.ok) return;` 直接退出，不报错，不影响其他功能。

---

## 七、数据加载的并发结构

`main()` 里的核心：

```javascript
var promises = prefixes.map(prefix =>
    fetch(`${BASE_URL}data/${prefix}.jsonl`).then(res => res.text())
);
var texts = await Promise.all(promises);
```

**`prefixes.map(...)`**：为每个前缀创建一个 Promise。每个 Promise 内部发起一次 `fetch`。

**`Promise.all(promises)`**：等所有 fetch 完成。总耗时取决于最慢的那个，不是求和。

**为什么并发快**：

| 分片数 | 串行耗时（每次 100ms） | 并发耗时 |
| :--- | :--- | :--- |
| 1 | 100ms | 100ms |
| 6 | 600ms | 100ms |
| 20 | 2000ms | 100ms |

**如果某个分片 fetch 失败**：

```javascript
fetch(`${BASE_URL}data/${prefix}.jsonl`).then(res => res.text())
```

`fetch` 只在网络层失败（断网、DNS 解析失败）时 reject。如果服务器返回 404，`fetch` 依然 resolve，`res.text()` 返回 `"404: Not Found"` 之类的文本。

然后 `text.split('\n')` 会把这段文本当作 JSONL 解析，`JSON.parse` 会抛异常。整个 `main()` 被 `try...catch` 捕获，进入 `showRetry()`，整个页面显示"加载失败，点击重试"。

**没有 try/catch 的 JSON.parse**：`main()` 里的 `JSON.parse` 没有逐个 try/catch，所以只要有一个分片里有一行非法 JSON，整个 `main()` 就会失败。

---

## 八、卡片渲染

```javascript
allSites.forEach(function (site) {
    var li = document.createElement('li');

    var a = document.createElement('a');
    a.className = 'card';
    a.href = 'javascript:void(0)';
    a.addEventListener('click', function (e) {
        e.preventDefault();
        handleCardClick(site.url, this);
    });

    // ...创建 img、textDiv、nameEl、descEl、skipLink...

    textDiv.appendChild(nameEl);
    textDiv.appendChild(descEl);
    a.appendChild(img);
    a.appendChild(textDiv);
    li.appendChild(a);
    a.appendChild(skipLink);
    siteList.appendChild(li);
});
```

每个站点的渲染流程：

1. 创建 `<li>`
2. 创建 `<a class="card">`，绑定点击事件
3. 创建 `<img class="icon">`，处理 `onerror` 兜底
4. 创建 `<div class="site-text">`，里面包含名称和描述
5. 创建 `<span class="skip-link">`，"直接跳转↗"
6. 组装：`textDiv` 放进 `a`，`a` 放进 `li`，`skipLink` 也放进 `a`
7. `li` 追加到 `#site-list`

**性能**：`appendChild` 逐个添加，每次都会触发浏览器的重排。对于几十个站点，性能无感。对于上千个，会有可感知的卡顿。SiteHub 目前的量级完全无所谓。

**图片加载**：

```javascript
img.src = site.icon || defaultIcon;

img.onerror = function () {
    this.onerror = null;
    this.src = defaultIcon;
};
```

- 用户填了图标：`img.src` 是用户的图标 URL
- 用户没填图标：`img.src` 是内联 SVG 的 data URI
- 用户填了但加载失败：`onerror` 把 `src` 换成默认 SVG

`this.onerror = null` 是防止死循环（如果默认图也加载失败，不再触发 onerror）。

---

## 九、打字机效果

```javascript
async function typeWriter() {
    var p = document.getElementById('text-print');
    if (!p) return;

    try {
        var res = await fetch(`${BASE_URL}say.txt`);
        if (!res.ok) return;
        var text = await res.text();

        var lines = text.split('\n').map(s => s.trim()).filter(s => s !== '');
        if (lines.length === 0) return;
        p.textContent = '';

        while (true) {
            var randomLine = lines[Math.floor(Math.random() * lines.length)];
            for (var i = 0; i < randomLine.length; i++) {
                p.textContent += randomLine.charAt(i);
                await sleep(120);
            }
            await sleep(2000);
            var original = p.textContent;
            for (var j = 0; j < original.length; j++) {
                p.textContent = original.slice(0, -j - 1);
                await sleep(50);
            }
            p.textContent = '';
        }
    } catch (e) {
        console.error('打字机加载失败:', e);
    }
}
```

**逐字打印**：每次循环 `await sleep(120)`，每字 120ms。

**停顿**：打印完一句后 `await sleep(2000)`，停 2 秒。

**逐字删除**：每次 `await sleep(50)`，每字 50ms。

**循环**：`while (true)` 无限循环，永远不会退出。

**`#text-print` 的高度约束**：CSS 里 `max-height: 6em` 和 `-webkit-line-clamp: 4` 保证无论文本多长，元素最多占 4 行。超出部分被截断并显示省略号。外层 `.text-print-wrapper` 固定 6em 高度，防止页面布局跳动。

---

## 十、加载失败的处理

```javascript
function showRetry(err) {
    const ul = document.getElementById('site-list');
    ul.innerHTML = '';

    const li = document.createElement('li');
    const a = document.createElement('a');
    a.href = 'javascript:void(0)';
    a.textContent = '加载失败，点击重试';
    a.style.cursor = 'pointer';
    a.style.color = '#fff';
    a.style.textDecoration = 'underline';

    a.addEventListener('click', function (e) {
        e.preventDefault();
        window.location.reload();
    });

    li.appendChild(a);
    ul.appendChild(li);
}
```

**触发条件**：`main()` 里的任何一步抛异常（`index.txt` 404、JSONL 解析失败、网络中断等）。

**显示效果**：清空 `#site-list`，插入一条"加载失败，点击重试"的链接。点击后 `window.location.reload()` 重新加载整个页面。

**注意**：`showRetry` 只在 `main()` 里被调用。`typeWriter()` 失败不触发 `showRetry`。

---

## 十一、页面完全可用的标志

**用户视角**：

- 背景图显示
- 标题显示
- 打字机开始逐字打印
- 卡片列表出现

**技术视角**：

| 条件 | 状态 |
| :--- | :--- |
| `document.body.style.visibility === 'visible'` | ✅ |
| `#site-list` 有子元素 | ✅ |
| `#text-print` 内容非空 | ✅ |
| `redirectTimer === null` | ✅（没有 iframe 显示） |
| `allSites.length > 0` | ✅ |

---

## 十二、完整时序图

```
T=0ms      浏览器开始解析 index.html
T≈10ms     HTML 解析完成，DOM 树建立
           CSS 应用，body 因 visibility:hidden 不可见
           <script> 开始执行
T≈15ms     注册 message 监听器
           注册 keydown 监听器
           声明变量和函数
T≈20ms     调用 document.fonts.load('1em Unifont')
           调用 setTimeout(start, 2000)
T=20~2000ms 等待字体加载
           ├─ 本地命中：立即 resolve
           ├─ 网络下载：等待完成
           └─ 2秒超时：setTimeout 触发
T=start()  document.body.style.visibility = 'visible'
           main() 启动（异步）
           typeWriter() 启动（异步）
T+50ms     fetch index.txt 完成
           fetch 所有 data/*.jsonl 并发启动
T+100ms    所有 JSONL 完成
           解析完成，allSites 填充
           开始逐个 appendChild 卡片
T+150ms    所有卡片渲染完成
           typeWriter 打印第一个字
T+150ms    页面完全可用
```

---

## 十三、缓存与重复访问

**首次访问**：

- 所有资源从网络加载
- 字体、背景图、JSONL 都走一遍 HTTP

**后续访问**：

- 浏览器缓存命中，直接读本地
- Cloudflare Pages / GitHub Pages 的 CDN 缓存命中
- 加载速度显著提升

**缓存失效**：

- 用户强制刷新（Ctrl+Shift+R）：绕过所有缓存
- 资源 URL 变化：视为新资源
- 缓存过期：`Cache-Control` 头决定

SiteHub 没有显式设置 `Cache-Control`，依赖托管平台的默认行为。

---

## 十四、性能瓶颈

| 阶段 | 可能瓶颈 |
| :--- | :--- |
| 字体加载 | 首次访问需下载 `unifont-17.0.05.woff2`（约 1MB） |
| `index.txt` | 极小，通常 < 1KB |
| `data/*.jsonl` | 与分片数量成正比，但每个分片很小 |
| 图标加载 | 取决于用户图标服务器的响应速度 |
| 卡片渲染 | 与站点数量成正比，几十个站点无感 |

**最大瓶颈通常是字体**。1MB 的 WOFF2 在慢速网络下可能要几秒。这就是为什么要用 `local()` 优先。

---

## 十五、一个已知限制

**本地双击打开时，`BASE_URL` 走代理地址**：

```javascript
var BASE_URL = window.location.protocol === 'file:'
    ? 'https://v4.gh-proxy.org/https://github.com/Vingturbo/sitehub/blob/main/'
    : './';
```

如果 `v4.gh-proxy.org` 挂了，本地测试就打不开数据。线上不受影响。

**代理地址返回的是 HTML 页面而非纯文本**：`https://v4.gh-proxy.org/https://github.com/Vingturbo/sitehub/blob/main/index.txt` 返回的是 GitHub 的 HTML 页面（含有 `index.txt` 内容），而不是纯文本。但 SiteHub 的 `fetch` 拿到后会当作纯文本解析。**这实际上会导致本地测试时 `index.txt` 解析错误**。

如果你本地测试时 `main()` 失败，多半是这个原因。改用 GitHub 的 raw 地址：

```javascript
'https://raw.githubusercontent.com/Vingturbo/sitehub/main/'
```

或者直接用本地 HTTP 服务器（如 `python -m http.server`）打开 `index.html`，走 `./` 分支。

---

## 十六、总结

SiteHub 的加载流程可以概括为：

1. **HTML 解析** → body 隐藏
2. **字体加载** → 等待最多 2 秒
3. **显示 body** → 用户第一次看到页面
4. **并行加载** → 数据（main）和打字机（typeWriter）同时启动
5. **渲染卡片** → 逐个 appendChild
6. **完全可用** → 打字机运行，卡片可点击