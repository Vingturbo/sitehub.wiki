# SiteHub 自定义跳转页指南

本页面说明如何使用 SiteHub 的「自定义跳转页」功能。

---

## 一、这是什么

默认情况下，用户点击你在 SiteHub 上的卡片，会直接在新标签页打开你的网站。

如果你填写了「自定义跳转页 URL」，点击流程会变成：

```
用户点击卡片
    ↓
SiteHub 弹出一层全屏页面（iframe）
    ↓
加载你的跳转页
    ↓
你的页面播放动画
    ↓
你的页面发一个信号
    ↓
SiteHub 跳转到你的网站
```

如果 10 秒内 SiteHub 没有收到信号，会自动强制跳转。这是保底机制，防止用户卡住。

---

## 二、如何启用

在提交网站的 Issue 表单里，找到这个字段：

> **自定义跳转页 URL**
> 可选，留空则直接跳转网站首页
> 例如：`https://你的网站.com/redirect.html`

填写你的跳转页地址。SiteHub 会在收录前验证这个 URL 是否可访问（HTTP 200），打不开会被拒绝收录。

---

## 三、跳转页需要做什么

**核心只有一件事**：在动画播放完毕后，通知 SiteHub 可以跳转了。

```javascript
window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
```

这行代码什么时候执行，由你决定：

- 动画播完后
- 倒计时结束时
- 用户点击按钮后
- 页面加载完立刻执行（等同于没有动画，但会走一遍 iframe）

---

## 四、SiteHub 传给你的参数

SiteHub 会在你的跳转页 URL 后面附加这些参数：

| 参数 | 类型 | 说明 |
| :--- | :--- | :--- |
| `x` | 整数 | 图标左上角在视口里的 X 坐标（像素） |
| `y` | 整数 | 图标左上角在视口里的 Y 坐标（像素） |
| `w` | 整数 | 图标宽度（像素） |
| `h` | 整数 | 图标高度（像素） |
| `icon` | 字符串 | 图标地址。如果用户没填图标，这里是内联 SVG 的 data URL |
| `color` | 字符串 | 主题色，形如 `#1a73e8`。用户没填时默认是 `#0F0F0F` |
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

---

## 六、最小可用示例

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

## 七、进阶示例：图标从卡片位置放大铺满屏幕

这个示例演示如何使用 SiteHub 传来的参数，让用户的图标从卡片上的位置开始，放大铺满整个屏幕。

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

        // 下一帧触发动画
        requestAnimationFrame(function () {
            img.style.left = '0';
            img.style.top = '0';
            img.style.width = '100vw';
            img.style.height = '100vh';
            img.style.borderRadius = '0';
        });

        // 动画播完，通知 SiteHub
        setTimeout(function () {
            window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
        }, 900);
    </script>
</body>
</html>
```

**关键点**：
- 用 `position: fixed` 让图标脱离文档流，相对于视口定位。
- 用 `requestAnimationFrame` 让浏览器先渲染初始状态，再触发 transition。
- `setTimeout` 的时长要比 transition 稍长一点（0.8s → 0.9s），保证动画播完再发信号。

---

## 八、常见问题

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

建议动画时长控制在 5 秒以内。

### Q5：可以在跳转页里放音效吗？

技术上可以，但不建议。现代浏览器对 iframe 里的音频自动播放限制很严，大概率不会响。而且用户点击卡片时没有心理预期，突然出声体验很差。

### Q6：跳转页里可以放广告吗？

技术上可以。但用户点卡片本来是想访问你的网站，你用中转页挡住了他。内容太多、跳转太慢会让用户体验很差。建议谨慎。

---

## 九、测试方法

1. 把你的跳转页保存为本地 HTML 文件，用浏览器直接打开，看动画是否正常。
2. 在 SiteHub 仓库里新建一个测试 Issue，填写你的跳转页 URL。
3. 等 Actions 处理完（会自动回复）。
4. 打开 SiteHub 前端，找到你的卡片，点击。
5. 观察整个流程，如果没跳转，打开浏览器控制台看报错。

---

## 十、安全说明

SiteHub 用 `sandbox="allow-scripts allow-same-origin"` 加载你的页面，这意味着：

- ✅ 你的 JS 可以正常运行
- ✅ 你可以访问自己的 localStorage、cookie
- ❌ 你不能修改 SiteHub 顶层页面
- ❌ 你不能弹窗、打开新窗口、全屏

SiteHub 只监听 `{ type: 'sitehub-redirect-ready' }` 这一种信号。任何人都能发这个信号，但最坏结果只是「提前跳转」，不构成安全威胁。

---

## 总结

要写一个跳转页，只需要三步：

1. 写一个 HTML 页面，用参数里的 `x`、`y`、`w`、`h`、`icon`、`color` 做你想做的动画。
2. 在合适的时候执行：`window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');`
3. 把 URL 填到 Issue 里。

剩下的都是你的自由发挥。