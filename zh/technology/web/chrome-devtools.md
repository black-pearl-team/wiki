---
title: Chrome 开发者工具使用
description: 浏览器开发者调试工具的使用小指南
published: true
date: 2020-12-24T17:20:00.200Z
tags: browser, chrome
editor: markdown
dateCreated: 2020-12-20T11:34:33.734Z
---

[English](/technology/web/chrome-devtools.md) · **中文**

# 前言

先按问题选面板。怀疑一次点击发了两次请求，就在 **Network** 记录这次操作，沿 **Initiator** 分别找到发起位置。按钮外观不对，就到 **Elements** 看实际 DOM 和计算后的样式。面板关闭后旧对象还留在内存，就到 **Memory** 查持有它的引用。下文的命令帮助在这些证据之间切换。[^1] [内存排查](performance.md)


# 通用

## start 快捷键

### 打开 Devtool
	Ctrl + Shift + I（Windows） 或 Cmd + Opt + I（Mac）

### 打开 Devtool & 审查元素
	Ctrl + Shift + C（Windows） 或 Cmd + Opt + C（Mac）

## 面板

- 元素面板
- 控制台面板
- 源代码面板
- 网络面板
- 性能面板
- 内存面板
- 应用面板
- 安全面板

## copying & saving

- copy(...)
	`location --> copy(location) --> paste`
	`copy($0)`
- Store as global (存储为一个全局变量)
	`console --> 右击 -->  “Store as global variable”`
- 保存堆栈信息( Stack trace )
	`右击 × --> Save as ...`
- 在 **Elements** 中右键节点，选择 **Copy → Copy outerHTML**，复制所选节点和它的内容。

## 快捷键和通用技巧

### 切换 DevTools 窗口的展示布局

- Spot: ctrl + shift + D (⌘ + shift + D Mac) 
- Mobile: ctrl + shift + M (⌘ + shift + M Mac) 

### 切换 DevTools 的面板

- 切换左右面板: ctrl + \[ 和 ctrl + \] (Mac 对应 ⌘)
- 也可以打开命令菜单，输入面板名直接跳转。 [键盘快捷键](https://developer.chrome.com/docs/devtools/shortcuts/)

### 递增/递减

调整样式:
	通过使用 带有 或者 不带有修饰键 的 上 / 下 箭头按键， 你可以实现递增和递减 0.1 、 1 或者 10 这样数值类型的值  
![addsub.png](/tech/web/chrome-devtools/addsub.png)

### elements， logs， sources & network 中的查找

DevTools 中的前4个主要的面板，每一个都支持 [ctrl] + [f] 快捷方式，你可以使用对应的查询方式来查找信息:

- 在 Elements 面板中 - 通过 string ，选择器 或者 XPath 来查找
- 在 Console， Network 以及 Source 面板 - 通过区分大小写，或者可以被视为表达式的 strings， 来查找
![find.png](/tech/web/chrome-devtools/find.png)

## 使用 Command

Command 菜单可以帮助我们快速找到那些被隐藏起来的功能

- 在 Chrome 的调试打开的情况下 按下 Ctrl + Shift + P ( Mac：⌘ + Shift + P )
- 使用 DevTools 的 dropdown 按钮下的 Run Command 选项

![command.png](/tech/web/chrome-devtools/command.png)

### 截屏
- 节点：Command --> screen --> node...
- 全屏：Command --> screen --> full size...

### 切换面板布局
- Command --> layout   三个选项

### 切换主题
- Command --> theme

## 代码块的使用

### 保存代码块
- 在 **Sources → Snippets** 新建并保存代码片段，按 `Ctrl + Enter` 运行，Mac 上用 `⌘ + Enter`。脚本在当前选中的页面环境里运行，可以改变那个页面。 [Snippets 指南](https://developer.chrome.com/docs/devtools/javascript/snippets/)

### 各处都可使用代码块
- Command --> 输入 !

# console

## **关于 `$`**
### `$0`
- $0 是对当前选中的 html 节点的引用
- $1 是对上一次选择的节点的引用
- ... 顺推到 $4

可以尝试一些相关操作(例如: $1.appendChild($0))

### `$ 和 $$`

在 DevTools Console 中，`$('div')` 找到当前文档里第一个匹配的 `div`，`$$('div')` 返回所有匹配节点的数组。如果页面的库已经定义了 `$`，可以写 `document.querySelector('div')`，明确调用 DOM 接口。 [Console Utilities](https://developer.chrome.com/docs/devtools/console/utilities/)

### `$_`

- `$_`: 对上次执行的结果的引用

### `$i`

早期笔记里的 `$i` 来自 Console Importer 扩展。[^2] 下文示例使用 DevTools 自带的 Console 命令。需要试验某个库时，可以在本地开发构建里加载项目声明的依赖，检查应用实际使用的运行环境。 [Console Utilities](https://developer.chrome.com/docs/devtools/console/utilities/)

## Conditional breakpoints 条件断点

- 右击行号，选择 Add conditional breakpoint...（添加条件断点）
- 已经设置: Edit breakpoint（编辑断点）

## BreakPoints Section

- 右击 --> disable all ...

## console.?

1. console.assert

2. 增强 log 的阅读体验: console.log({ var1, var2 })

3. console.table(): 适用于数组、类数组、对象，第二个参数传想看的列

4. `console.dir($('div'))` 查看现有节点的 JavaScript 属性。`document.createElement('div')` 可以创建一个尚未插入文档的节点。

5. 监测执行时间  
`console.time()` — 开启一个计时器  
`console.timeEnd()` — 结束计时并且将结果在 console 中打印出来
可以传入一个标签值

6. "眼睛" 符号, 定义任何 JavaScript 表达式: e.g.: location.href
7. 给 logs 加上时间戳: Command --> timestamps
8. console.log 加上 CSS 样式: console.log('%cWhoops...','font-size: 50px; color: red;')

# Network

1. 怀疑一次点击发了两次请求时，先打开 Network，再操作一次。按路径筛选，比较每条记录的方法和 Initiator。由脚本发起的请求可以显示调用栈。栈顶如果落在共用的请求库里，就往上找到调用该库的页面代码。同一路径也可能有不同的方法，例如先出现 OPTIONS，再出现 GET。 [Network 参考](https://developer.chrome.com/docs/devtools/network/reference/)

2. 过滤器: 可以输入字符串或正则表达式，过滤请求，Ctrl + Space显示所有可能的关键字  
domain
method
...

3. 请求表：在表头上右键可以添加列（例如经常添加Method）
initiator列: 显示调用堆栈信息，显示哪个脚本的哪一行触发了请求  
Response Headers: 控制响应头的显示

4. 重发操作会向服务端再发一条请求。只查原请求时，可以看它的 **Headers**、**Payload**、**Response** 和 **Initiator**。如果请求会改变数据，可以用原请求和服务端同一次操作的记录相互核对。

5. 如果 Initiator 仍不能确定调用方，到 **Sources** 用 URL 中稳定的一段设置 XHR/fetch 断点。在开发环境复现一次，可以在匹配请求发出前查看调用栈。 [断点指南](https://developer.chrome.com/docs/devtools/javascript/breakpoints/)
![xhr_breakpoints.png](/tech/web/chrome-devtools/xhr_breakpoints.png)


# 元素面板

## 小技巧

### `h`
  通过 'h' 来隐藏元素

### 拖动 & 放置 元素
  Elements里

### 使用 control (按钮) 来移动元素
  `[ctrl]` + `[⬆]` / `[ctrl]` + `[⬇]`
  \(`[⌘]` + `[⬆]` / `[⌘]` + `[⬇]` on Mac)

### 元素面板中类似于基础编辑器的操作

#### 编辑、撤销：

- `[ctrl]` + `[z]`
- \(`[⌘]` + `[z]` on Mac)

### Shadow editor 阴影编辑器

Style面板 --> box-shadow / text-shadow属性 --> 阴影方形符号

### Timing function editor 定时函数编辑器

如果timing 函数的值没有设置在这个简写的形式中，这个符号不会显示出来)边上的曲线符号

### 插入样式规则的按钮

把鼠标放在样式选择器的选择区域的最后时，显示可以快速地使用 Color 和 Shadow 编辑器添加 CSS 属性的按钮：

- text-shadow
- box-shadow
- color
- background-color

### 在元素面板中展开所有的子节点
右击节点后的 expand recursively 命令

### DOM 断点

追踪DOM的修改  

- 选择 subtree modifications :监听任何它内部的节点被 移除 或者 添加的事件
- 选择 attribute modifications :监听任何当前选中的节点被 添加，移除 或者 被修改值的事件
- 选择 node removal :监听被选中的元素被 移除 的事件
![dom_breakpoints.png](/tech/web/chrome-devtools/dom_breakpoints.png)

断点列表

![breakpoints_hint.png](/tech/web/chrome-devtools/breakpoints_hint.png)

## 颜色选择器

![color_selector.png](/tech/web/chrome-devtools/color_selector.png)

### 只选择你正在用的颜色

介绍颜色选择器的一部分：

- 切换到一个有色调变化的 Material 调色板
- 自定义，可以添加和删除颜色
- 从 CSS Variables 中选择一个你当前页面使用的样式表中存在的颜色
- 或者所有你在页面的 CSS 中使用的颜色

![color_palettes.png](/tech/web/chrome-devtools/color_palettes.png)

### 直观地选择你的颜色

在 **Styles** 打开文字 `color` 旁的色块。读出的对比度以文字前景和 DevTools 能确定的背景计算。WCAG 2.2 对普通文字的 AA 阈值为 `4.5:1`，AAA 为 `7:1`。大字的阈值分别是 `3:1` 和 `4.5:1`。例如不透明的 `#777` 放在白色上约为 `4.478:1`，达到大字 AA，普通文字仍低于阈值。应按未四舍五入的值判定。背景有透明度或状态变化时，检查所评估状态的实际叠色。[^3] [WCAG 增强对比度](https://www.w3.org/WAI/WCAG22/Understanding/contrast-enhanced.html)

# Drawer

有一组平行的选项卡，被隐藏在主窗口之下。
这个组合被称为 `Drawer`，可在其他面板视图下查看 console 等等。

### 如何打开 Drawer
在 DevTools（任何选项卡）中时，按 `[esc]` 来显示它，再次按 `[esc]` 隐藏它

### Drawer 里面到底有什么
- 点击主页面在 Drawer的 console 面板前面的 `⋮` 图标来打开完整选项列表
- Command --> Drawer

再看一遍所有的选项：

- Animations
- Changes
- Console
- Coverage
- Network conditions
- Performance monitor
- Quick source
- Remote devices
- Rendering
- Request blocking
- Search
- Sensors
- What’s new

### 控制传感器
Drawer --> Sensors(传感器)

### 模拟网络状态
Drawer --> Network conditions

### 拿到 source
Drawer --> Quick Source

### 检查代码 coverage

从命令菜单打开 **Show Coverage** 并开始录制。操作一个明确的页面或状态，然后看这段流程实际使用了哪些 JavaScript 和 CSS。按需加载的面板只有打开后才会增加对应的记录。准备删代码前，应录到会使用它的页面与状态。 [Coverage 指南](https://developer.chrome.com/docs/devtools/coverage/)
![coverage.png](/tech/web/chrome-devtools/coverage.png)


[^1]: [Chrome DevTools 文档](https://developer.chrome.com/docs/devtools/)
[^2]: [Console Importer](https://chrome.google.com/webstore/detail/console-importer/hgajpakhafplebkdljleajgbpdmplhie/related)
[^3]: [WCAG 2.2 最低文字对比度](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
