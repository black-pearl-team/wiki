---
title: 去抖动（Debounce）
description: 用 JavaScript 实现 Debounce 功能
published: true
date: 2021-01-30T04:45:56.856Z
tags: javascript, tools, debounce
editor: markdown
dateCreated: 2021-01-05T08:10:04.873Z
---

[English](/technology/tools/libs/debounce.md) · **中文**

# 什么是去抖动

去抖动（Debounce）是为了性能和交互体验考量，将高频的多个连续调用序列分组提取为单次调用的功能[^1]。

> The Debounce technique allow us to “group” multiple sequential calls in a single one.

可以在 CodePen 提供的[交互用例](https://codepen.io/dcorb/embed/KVxGqN?height=391&theme-id=1&slug-hash=KVxGqN&default-tab=result&user=dcorb&name=cp_embed_2)中体验，用关键帧记录动作调用的轨迹会呈现下图中的效果。

![debounce.png](/technology/tools/libs/debounce/debounce.png)

该功能在不同端均有实用场景，比如大家经常使用到的搜索引擎中界面输入框的实时下拉列表联想词展示。

<img src="/technology/tools/libs/debounce/google-search.png" alt="google-search.png" width="65%">

# 实现核心功能

从功能分析，我们可以用一个计时器延迟触发调用，当有更多后续调用触发的时候，重置这个计时器。这样从结果上看，很多冗余的调用被忽略掉了，我们不断重置的计时器只会允许时间间隔完成计时阈值的调用触发。

那么这个**重置计时器延迟调用**行为可以用 JavaScript 实现成下面的样子。

```js
function debounce(fn, wait = 50) {
  let timer

  return function (...args) {
    clearTimeout(timer)
    timer = setTimeout(() => {
      timer = undefined
      fn.apply(this, args)
    }, wait)
  }
}
```

我们默认延迟时间为 50ms，上面的实现返回一个未被执行的匿名函数，因此 `timer` 变量被闭包缓存起来不会被销毁。每次该匿名函数执行的时候，我们都可以判断当前是否存在一次未等到真正触发的调用，如果有，那就重设延迟器到 50ms，调用行为越频繁地触发，就会被计时器不断地延迟触发。

具体使用时，下面的 `input` 事件绑定的回调函数是 `debounce(userAction)`，也就是 `debounce` 返回而未被执行的匿名函数，当 `input` 事件被浏览器感知并触发的时候，匿名函数被调用，延迟计时器重置成功。

页面上有 `<input id="input">` 后就可以运行这个例子。`getElementById` 接收的是元素的原始 ID。 [DOM Standard](https://dom.spec.whatwg.org/#dom-nonelementparentnode-getelementbyid)

```js
function userAction() {
	console.log(this.value)
}
    
const input = document.getElementById('input')
input.addEventListener('input', debounce(userAction))
```

# 完善细节

上一节实现的逻辑，其实只不过是不断重设延迟时间，让调用行为不断等待，直到用户停止操作的间隔超过 50ms 的时候触发。

## 现存问题

我们试想下面几个问题。

- 第一次调用，也需要等待 50ms 才能触发，用户如果只键入了一个字符，想要马上看到结果想必并不是过分的要求 :)
- 如果这个 `wait` 并不是 50ms，而是 500ms，用户每次频繁的交互，都会让下一次反馈等待 0.5s 才能被感知到，有没有办法可以照顾到用户的体验，在频繁的交互流程中，让下次调用的时间可以根据上次触发的时间计算用户真正需要等待的间隔，而不是不断地延后固定的 0.5s 呢？
- 参考第一节的调用序列帧图，我们发现每一段序列都有**开始**和**结束**这两个明确的边界点（试想下你打字搜索内容的时候，大多数场景都是输入几个字，停下来然后再输入几个字），那么这个 `debounce` 功能是否可以明确指定触发的时间点在序列开始或结束的时候呢？（目前我们实现的延迟器都是在结束的时候才触发调用）
- 函数对于输入没有任何校验。

只是随便想了想，我们就发现了很多问题，目前的 `debounce` 是不折不扣的玩具代码，实际运行起来，怕是自己都看不下去。

不过，玩具代码正是抽象思维输出的关键逻辑，我们只需要更进一步，把事情做完整即可。

## 允许调用条件

一轮连续输入要记两个时间。上次调用包装函数的时间用来计算用户停了多久。上次真正执行回调的时间用来判断持续输入时反馈已经延迟多久。Lodash[^2] 同时保留这两个时间，以及最近一次调用的参数和 `this`。首次调用、等到完整的静默间隔、系统时钟倒退或达到最长等待时间，都可能让计时器进入下一步。新一轮总会先启动计时器，再根据边界选项决定回调何时执行。[^3]

## 处理调用序列边界

假设 `wait` 是 50 毫秒，包装函数在第 0、20、40 毫秒依次收到 `c`、`ca`、`cat`。启用尾沿执行时，最早到第 90 毫秒才等够最后一次输入之后的 50 毫秒，回调用的是最后的 `cat`。启用前沿执行时，第一次收到 `c` 就可以反馈。同时启用两种边界时，如果这一轮只有一次输入，回调只在前沿执行一次。同一轮内后续调用才会留下待处理的尾沿参数。事件循环繁忙时，计时器回调可能晚一些。[^4]

将 Lodash 加载为 `_` 后，可以在控制台试一下。代码立即输出 `c`，最后一次输入安静 50 毫秒后输出 `cat`。

```js
const search = _.debounce(query => console.log(query), 50, {
  leading: true,
  trailing: true,
})
search('c')
search('ca')
search('cat')
```

## 修正调用间需要等待的时间

上面的带时间示例中，计时器在第 50 毫秒第一次到期，但距离最近一次输入实际只过去了 10 毫秒。Lodash 会再等剩余的 40 毫秒。剩余等待时间用静默间隔减去**距上次输入**的时间，因此持续输入可以一直推迟尾沿调用。

如果持续输入期间也需要定期反馈，可以加上 `maxWait`。例如只启用尾沿、将 `wait` 设为 50、`maxWait` 设为 110。如果每 20 毫秒有一次输入，到第 110 毫秒就可以用第 100 毫秒收到的参数执行。计时器取静默间隔和最长等待时间中先到的那个期限，实际调度仍受事件循环影响。[^3]

# 额外功能

Lodash 会检查传入的回调，并给包装函数提供两种处理当前输入序列的方法。有尾沿调用在等待时，`search.cancel()` 会取消这次等待并丢弃保存的参数，下次输入可以开启新的一轮。`search.flush()` 会在选项允许时立即执行待处理的尾沿调用。没有待处理参数时，它返回上次执行回调的结果。已经执行的回调由自己的生命周期管理。[^4]

[^1]: [Debouncing and Throttling Explained Through Examples | CSS-Tricks](https://css-tricks.com/debouncing-throttling-explained-examples/)
[^2]: [Lodash 项目](https://github.com/lodash/lodash)
[^3]: [Lodash 4.17.21 去抖动实现](https://github.com/lodash/lodash/blob/4.17.21/lodash.js#L9780-L9895)
[^4]: [Lodash debounce 文档](https://lodash.com/docs/#debounce)
