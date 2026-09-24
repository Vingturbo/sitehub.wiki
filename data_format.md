# SiteHub 数据结构 Wiki

本页面详细说明 SiteHub 的数据存储方式、字段含义、读写流程，以及手动维护的方法。

---

## 一、数据存储在哪里

所有站点数据都存放在仓库的 `data/` 目录下，配合仓库根目录的 `index.txt` 使用。

```
仓库根目录/
├── index.txt          # 分片索引
├── data/
│   ├── 27.jsonl       # 分片文件，每行一个站点
│   ├── 30.jsonl
│   ├── 48.jsonl
│   └── ...
└── ...
```

- `index.txt` 记录当前存在哪些分片。
- `data/xx.jsonl` 是实际的数据文件，`xx` 是两位十六进制。
- 没有数据库，没有服务器，全部是纯文本。

---

## 二、为什么用 JSONL 而不是 JSON

### JSON 数组的问题

如果用一个 `sites.json` 存所有站点：

```json
[
  {"url": "https://a.com", "name": "A"},
  {"url": "https://b.com", "name": "B"}
]
```

每次新增一个站点，都要：
1. 读取整个文件
2. 解析成数组
3. 追加一个对象
4. 序列化整个数组
5. 写回文件

数据量越大，越慢。而且两个人同时提交时，都在改同一个文件，Git 合并冲突概率极高。

### JSONL 的优势

JSONL（JSON Lines）是「每行一个独立 JSON 对象」：

```
{"url": "https://a.com", "name": "A"}
{"url": "https://b.com", "name": "B"}
```

新增一个站点只需往文件末尾**追加一行**，不需要读取原有内容。写入极快，且两个并发提交如果追加到不同分片，几乎不会冲突。

---

## 三、为什么分片

假设所有站点都放在一个 `sites.jsonl` 里，几千个站点后：
- 单文件体积会很大
- 每次写入都要重新拉取整个文件
- 两个人同时提交必然冲突

分片的思路：**用 URL 的哈希值决定它归哪个文件。**

具体做法：
1. 对 URL 做 MD5 哈希，得到一个 32 位十六进制字符串。
2. 取前两位作为分片 ID。
3. 存到 `data/<前两位>.jsonl`。

例如：

| URL | MD5 | 分片 |
| :--- | :--- | :--- |
| `https://a.com` | `e8...` | `data/e8.jsonl` |
| `https://b.com` | `f3...` | `data/f3.jsonl` |
| `https://c.com` | `e8...` | `data/e8.jsonl` |

**最多只有 256 个分片**（`00` 到 `ff`），文件数量固定，不会随站点数量增长而增长。MD5 分布均匀，所以每个分片的大小也大致均匀。

---

## 四、`index.txt` 的作用

`index.txt` 是一个纯文本文件，每行一个分片 ID：

```
27
30
48
58
af
b5
```

它记录「当前 `data/` 目录下存在哪些分片」。

**为什么需要它？**

前端加载数据时，如果不知道有哪些分片，就只能盲猜 256 个分片 ID，然后逐个请求，256 个 HTTP 请求显然太多。

有了 `index.txt`，前端只需：
1. 请求一次 `index.txt`，拿到所有存在的分片 ID。
2. 并发请求这几个分片，比如 6 个。
3. 合并数据。

**顺序不要求**，因为前端会把所有分片的数据合并成一个数组，跟顺序无关。

---

## 五、字段说明

每一行是一个 JSON 对象，字段如下：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `url` | string | ✅ | 网站完整 URL，作为唯一标识 |
| `name` | string | ✅ | 网站名称 |
| `description` | string | ❌ | 网站简介，可能为空字符串 |
| `icon` | string | ❌ | 图标 URL，可能为空字符串 |
| `color` | string | ❌ | 主题色，形如 `#1a73e8`，可能为空字符串 |
| `email` | string | ❌ | 所有者邮箱，可能为空字符串 |
| `submitter` | string | ✅ | 网站所有者的 GitHub 用户名 |
| `redirect_url` | string | ❌ | 自定义跳转页 URL，可能为空字符串 |
| `added_at` | string | ✅ | 收录时间，ISO 8601 格式 |

### 示例

完整的一条记录：

```json
{"url":"https://vingturbo.github.io/web-pages/","name":"Vingturbo的个人网站","description":"用来记录各种东西","icon":"https://vingturbo.github.io/web-pages/favicon.png","color":"#0F0F0F","email":"1737223844@qq.com","submitter":"Vingturbo","redirect_url":"","added_at":"2026-09-09T15:29:07Z"}
```

**注意事项**：

1. **JSONL 每行必须是完整的 JSON 对象，不能换行。** 如果字段里有换行符，`jq` 会把它转义成 `\n`，所以文件里仍然是一行。
2. **`_No response_` 会被转成空字符串。** 用户没填的可选字段在 Issue 里会显示为 `_No response_`，脚本会把它清成 `""`。
3. **`added_at` 是 UTC 时间。** 格式是 `YYYY-MM-DDTHH:MM:SSZ`，`Z` 表示 UTC。

---

## 六、数据是怎么写入的

### 触发

用户在 GitHub 上创建一个带 `new-site` 标签的 Issue。

### 处理流程

1. **GitHub Actions 触发**：`add_website.yml` 检测到 `issues` 事件，执行脚本。
2. **脚本提取字段**：`add_website_for_issue.sh` 从 Issue Body 中按固定行号提取各字段。
3. **校验数据**：
   - 长度检查
   - 站点 URL 可访问性（HTTP 200）
   - 图标 URL 可访问性（如果填了）
   - 跳转页 URL 可访问性（如果填了）
   - 主题色格式（正则）
   - 邮箱格式（正则）
4. **计算哈希前缀**：
   ```bash
   PREFIX=$(echo "$SITE_URL" | md5sum | cut -c1-2)
   ```
5. **构建 JSON 行**：
   ```bash
   jq -c -n --arg url "$SITE_URL" ... '{url: $url, ...}'
   ```
6. **更新 `index.txt`**：如果前缀不在文件里，追加一行。
7. **追加到 JSONL**：`echo "$JSON_LINE" >> "data/$PREFIX.jsonl"`。
8. **提交推送**：`git add data/ index.txt && git commit && git push`。

### 关键点

- **`jq` 的 `-c` 参数**：输出紧凑 JSON，一行一个对象。
- **追加而不是重写**：`>>` 是追加操作，不读取原有内容，写入极快。
- **重复 URL 检查**：脚本逐行解析 JSONL，查找是否有相同 URL。如果找到，拒绝收录。

---

## 七、数据是怎么读取的

### 前端加载

`index.html` 里的 JS 会：

1. **请求 `index.txt`**：
   ```javascript
   var res = await fetch(`${BASE_URL}index.txt`);
   var text = await res.text();
   var prefixes = text.split(/\s+/).filter(p => p !== '');
   ```
   得到 `["27", "30", "48", ...]`。

2. **并发请求所有分片**：
   ```javascript
   var promises = prefixes.map(prefix =>
       fetch(`${BASE_URL}data/${prefix}.jsonl`).then(res => res.text())
   );
   var texts = await Promise.all(promises);
   ```

3. **逐行解析 JSON**：
   ```javascript
   allSites = [];
   texts.forEach(text => {
       text.split('\n').forEach(line => {
           var trimmed = line.trim();
           if (trimmed !== '') {
               allSites.push(JSON.parse(trimmed));
           }
       });
   });
   ```

4. **渲染列表**：把 `allSites` 里的每个对象变成一个卡片。

### 关键点

- **`split(/\s+/)`** 兼容空格、换行、制表符分隔，因为 `index.txt` 里可能既有换行又有空格。
- **`split('\n')`** 是 JSONL 的标准解析方式。
- **`Promise.all`** 让所有分片请求并发执行，总耗时取决于最慢的那个，而不是求和。

---

## 八、手动维护

### 手动添加一个站点

如果你不想通过 Issue，想直接往仓库里加一条数据：

1. 计算 URL 的 MD5：
   ```bash
   echo -n "https://example.com" | md5sum
   # 输出类似 e8d9c... 
   ```
2. 取前两位：`e8`。
3. 编辑 `data/e8.jsonl`，追加一行：
   ```json
   {"url":"https://example.com","name":"示例","description":"","icon":"","color":"","email":"","submitter":"yourname","redirect_url":"","added_at":"2026-09-24T00:00:00Z"}
   ```
4. 检查 `index.txt` 里有没有 `e8`，没有的话加一行。
5. 提交推送。

### 手动删除一个站点

1. 计算该 URL 的 MD5 前两位，确定它在哪个分片。
2. 打开对应的 `.jsonl` 文件，删掉那一行。
3. 如果这个分片被清空了，可以选择：
   - 保留空文件（无害）
   - 删除文件并从 `index.txt` 里移除该前缀
4. 提交推送。

### 手动修改一个站点

1. 找到那个站点所在的分片。
2. 替换那一行为新的 JSON。
3. 提交推送。

**注意**：修改字段时，`url` 字段**不建议修改**，因为它是数据的主键（哈希分片依赖它，去重检查也依赖它）。如果用户更换了域名，正确的做法是删掉旧的、添加新的。

---

## 九、数据一致性规则

### 规则 1：`index.txt` 必须与实际存在的分片一致

如果 `data/e8.jsonl` 存在，但 `index.txt` 里没有 `e8`，前端就永远不会去请求它，数据等于丢失。

如果 `index.txt` 里有 `e8`，但 `data/e8.jsonl` 不存在，前端会请求失败（404），但因为有 `catch` 兜底，不影响其他分片。

**结论**：`index.txt` 应该只包含实际存在的分片。手动维护时尤其要注意这一点。

### 规则 2：每行必须是合法 JSON

`JSON.parse` 遇到不合法 JSON 会抛异常，整个前端加载流程会中断。

**结论**：手动编辑 JSONL 时，不要漏引号、不要漏逗号、不要在行内换行。

### 规则 3：`url` 是唯一标识

同一 URL 不能出现两次。虽然脚本在收录时会检查，但手动编辑时没有这个保证。

**结论**：手动添加前先搜索一遍该 URL 是否已经存在。

### 规则 4：JSONL 是「追加优先」的

不要重新排序 JSONL 里的行，不要插入到中间，只往末尾追加。这保证了 Git 的差异最小化，减少合并冲突。

---

## 十、数据是如何避免 Git 冲突的

### 场景

两个用户同时提交不同网站，同时触发 Actions。

### 没有分片的情况

两份 Actions 都在改同一个 `sites.jsonl`：
- A 先 push 成功
- B push 失败（non-fast-forward）
- B 的工作流终止，用户收到通知

### 有分片的情况

如果两个 URL 的哈希前缀不同（这是大概率事件）：
- A 改 `data/e8.jsonl`
- B 改 `data/f3.jsonl`
- Git 可以自动合并，两个 push 都成功

如果两个 URL 的哈希前缀相同（小概率）：
- 两个 Actions 都在改 `data/e8.jsonl`
- A 先 push 成功
- B 因为只允许快进合并（`git pull --ff-only`），push 失败
- B 的工作流终止，用户收到通知，重试即可

**结论**：分片把「大概率冲突」变成「小概率冲突」，把「必然冲突」变成「偶发冲突」。

---

## 十一、数据格式的演进历史

| 版本 | 存储方式 | 是否使用 | 备注 |
| :--- | :--- | :--- | :--- |
| v1 | 单个 `sites.json` | ❌ | 冲突频繁，放弃 |
| v2 | 单个 `sites.jsonl` | ❌ | 冲突减少，但单文件会变大 |
| **v3** | **JSONL + 哈希分片** | ✅ | 当前方案 |

如果未来需要添加新字段，只需在 `jq` 构建 JSON 时加上，旧记录不会自动获得新字段，前端读取时用默认值兜底即可。

---

## 十二、总结

| 核心概念 | 说明 |
| :--- | :--- |
| **存储位置** | `data/*.jsonl` + `index.txt` |
| **格式** | JSONL，每行一个站点 |
| **分片规则** | URL 的 MD5 前两位 |
| **分片数量** | 最多 256 个 |
| **索引作用** | 告诉前端有哪些分片存在 |
| **唯一标识** | `url` 字段 |
| **写入方式** | 追加到 JSONL 末尾 |
| **读取方式** | 并发请求所有分片，逐行解析 |
| **避免冲突** | 分片 + 只快进合并 |

> 如果你能力足够，去自己阅读[Issue模板](https://raw.githubusercontent.com/Vingturbo/sitehub/refs/heads/main/.github/ISSUE_TEMPLATE/Apply_your_website_links.yml)和[bash脚本](https://raw.githubusercontent.com/Vingturbo/sitehub/refs/heads/main/add_website_for_issue.sh)无疑是最好的选择