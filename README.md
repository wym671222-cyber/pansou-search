[![网盘搜索 · PanSou Cloud Drive and Ebook Search](ross-guide/cover.svg)](https://wym671222-cyber.github.io/pansou-search/)

# 网盘搜索 · PanSou Cloud Drive and Ebook Search

**[在线体验 ↗](https://wym671222-cyber.github.io/pansou-search/)**　·　[使用示例](#使用示例)　·　[Agent 指南](AGENTS.md)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)

同一部书可能有原著、简写版和戏剧改编版。先指定要找的资源类型，再用关键词和匹配方式缩小范围，最后在结果页对照标题、作者和来源。整个入口由一个 HTML 文件实现。

[![网盘搜索界面全览](ross-guide/overview.png)](https://wym671222-cyber.github.io/pansou-search/)

示例选中「电子书」和「精准」，输入 Alice in Wonderland。页面会在提交前提示关键词将出现在结果页网址中。

## 适合做什么

| 如果你想 | 可以这样用 |
| --- | --- |
| 需要限定资源类型 | 可从网盘、磁力、电子书和直播频道四个入口开始搜索。 |
| 只记得部分名称 | 可选自动、精准或模糊匹配，进入结果页后继续按来源和文件类型筛选。 |
| 想浏览频道目录 | 选择直播频道时可以留空关键词，也可以直接点击「浏览直播频道」。 |

## 使用示例

1. 选择「电子书」，输入 Alice in Wonderland。
2. 选择「精准」并点击「搜索」，浏览器将打开 aiross.wang 的结果页。
3. 确认文件类型为「书籍」，对照 Project Gutenberg 条目中的作者和书名，区分原著、简写版及改编版。
4. 需要核实版本时点击「查看原书」，回到来源页面确认详情。

![网盘搜索操作示例](ross-guide/detail.png)

原站结果页同时列出了简写版、戏剧改编和原著。示例中部分来源未返回，已显示的条目仍可按来源和标题核对。

## 使用范围

仓库只包含搜索表单。查询由 aiross.wang 处理，需要联网，结果数量和可用性取决于上游来源。关键词会进入网址和浏览器历史，请勿输入私人信息、凭证或内部文件名。使用资源前请核实来源和授权。

## 本地预览

下载本仓库并在仓库根目录执行以下命令，用浏览器打开 [本地预览](http://127.0.0.1:8080/pansou-search/)。

```sh
site=$(mktemp -d)
ln -s "$PWD/." "$site/pansou-search"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

核对 index.html 中表单的 action、method 和 formdata 处理逻辑。电子书示例应产生 type=netdisk、ft=book、mode=exact 和书名参数 q。可在本地浏览器用 FormData 验证，不必提交真实查询。仓库不提供索引、爬虫或搜索 API 服务。

- [index.html](./index.html)　HTML 搜索表单、响应式样式、匹配选项和参数转换逻辑

可检索的任务包括 「网盘搜索 精准 模糊匹配」、「Project Gutenberg 电子书 版本检索」。

cloud drive and magnet link search form · open ebook search with Project Gutenberg filters

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

AI战略小咨询（Ross Wang）提供搜索入口。示例书目来自 Project Gutenberg，原书信息与许可请以来源页为准。
