---
title: Modern Browsers - A Deeper Look
description: Our reading of Mariko Kosaka's Inside look at modern web browser
published: true
date: 2026-09-30T13:35:19.000Z
tags: browser
editor: markdown
dateCreated: 2026-09-30T13:35:19.000Z
---

**English** · [中文](/zh/technology/web/inside-look-at-browser.md)

# Preface

These notes follow the first two parts of Mariko Kosaka's 2018 Chrome series. They trace one navigation from the address bar, through request and response handling, to the renderer that loads the new document. The original diagrams help explain which part of the browser owns each step. Chromium's current process documentation supplies the details where process placement has evolved. [Part 1](https://developer.chrome.com/blog/inside-browser-part1) · [Part 2](https://developer.chrome.com/blog/inside-browser-part2) · [Chromium process model](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/process_model_and_site_isolation.md)


> In this 4-part article, we'll explore the Chrome browser from the shallow end to the deep, from its high-level architecture down to the details of the rendering pipeline. If you want to know how a browser turns your code into a working website, or you aren't sure why certain techniques get recommended for improving performance, this series is for you.


# Part 1

Core computing terms, Chrome's multi-process architecture

## At the core of a computer are the CPU and the GPU

### Central processing unit - CPU
The central processing unit, the CPU, can be thought of as the computer's brain.
A CPU core can handle many different tasks one after another as they come in.
In the past, most CPUs were a single chip. A core is like a CPU living in the same chip.

### Graphics processing unit - GPU
The graphics processing unit, the GPU, is different from the CPU: the GPU is good at handling simple tasks, but **across** many cores at the same time.

![computerlevelstruc.png](/tech/web/browser/computerlevelstruc.png)
(The three layers of computer architecture. **Machine hardware** at the bottom, the **operating system** in the middle, **applications** on top.)

## Processes and threads

A process can be described as an application's executing program.
A thread is what lives inside a process and carries out any part of its process's program.

![process&thread.png](/tech/web/browser/process&thread.png)
(The process as a bounding box, with threads as abstract fish swimming inside it.)

![process&threadinmemory.png](/tech/web/browser/process&threadinmemory.png)
The operating system gives a process its own virtual address space. Its threads share that space. Separate processes exchange messages and can deliberately share selected memory. Process exit is what lets the operating system reclaim the process's resources.

![ipc.png](/tech/web/browser/ipc.png)
A process can ask the operating system to start another process to run a different task. When that happens, a different part of memory is allocated to the new process.
If two processes need to talk, they can do it with **inter-process communication (IPC)**.
Many applications work this way, so if a worker process stops responding, it can be restarted without stopping the other processes that run different parts of the application.

## Browser architecture

So how is a web browser built out of processes and threads?
It could be one process with many different threads, or many processes, each with a few threads, communicating over IPC.
The important thing to note here is that these **different architectures are implementation details**. Chrome is the example here.

![browserstruc.png](/tech/web/browser/browserstruc.png)
At the top is the **browser process**, which coordinates with the other processes that take care of different parts of the application.
A renderer runs document code and renders frames. One tab can contain frames in more than one renderer. Compatible frames or tabs can share a renderer under the process model and platform's resource policy. The browser follows the documents' site assignments when it chooses a process. [Chromium process model](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/process_model_and_site_isolation.md)

## What does each process manage?

![kindsofprocesses.png](/tech/web/browser/kindsofprocesses.png)

- **Browser process**
Owns the browser controls and coordinates privileged operations such as navigation and file access. Network I/O is handled by Chromium's network service, which can run in a dedicated utility process. [Chromium network service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/services/network/)

- **Renderer process**
Runs the web documents and frames assigned to it. It parses their content, runs their JavaScript and participates in rendering them.

- **Plugin process**
Flash illustrates a separate plugin process in the series' historical diagram. The navigation example below uses the browser, network service and renderer.

- **GPU process**
Handles GPU tasks in isolation from the other processes. Because the GPU handles requests from multiple applications and draws them on the same surface, it's split out into its own process.

## Advantages of Chrome's multi-process design

- **Not affected when another tab freezes**
Say you have 3 tabs open, each run by its own renderer process. If one tab becomes unresponsive, you can close it and move on while the other tabs stay alive.
If several tabs share the failing renderer, they can be affected together. A browser-process failure has a wider scope.

- **Security and sandboxing** (memory protection, access control)
Since the operating system provides a way to restrict a process's privileges, the browser can keep certain processes away from certain features. For example, Chrome restricts arbitrary file access for processes that handle arbitrary user input, like the renderer process.

- **Memory-saving controls**
Because processes have their own private memory space, they often contain copies of common infrastructure (V8, for example). That means more memory use, since they can't share these the way threads in the same process could.
Chromium can reuse renderer processes when compatible. The process model considers device resources and isolation requirements together. [Chromium process model](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/process_model_and_site_isolation.md)

## Saving more memory - servicification in Chrome

The same approach is applied to the browser process.
Chrome is going through architecture changes to run each part of the browser program as a service, so it can easily be split into different processes or combined into one.

The general idea is that when Chrome runs on powerful hardware, it may split each service into a different process for more stability, but on a resource-constrained device, Chrome consolidates the services into one process to save memory.

## Per-frame renderer processes - site isolation

The same-origin policy[^1] governs many interactions between documents. An origin includes scheme, host and port. A site used for renderer isolation can group subdomains of the same registrable domain under the same scheme. `https://shop.example.com` and `https://account.example.com` are cross-origin and same-site. A frame from `https://reviews.example.net` is cross-site to that shop and can run outside the shop's renderer. Cross-site process separation limits the data available to a compromised renderer. The browser can reuse a renderer for compatible frames from the same site. This boundary became more important after Spectre and Meltdown.[^2] [Chromium Site Isolation](https://www.chromium.org/Home/chromium-security/site-isolation/)


# Part 2

Address bar input, request and response handling, and the handoff to the renderer

## What happens in navigation

Let's start with a simple web browsing use case: you type a URL into the browser, then the browser fetches data from the internet and displays a page. (The move you can't dodge in an interview.)
This section focuses on the part where the user requests a site and the browser gets ready to render the page (also called navigation).

## It starts with the browser process

The **browser process** owns the navigation. The 2018 illustration labels its UI, network and storage threads. The UI accepts input. Network and storage work can cross process boundaries through services. In the steps below, the network service handles the request while the browser coordinates the choice of document and renderer. [Chromium network service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/services/network/)

When you type a URL into the address bar, your input is handled by the browser process's UI thread.
![navigation.png](/tech/web/browser/navigation.png)

## A simple navigation

### Step 1: handling input

When the user starts typing into the address bar, the first thing the **UI thread** asks is: "Is this a search query or a URL?".
In Chrome, the **address bar** is also a **search input field**, so the UI thread needs to parse the input and decide whether to send you to a search engine or to the site you requested.
- Search query: sent to the search engine
- URL: request the site at that URL

### Step 2: starting navigation

When the user presses Enter, the browser begins navigation. In an ordinary uncached HTTPS fetch, the network service resolves the destination and makes or reuses a connection. A cache entry or a service worker can satisfy some navigations sooner. The loading icon represents the navigation in progress.
![startnavi.png](/tech/web/browser/startnavi.png)
(The UI thread talks to the network thread to navigate to mysite.com)

At this point, the network thread may get a redirect status code from the server, such as HTTP 301. In that case, the network thread tells the UI thread that the server is asking for a redirect. Then another URL request is started.

### Step 3: reading the response

#### 3.1 Working out the file's MIME type
Once the response body (the payload) starts coming in, the network thread looks at the first few bytes of the stream if needed. The response's `Content-Type` header should say what type of data it is, but since it can be missing or wrong, [MIME Type sniffing](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Basics_of_HTTP/MIME_types) (in Chinese) is done here.

The server can send the response header `X-Content-Type-Options: nosniff`. Fetch uses it together with the response's `Content-Type` and the requested destination. For example, a response declared `text/plain` with `nosniff` is blocked as a script. The response headers in the Network panel are the first place to check for this failure. [Fetch Standard](https://fetch.spec.whatwg.org/#x-content-type-options-header)

![filemimetype.png](/tech/web/browser/filemimetype.png)

#### 3.2 Handling different MIME files
An HTML response accepted for navigation can be passed to the renderer. A response marked with `Content-Disposition: attachment` can instead enter the download flow. Response headers and browser policy decide how the browser handles the content. [HTTP Content-Disposition](https://www.rfc-editor.org/rfc/rfc6266.html#section-4.2)

#### 3.3 Security checks

- Malicious list check: if the domain and the response data match a list of malicious sites, the network thread raises an alert to show a warning page.
- Cross-origin response protections: the 2018 article describes Cross-Origin Read Blocking.[^3] Chromium's later Opaque Response Blocking can stop some `no-cors` responses before they reach a renderer. [Chromium ORB source](https://github.com/chromium/chromium/tree/main/services/network/orb)
![securitycheckbynetworkthread.png](/tech/web/browser/securitycheckbynetworkthread.png)
(The network thread checks whether the response data is HTML from a safe site)

### Step 4: finding a renderer process

Once all the checks are done and the network thread is confident the browser should navigate to the requested site, the network thread tells the UI thread that the data is ready.
The UI thread then finds a **renderer process** to render the web page.
![findrendererprocess.png](/tech/web/browser/findrendererprocess.png)

> **Optimization**
Since a network request can take a few hundred milliseconds to get a response, an optimization is applied to speed this process up. When the UI thread sends the URL request to the network thread in step 2, it already knows which site they're navigating to.
**The UI thread tries to proactively find or start a renderer process in parallel with the network request.** 
This way, if everything goes as expected, a renderer process is already on standby by the time the network thread receives the data. If the navigation redirects cross-site, this standby process might not be used, and in that case a different process may be needed.

### Step 5: committing the navigation

Now that the data and the renderer process are ready, an IPC is sent from the **browser process** to the **renderer process** to commit the navigation.
It also passes along the data stream, so the renderer process can keep receiving HTML data.
The commit confirmation means the new document has been selected for this navigation. Parsing, subresource loading and rendering continue in the renderer.

At this point the address bar is updated, and the security indicator and the site settings UI reflect the site information of the new page.
The tab's session history is updated, so the back/forward buttons will step through the sites just navigated to.
The browser can persist information used to restore a session later. A Back navigation can also restore a still-live document from the back/forward cache, depending on its eligibility. Those use different state. [Back/forward cache](https://web.dev/articles/bfcache)

![commitnavigation.png](/tech/web/browser/commitnavigation.png)

### Extra step: initial load complete

After the navigation is committed, the renderer process keeps loading resources and renders the page.
Once the renderer process "finishes" rendering, it sends an IPC back to the browser process (this is after all the `onload` events have fired on all the frames in the page and finished running). At this point, the UI thread stops the loading icon on the tab.
("Finishes" here, because client-side JavaScript can still load extra resources and render new views after this.)

![pageloaded.png](/tech/web/browser/pageloaded.png)

## Navigating to a different site

What happens if the user puts a different URL into the address bar again?
Well, the browser process goes through the same steps to navigate to the different site.
Before leaving the current document, the browser can check `beforeunload` when it applies to that navigation.

A `beforeunload` handler can request a confirmation for unsaved work. A prompt depends on browser policy and prior user interaction. Save important state as it changes and use lifecycle events to observe the page's state. [Page Lifecycle API](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)
![navitodifferentpage.png](/tech/web/browser/navitodifferentpage.png)

A link click or a script that assigns `window.location` can initiate navigation from a renderer. The browser still coordinates the request and the new document. A fragment-only change can instead keep the current document.

Cross-site navigation can switch renderer processes. The previous document can be discarded or kept for possible back/forward restoration. After going Back, a `pageshow` event with `persisted === true` confirms that this visit restored the document from that cache. [Back/forward cache](https://web.dev/articles/bfcache)
For more, see the **overview of page lifecycle states**[^4] and how to hook into events with the **Page Lifecycle API**[^5].

![asyncunload&navi.png](/tech/web/browser/asyncunload&navi.png)


[^1]: [Same-origin_policy - Web | MDN](https://developer.mozilla.org/zh-CN/docs/Web/Security/Same-origin_policy) (in Chinese)

[^2]: Meltdown and Spectre: a process can use these vulnerabilities to read (in the worst case) arbitrary memory, including memory that doesn't belong to that process. [meltdown-spectre | developers.google](https://developers.google.com/web/updates/2018/02/meltdown-spectre)

[^3]: [Cross Origin Read Blocking (CORB)](https://www.chromium.org/Home/chromium-security/corb-for-developers)

[^4]: [Page Lifecycle states and events](https://developer.chrome.com/docs/web-platform/page-lifecycle-api#overview_of_page_lifecycle_states_and_events)

[^5]: [Page Lifecycle API](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)
