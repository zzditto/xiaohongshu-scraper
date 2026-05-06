---
name: xiaohongshu-scraper
description: >
  Scrape and download images and content from a Xiaohongshu (小红书) post detail page.
  Use this skill whenever the user provides a Xiaohongshu post URL (xiaohongshu.com/explore/xxx or xhslink.com/xxx)
  and wants to download images, save post content, or crawl/scrape the post.
  Also trigger when the user asks to save, download, or archive Xiaohongshu posts, pictures, or articles.
  The skill handles login detection, blogger name extraction, post date extraction, image downloading,
  and content saving to a structured directory.
---

# 小红书博文爬取器

从小红书博文详情页爬取图片和内容，使用 playwright-cli + curl。

## 快速参考

```text
URL 格式:   https://www.xiaohongshu.com/explore/<post_id>
            https://www.xiaohongshu.com/explore/<post_id>?xsec_token=...
            https://xhslink.com/<short_id>
输出目录:   小红书/<博主名称>/<yyyy-MM-dd>/<博文主题>/
图片命名:   1.webp, 2.webp, 3.webp ...
内容文件:   博文内容.md
```

## 工作流程

### 第 1 步：URL 预检查

在打开浏览器之前，验证 URL 是否为小红书详情页：

```text
https?://(www\.)?xiaohongshu\.com/explore/\w+
https?://(www\.)?xhslink\.com/\w+
```

- 如果 URL 不匹配上述模式，告知用户 URL 格式不正确，要求提供有效的详情页 URL。
- 如果 URL 匹配，继续第 2 步。

### 第 2 步：打开小红书页面

```bash
playwright-cli open "<xiaohongshu_url>" --persistent --headed
```

始终使用 `--persistent` 保留登录 cookies，`--headed` 让用户可以看到浏览器并手动操作。

**反检测措施 - 页面加载后**：

```bash
# 随机等待 2-5 秒，模拟页面加载时间
sleep $((2 + RANDOM % 4))

# 模拟人类行为：随机滚动页面
playwright-cli --raw eval "
  const scrollAmount = 100 + Math.floor(Math.random() * 300);
  window.scrollBy(0, scrollAmount);
  setTimeout(() => window.scrollBy(0, -scrollAmount/2), 500);
"

# 随机等待 1-3 秒
sleep $((1 + RANDOM % 3))
```

### 第 3 步：检测登录状态

等待页面加载完成后，获取页面快照：

```bash
playwright-cli snapshot
```

**判断是否需要登录** — 满足以下任一条件即为需要登录：

1. **URL 重定向**：页面 URL 被重定向到 `/login` 路径
2. **快照包含登录元素**：快照中出现"手机号登录"、"扫码"、"登录后推荐"等登录相关文本
3. **无博文内容**：快照中没有博文标题、正文或图片区域

**判断页面是否正常加载** — 以下条件全部满足表示详情页已加载：

1. 页面 URL 保持在 `/explore/<post_id>` 路径（未重定向）
2. 快照中包含博文标题文本
3. 快照中包含图片区域（多个 `img` 元素）或博文正文区域

**判断博文是否已删除** — 如果快照显示"页面不存在"、"笔记已删除"或错误页面，告知用户该博文已删除或不存在。

如果需要登录：
1. **暂停并告知用户**："检测到需要登录，请在浏览器中手动完成登录（支持扫码或手机号登录），登录完成后告诉我继续。"
2. **等待用户确认**已登录。
3. 用户确认后，**反检测措施 - 登录后等待**：
   ```bash
   # 登录后等待 5-10 秒，让页面完全加载并建立会话
   sleep $((5 + RANDOM % 6))

   # 模拟登录后的正常浏览行为
   playwright-cli --raw eval "
     // 随机滚动一点，模拟用户浏览
     const scrollAmount = 50 + Math.floor(Math.random() * 150);
     window.scrollBy(0, scrollAmount);
   "

   # 再等待 2-4 秒
   sleep $((2 + RANDOM % 3))
   ```
4. 重新导航到原始博文 URL：
   ```bash
   playwright-cli goto "<xiaohongshu_url>"
   ```
5. **反检测措施 - 导航后等待**：
   ```bash
   # 导航后等待 3-6 秒
   sleep $((3 + RANDOM % 4))
   ```
6. 获取新的快照并继续。

如果页面正常加载（博文内容可见），直接继续。

### 第 4 步：提取博主名称

从快照中提取博主名称。小红书详情页的博主名称通常出现在以下位置：

- 快照中博文标题上方的链接文本，格式类似：`link "博主名称" [ref=eXXX]`
- 该链接通常指向 `/user/profile/<user_id>`

**提取规则**：
- 在博文标题（`generic` 元素，包含较长文本）之前，找到最近的 `link` 元素
- 该 `link` 的文本内容即为博主名称
- 排除"关注"、"回复"等按钮文本

如果无法从快照提取，使用 JavaScript：

```bash
playwright-cli --raw eval "document.querySelector('.username')?.textContent || document.querySelector('[class*=\"name\"]')?.textContent || 'UNKNOWN'"
```

### 第 5 步：提取博文标题和日期

**博文标题**：快照中通常是博文区域的第一个 `generic` 元素，包含简短的标题文本（通常 10-50 个字符）。在快照中格式类似：

```yaml
- generic [ref=eXXX]: 用了三个月ClaudeCode，这5套指令最常用
```

**发布日期**：快照中通常包含"编辑于 MM-DD 地区"或"发布于 MM-DD 地区"的文本。

**日期解析规则**：
- 从快照中找到包含"编辑于"或"发布于"的文本
- 提取其中的日期部分（如 "04-24"）
- 由于小红书不显示年份，使用当前年份推断：
  - 如果提取的月份 <= 当前月份，年份 = 当前年份
  - 如果提取的月份 > 当前月份，年份 = 当前年份 - 1
- 转换为 `yyyy-MM-dd` 格式

如果无法从快照提取日期，使用 JavaScript：

```bash
playwright-cli --raw eval "document.querySelector('.date')?.textContent || document.querySelector('[class*=\"date\"]')?.textContent || document.querySelector('[class*=\"time\"]')?.textContent || 'UNKNOWN'"
```

### 第 6 步：提取博文内容

使用 JavaScript 从页面提取完整的博文正文内容：

```bash
playwright-cli --raw eval "
  // 尝试多种选择器获取博文内容
  const content = document.querySelector('.note-scroller')
    || document.querySelector('#detail-desc')
    || document.querySelector('[class*=\"desc\"]')
    || document.querySelector('[class*=\"content\"]');
  content ? content.textContent.trim() : 'NOT_FOUND';
"
```

**内容处理**：
- 保留原始文本格式（换行、列表等）
- 提取标签（#话题标签#）并保留
- 去除多余的空白字符和广告内容

### 第 7 步：提取图片 URL

**反检测措施 - 图片加载前**：

```bash
# 模拟浏览图片区域，触发懒加载
playwright-cli --raw eval "
  // 找到图片容器并模拟滚动
  const slider = document.querySelector('.note-slider') || document.querySelector('[class*=\"slide\"]');
  if (slider) {
    // 缓慢滚动图片区域
    let scrollPos = 0;
    const scrollInterval = setInterval(() => {
      scrollPos += 100;
      slider.scrollLeft = scrollPos;
      if (scrollPos >= slider.scrollWidth) {
        clearInterval(scrollInterval);
        // 滚回起点
        setTimeout(() => slider.scrollLeft = 0, 500);
      }
    }, 300);
  }
"

# 等待图片加载完成
sleep $((2 + RANDOM % 3))
```

使用 JavaScript 提取博文中的图片 URL：

```bash
playwright-cli --raw eval "
  JSON.stringify(
    [...document.querySelectorAll('.note-slider-img img, .carousel img, [class*=\"slide\"] img, [class*=\"image\"] img')]
      .map(img => ({src: img.src, naturalWidth: img.naturalWidth}))
      .filter(img => img.src && !img.src.includes('avatar') && !img.src.includes('icon') && !img.src.includes('emoji'))
  )
"
```

**图片过滤规则**：
- **包含**：博文内容中的图片（通常宽度 >= 500px）
- **排除**：头像图片（通常宽度 <= 400px）、图标、表情符号、广告图片

**图片格式处理**：
- 小红书图片通常为 WebP 格式
- 如果 URL 包含 `!` 后缀（如 `!nd_dft_wlteh_webp_3`），保留原始 URL，curl 会自动处理
- 不需要替换 URL 中的尺寸参数，直接使用原始 URL 下载

**如果图片数量为 0**：检查页面是否包含视频元素。如果是视频博文，告知用户该博文为视频内容，无图片可下载。

### 第 8 步：创建目录结构

```bash
mkdir -p "小红书/<博主名称>/<yyyy-MM-dd>/<博文主题>"
```

**目录命名规则**：
- 博主名称：直接使用提取的名称，去除首尾空格
- 日期：使用 `yyyy-MM-dd` 格式
- 博文主题：直接使用提取的标题，去除首尾空格
- 如果标题包含文件系统不允许的字符（`/`、`\`、`:`、`*`、`?`、`"`、`<`、`>`、`|`），替换为 `_`

### 第 9 步：下载图片

**使用 curl 直接下载** — 不需要 Python 脚本。小红书图片 CDN 可以直接访问，不需要特殊 headers。

**反检测措施 - User-Agent 池**：

```bash
# 定义 User-Agent 池
USER_AGENTS=(
  "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
  "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
  "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.2 Safari/605.1.15"
  "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:121.0) Gecko/20100101 Firefox/121.0"
  "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
)
```

**反检测措施 - 随机延迟下载**：

对于每个图片 URL，按顺序下载并重命名为数字格式，在每次下载之间添加随机延迟：

```bash
# 下载图片函数，包含反检测措施
download_image() {
  local url="$1"
  local output="$2"
  local ua_index=$((RANDOM % ${#USER_AGENTS[@]}))
  local ua="${USER_AGENTS[$ua_index]}"

  curl -sL \
    -A "$ua" \
    -H "Referer: https://www.xiaohongshu.com/" \
    -H "Accept: image/webp,image/apng,image/*,*/*;q=0.8" \
    -H "Accept-Language: zh-CN,zh;q=0.9,en;q=0.8" \
    -o "$output" "$url"

  # 随机等待 1-3 秒，模拟人类浏览速度
  sleep $((1 + RANDOM % 3))
}

# 使用示例
download_image "<image_url_1>" "小红书/<博主名称>/<yyyy-MM-dd>/<博文主题>/1.webp"
download_image "<image_url_2>" "小红书/<博主名称>/<yyyy-MM-dd>/<博文主题>/2.webp"
download_image "<image_url_3>" "小红书/<博主名称>/<yyyy-MM-dd>/<博文主题>/3.webp"
```

**下载注意事项**：
- 图片从 1 开始编号
- 使用 `.webp` 扩展名（小红书图片通常为 WebP 格式）
- 每次下载使用随机 User-Agent
- 添加 Referer 头模拟正常浏览器请求
- 下载间隔 1-3 秒随机延迟
- 如果下载失败（文件大小为 0），等待 5 秒后重试：
  ```bash
  sleep 5
  download_image "<url>" "<filename>"
  ```
- 不要使用 `cd` 切换目录后再下载，始终使用完整路径或从当前工作目录执行
- **重要**：不要一次性下载所有图片，保持随机延迟避免触发频率限制

### 第 10 步：保存博文内容

将博文内容保存为 Markdown 格式：

```bash
cat > "小红书/<博主名称>/<yyyy-MM-dd>/<博文主题>/博文内容.md" << 'EOF'
# <博文标题>

**博主**: <博主名称>
**发布日期**: <yyyy-MM-dd>
**来源**: <原始URL>

---

<博文正文内容>

---

**标签**: <#标签1> <#标签2> ...

## 图片列表
- 1.webp
- 2.webp
- 3.webp
...
EOF
```

**内容格式化规则**：
- 使用 Markdown 格式，便于阅读和后续处理
- 保留原始文本的换行和段落结构
- 标签单独列出，便于检索
- 图片列表记录所有已下载的图片文件名

### 第 11 步：验证并报告结果

下载完成后，验证文件：

```bash
ls -lh "小红书/<博主名称>/<yyyy-MM-dd>/<博文主题>/"
```

检查：
- 每个图片文件大小 > 0（表示下载成功）
- 博文内容文件存在且不为空

**反检测措施 - 关闭前**：

```bash
# 在关闭前等待 2-4 秒，模拟正常浏览结束
sleep $((2 + RANDOM % 3))

# 清除可能的追踪痕迹
playwright-cli --raw eval "
  // 清除定时器和事件监听器
  window.onbeforeunload = null;
"
```

关闭浏览器：

```bash
playwright-cli close
```

向用户报告：
- 博主名称
- 博文标题
- 发布日期
- 下载的图片数量
- 输出目录路径

## 完整示例

用户输入："帮我下载这个小红书的图片和内容 https://www.xiaohongshu.com/explore/69e86757000000002301f84b?xsec_token=..."

步骤：
1. URL 预检查：`xiaohongshu.com/explore/69e86757000000002301f84b` 匹配详情页模式 ✓
2. `playwright-cli open "https://www.xiaohongshu.com/explore/69e86757000000002301f84b?xsec_token=..." --persistent --headed`
3. **反检测**：等待 3 秒，模拟滚动页面
4. 获取快照，检查：URL 未重定向到登录页，快照包含博文标题和图片 → 页面正常加载
5. 提取：博主 = "布灵布灵灵"，标题 = "用了三个月ClaudeCode，这5套指令最常用"，日期 = "04-24" → "2026-04-24"
6. 提取博文正文内容
7. **反检测**：模拟浏览图片区域，触发懒加载
8. 提取图片 URL → 7 个图片链接
9. `mkdir -p "小红书/布灵布灵灵/2026-04-24/用了三个月ClaudeCode，这5套指令最常用"`
10. **反检测**：使用随机 User-Agent 和 Referer 头，每次下载间隔 2 秒
11. 下载 7 张图片，重命名为 1.webp 到 7.webp
12. 保存博文内容为 博文内容.md
13. `ls -lh` → 7 张图片 + 1 个内容文件
14. 报告："博主: 布灵布灵灵, 标题: 用了三个月ClaudeCode，这5套指令最常用, 日期: 2026-04-24, 下载 7 张图片到 小红书/布灵布灵灵/2026-04-24/用了三个月ClaudeCode，这5套指令最常用/"
15. **反检测**：关闭前等待 3 秒
16. `playwright-cli close`

## 反检测最佳实践

**请求频率控制**：
- 每次页面操作后等待 2-5 秒
- 图片下载间隔 1-3 秒
- 避免短时间大量请求（每分钟不超过 10 个请求）
- 避开平台流量高峰时段（如晚上 8-11 点）

**行为模拟**：
- 使用随机 User-Agent 轮换
- 添加正确的 Referer 头
- 模拟页面滚动行为
- 操作之间添加随机延迟

**账号安全**：
- 不要使用重要账号进行爬虫操作
- 控制每日请求量（建议不超过 50 个博文）
- 如果收到违规预警，立即停止操作并等待 24-72 小时
- 考虑使用多个账号轮换（如果需要大量数据）

**技术优化**：
- 使用 `--persistent` 保持登录状态，避免频繁登录
- 如果可能，使用代理 IP 轮换
- 定期清理浏览器缓存和 Cookies
- 监控下载文件大小，确保下载成功

## 边界情况处理

- **视频博文**：如果博文包含视频而非图片，图片提取可能返回 0 个结果。告知用户该博文为视频内容。
- **长文博文**：小红书支持长文，内容可能很长。确保完整提取所有文本内容。
- **多图博文**：小红书最多支持 18 张图片。提取和下载应处理任意数量的图片。
- **图片加载延迟**：某些图片可能需要滚动才能加载。如果提取的图片数量明显少于预期（快照中显示 "1/7" 但只提取到 3 张），尝试滚动页面后重新提取。
- **登录过期**：如果之前已登录但 cookies 过期，第 3 步的登录检测会捕获到。
- **博文已删除**：如果页面显示"笔记已删除"或"页面不存在"，告知用户。
- **特殊字符**：博主名称或标题可能包含 emoji 或特殊字符，保留原样，仅替换文件系统不允许的字符。
- **网络问题**：如果下载失败，重试一次。如果仍然失败，告知用户具体的失败图片和错误信息。
- **日期格式**：小红书可能显示"昨天"、"X天前"、"X小时前"等相对日期，需要转换为绝对日期。
- **xsec_token 过期**：如果 URL 中的 xsec_token 过期，页面可能无法正常加载。告知用户需要重新获取链接。
- **反检测触发**：如果收到"账号违规预警"或"疑似使用AI自动流量"提示：
  1. 立即停止所有操作
  2. 告知用户需要等待 24-72 小时让账号恢复正常
  3. 建议用户检查账号状态后再继续
  4. 后续操作时增加延迟时间（建议翻倍）
