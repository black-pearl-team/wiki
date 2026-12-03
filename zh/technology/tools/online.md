---
title: 实用在线工具
description: 记录工作和生活常用的在线工具，长期迭代维护
published: true
date: 2021-01-14T07:33:09.534Z
tags: tools
editor: markdown
dateCreated: 2020-12-30T13:08:55.189Z
---

[English](/technology/tools/online.md) · **中文**

先按要回答的问题选工具。多地 Ping 用来看服务在探测点的网络可达性和往返时延。JSON 格式化工具用来检查语法，Schema 校验器用来检查解析成功的数据是否符合约定结构。向这些第三方工具提交数据时，使用公开内容或构造的样例。

# 网络

- [站长工具 Ping](https://ping.chinaz.com/) 对比不同探测点的 ICMP 可达性和往返时延。要测网页加载，用浏览器计时或 HTTP 请求计时。
- [ping.eu](https://ping.eu/) 提供远程 Ping、路由追踪和 DNS 查询。结果反映该服务所在网络能访问或解析到什么。

# 格式化

- [JSON Formatter & Validator](https://jsonformatter.curiousconcept.com/) 整理 JSON 格式，定位遗漏逗号等语法错误。
- [JSON Schema Lint](https://jsonschemalint.com/) 接收 Schema 和 JSON 实例。例如一段 JSON 能正常解析，仍可能因 `count` 不是整数而违反约定。选择与数据消费端相同的 Schema 版本。
- [HTML 2 Jade](https://github.com/aaronpowell/html2jade-website) 曾提供 HTML 转 Jade（现称 Pug）的在线工具。原在线地址未能确认可用，源码仓库保留了它的用途和实现。
- [Esprima](https://esprima.org/) 把 JavaScript 解析成抽象语法树（AST）。可用演示查看一段源码如何变成声明、表达式等节点。

# 编辑开发

- [regex101](https://regex101.com/) 显示正则表达式匹配了测试字符串的哪些部分。先选实际运行时使用的正则引擎，再对照结果。
- [Dillinger](https://dillinger.io/) 在线预览 Markdown，并导出 Markdown、HTML 或 PDF。
- [Tutorialspoint 在线编译器](https://www.tutorialspoint.com/compilers/index.htm) 可以在浏览器里运行小段示例。先选程序实际使用的语言或运行时。

# 图像处理

- 原目录中的 ImgFuel 用于图像缩放、裁切和格式转换。原网站未能确认可用。
- [PicResize](https://picresize.com/en/resize-pictures) 可裁剪图片、调整尺寸后再导出。
- [LunaPic](https://www5.lunapic.com/editor/) 提供图像编辑、滤镜和艺术效果。
- [TinyPNG](https://tinypng.com/) 用于压缩网页图像。可对照导出前后的文件大小，在实际展示尺寸下比较画面。
- [RealFaviconGenerator](https://realfavicongenerator.net/) 生成网站图标和引用这些图标的 HTML。

# 原型和图表

- [Moqups](https://moqups.com/) 用于制作线框图并连起原型页面。
- [yUML](https://yuml.me/) 用文本生成 UML 类图、时序图等。
- [Bubbl.us](https://bubbl.us/) 用思维导图组织想法。
- [Smartsheet](https://www.smartsheet.com/platform) 用表格组织与共享工作内容。进入工作区需要登录。
