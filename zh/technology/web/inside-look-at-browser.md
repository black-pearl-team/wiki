---
title: 现代浏览器 - 深入理解
description: 对 Mariko Kosaka 所著 Inside look at modern web browser 的理解
published: true
date: 2021-05-20T06:26:25.889Z
tags: browser
editor: markdown
dateCreated: 2020-12-07T07:23:09.114Z
---

[English](/technology/web/inside-look-at-browser.md) · **中文**

# 前言

这篇笔记沿着 Mariko Kosaka 2018 年 Chrome 系列的前两篇，追踪一次打开网页的过程。从地址栏输入，到浏览器处理响应，再到渲染进程接手加载新文档，每一步都有负责的组件。原图展示了它们如何交接，现行的 Chromium 进程文档补足后来发生变化的部分。 [第一篇](https://developer.chrome.com/blog/inside-browser-part1) · [第二篇](https://developer.chrome.com/blog/inside-browser-part2) · [Chromium 进程模型](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/process_model_and_site_isolation.md)


> 在这个由 4 部分组成的文章中，我们将在 Chrome 浏览器中由浅至深地探索从高级架构到渲染管道细节的内容。如果您想知道浏览器如何将你的代码变成运转起来的网站，或者不确定为什么某些特定技术会被推荐用来提高性能，那么本系列适合您。


# 第一部分

核心计算术语、Chrome 多进程结构

## 计算机的核心是 CPU 和 GPU

### 中央处理器-CPU
中央处理器-CPU，可以视为计算机的大脑。
一个CPU内核可以在许多不同的任务传入时一个接一个地处理。
过去，大多数CPU都是单芯片。内核就像生活在同一芯片中的一个CPU。

### 图形处理单元-GPU
图形处理单元-GPU，与CPU不同，GPU擅长处理简单任务，但同时**跨**多个内核。

![computerlevelstruc.png](/tech/web/browser/computerlevelstruc.png)
（计算机体系结构的三层。**机器硬件**在底部，**操作系统**在中间，**应用程序**在顶部。）

## 进程 与 线程

进程可以描述为应用程序的执行程序。
线程是存在于进程内部并由它们执行其进程程序的任何部分。

![process&thread.png](/tech/web/browser/process&thread.png)
（进程作为边界框，线程作为抽象鱼在进程内部游动。）

![process&threadinmemory.png](/tech/web/browser/process&threadinmemory.png)
操作系统给每个进程独立的虚拟地址空间。同一进程里的线程共享这片空间。不同进程可以互发消息，也可以有意共享指定的内存。进程退出时，由操作系统回收它的资源。

![ipc.png](/tech/web/browser/ipc.png)
一个进程可以要求操作系统启动另一个进程来运行不同的任务。发生这种情况时，将为新进程分配内存的不同部分。
如果两个进程需要通话，则可以使用 **进程间通信（IPC）** 进行通话。
许多应用程序都以这种方式工作，因此，如果工作进程无响应，则可以重新启动它，而无需停止正在运行应用程序不同部分的其他进程。

## 浏览器结构

那么如何使用进程和线程构建 Web 浏览器？
它可以是一个具有许多不同线程的进程，也可以是多个具有几个通过 IPC 进行通信的线程的进程。
这里要注意的重要一点是，这些**不同的体系结构是实现细节**。这里以 Chrome 举例。

![browserstruc.png](/tech/web/browser/browserstruc.png)
顶部是**浏览器进程**，它与负责应用程序不同部分的其他进程进行协调。
渲染器执行文档代码并绘制分配给自己的 frame。同一个标签页可以包含由不同渲染器负责的 frame。符合条件的 frame 或标签页也可以复用进程。浏览器会结合站点归属、隔离要求和平台资源选择渲染器。 [Chromium 进程模型](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/process_model_and_site_isolation.md)

## 哪些进程都是管理些什么呢？

![kindsofprocesses.png](/tech/web/browser/kindsofprocesses.png)

- **浏览器进程**
负责地址栏、书签和前进后退等浏览器界面，也协调导航和文件访问等需要较高权限的操作。网络请求由 Chromium 的网络服务执行，可以运行在专用的工具进程中。 [Chromium 网络服务](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/services/network/)

- **渲染器进程**
解析分配给自己的文档和 frame，执行其中的 JavaScript，并参与页面绘制。

- **插件进程**
原示意图用 Flash 说明历史上的独立插件进程。下文的导航例子涉及浏览器、网络服务和渲染器。

- **GPU进程**
与其他进程隔离地处理 GPU 任务。由于 GPU 处理来自多个应用程序的请求并将它们绘制在同一表面上，因此将其分为不同的进程。

## Chrome 多进程的优势

- **不受其他 tab 页的卡顿影响**
假设您有 3 个标签页处于打开状态，每个标签页均由独立的渲染器进程运行。如果一个选项卡变得无响应，则可以关闭无响应的选项卡并继续运行，同时保持其他选项卡的活动状态。
如果几个标签页复用了出问题的渲染进程，它们可能一起受影响。浏览器主进程故障的影响范围更大。

- **安全性和沙箱隔离**(内存保护、访问控制)
由于操作系统提供了一种限制进程特权的方法，因此浏览器可以从某些功能中限制某些进程。例如，Chrome 浏览器限制了处理诸如渲染器进程之类的任意用户输入的进程的任意文件访问。

- **节省内存的控制**
由于进程具有自己的私有内存空间，因此它们通常包含通用基础结构的副本（例如 V8）。这意味着更多的内存使用情况，因为如果它们是同一进程中的线程，将无法共享它们。
符合条件的渲染进程可以复用，浏览器会同时考虑设备的资源和必须满足的隔离要求。 [Chromium 进程模型](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/process_model_and_site_isolation.md)

## 节省更多内存 - Chrome 中的服务化

将相同的方法应用于浏览器进程。
Chrome 正在进行架构更改，以将浏览器程序的每个部分作为一项服务运行，从而可以轻松拆分为不同的进程或聚合为一个进程。

一般的想法是，当 Chrome 在功能强大的硬件上运行时，它可能会将每个服务拆分为不同的进程，从而提供更高的稳定性，但是如果在资源受限的设备上，Chrome 会将服务整合为一个进程，从而节省了内存。

## 分帧渲染器进程 - 站点隔离

同源策略[^1]约束文档之间的多种访问。源由协议、主机和端口确定。用于渲染器分配的站点可以把同一协议和可注册域名下的多个子域归在一起。`https://shop.example.com` 和 `https://account.example.com` 跨源、同站。对前者来说，`https://reviews.example.net` 的 frame 是跨站的，可以分配到店铺渲染器以外的进程。跨站进程隔离减少了渲染器失陷时能接触的数据。同站且兼容的 frame 仍可复用渲染器。Spectre 和 Meltdown 使这一边界更重要。[^2] [Chromium 站点隔离](https://www.chromium.org/Home/chromium-security/site-isolation/)


# 第二部分

地址栏输入、请求和响应处理，以及把文档交给渲染器

## 导航栏中会发生什么

从一个简单的网络浏览用例开始：您在浏览器中输入一个 URL，然后浏览器从 Internet 上获取数据并显示一个页面。（面试中躲不掉的招）
这一小节，重点介绍用户请求网站且浏览器准备呈现页面（也称为导航）的部分。

## 从浏览器进程开始

**浏览器进程**协调导航。2018 年的图把浏览器内的工作画成 UI、网络和存储线程。UI 接收输入。网络与存储工作也可以交给独立服务。以下步骤中，网络服务提供请求结果，浏览器据此选择要呈现的文档和对应的渲染器。 [Chromium 网络服务](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/services/network/)

在地址栏中键入 URL 时，输入的内容将由浏览器进程的 UI 线程处理。
![navigation.png](/tech/web/browser/navigation.png)

## 来一个简单的导航过程

### 第一步：处理输入

当用户开始在地址栏中输入内容时，**UI 线程**首先问的是：“这是搜索查询还是 URL？”。
在Chrome浏览器中，**地址栏**也是**搜索输入字段**，因此UI线程需要解析并决定是定位到搜索引擎还是请求的网站。
- 搜索查询：发送到搜索引擎
- URL：请求 URL 的网站

### 第二步：开始导航

用户按下 Enter 后，浏览器开始导航。以一次未命中缓存的 HTTPS 请求为例，网络服务解析目的地址并建立或复用连接。有些导航可以直接使用缓存或由 Service Worker 提供响应。标签页的加载图标表示导航正在进行。
![startnavi.png](/tech/web/browser/startnavi.png)
（UI 线程与网络线程通信，以导航到mysite.com）

此时，网络线程可能会收到服务器的重定向状态码，例如 HTTP 301。在这种情况下，网络线程与 UI 线程进行通信，告知请求的服务器正在请求重定向。然后，将启动另一个 URL 请求。

### 第三步：读取响应结果

#### 3.1 确定文件MIME类型
一旦响应体（有效负载）开始进入，网络线程将在必要时查看流的前几个字节。响应的 `Content-Type` 标头应说明数据的类型，但是由于可能丢失或错误，因此在此处进行 [MIME Type 嗅探](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Basics_of_HTTP/MIME_types)。

服务器可以发送响应头 `X-Content-Type-Options: nosniff`。Fetch 根据该字段、响应的 `Content-Type`，以及资源在请求中的用途来判断。例如，当一个脚本请求收到声明为 `text/plain` 且带 `nosniff` 的响应时，这个脚本会被阻止。排查时在 Network 面板看实际响应头。 [Fetch 标准](https://fetch.spec.whatwg.org/#x-content-type-options-header)

![filemimetype.png](/tech/web/browser/filemimetype.png)

#### 3.2 处理不同MIME文件
作为页面接收的 HTML 会交给渲染器。若响应带有 `Content-Disposition: attachment`，浏览器可以进入下载流程。浏览器结合响应标头和自己的处理策略决定如何交付内容。 [HTTP Content-Disposition](https://www.rfc-editor.org/rfc/rfc6266.html#section-4.2)

#### 3.3 安全检查

- 恶意名单检查：如果域和响应数据在恶意站点名单中，则网络线程将发出警报以显示警告页面。
- 跨源响应保护。2018 年的文章描述了跨源读取拦截（CORB）。[^3] 后续 Chromium 的 Opaque Response Blocking 可以在部分 `no-cors` 响应进入渲染器前阻断它们。 [Chromium ORB 源码](https://github.com/chromium/chromium/tree/main/services/network/orb)
![securitycheckbynetworkthread.png](/tech/web/browser/securitycheckbynetworkthread.png)
（网络线程检查响应数据是否为来自安全站点的 HTML）

### 第四步：查找渲染进程

一旦完成所有检查，并且网络线程确信浏览器应导航到请求的站点，则网络线程将告知 UI 线程数据已准备就绪。
然后，UI 线程找到一个**渲染进程**来进行网页渲染。
![findrendererprocess.png](/tech/web/browser/findrendererprocess.png)

> **优化**
由于网络请求可能需要几百毫秒才能获得响应，因此将应用优化来加快此过程。当 UI 线程在步骤 2 向网络线程发送 URL 请求时，它已经知道他们正在导航到哪个站点。
**UI 线程尝试与网络请求并行地主动查找或启动渲染器进程。** 
这样，如果一切按预期进行，则当网络线程接收到数据时，渲染器进程已经处于备用位置。如果导航跨站点重定向，则可能不会使用此备用进程，在这种情况下，可能需要其他进程。

### 第五步：提交导航

现在已经准备好数据和渲染器进程，将 IPC 从**浏览器进程**发送到**渲染进程**以提交导航。
它还会传递数据流，因此渲染器进程可以继续接收HTML数据。
渲染器确认提交后，本次导航的新文档已经确定。接下来仍要解析文档、加载其他资源并渲染内容。

此时，地址栏已更新，安全指示符和站点设置UI反映了新页面的站点信息。
选项卡的会话历史记录将被更新，因此 后退/前进 按钮将逐步浏览刚刚导航到的站点。
浏览器有时会保留用于以后恢复会话的信息。按后退键时，还可能从前进后退缓存恢复仍然存活的旧文档。两条路径依赖的状态不同。 [前进后退缓存](https://web.dev/articles/bfcache)

![commitnavigation.png](/tech/web/browser/commitnavigation.png)

### 额外步骤：初始加载完成

提交导航后，渲染器进程将继续加载资源并渲染页面。
渲染器进程“完成”渲染后，它将 IPC 发送回浏览器进程（这是在页面上所有帧上触发所有 `onload` 事件并完成执行之后）。此时，UI 线程在选项卡上停止加载 Loading 图标。
（此处“完成”是因为客户端 JavaScript 仍然可以在此之后加载其他资源并呈现新视图。）

![pageloaded.png](/tech/web/browser/pageloaded.png)

## 导航到其他站点

如果用户再次将不同的 URL 放入地址栏会发生什么？
好吧，浏览器进程将通过相同的步骤导航到不同的站点。
离开当前文档前，浏览器会在适用的导航中检查 `beforeunload`。

`beforeunload` 可以为尚未保存的内容申请一次离开确认。是否弹出取决于浏览器策略和此前的用户交互。重要状态应在内容变化时保存，并用生命周期事件观察页面的实际状态。 [页面生命周期](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)
![navitodifferentpage.png](/tech/web/browser/navitodifferentpage.png)

点击链接或给 `window.location` 赋值，都可能从渲染器发起导航。浏览器负责协调随后的请求和新文档。若只改变地址片段，导航也可以继续使用当前文档。

跨站导航可能切换渲染器。旧文档可能被丢弃，也可能被保留供后退或前进时复用。按后退键以后，如果 `pageshow` 事件的 `persisted === true`，便确认这次访问是从前进后退缓存恢复的。 [前进后退缓存](https://web.dev/articles/bfcache)
有关更多信息，请参见 **页面生命周期状态概述**[^4] 以及如何使用 **页面生命周期 API**[^5] 挂载事件。

![asyncunload&navi.png](/tech/web/browser/asyncunload&navi.png)


[^1]: [Same-origin_policy - Web | MDN](https://developer.mozilla.org/zh-CN/docs/Web/Security/Same-origin_policy)

[^2]: Meltdown and Spectre：一个进程可以使用该漏洞读取（最坏的情况下）任意内存，包括不属于该进程的内存。[meltdown-spectre | developers.google](https://developers.google.com/web/updates/2018/02/meltdown-spectre)

[^3]: [跨源读取拦截 Cross Origin Read Blocking（CORB）](https://www.chromium.org/Home/chromium-security/corb-for-developers)

[^4]: [Page Lifecycle states and events](https://developer.chrome.com/docs/web-platform/page-lifecycle-api#overview_of_page_lifecycle_states_and_events)

[^5]: [Page Lifecycle API](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)
