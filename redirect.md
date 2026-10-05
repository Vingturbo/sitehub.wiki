# SiteHub 自定义跳转页指南

本页面说明 SiteHub 的「自定义跳转页」功能。所有内容以 SiteHub 仓库中的实际代码为准。

---

## 一、这是什么

SiteHub 的卡片点击行为有两种：

**默认行为**：点击卡片，直接在新标签页打开目标网站。

**启用跳转页后**：点击卡片，SiteHub 先弹出一层全屏 iframe，加载你指定的跳转页。你的页面播放动画，然后通过 `postMessage` 通知 SiteHub。SiteHub 收到信号后打开目标网站，关闭 iframe。

如果 SiteHub 在 10 秒内没有收到信号，会强制打开目标网站并关闭 iframe。

---

## 二、如何启用

在提交网站的 Issue 表单中，有一个可选字段：

**自定义跳转页 URL**

填写你的跳转页完整地址（必须以 `http://` 或 `https://` 开头）。

该 URL 会被 SiteHub 的收录脚本校验：
- 长度不超过 500 字符
- 使用 `curl` 请求，返回 HTTP 200 才通过

校验不通过，整个收录请求被拒绝，Issue 收到失败回复。

---

## 三、SiteHub 传给你的参数

当用户点击卡片、SiteHub 弹出 iframe 时，会在你的跳转页 URL 后面附加以下参数。

### 参数列表

| 参数 | 类型 | 来源 | 说明 |
| :--- | :--- | :--- | :--- |
| `x` | 整数 | `img.getBoundingClientRect().left` | 图标左上角的视口 X 坐标（像素） |
| `y` | 整数 | `img.getBoundingClientRect().top` | 图标左上角的视口 Y 坐标（像素） |
| `w` | 整数 | `img.getBoundingClientRect().width` | 图标宽度（像素） |
| `h` | 整数 | `img.getBoundingClientRect().height` | 图标高度（像素） |
| `icon` | 字符串 | `img.src` | 图标 URL。若用户未填图标，是内联 SVG 的 data URI |
| `color` | 字符串 | `site.color \|\| '#0F0F0F'` | 主题色，用户未填时为 `#0F0F0F` |
| `url` | 字符串 | `site.url` | 目标网站的完整 URL |
| `name` | 字符串 | `site.name \|\| ''` | 网站名称，可能为空字符串 |
| `desc` | 字符串 | `site.description \|\| '暂无描述'` | 网站描述，用户未填时为 `暂无描述` |

### 参数拼接方式

SiteHub 使用 `URLSearchParams` 构建参数，然后根据你的跳转页 URL 是否已带 `?` 决定用 `?` 还是 `&` 拼接：

```javascript
var params = new URLSearchParams({
    x: Math.round(rect.left),
    y: Math.round(rect.top),
    w: Math.round(rect.width),
    h: Math.round(rect.height),
    icon: img.src,
    color: site.color || '#0F0F0F',
    url: url,
    name: site.name || '',
    desc: site.description || "暂无描述"
});
var sep = redirectUrl.indexOf('?') >= 0 ? '&' : '?';
redirectUrl += sep + params.toString();
```

`URLSearchParams` 会自动对值进行 URL 编码。中文、空格、斜杠、冒号等字符都会被转义，你在页面里用 `URLSearchParams.get()` 读取时会自动解码。

### 坐标说明

`x`、`y` 来自 `getBoundingClientRect()`，是**视口坐标**，相对于浏览器窗口左上角，不随页面滚动变化。

如果你的跳转页里用 `position: fixed` 定位元素，可以直接套用这两个值。如果用 `position: absolute`，需要自己加上滚动偏移。

SiteHub 在弹出 iframe 时会锁定父页面滚动（见下方第八节），所以视口坐标在动画期间是稳定的。

### `icon` 的两种形态

- 用户填了图标：`icon` 是图标的完整 URL
- 用户没填图标：`icon` 是内联 SVG 的 data URI，格式为 `data:image/svg+xml;charset=utf-8,...`

两种都可以直接塞进 `<img>` 的 `src` 属性，浏览器都能渲染。

---

## 四、你的跳转页需要做什么

只有一件事：**在动画播放完毕后，通知 SiteHub 可以跳转了。**

```javascript
window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
```

### 信号格式

- 消息类型：对象
- 必须包含 `type` 字段，值为字符串 `'sitehub-redirect-ready'`
- 目标源写 `'*'`（SiteHub 不校验来源）

### 什么时候发

完全由你决定：
- 动画播完后
- 倒计时结束时
- 用户点击按钮后
- 页面加载完立刻执行

SiteHub 只关心"收到信号"，不关心你什么时候发。

### 读取参数

```javascript
var p = new URLSearchParams(window.location.search);
var x = parseInt(p.get('x'));
var y = parseInt(p.get('y'));
var w = parseInt(p.get('w'));
var h = parseInt(p.get('h'));
var iconUrl = p.get('icon') || '';
var color = p.get('color') || '#0F0F0F';
var targetUrl = p.get('url');
var siteName = p.get('name') || '';
var desc = p.get('desc') || '';
```

`URLSearchParams.get()` 会自动解码，拿到的都是正常字符串。

---

## 五、背景怎么处理

SiteHub 的 iframe 容器和 iframe 本身都设置了 `background: transparent`：

```html
<div id="redirect-modal" style="...background:transparent;...">
    <iframe id="redirect-iframe" src="about:blank" sandbox="allow-scripts"
        style="...background:transparent;">
    </iframe>
</div>
```

但这只保证**容器**透明。你的页面本身会被浏览器赋予一个**默认的白色背景**，除非你显式声明。

### 三种选择

| 你想要的效果 | 你的 CSS 应该怎么写 |
| :--- | :--- |
| 完全透明，露出 SiteHub 背景 | `html, body { background: transparent; }` |
| 半透明，叠加在 SiteHub 上 | `html, body { background: rgba(0, 0, 0, 0.5); }` |
| 完全不透明，遮住 SiteHub | `html, body { background: #000; }` 或任意颜色 |

**注意**：`html` 和 `body` 都要写。浏览器可能把默认白色背景渲染到 `html` 上，只写 `body` 不一定有效。

---

## 六、`postMessage` 的技术细节

### 为什么用 `window.parent`

你的跳转页被加载在 iframe 里。`window.parent` 指向包含你的 iframe 的父窗口，也就是 SiteHub 页面。

用 `window.postMessage` 会发给自己，SiteHub 收不到。

### 为什么目标源写 `'*'`

SiteHub 不校验来源。你的跳转页来自任意域名，SiteHub 无法预知，因此只能用 `'*'` 作为目标源。

### SiteHub 端的监听逻辑

```javascript
window.addEventListener('message', function (event) {
    if (event.data && event.data.type === 'sitehub-redirect-ready') {
        forceRedirect();
    }
});
```

SiteHub 只检查 `event.data.type`，不校验 `event.origin` 和 `event.source`。这意味着：

- 任何 iframe 里的页面都能发这个信号
- 任何打开 SiteHub 的窗口都能通过 `window.opener` 发这个信号

但最坏结果只是"提前触发跳转"，跳转目标由 SiteHub 内部的 `redirectTarget` 决定，攻击者无法改变。这不构成安全威胁。

---

## 七、10 秒超时机制

SiteHub 在弹出 iframe 时启动一个 10 秒定时器：

```javascript
redirectTimer = setTimeout(forceRedirect, 10000);
```

10 秒内无论是否收到信号，`forceRedirect()` 都会被执行，强制跳转并关闭 iframe。

### 为什么需要这个

- 你的页面写错了，信号一直没发
- 你的页面被浏览器拦截，iframe 里一片空白
- 你的页面依赖的外部资源加载失败
- 你的页面服务器挂了

10 秒是保底，不是建议时长。**你的动画总时长建议控制在 5 秒以内。**

---

## 八、滚动锁定

SiteHub 在弹出 iframe 时会锁定父页面滚动：

```javascript
var scrollY = window.scrollY;
document.body.style.overflow = 'hidden';
document.body.style.position = 'fixed';
document.body.style.top = -scrollY + 'px';
document.body.style.width = '100%';
```

`forceRedirect()` 里解锁：

```javascript
var scrollY = -parseInt(document.body.style.top || '0');
document.body.style.overflow = '';
document.body.style.position = '';
document.body.style.top = '';
document.body.style.width = '';
window.scrollTo(0, scrollY);
```

### 对你的影响

**视口坐标稳定**。因为滚动被锁住，`x`、`y` 在动画期间不会因为页面滚动而失效。

**滚动条会消失**。桌面端滚动条消失会让视口变宽，如果你在动画里做基于 `vw` 的定位，位置会自动适应。

---

## 九、按下 P 键跳过

SiteHub 在弹出 iframe 期间监听键盘：

```javascript
window.addEventListener('keydown', function (e) {
    if (e.key.toLowerCase() === 'p') {
        if (redirectTimer) {
            forceRedirect();
        }
    }
});
```

### 效果

- 动画播放中按 `P` 或 `p`：立即跳转，跳过剩余动画
- 平时按 `P`：无效果（`redirectTimer` 为 `null`）

### 一个限制

如果用户的焦点落在 iframe 内部（比如点进了你的页面），父页面的 `keydown` 监听器收不到这个事件。用户需要先点一下 iframe 外面才能让 P 键生效。

这是浏览器跨源 iframe 的硬性行为，无法绕过。

---

## 十、iframe 的 `sandbox` 限制

SiteHub 用以下 `sandbox` 属性加载你的页面：

```html
<iframe sandbox="allow-scripts" ...></iframe>
```

**只开启了 `allow-scripts`，没有开启 `allow-same-origin`。**

### 对你的影响

| 能力 | 是否可用 |
| :--- | :--- |
| 运行 JavaScript | ✅ |
| 加载自己的图片、样式、脚本 | ✅ |
| 通过 `postMessage` 与父页面通信 | ✅ |
| 读写自己的 localStorage | ❌ |
| 读写自己的 cookie | ❌ |
| 访问父页面的 DOM | ❌ |
| 通过 `window.frameElement` 拿到自己所在的 iframe | ❌ |
| 移除自己的 sandbox 属性 | ❌ |

### 为什么去掉 `allow-same-origin`

如果开启，当你的跳转页恰好和 SiteHub 同源时，iframe 里的脚本可以通过 `window.parent.document` 访问父页面，甚至通过 `window.frameElement` 移除自己的 `sandbox` 属性，突破隔离。

去掉之后，iframe 里的页面被赋予一个唯一的、空白的 origin，无法访问任何同源资源。

### 你需要做的

如果你的动画依赖 localStorage 或 cookie，**需要改成用 URL 参数传递状态**，或者用 `postMessage` 与父页面通信。

对于「播放动画然后跳转」这个场景，不使用存储 API 完全没有影响。

---

## 十一、完整示例：从卡片位置放大铺满屏幕

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <style>
        html, body {
            margin: 0;
            height: 100%;
            background: transparent;
            overflow: hidden;
        }
        #grow {
            position: fixed;
            object-fit: cover;
            border-radius: 8px;
            transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
        }
    </style>
</head>
<body>
    <img id="grow" src="">
    <script>
        var p = new URLSearchParams(window.location.search);
        var x = parseInt(p.get('x'));
        var y = parseInt(p.get('y'));
        var w = parseInt(p.get('w'));
        var h = parseInt(p.get('h'));
        var iconUrl = p.get('icon');
        var color = p.get('color') || '#0F0F0F';

        var img = document.getElementById('grow');
        img.src = iconUrl;
        img.style.left = x + 'px';
        img.style.top = y + 'px';
        img.style.width = w + 'px';
        img.style.height = h + 'px';
        img.style.background = color;

        requestAnimationFrame(function () {
            img.style.left = '0';
            img.style.top = '0';
            img.style.width = '100vw';
            img.style.height = '100vh';
            img.style.borderRadius = '0';
        });

        setTimeout(function () {
            window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
        }, 900);
    </script>
</body>
</html>
```

### 关键点

- `requestAnimationFrame` 让浏览器先渲染初始状态，再触发 transition。不加这层，浏览器会把两个状态合并，动画不会播。
- `setTimeout` 的时长要比 transition 稍长（0.8s → 0.9s），保证动画播完再发信号。

---

## 十二、最小可用示例：3 秒倒计时

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <style>
        html, body {
            margin: 0;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
        }
        h1 {
            color: #fff;
            font-family: sans-serif;
            font-size: 6rem;
            display: flex;
            align-items: center;
            justify-content: center;
            height: 100%;
            margin: 0;
        }
    </style>
</head>
<body>
    <h1 id="countdown">3</h1>
    <script>
        var n = 3;
        var el = document.getElementById('countdown');
        var timer = setInterval(function () {
            n--;
            if (n > 0) {
                el.textContent = n;
            } else {
                clearInterval(timer);
                window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
            }
        }, 1000);
    </script>
</body>
</html>
```

---

## 十三、常见问题

### 为什么我的页面一片空白？

最常见的原因是**你的服务器禁止页面被 iframe 嵌套**。

检查你的服务器响应头里有没有 `X-Frame-Options: DENY` 或 `SAMEORIGIN`。如果有，需要去掉或者改成允许 SiteHub 的域名嵌套。

### 为什么背景是白的？

浏览器默认会给 iframe 里的文档一个白色背景。想透出 SiteHub 的背景，需要在你的 CSS 里写：

```css
html, body {
    background: transparent;
}
```

只写 `body` 不够，`html` 也要写。

### `postMessage` 写了但没反应？

确认两点：
1. `event.data.type` 是否严格等于 `'sitehub-redirect-ready'`
2. 是否用的是 `window.parent.postMessage`，不是 `window.postMessage`

### 动画最长能播多久？

SiteHub 在 10 秒后强制跳转。建议动画总时长控制在 5 秒以内。

### 可以用 localStorage 吗？

不能。SiteHub 的 iframe 只开启了 `allow-scripts`，没有 `allow-same-origin`，你的页面无法访问 localStorage 和 cookie。

### P 键跳过功能需要我做什么吗？

不需要。P 键由 SiteHub 父页面处理。但如果用户的焦点落在你的 iframe 内部，父页面收不到键盘事件。你可以选择在自己的页面里也监听 P 键，然后主动 `postMessage`：

```javascript
window.addEventListener('keydown', function (e) {
    if (e.key.toLowerCase() === 'p') {
        window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
    }
});
```

但这不是必须的。

---

## 十四、安全边界

### SiteHub 对你的信任

- SiteHub 会从服务端 `curl` 你的跳转页 URL，只验证 HTTP 200，**不会执行你的页面代码**
- SiteHub 只监听 `{ type: 'sitehub-redirect-ready' }` 这一种信号
- SiteHub 不校验信号来源

### 你对 SiteHub 的影响范围

- 你可以在 iframe 里运行任意 JavaScript
- 你不能访问 SiteHub 的 DOM、localStorage、cookie
- 你不能移除自己的 sandbox 属性
- 你不能弹窗、全屏、打开新窗口

### 信号伪造的边界

任何页面都能伪造 `{ type: 'sitehub-redirect-ready' }` 信号，但最坏结果只是"提前触发跳转"。跳转目标由 SiteHub 内部的 `redirectTarget` 决定，外部无法篡改。

---

## 十五、总结

要写一个跳转页，你只需要：

1. **写一个 HTML 页面**，用参数里的 `x`、`y`、`w`、`h`、`icon`、`color`、`url`、`name`、`desc` 做动画
2. **在合适的时候执行**：`window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');`
3. **把 URL 填到 Issue 里**

SiteHub 会在 10 秒内等待你的信号，超时自动跳转。滚动锁定、P 键跳过、iframe 隔离都由 SiteHub 处理，你不需要操心。