---
title: Webpack in Practice and Principle
description: A build and bundling tool for front-end engineering
published: true
date: 2026-09-30T13:35:19.000Z
tags: webpack
editor: markdown
dateCreated: 2026-09-30T13:35:19.000Z
---

**English** · [中文](/zh/technology/web/webpack.md)

# Introduction

Suppose a page imports a utility library, a stylesheet and an image. The browser needs URLs it can actually load. Webpack starts from the source entry, follows the dependencies and emits a JavaScript bundle and related files. This article builds that example in stages, then shows how to tell when a local module belongs in the first bundle or is loaded later.

## Front-end engineering

In the front-end field these days, how complete a project is has gradually come to be measured by the word engineering[^1]. It mainly means the combined effect of the following aspects, which together can build a fairly efficient workflow for many people working together.

### Modularization

Files with different functions are split up and organized as modules, which can be further divided into

- modularization of front-end code logic
- modularization of assets and style files

> The FEE can be divided into separate packages covering different portions of the project.

### Componentization

Split pages into components with design-pattern thinking; each component can be further made polymorphic and reused for different scenarios

### Standardization

Project standardization can be further divided into:
  
- A sensible division of the project structure
- Syntax and indentation standards at the code-writing level
- Unified documentation output for components, functions and utility libraries
- Sensible version control logic for the source code
- Color schemes and visual interaction logic for components

### Testing

Depending on the testing scenario and intent, it can be further divided into:

- Tests of the data structure and completeness of the RESTful API data fetched from the backend over the network
- Tests that UI components render correctly
- Functional tests from interactions through to complete business flows
- End-to-end smoke tests

### Automation

The automated workflow can be further divided into:

- Automated bundling (bundling locally or online)
- Automated local syntax checks and test-case coverage checks for each commit
- Automated deployment to different environments through scripts, platforms and containerization
- And continuous integration through automated pipelines in different environments, with reports on test pass rates and failures

### Environment isolation

Isolate the development, testing, canary, pre-release and production environments (exactly how many environments depends on the business), and let the pipeline run integration tests in the different environments.

## What is Webpack

So what does Webpack have to do with the engineering mentioned in the last section?

Think about it: the JavaScript we write, supported by different module systems[^2] and language specifications (ECMAScript)[^3], has to work together with CSS organized in different ways (Less, Scss) and get past lots of browser platform and compatibility problems before it can finally be output and shown as a complete front-end page.

As a bundler for project modules, backed by a rich ecosystem of plugins, Webpack can work with scripts to handle many problems such as front-end project dependencies, components and standardization, so we can get the workflow above running at a fairly small cost.

<img src="/technology/web/webpack/webpack.png" alt="webpack.png" width="95%">

# Core features

Since Webpack can solve part of the problems of front-end engineering, next we'll go through the docs and understand how to use the tool step by step, and then think about its principles and implementation in light of the use cases.

## Starting with a simple example

We start from a simple example[^4] to understand how Webpack organizes and compiles modules written in JavaScript, and finally outputs them into an HTML page.

Use one empty demo directory throughout. Run each build from the directory containing `package.json` and `webpack.config.cjs`. The steps here use Webpack 5. The companion Latte Web exercise uses a generated HTML page from the start. [Latte Web getting-started example](https://github.com/L-Jovi/latte-web/tree/d0da86df1c44fa21330221e05161228a074aa0b9/tooling/webpack/getting-started)

```bash
mkdir webpack-demo && cd webpack-demo
npm init -y
npm pkg set type=module
npm install --save-dev webpack@5.113.0 webpack-cli@6.0.1
npm install lodash@4.18.1
mkdir -p src dist
```

Add an HTML template and source files so the directory matches the structure below. The package uses ES modules for its `src/*.js` files. The `.cjs` suffix keeps the build configuration in CommonJS so it can use `require` and `module.exports`.

```bash
.
├── dist
│   └── index.html
├── src
│   └── index.js
└── webpack.config.cjs

```

Put the following in `src/index.js`. The Lodash import gives Webpack an external package to resolve from this entry.

```js
import _ from 'lodash'

function component() {
  var element = document.createElement('div')

  element.innerHTML = _.join(['Hello', 'Webpack'], ' ')

  return element
}

document.body.appendChild(component())
```

Although Webpack has supported running without configuration since Webpack 4, to make the later iterations easier we go on to add a `webpack.config.cjs` configuration.

The configuration below follows imports starting at `src/index.js` and writes `dist/bundle.js`. Bundling module formats and transpiling source syntax for older browsers are separate decisions. A browser compatibility requirement belongs in the build target and any source transpiler configuration. [Webpack getting started](https://webpack.js.org/guides/getting-started/)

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

Next, prepare the HTML template and bring in the JavaScript file above.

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

Finally, run the Webpack command with npx.

```bash
npx webpack
```

Open `dist/index.html`. The hand-written HTML loads `bundle.js`, which contains the entry code and Lodash. The bundle adds `Hello Webpack` to the page.

## Asset management

The first build packages the JavaScript. This build shows three different ways the bundle can refer to other files. CSS is transformed into runtime style content, the image import produces the URL of an emitted file, and the XML import provides the original text.

In this section we configure things to handle that; for the changes, see [`asset-management`](https://github.com/L-Jovi/latte-web/tree/d0da86df1c44fa21330221e05161228a074aa0b9/tooling/webpack/asset-management).

Put any small JPEG at `src/icon.jpg`. Put `<catalog><item>Hello webpack</item></catalog>` in `src/data.xml`, add the `src/style.css` shown below, and replace `src/index.js` with this code. The historical demo used separate file and XML loaders. [Latte Web asset inputs](https://github.com/L-Jovi/latte-web/tree/d0da86df1c44fa21330221e05161228a074aa0b9/tooling/webpack/asset-management/src)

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

Note that our stylesheet gives the `.hello` class the image above as its background.

```css
.hello {
  color: red;
  background: url('./icon.jpg');
}
```

You may have noticed that we've been writing ES6 all along, and Webpack, through its modules[^5] feature, can handle different types of files and JavaScript syntax following different standards; this is modularization support from Webpack's point of view. Without relying on the module abilities the ecosystem provides, Webpack natively supports these module types.

- ECMAScript modules
- CommonJS modules (the module system Node.js uses)
- AMD modules
- Assets
- WebAssembly modules

The new rules match file types by extension. Webpack 5's `asset/resource` emits the JPEG and returns its URL to both JavaScript and CSS. `asset/source` gives the JavaScript the XML contents as a string. [Asset Modules](https://webpack.js.org/guides/asset-modules/)

For CSS, the normal loaders run right to left. `css-loader` handles the CSS and follows its `url()` to the image. `style-loader` puts the generated CSS into a style element when the bundle runs in the browser. The static HTML file still only loads the script. [style-loader](https://webpack.js.org/loaders/style-loader/)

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

Install the CSS loaders at the project root and build again. Check that `dist` contains the image, then open `dist/index.html` to see the styled output and the XML text in the console.

```bash
npm install --save-dev style-loader@4.0.0 css-loader@7.1.5
npx webpack
```

## Output management

Replace the asset example with a button that imports a local `print.js`. Both files belong to one entry initially because the import is static. The build can generate the HTML that points at that entry's hashed JavaScript filename. A later dynamic import produces a second chunk so you can compare how the two files are loaded. Latte Web also shows what happens with two explicitly named entries. [Latte Web two-entry example](https://github.com/L-Jovi/latte-web/tree/d0da86df1c44fa21330221e05161228a074aa0b9/tooling/webpack/output-management)

To simulate an extra module referenced from the entry, we change `src/index.js` to:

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

Now, besides the third-party Lodash module, there's also a local module we wrote ourselves, `src/print.js`; here we just give it a simple print function.

```js
export default function printMe() {
  console.log('I get called from print.js!')
}
```

Use the following configuration after replacing `src/index.js` and adding `src/print.js`. This stage generates the HTML, and `output.clean` removes stale files in `dist`. Keep files written by hand outside this generated directory from this point on. [Webpack output configuration](https://webpack.js.org/configuration/output/#outputclean)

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

Plugins register for build hooks. `HtmlWebpackPlugin` reads the emitted entry assets when it generates `index.html`. Run the build and compare the script's `src` with the hashed JavaScript filename on disk. Open the generated page and press the button to exercise the static import. [Output guide](https://webpack.js.org/guides/output-management/)

```bash
npm install --save-dev html-webpack-plugin@5.6.8
npx webpack
```

## Development

Start from the reproducible one-off build above. Watch mode rebuilds on source edits. A development server can also serve the current build and reload or update the page. [Development guide](https://webpack.js.org/guides/development/)

## Code splitting

Remove the static `import printMe from './print.js'` line and replace `btn.onclick = printMe` with the following. The clean build now emits a separate chunk for `print.js`. The generated HTML loads the entry. The click asks the runtime to load the additional chunk. On a local HTTP server, record the first click in DevTools Network to see when it is fetched. [Code splitting guide](https://webpack.js.org/guides/code-splitting/)

```js
btn.onclick = async () => {
  const { default: printMe } = await import('./print.js');
  printMe();
};
```

## Caching

With `[contenthash]`, changes to emitted entry code can change its URL. Using the generated HTML keeps the entry URL tied to the same build. When deploying, keep old referenced assets available as long as readers can still receive old HTML. [Caching guide](https://webpack.js.org/guides/caching/)

## Hot Module Replacement (HMR)

HMR exchanges changed modules in the running development page. An accepting module can preserve surrounding state and must release subscriptions or other resources it replaces. A full page reload creates a new page state. [HMR guide](https://webpack.js.org/guides/hot-module-replacement/)

## Tree shaking

The build can remove unused exports when it understands the module's imports and side effects. Check a production build to see which code actually stopped shipping. A side-effect declaration must account for modules such as stylesheets that need to run when imported. [Tree shaking guide](https://webpack.js.org/guides/tree-shaking/)

## Shimming

Legacy code sometimes expects a global that does not appear in its imports. `ProvidePlugin` can insert an import for a known identifier as a compatibility step. Inspect which identifiers the code needs when choosing the shim. [Shimming guide](https://webpack.js.org/guides/shimming/)

## Plugins

A plugin can act on the compilation as a whole. Here `HtmlWebpackPlugin` sees the entry assets after Webpack determines their filenames, then writes HTML that points to them. [Plugins](https://webpack.js.org/concepts/plugins/)

## DLL

The older DLL approach prebuilds a set of modules and shares a manifest with app builds that use those exact modules. It depends on keeping the prebuild and app configuration in agreement. [DllPlugin](https://webpack.js.org/plugins/dll-plugin/)

# How Webpack works

## AST

For JavaScript modules, Webpack parses code into an abstract syntax tree (AST). It discovers module relationships from constructs such as imports and uses the dependency graph to decide what belongs to each chunk. The discovery and output are separate stages. [Under the hood](https://webpack.js.org/concepts/under-the-hood/)

## Hooks

Compiler and compilation hooks give plugins access to specific points in the build. In the example, HTML generation needs the names of emitted entry assets, so the plugin observes compilation results. A per-file loader transforms module input before that output exists. [Compiler hooks](https://webpack.js.org/api/compiler-hooks/)
[^1]: [Front-end engineering - Wikipedia](https://en.wikipedia.org/wiki/Front-end_engineering)
[^2]: [Understanding (all) JavaScript module formats and tools](https://weblogs.asp.net/dixin/understanding-all-javascript-module-formats-and-tools)
[^3]: [ECMAScript - Wikipedia](https://en.wikipedia.org/wiki/ECMAScript)
[^4]: [Getting Started | webpack](https://webpack.js.org/guides/getting-started/)
[^5]: [Modules | webpack](https://webpack.js.org/concepts/modules/#what-is-a-webpack-module)
