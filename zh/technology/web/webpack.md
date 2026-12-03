---
title: Webpack 应用和原理
description: 前端工程化构建和打包工具
published: true
date: 2021-01-14T14:05:57.042Z
tags: webpack
editor: markdown
dateCreated: 2021-01-11T15:39:33.917Z
---

[English](/technology/web/webpack.md) · **中文**

# 引入

假设一个页面用到了工具库、样式表和图片。交给浏览器之前，需要确定网页要请求哪些文件，以及它们的地址。Webpack 从入口顺着依赖找全文件，生成 JavaScript 包和相关资源。这里分几步搭一个小例子，再比较本地模块随首包加载和按需加载时，构建产物有什么变化。

## 前端工程化

当下前端领域，逐渐被工程化[^1]一词衡量项目的完整性，主要指下面几个方面的综合作用，可以构建出相对高效的多人协作流程。

### 模块化

不同功能的文件拆分，组织为模块，可以进一步划分为

- 前端代码逻辑的模块化
- 资源和样式文件的模块化

> The FEE can be divided into separate packages covering different portions of the project.

### 组件化

用设计模式的思路拆分页面为组件，每个组件可以针对不同场景进一步做多态和复用

### 规范化

项目规范化，可以进一步划分为：
  
- 项目结构的合理划分
- 代码编写层面的语法和缩进规范
- 组件、函数和工具库的统一文档输出
- 合理的代码源版本控制逻辑
- 组件的配色和交互视觉逻辑

### 测试

结合不同的测试场景和意图，可以进一步划分为：

- 与后端网络交互获取的 RESTful API 数据结构和完整性测试
- 界面组件表现的正确性测试
- 交互到完整业务流程的功能性测试
- 端到端的冒烟测试

### 自动化

自动化流程，可以进一步划分为：

- 自动化打包流程（本地或线上打包）
- 单次提交的自动化本地语法检查和测试用例覆盖检测
- 通过脚本、平台和容器化技术自动化部署到不同环境
- 以及不同环境的自动化流水线持续集成，测试通过率、失败错误信息报告

### 环境隔离

将开发、测试、灰度、预发布和生产环境做隔离（具体区分几个环境视业务场景而定），并使流水线能够在不同的环境中做集成测试。

## 什么是 Webpack

那么 Webpack 和上一节提及的工程化又有什么关系？

试想一下，我们编写的 JavaScript，可能在不同的模块化[^2]和语言规范（ECMAScript）[^3]支持下，与不同开发组织形式的 CSS（Less、Scss）相互配合，克服诸多浏览器平台和兼容性问题，才能顺利输出展示为完整的前端页面。

而 Webpack 作为项目模块的打包工具，依赖丰富的生态插件支持，可以配合脚本处理前端项目依赖、组件和规范化等诸多问题，我们可以以较小的代价完成上述流程的运作。

<img src="/technology/web/webpack/webpack.png" alt="webpack.png" width="95%">

# 核心功能

既然 Webpack 可以解决前端工程化的部分问题，接下来我们便结合文档，一步步理解该工具的使用方式，然后结合使用场景思考其原理和实现方法。

## 从一个简单的用例开始

从一个简单的示例[^4]开始理解 Webpack 如何组织并编译 JavaScript 实现的模块，最终输出到 HTML 页面中。

下面各阶段共用一个空的演示项目。从含有 `package.json` 和 `webpack.config.cjs` 的目录运行构建。步骤使用 Webpack 5。Latte Web 的配套练习从一开始就生成 HTML。 [Latte Web 起步示例](https://github.com/L-Jovi/latte-web/tree/d0da86df1c44fa21330221e05161228a074aa0b9/tooling/webpack/getting-started)

```bash
mkdir webpack-demo && cd webpack-demo
npm init -y
npm pkg set type=module
npm install --save-dev webpack@5.113.0 webpack-cli@6.0.1
npm install lodash@4.18.1
mkdir -p src dist
```

添加 HTML 模板和源码文件同步为下面的目录结构。 项目设置为 ES module，`src/*.js` 使用 import。构建配置用 `.cjs`，因而可以继续用 CommonJS 的 `require` 和 `module.exports`。

```bash
.
├── dist
│   └── index.html
├── src
│   └── index.js
└── webpack.config.cjs

```

把下面的内容放到 `src/index.js`。Lodash 提供一个可从入口找到的外部依赖。

```js
import _ from 'lodash'

function component() {
  var element = document.createElement('div')

  element.innerHTML = _.join(['Hello', 'Webpack'], ' ')

  return element
}

document.body.appendChild(component())
```

虽然 Webpack 4 开始就支持无配置执行，为便于后面的功能迭代，我们继续添加配置 `webpack.config.cjs` 的内容。

配置以 `src/index.js` 为入口，顺着 import 找依赖，输出 `dist/bundle.js`。打包模块和为旧浏览器转换语法是两项构建决策。如果需要兼容某个浏览器，要明确构建目标，并按所需语法配置转换工具。 [Webpack 起步指南](https://webpack.js.org/guides/getting-started/)

```js
const path = require('node:path');

module.exports = {
  mode: 'development',
  entry: './src/index.js',
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
};
```

接着准备 HTML 模板，引入上述的 JavaScript 文件。

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Getting Started</title>
  </head>
  <body>
    <script defer src="./bundle.js"></script>
  </body>
</html>
```

最后使用 npx 调用 Webpack 命令运行。

```bash
npx webpack
```

打开 `dist/index.html`。手写的 HTML 会加载 `bundle.js`，其中包含入口逻辑和 Lodash。脚本运行后页面上会出现 `Hello Webpack`。

## 资源管理

上一节把 JavaScript 模块打进了包。这一节用三种方式引用其他文件。CSS 转成浏览器运行时将应用的样式，图片导入得到一个输出文件的 URL，XML 导入得到原始文本。

这一节我们针对该问题进行配置和处理，改动点可以参考 [`asset-management`](https://github.com/L-Jovi/latte-web/tree/d0da86df1c44fa21330221e05161228a074aa0b9/tooling/webpack/asset-management)。

把一张小 JPEG 放在 `src/icon.jpg`，把 `<catalog><item>Hello webpack</item></catalog>` 写入 `src/data.xml`，再加上下文的 `src/style.css`，最后用以下代码替换 `src/index.js`。早期例子使用独立的文件和 XML loader。 [Latte Web 资源文件](https://github.com/L-Jovi/latte-web/tree/d0da86df1c44fa21330221e05161228a074aa0b9/tooling/webpack/asset-management/src)

```js
import _ from 'lodash'
import './style.css'
import Icon from './icon.jpg'
import Data from './data.xml'

function component() {
  var element = document.createElement('div')

  element.innerHTML = _.join(['Hello', 'webpack'], ' ');
  element.classList.add('hello')

  var myIcon = new Image()
  myIcon.src = Icon

  element.appendChild(myIcon)

  console.log(Data)

  return element
}

document.body.appendChild(component())
```

注意我们的样式文件中对 `.hello` 类名引入了上述图片作为背景图。

```css
.hello {
  color: red;
  background: url('./icon.jpg');
}
```

你可能已经意识到了，我们一直使用 ES6 作为开发语言，而 Webpack 通过其模块[^5]功能可以对不同类型的文件和不同规范化的 JavaScript 语法做处理，即为 Webpack 视角的模块化支持，如果不依赖生态提供的模块能力，Webpack 原生就支持下面几种模块类型。

- ECMAScript 模块
- CommonJS 模块（Node.js 使用的模块系统）
- AMD 模块
- 资源文件
- WebAssembly 模块

配置按后缀匹配不同输入。Webpack 5 的 `asset/resource` 会输出 JPEG，并把它的 URL 提供给 JavaScript 和 CSS。`asset/source` 把 XML 原文作为字符串提供给 JavaScript。 [Asset Modules](https://webpack.js.org/guides/asset-modules/)

以 CSS 为例，普通 loader 从右往左执行。`css-loader` 处理 CSS，并顺着 `url()` 找到图片。打包后的脚本在浏览器中执行时，`style-loader` 把生成的样式加入页面。静态 HTML 仍只负责加载脚本。 [style-loader](https://webpack.js.org/loaders/style-loader/)

```js
const path = require('node:path');

module.exports = {
  mode: 'development',
  entry: './src/index.js',
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
  module: {
    rules: [
      { test: /\.css$/, use: ['style-loader', 'css-loader'] },
      { test: /\.(png|svg|jpe?g|gif)$/, type: 'asset/resource' },
      { test: /\.xml$/, type: 'asset/source' },
    ],
  },
};
```

在项目根目录安装 CSS loader 后重新构建。先确认 `dist` 中输出了图片，再打开 `dist/index.html` 看样式和控制台里的 XML 文本。

```bash
npm install --save-dev style-loader@4.0.0 css-loader@7.1.5
npx webpack
```

## 输出管理

用一个在点击时执行 `print.js` 的按钮替换上一节的资源示例。静态 import 会让本地模块和入口一起进入最初的包。构建生成的 HTML 可以直接引用含哈希的入口文件。后面的动态 import 会另外生成一个 chunk，便于比较两种加载时机。 Latte Web 的另一个例子可用于比较显式设置两个入口的输出。 [Latte Web 双入口示例](https://github.com/L-Jovi/latte-web/tree/d0da86df1c44fa21330221e05161228a074aa0b9/tooling/webpack/output-management)

为了模拟增加的入口引用模块，我们修改 `src/index.js` 为：

```js
import _ from 'lodash'
import printMe from './print.js'

function component() {
  var element = document.createElement('div')
  var btn = document.createElement('button')

  element.innerHTML = _.join(['Hello', 'webpack'], ' ')

  btn.innerHTML = 'Click me and check the console!'
  btn.onclick = printMe

  element.appendChild(btn)

  return element
}

document.body.appendChild(component())
```

这样，不仅有从第三方依赖的 Lodash 模块，又多出来了我们自己实现的本地模块 `src/print.js`，这里我们简单提供一个打印功能即可。

```js
export default function printMe() {
  console.log('I get called from print.js!')
}
```

替换好 `src/index.js` 并添加 `src/print.js` 后，使用下面的配置。这一步开始生成 HTML，`output.clean` 会清理 `dist` 内的过期产物。此后手写文件放在输出目录之外。 [Webpack 输出配置](https://webpack.js.org/configuration/output/#outputclean)

```js
const path = require('node:path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  mode: 'development',
  entry: { app: './src/index.js' },
  output: {
    filename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
    clean: true,
  },
  plugins: [new HtmlWebpackPlugin({ title: 'Output Management' })],
};
```

插件会注册到构建过程的钩子上。`HtmlWebpackPlugin` 生成 `index.html` 时能拿到本次构建的入口产物。运行下面的命令后，比较 HTML 中的脚本 `src` 和磁盘上的哈希文件名。再打开生成的页面，点击按钮走一遍静态导入。 [输出管理指南](https://webpack.js.org/guides/output-management/)

```bash
npm install --save-dev html-webpack-plugin@5.6.8
npx webpack
```

## 开发

先确认上面的一次性构建能重现。Watch 模式在文件变化后重新构建。开发服务器还可以提供当前构建结果并刷新或更新页面。 [开发指南](https://webpack.js.org/guides/development/)

## 代码切分

删掉 `import printMe from './print.js'`，再用下面的代码替换 `btn.onclick = printMe`。重新构建会给 `print.js` 生成独立 chunk。生成的 HTML 加载入口包，点击按钮后再由运行时请求该 chunk。用本地 HTTP 服务打开生成页，可以在 DevTools 的 Network 里观察第一次点击时的请求。 [代码切分指南](https://webpack.js.org/guides/code-splitting/)

```js
btn.onclick = async () => {
  const { default: printMe } = await import('./print.js');
  printMe();
};
```

## 缓存

使用 `[contenthash]` 后，输出内容变化可以带来新的 URL。构建生成的 HTML 会引用同一批入口文件。部署时，只要读者还有可能拿到旧 HTML，对应的老资源就还有消费者。 [缓存指南](https://webpack.js.org/guides/caching/)

## 热模块替换（HMR）

HMR 在运行中的开发页面替换修改过的模块。接受更新的模块可以保留周边状态，并要释放自己换下来的订阅等资源。整页刷新会重建页面状态。 [HMR 指南](https://webpack.js.org/guides/hot-module-replacement/)

## 代码裁剪

当构建知道模块的导入关系和副作用时，可以裁剪未用的导出。应在生产构建产物里确认哪些代码消失。样式表等只要 import 就需要执行的模块，要如实声明它们的副作用。 [Tree shaking 指南](https://webpack.js.org/guides/tree-shaking/)

## 填充

旧代码有时默认存在某个全局标识符。`ProvidePlugin` 可在构建时给指定的标识符补上所需导入。选用这种兼容做法时，应先查清旧代码实际依赖哪些标识符。 [Shimming 指南](https://webpack.js.org/guides/shimming/)

## 插件

插件可以作用于整个构建。本例中，`HtmlWebpackPlugin` 在入口产物的文件名确定后，生成引用这些文件的 HTML。 [插件概念](https://webpack.js.org/concepts/plugins/)

## DLL

早期的 DLL 做法先打包一组模块，再把清单交给使用那组模块的应用构建。应用和预构建的配置需要保持一致。 [DllPlugin](https://webpack.js.org/plugins/dll-plugin/)

# Webpack 原理

## AST

Webpack 把 JavaScript 模块解析成抽象语法树（AST），从 import 等结构找出模块依赖。依赖图随后用于决定每个 chunk 包含哪些模块。解析关系和输出文件发生在不同阶段。 [Webpack 内部机制](https://webpack.js.org/concepts/under-the-hood/)

## Hooks

Compiler 和 Compilation 的钩子让插件在构建的特定阶段取得信息。这里生成 HTML 需要已经确定的入口文件名，插件因此读取编译产物。对单个模块的 loader 处理则发生在形成产物之前。 [Compiler hooks](https://webpack.js.org/api/compiler-hooks/)
[^1]: [Front-end engineering - Wikipedia](https://en.wikipedia.org/wiki/Front-end_engineering)
[^2]: [Understanding (all) JavaScript module formats and tools](https://weblogs.asp.net/dixin/understanding-all-javascript-module-formats-and-tools)
[^3]: [ECMAScript - Wikipedia](https://en.wikipedia.org/wiki/ECMAScript)
[^4]: [Getting Started | webpack](https://webpack.js.org/guides/getting-started/)
[^5]: [Modules | webpack](https://webpack.js.org/concepts/modules/#what-is-a-webpack-module)
