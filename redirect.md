# SiteHub 自定义跳转页 Wiki

本页面详细说明 SiteHub 的「自定义跳转页」功能。这是一个可选功能，用于在你网站被点击时，先播放一段由你自己编写的过渡动画，再跳转到你的网站。

---

## 一、这是什么

默认情况下，SiteHub 上的卡片被点击时，会直接在新标签页打开你的网站。

如果你填写了「自定义跳转页 URL」，点击流程会变成：

```
用户点击卡片
    ↓
SiteHub 弹出一层全屏幕布（iframe）
    ↓
幕布中加载你的跳转页
    ↓
你的页面播放动画
    ↓
你的页面发信号："我好了"
    ↓
SiteHub 跳转到你的网站
```

如果 10 秒内 SiteHub 没有收到信号，会自动强制跳转，保证用户不会卡住。

---

## 二、如何启用

在提交网站时，找到 Issue 表单中的这个字段：

> **自定义跳转页 URL**
> 可选，留空则直接跳转网站首页
> 例如：`https://你的网站.com/redirect.html`

填写你的跳转页地址即可。SiteHub 会在收录前验证这个 URL 是否可访问（HTTP 200），如果不可访问，收录会被拒绝。

**注意**：
- 必须是完整的 URL，以 `http://` 或 `https://` 开头
- 必须能正常访问（返回 200）
- 长度不超过 500 字符

---

## 三、跳转页需要做什么

你的跳转页只需要做一件事：**在动画播放完毕后，通知 SiteHub 可以跳转了。**

通知的方法只有一行代码：

```javascript
window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
```

`window.parent` 指的是包含你的页面的那个 SiteHub 页面。`postMessage` 是浏览器官方提供的跨页面通信方式。

**这行代码什么时候执行，完全由你决定。**
- 可以是动画播完后
- 可以是倒计时结束时
- 可以是用户点击某个按钮后
- 甚至可以是页面加载完立刻执行（等同于没有动画，但会走一遍 iframe）

---

## 四、最小可用示例

这是一个最简单的跳转页，显示 3 秒倒计时后跳转。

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

## 五、背景怎么处理

**这是最容易踩坑的部分。**

当你的页面被塞进 iframe 时，浏览器**默认会给它一个白色背景**，无论你写没写 `background`。所以：

| 你想要的效果 | 你的 CSS 应该怎么写 |
| :--- | :--- |
| 纯透明，露出 SiteHub 背景 | `html, body { background: transparent; }` |
| 半透明黑，叠加在 SiteHub 上 | `html, body { background: rgba(0,0,0,0.5); }` |
| 完全不透明，遮住 SiteHub | `html, body { background: #000; }` 或任何不透明色 |

**示例：半透明黑**

```css
html, body {
    margin: 0;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
}
```

SiteHub 那层幕布本身是透明的，不会遮挡你。你看到的黑色完全来自你自己的 `background`。

---

## 六、动画怎么做

你有完全的自由。几种常见方式：

### 方式一：纯 CSS 动画

```html
<style>
    @keyframes fadeIn {
        from { opacity: 0; transform: scale(0.8); }
        to   { opacity: 1; transform: scale(1); }
    }
    .box {
        animation: fadeIn 0.8s ease forwards;
        /* ... */
    }
</style>
```

配合 `animationend` 事件发信号：

```javascript
document.querySelector('.box').addEventListener('animationend', function () {
    window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
});
```

### 方式二：`setTimeout` 估算时长

```javascript
setTimeout(function () {
    window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
}, 1500);
```

简单直接，但时长要自己估准。

### 方式三：用 GIF

```html
<img src="animation.gif" alt="loading">
<script>
    setTimeout(function () {
        window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
    }, 2000);
</script>
```

GIF 播放完不会触发任何事件，所以还是得靠 `setTimeout` 估算。

### 方式四：用户点击后跳转

```html
<button onclick="go()">进入网站</button>
<script>
    function go() {
        window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
    }
</script>
```

完全由用户触发。

---

## 七、10 秒兜底机制

SiteHub 会在弹出 iframe 时启动一个 10 秒的定时器。10 秒内无论是否收到信号，都会强制跳转。这是为了防止：

- 你的页面写错了，信号一直没发
- 你的页面被浏览器拦截，iframe 里一片空白
- 你的页面依赖的外部资源加载失败，动画播不出来

**建议**：你的动画时长尽量控制在 5 秒以内。10 秒兜底只是保底，不要让用户等太久。

---

## 八、测试你的跳转页

**本地测试**：

1. 把你的跳转页保存。
2. 用浏览器直接打开它，看动画是否能正常播放。
3. 在浏览器控制台里看有没有报错。

**在 SiteHub 中测试**：

1. 在 SiteHub 仓库里新建一个测试 Issue，填写你的跳转页 URL。
2. 等 Actions 处理完（会自动回复你）。
3. 打开 SiteHub 前端，找到你的卡片，点击它。
4. 观察流程：幕布弹出 → 动画 → 自动跳转。

**如果没跳转**：

打开浏览器控制台（F12），看有没有报错。常见报错：

- `Refused to display 'xxx' in a frame because it set 'X-Frame-Options' to 'deny'.`
- `Uncaught TypeError: ...`

---

## 九、常见问题

### Q1：为什么我的页面在 iframe 里一片空白？

可能原因：
1. **你的服务器设置了 `X-Frame-Options: DENY` 或 `SAMEORIGIN`**，禁止页面被 iframe 嵌套。这是服务器的安全策略，你需要在服务器端放开（改成允许 SiteHub 的域名），或者换一个不设这个头的页面。
2. **你的页面依赖的资源加载失败**（比如图片、JS 文件路径错了）。
3. **你的页面本身有 JS 报错**，导致白屏。

### Q2：为什么我的背景是白的，我明明写了 `background: transparent`？

请确认你写的是：

```css
html, body {
    background: transparent;
}
```

而不是只写了 `body { background: transparent; }`。**`html` 和 `body` 都要写**，因为浏览器可能把白色背景渲染到 `html` 上。

### Q3：`postMessage` 写了但没反应？

检查两个地方：
1. `event.data.type` 是否严格等于 `'sitehub-redirect-ready'`（大小写、连字符都要对）。
2. `window.parent` 是否是你要通信的对象。如果你在深层嵌套的 iframe 里，可能需要用 `window.top`。

### Q4：SiteHub 会传给我什么参数吗？

**目前不会。** SiteHub 只负责加载你的页面，不传任何参数。你的页面需要的一切数据（动画时长、颜色、图片等）都由你自己在页面里写死。

未来可能会支持传递点击坐标、主题色等参数，但当前版本没有。

### Q5：我能不能让动画跟随我的网站主题色？

可以。你的跳转页本来就是你自己写的，你完全可以在里面用任何 CSS 变量、颜色、字体。SiteHub 不做任何干预。

### Q6：我可以放音效吗？

技术上可以，但**不建议**。原因：
1. 现代浏览器对 iframe 里的自动播放音频有严格限制，大概率会被拦截。
2. 用户点击卡片时通常没有心理预期，突然出声会吓到人。

---

## 十、完整示例：从卡片位置放大的过渡动画

这是一个稍微复杂一点的示例，模拟「卡片图标放大铺满屏幕」的效果。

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
            left: 50%;
            top: 50%;
            width: 64px;
            height: 64px;
            margin-left: -32px;
            margin-top: -32px;
            border-radius: 12px;
            background: #1a73e8;
            transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
        }
    </style>
</head>
<body>
    <div id="grow"></div>
    <script>
        var el = document.getElementById('grow');
        requestAnimationFrame(function () {
            el.style.left = '0';
            el.style.top = '0';
            el.style.width = '100vw';
            el.style.height = '100vh';
            el.style.marginLeft = '0';
            el.style.marginTop = '0';
            el.style.borderRadius = '0';
        });
        setTimeout(function () {
            window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');
        }, 900);
    </script>
</body>
</html>
```

**关键点**：
- `position: fixed` 让它脱离文档流，相对于视口定位。
- `requestAnimationFrame` 让浏览器先渲染初始状态，再触发 `transition`。
- `setTimeout` 的时长要比 `transition` 稍长一点（0.8s → 0.9s），保证动画播完再发信号。

---

## 十一、安全说明

SiteHub 使用 `sandbox="allow-scripts allow-same-origin"` 加载你的页面，这意味着：

| 允许 | 不允许 |
| :--- | :--- |
| 运行 JavaScript | 修改 SiteHub 顶层页面（如强制跳转钓鱼站） |
| 访问自己的 localStorage / cookie | 访问 SiteHub 的 localStorage / cookie |
| 加载自己的资源 | 弹窗、全屏、打开新窗口 |

同时，SiteHub 只监听 `{ type: 'sitehub-redirect-ready' }` 这一种信号。任何人都能伪造它，但最坏结果只是「提前跳转」，不构成安全威胁。

---

## 十二、总结

要写一个跳转页，你只需要三步：

1. **写一个 HTML 页面**，让它好看（或不好看）。
2. **在合适的时候执行**：`window.parent.postMessage({ type: 'sitehub-redirect-ready' }, '*');`
3. **把 URL 填到 Issue 里**，等 Actions 收录。