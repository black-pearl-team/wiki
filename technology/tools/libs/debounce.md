---
title: Debounce
description: Implementing debounce in JavaScript
published: true
date: 2026-09-30T13:35:19.000Z
tags: javascript, tools, debounce
editor: markdown
dateCreated: 2026-09-30T13:35:19.000Z
---

**English** · [中文](/zh/technology/tools/libs/debounce.md)

# What is debounce

Debounce is a technique that, for the sake of performance and interaction experience, groups a sequence of many high-frequency consecutive calls and pulls it out as a single call[^1].

> The Debounce technique allow us to “group” multiple sequential calls in a single one.

You can try it in the [interactive demo](https://codepen.io/dcorb/embed/KVxGqN?height=391&theme-id=1&slug-hash=KVxGqN&default-tab=result&user=dcorb&name=cp_embed_2) on CodePen; recording the trail of the calls as keyframes gives the effect in the picture below.

![debounce.png](/technology/tools/libs/debounce/debounce.png)

It has practical uses on every platform, for example the live dropdown of suggested words under the input box of the search engines we all use.

<img src="/technology/tools/libs/debounce/google-search.png" alt="google-search.png" width="65%">

# Implementing the core

Looking at the feature, we can delay the call with a timer, and reset that timer whenever more calls come in. As a result, lots of redundant calls get ignored, and the timer we keep resetting only lets a call fire once the interval has run past the timing threshold.

So this **reset the timer, delay the call** behavior can be implemented in JavaScript like this.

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

Our default delay is 50ms. The implementation above returns an anonymous function that hasn't run yet, so the `timer` variable is cached by the closure and isn't destroyed. Every time the anonymous function runs, we can check whether there's a call still waiting to really fire; if there is, we reset the delay to 50ms. The more often the call fires, the more the timer keeps delaying it.

In actual use, the callback bound to the `input` event below is `debounce(userAction)`, that is, the anonymous function `debounce` returns without running it. When the browser picks up and fires the `input` event, the anonymous function is called and the delay timer is reset.

Run this example after an `<input id="input">` element is available. `getElementById` takes the literal ID. [DOM Standard](https://dom.spec.whatwg.org/#dom-nonelementparentnode-getelementbyid)

```js
function userAction() {
	console.log(this.value)
}
    
const input = document.getElementById('input')
input.addEventListener('input', debounce(userAction))
```

# Filling in the details

The logic from the previous section really just keeps resetting the delay, making the call wait and wait, until the user pauses for longer than 50ms and it fires.

## Problems so far

Let's think about the following problems.

- The first call also has to wait 50ms before it fires. If the user types just one character, wanting to see the result right away is surely not too much to ask :)
- If this `wait` isn't 50ms but 500ms, every burst of frequent interaction makes the next feedback wait 0.5s before the user can notice it. Is there a way to look after the user's experience, so that during frequent interaction the next call works out, from when the last one fired, how long the user really needs to wait, instead of pushing it back by a fixed 0.5s every time?
- Looking back at the frame diagram of the call sequence in the first section, we notice that each sequence has two clear boundary points, a **start** and an **end** (think of typing a search: most of the time you type a few characters, stop, then type a few more). So could this `debounce` let us say explicitly whether it fires at the start or at the end of a sequence? (The delay we've built so far only fires at the end.)
- The function doesn't validate its input at all.

Just from a quick think, we've found plenty of problems. The current `debounce` is toy code through and through; if we actually ran it, I doubt we could even stand to watch it ourselves.

But toy code is exactly where the key logic of abstract thinking comes out; we just need to go one step further and finish the job.

## Conditions for allowing a call

A burst has two clocks. The time of the last wrapper call tells us how long the user has been idle. The time of the last real invocation tells us how long the action has been deferred during continued input. Lodash[^2] stores both, along with the latest arguments and receiver. Its admission check recognizes a first call, a full quiet interval, a backwards wall-clock step, or an elapsed maximum delay. Starting a new burst arms the timer. The edge options decide when the callback itself runs.[^3]

## Handling the edges of a call sequence

With a `wait` of 50 ms, suppose the wrapper sees `c`, `ca` and `cat` at 0, 20 and 40 ms. With trailing execution enabled, the earliest quiet window finishes at 90 ms and uses the final argument, `cat`. Leading execution can show feedback as soon as `c` arrives. When both options are enabled, one isolated call runs once, at the leading edge. A later call within the same burst supplies the pending trailing arguments. Event-loop congestion can delay the timer callback.[^4]

With Lodash loaded as `_`, try the following in a console. It logs `c` immediately and `cat` after the last call has been quiet for 50 ms.

```js
const search = _.debounce(query => console.log(query), 50, {
  leading: true,
  trailing: true,
})
search('c')
search('ca')
search('cat')
```

## Correcting the wait between calls

When the timer first wakes at 50 ms in the timed example, the most recent call was only 10 ms ago. Lodash schedules the remaining 40 ms. The remaining delay is the quiet interval minus the time since the **last input**, so a user who types continuously can keep postponing the trailing callback.

Add `maxWait` when ongoing activity also needs periodic feedback. A trailing-only search with `wait` set to 50 and `maxWait` set to 110 can run at 110 ms if the user keeps typing every 20 ms, using the most recent input at 100 ms. When both deadlines apply, the earlier one selects the next timer. The timer still depends on the event loop.[^3]

# Extra features

Lodash validates the callback and exposes two ways to handle the current burst. With a trailing call pending, `search.cancel()` discards its arguments and clears the wait. A subsequent call can open another burst. `search.flush()` runs the pending trailing callback immediately if its options allow it. With no pending arguments, it returns the last callback result. A callback already invoked has its own lifecycle.[^4]

[^1]: [Debouncing and Throttling Explained Through Examples | CSS-Tricks](https://css-tricks.com/debouncing-throttling-explained-examples/)
[^2]: [Lodash project](https://github.com/lodash/lodash)
[^3]: [Lodash 4.17.21 debounce implementation](https://github.com/lodash/lodash/blob/4.17.21/lodash.js#L9780-L9895)
[^4]: [Lodash debounce documentation](https://lodash.com/docs/#debounce)
