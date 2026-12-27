# [![网盘搜索 · PanSou Cloud Drive and Ebook Search · 打开网盘搜索](ross-guide/cover.svg)](https://aiross.wang/netdisk-search)

**[打开网盘搜索 ↗](https://aiross.wang/netdisk-search)** · [个人主页](https://aiross.wang/projects/pansou) · [GitHub 版](https://wym671222-cyber.github.io/pansou-search/)

想找《爱丽丝梦游仙境》的英文原著，排在前面的却可能是简写本，甚至是剧本。用同一个书名搜一次，就能看到作者、版本和来源比结果排名更管用。

个人主页可以直接筛选书籍。下图的 [GitHub 版](https://wym671222-cyber.github.io/pansou-search/) 多了「电子书」快捷入口，搜索结果同样在个人主页打开。

[![网盘搜索界面全览](ross-guide/overview.png)](https://wym671222-cyber.github.io/pansou-search/)

这里选了「电子书」和「精准」。提交前留意搜索框下面的提示，关键词会写进结果页的网址。

## 从几个相似的 Alice 里找出英文原著

1. 在个人主页打开「网盘搜索」，保留「网盘」标签，把「文件类型」设为「书籍」。
2. 输入 `Alice in Wonderland`，选「精准」后搜索。也可以从图中的 GitHub 表单直接选择「电子书」。
3. 先读完整书名。看到 `Retold`，往往是改写本。看到 `Dramatization`，则要留意它是否为戏剧改编。
4. 找到 Lewis Carroll 的作品后，点「查看原书」，到 Project Gutenberg 核对标题、作者和版本。

[![网盘搜索 · 从几个相似的 Alice 里找出英文原著](ross-guide/detail.png)](https://aiross.wang/netdisk-search)

图中前两条标题都带有 Alice in Wonderland，后半行却分别写着简写和戏剧改编。再向下看，才是要找的 Alice’s Adventures in Wonderland。

> 搜索人名或作品名时，先保留宽一点的关键词，再用来源和标题里的版本词筛选。译名有好几种时，这个办法也好用。

## 还能怎样用

| 想解决的问题 | 可以从这里开始 |
| --- | --- |
| 需要限定资源类型 | 可从网盘、磁力、电子书和直播频道四个入口开始搜索。 |
| 只记得部分名称 | 可选自动、精准或模糊匹配，进入结果页后继续按来源和文件类型筛选。 |
| 想浏览频道目录 | 选择直播频道时可以留空关键词，也可以直接点击「浏览直播频道」。 |

### 昨天看到的书，今天为什么排在别处？

不同来源返回结果的时间和条数会变。找到合适的版本后，收藏「查看原书」指向的来源页，更方便再次核对。

## 使用范围

仓库只包含搜索表单。查询由 aiross.wang 处理，需要联网，结果数量和可用性取决于上游来源。关键词会进入网址和浏览器历史，请勿输入私人信息、凭证或内部文件名。使用资源前请核实来源和授权。

## 本地预览

在 macOS 或 Linux 上准备 Git 和 Python 3，复制下面整段命令，即可预览仓库里的静态页面。启动后打开 [本地预览](http://127.0.0.1:8080/pansou-search/)，按 `Ctrl+C` 停止。

```sh
git clone --depth 1 https://github.com/wym671222-cyber/pansou-search.git
cd pansou-search
site=$(mktemp -d)
ln -s "$PWD/." "$site/pansou-search"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

核对 index.html 中表单的 action、method 和 formdata 处理逻辑。电子书示例应产生 type=netdisk、ft=book、mode=exact 和书名参数 q。可在本地浏览器用 FormData 验证，不必提交真实查询。仓库不提供索引、爬虫或搜索 API 服务。

- [index.html](./index.html)　HTML 搜索表单、响应式样式、匹配选项和参数转换逻辑

可检索的任务包括「网盘搜索 精准 模糊匹配」、「Project Gutenberg 电子书 版本检索」。

cloud drive and magnet link search form · open ebook search with Project Gutenberg filters

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

AI战略小咨询（Ross Wang）提供搜索入口。示例书目来自 Project Gutenberg，原书信息与许可请以来源页为准。

**[打开「网盘搜索」↗](https://aiross.wang/netdisk-search)**　·　[个人主页](https://aiross.wang/projects/pansou)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)
