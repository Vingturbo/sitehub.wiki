# SiteHub 自定义跳转页指南

本页面说明如何使用 SiteHub 的「自定义跳转页」功能。

---

## 一、这是什么

默认情况下，用户点击你在 SiteHub 上的卡片，会直接在新标签页打开你的网站。

如果你填写了「自定义跳转页 URL」，点击流程会变成：

```
用户点击卡片
    ↓
SiteHub 弹出一层全屏 iframe
    ↓
加载你的跳转页
    ↓
你的页面播放动画
    ↓
你的页面发一个信号
    ↓
SiteHub 跳转到你的网站
```

如果 10 秒内 SiteHub 没有收到信号，会自动强制跳转。

---

## 二、如何启用

在提交网站的 Issue 表单里，找到这个字段：

> **自定义跳转页 URL**
> 可选，留空则直接跳转网站首页
> 例如：`https://你的网站.com/redirect.html`

填写你的跳转页地址。SiteHub 会在收录前验证这个 URL 是否可访问（HTTP 200），打不开会被拒绝收录。

**注意**：
- 必须是完整的 URL，以 `http://` 或 `https://` 开头
- 必须能返回 HTTP 200
- 你的服务器**不能**设置 `X-Frame-Options: DENY` 或 `SAMEORIGIN`，否则无法被 iframe 嵌套

---

## 三、跳转页需要做什么

**核心只有一件事**：在动画播放完毕后，通知 SiteHub 可以跳转了。

```javascript
window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
```

这行代码什么时候执行，完全由你决定：
- 动画播完后
- 倒计时结束时
- 用户点击按钮后
- 页面加载完立刻执行

---

## 四、SiteHub 传给你的参数

SiteHub 会在你的跳转页 URL 后面附加这些参数：

| 参数 | 类型 | 说明 |
| :--- | :--- | :--- |
| `x` | 整数 | 图标左上角在视口里的 X 坐标（像素） |
| `y` | 整数 | 图标左上角在视口里的 Y 坐标（像素） |
| `w` | 整数 | 图标宽度（像素） |
| `h` | 整数 | 图标高度（像素） |
| `icon` | 字符串 | 图标地址。用户没填图标时，这里是内联 SVG 的 data URI |
| `color` | 字符串 | 主题色，形如 `#1a73e8`。用户没填时默认是 `#0F0F0F` |
| `name` | 字符串 | 网站名称（必填字段，一定有值） |
| `desc` | 字符串 | 网站简介。用户没填时是空字符串 |
| `url` | 字符串 | 目标网站的 URL |

**读取方式**：

```javascript
var p = new URLSearchParams(window.location.search);
var x = parseInt(p.get('x'));
var y = parseInt(p.get('y'));
var w = parseInt(p.get('w'));
var h = parseInt(p.get('h'));
var iconUrl = p.get('icon') || '';
var color = p.get('color') || '#0F0F0F';
var siteName = p.get('name') || '';
var desc = p.get('desc') || '';
var targetUrl = p.get('url');
```

`URLSearchParams.get()` 会自动解码，拿到的是正常字符串。

**关于坐标系**：`x`、`y` 是**视口坐标**，相对于浏览器窗口左上角，不随页面滚动变化。如果你的动画元素用 `position: fixed`，直接套用即可。

---

## 五、背景怎么处理

你的页面被 iframe 加载时，浏览器**默认会赋予它一个白色背景**。所以：

| 你想要的效果 | CSS 写法 |
| :--- | :--- |
| 完全透明，露出 SiteHub 背景 | `html, body { background: transparent; }` |
| 半透明黑，叠加在 SiteHub 上 | `html, body { background: rgba(0,0,0,0.5); }` |
| 完全不透明 | `html, body { background: #000; }` 或任意颜色 |

**注意**：`html` 和 `body` **都要写**，否则白色背景可能出现在 `html` 上。

SiteHub 那层幕布本身是透明的，不会遮挡你。

---

## 六、Unifont 字体

SiteHub 使用 Unifont 像素字体。如果你想在跳转页里保持视觉一致，可以直接引用 SiteHub 上的字体文件：

```css
@font-face {
    font-family: 'Unifont';
    src: url('https://web-site-hub.pages.dev/unifont-17.0.05.woff2') format('woff2');
    font-display: swap;
}
```

然后：

```css
font-family: 'Unifont', monospace;
```

或者你可以使用任何你喜欢的字体。

---

## 七、最小可用示例

显示 3 秒倒计时，然后跳转。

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

## 八、进阶示例：原地修改卡片文字

这个示例会**在卡片原本的位置**渲染一张一模一样的新卡片，然后把网站名逐字退格，再逐字打出欢迎语，最后跳转。

**效果**：

```
Vingturbo_
Vingturb_
Vingtur_
...
V_
_
欢_
欢迎_
...
欢迎你，陌生人……_
[停顿 0.5s]
[跳转]
```

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <style>
        @font-face {
            font-family: 'Unifont';
            src: url('https://web-site-hub.pages.dev/unifont-17.0.05.woff2') format('woff2');
            font-display: swap;
        }
        html, body {
            margin: 0;
            height: 100%;
            background: transparent;
            overflow: hidden;
        }
        /* 透明遮罩：阻挡用户滚动和点击，防止动画穿模 */
        #overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: transparent;
            z-index: 1;
        }
        #card {
            position: fixed;
            background: #000;
            border-radius: 16px;
            display: flex;
            align-items: center;
            padding: 0 8px;
            box-sizing: border-box;
            color: #fff;
            font-family: 'Unifont', monospace;
            z-index: 2;
        }
        #icon {
            width: 64px;
            height: 64px;
            flex-shrink: 0;
            object-fit: cover;
            border-radius: 8px;
            margin-right: 8px;
        }
        .site-text {
            flex: 1;
            min-width: 0;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            gap: 4px;
            padding: 12px 0;
            box-sizing: border-box;
            text-align: left;
            white-space: nowrap;
            overflow: hidden;
        }
        .site-text h3 {
            font-size: 1rem;
            font-weight: bold;
            margin: 0;
            overflow: hidden;
            text-overflow: ellipsis;
        }
        .site-text p {
            font-size: 0.85rem;
            color: #ccc;
            margin: 0;
            overflow: hidden;
            text-overflow: ellipsis;
        }
    </style>
</head>
<body>
    <div id="overlay"></div>
    <div id="card">
        <img id="icon" src="">
        <div class="site-text">
            <h3 id="name"></h3>
            <p id="desc"></p>
        </div>
    </div>
    <script>
        var p = new URLSearchParams(window.location.search);
        var x = parseInt(p.get('x'));
        var y = parseInt(p.get('y'));
        var w = parseInt(p.get('w'));
        var h = parseInt(p.get('h'));
        var iconUrl = p.get('icon');
        var siteName = p.get('name') || '';
        var desc = p.get('desc') || '';

        var welcomeText = '欢迎你，陌生人……';
        var cursor = '_';
        var interval = 200;

        // 用图标坐标反推卡片位置
        // SiteHub 的 .card padding 是 0 8px，图标左边缘比卡片左边缘多 8px
        var cardH = 80;
        var cardLeft = x - 8;
        var cardTop = y - (cardH - h) / 2;
        var cardW = window.innerWidth - cardLeft * 2;

        var card = document.getElementById('card');
        card.style.left = cardLeft + 'px';
        card.style.top = cardTop + 'px';
        card.style.width = cardW + 'px';
        card.style.height = cardH + 'px';

        document.getElementById('icon').src = iconUrl;
        document.getElementById('desc').textContent = desc || '暂无简介';

        var nameEl = document.getElementById('name');

        if (siteName.length === 0) {
            startTyping();
        } else {
            nameEl.textContent = siteName + cursor;
            var i = siteName.length;
            var deleteTimer = setInterval(function () {
                i--;
                if (i < 0) {
                    clearInterval(deleteTimer);
                    startTyping();
                    return;
                }
                nameEl.textContent = siteName.slice(0, i) + cursor;
            }, interval);
        }

        function startTyping() {
            var j = 0;
            var typeTimer = setInterval(function () {
                j++;
                if (j > welcomeText.length) {
                    clearInterval(typeTimer);
                    setTimeout(function () {
                        window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
                    }, 500);
                    return;
                }
                nameEl.textContent = welcomeText.slice(0, j) + cursor;
            }, interval);
        }
    </script>
</body>
</html>
```

**时间线**：

| 阶段 | 时长 |
| :--- | :--- |
| 逐字删掉网站名（每个字符 200ms） | 取决于名字长度 |
| 逐字打出欢迎语（每个字符 200ms） | 取决于欢迎语长度 |
| 末尾停顿 | 0.5s |

**关键设计**：

1. **卡片位置计算**：SiteHub 只传了图标的坐标，需要用 `cardLeft = x - 8` 反推卡片位置。`8` 是 SiteHub 卡片的左内边距。
2. **透明遮罩 `#overlay`**：占满全屏、`z-index` 高于卡片，但不响应任何点击，纯粹阻挡页面滚动。
3. **卡片背景改黑色**：`#000` 不透明，遮住下面的 SiteHub 卡片，视觉上像是"原来的卡片被原地修改了"。

---

## 九、常见问题

### Q1：为什么我的页面一片空白？

最常见的原因是**你的服务器禁止页面被 iframe 嵌套**。

检查你的服务器响应头里有没有 `X-Frame-Options`。如果有，需要把它去掉，或者改成允许你的域名被嵌套。

另一个可能是你的页面本身有 JS 报错，打开浏览器控制台看看。

### Q2：为什么背景是白的？

浏览器默认会给 iframe 里的文档一个白色背景。如果你想让 SiteHub 的背景透出来，需要在 CSS 里写：

```css
html, body {
    background: transparent;
}
```

只写 `body` 不够，`html` 也要写。

### Q3：`postMessage` 写了但没反应？

确认两点：
1. `event.data.type` 是否严格等于 `'sitehub-redirect-ready'`。
2. 是否用的是 `window.parent.postMessage`，不是 `window.postMessage`。

### Q4：动画最长能播多久？

SiteHub 会在弹出 iframe 时启动 **10 秒**倒计时。10 秒一到，强制跳转。

建议动画总时长控制在 5 秒以内。

### Q5：卡片位置对不上怎么办？

如果你在 SiteHub 上传的图标坐标是 `x`、`y`，你的卡片应该渲染在：

```javascript
cardLeft = x - 8;   // 8 是 SiteHub 卡片的左内边距
cardTop = y - (80 - h) / 2;   // 80 是卡片高度，h 是图标高度
```

如果还是偏，把 `8` 调一下。这是 SiteHub 的 CSS 决定的。

### Q6：可以在跳转页里放音效吗？

技术上可以，但不建议。现代浏览器对 iframe 里的音频自动播放限制很严，大概率不会响。而且用户点击卡片时没有心理预期，突然出声体验很差。

### Q7：可以传更多参数吗？

目前 SiteHub 只传上面列出的 9 个参数。如果你需要更多信息（比如卡片的完整尺寸），需要修改 SiteHub 前端代码。这属于定制范围，不在默认功能内。

### Q8：为什么我引用 SiteHub 的字体文件失败了？

如果控制台报 CORS 错误，说明 Cloudflare Pages 没有给字体文件返回 `Access-Control-Allow-Origin` 头。

解决方案：SiteHub 仓库根目录需要有一个 `_headers` 文件：

```
/unifont-17.0.05.woff2
  Access-Control-Allow-Origin: *
```

这需要 SiteHub 管理员配置。如果没配，你可以在跳转页里用系统字体或自己的字体。

---

## 十、安全说明

SiteHub 用 `sandbox="allow-scripts allow-same-origin"` 加载你的页面：

| 允许 | 不允许 |
| :--- | :--- |
| 运行 JavaScript | 修改 SiteHub 顶层页面 |
| 访问自己的 localStorage / cookie | 访问 SiteHub 的 localStorage / cookie |
| 加载自己的资源 | 弹窗、全屏、打开新窗口 |

SiteHub 只监听 `{ type: 'sitehub-redirect-ready' }` 这一种信号。任何人都能发这个信号，但最坏结果只是「提前跳转」，不构成安全威胁。

---

## 十一、测试方法

1. 把你的跳转页保存为本地 HTML 文件，用浏览器直接打开，看动画是否正常。
2. 如果本地测试时没有参数，可以手动在 URL 后面加 `?x=100&y=100&w=64&h=64&name=测试&desc=描述`，看看会不会报错。
3. 在 SiteHub 仓库里新建一个测试 Issue，填写你的跳转页 URL。
4. 等 Actions 处理完（会自动回复）。
5. 打开 SiteHub 前端，找到你的卡片，点击。
6. 观察整个流程，如果没跳转，打开浏览器控制台看报错。

---

## 十二、总结

要写一个跳转页，只需要三步：

1. **写一个 HTML 页面**，用参数里的 `x`、`y`、`w`、`h`、`icon`、`color`、`name`、`desc` 做你想做的动画。
2. **在合适的时候执行**：`window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');`
3. **把 URL 填到 Issue 里**。

剩下的都是你的自由发挥空间。