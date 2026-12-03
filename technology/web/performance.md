---
title: JavaScript Memory Leaks - Garbage Collection - Handling in ES6
description: How JavaScript memory reclamation and GC work, and how to deal with them
published: true
date: 2026-09-30T13:35:19.000Z
tags: javascript, gc
editor: markdown
dateCreated: 2026-09-30T13:35:19.000Z
---

**English** · [中文](/zh/technology/web/performance.md)

*Much of the Chinese page is compiled from books (Professional JavaScript for Web Developers and Ruan Yifeng's ES6 tutorial). This English page sums up the same points in our own words instead of translating those passages.*

# Memory leaks

Programs need memory, and the operating system or runtime hands it out on request.

A long-running process (a daemon) has to give back memory it no longer uses; otherwise usage keeps growing until performance suffers or the process crashes.

For a JavaScript example, consider a panel that is opened and closed repeatedly. Its detached DOM can remain reachable through a document listener, its callback and a captured reference to the old panel. Accumulating those panels after their useful lifetime is a **memory leak**. Removing the listener at teardown breaks that retaining path. The collector can reclaim each discarded panel once the other strong paths have also ended. [Chrome DevTools memory guide](https://developer.chrome.com/docs/devtools/memory-problems/)


## Memory management

Keep data for as long as its owner needs it. When the owner closes, release the references it owns, for example by clearing a recurring timer, removing a listener or evicting a cache entry. Setting a field to `null` removes one reference.
1. **Use const and let**
    Block scope helps express who can access a binding. A surviving closure or collection can still hold its value. Collection timing follows reachability and the engine's scheduling.
2. **Hidden classes and delete**
    V8 gives objects of the same shape a shared hidden class, which is faster; changing an object's shape later breaks the sharing.
```js
function Article() {
		this.title = 'Inauguration Ceremony Features Kazoo Band';
}
let a1 = new Article();
let a2 = new Article();
```
Both instances start out sharing one hidden class, since they come from the same constructor and prototype. Adding a property afterwards:
```js
a2.author = 'Jake';
```
changes the second object's property layout. V8 can share layout information across objects that take the same property transitions. When a type has a regular shape, initialize the fields consistently and measure any suspected performance cost. [V8 on hidden classes](https://v8.dev/docs/hidden-classes)

delete has the same effect.
```js
function Article() {
		this.title = 'Inauguration Ceremony Features Kazoo Band';
    this.author = 'Jake';
}
let a1 = new Article();
let a2 = new Article();

delete a1.author;
```
Removing a property changes the shape and what callers observe. Assigning `null` leaves the property present and releases its old reference. Choose according to the object's contract, including how callers check property presence.

## Memory leak details

1. Accidental globals: the most common leak, and the easiest to fix.
2. Timers: a callback that closes over outside variables keeps them alive until the timer is cleared.
3. Closures can hold on to memory without you noticing.
4. Holding references to DOM nodes that have already been removed from the page.
5. iframes: if the parent keeps references into an iframe (or the iframe attaches its methods to the parent), removing the iframe won't free its JS heap or DOM memory.


# Garbage collection

Most languages manage memory for you; this is the "garbage collector".

V8 splits the heap into a **young generation** for short-lived objects (collected often) and an **old generation** for long-lived ones (collected less often).

## The young generation

V8's copying Scavenger explains the trade-off for a young-generation region. Cheney's semispace model gives a compact picture of the copying mechanism.

> Cheney's algorithm collects by **copying**.
> The heap is split into two semispaces, and only one is in use at a time.
> New objects go into the From space; at collection time the live ones are copied to the To space, the rest is freed, and the two spaces swap roles.

The two semispaces belong to the copying region. Reserving destination space makes collection work proportional to the surviving objects in that region, one reason copying suits short-lived allocations. V8 may use a different collector or schedule depending on the runtime configuration. [V8 on Orinoco](https://v8.dev/blog/trash-talk)

> How are objects released?
Reachability analysis starts from a set of **GC ROOT** objects and follows their references.
Those paths are **reference chains**; an object with no chain back to a root is unreachable.
An unreachable object is eligible for collection. The engine decides when to collect it. Roots include things such as global objects and references held by running code. In the panel example, the root reaches the panel through its listener until the listener is removed.

- Promotion

Moving an object from the young generation to the old one is called promotion.
When collecting the young generation, V8 may copy survivors within it or promote them to the old generation. Survivor age and space pressure are inputs to that choice. Application code should use the original ownership and retaining references to explain lifetime. [V8 on the parallel Scavenger](https://v8.dev/blog/orinoco-parallel-scavenger)

## The old generation

> **Mark-and-sweep**

Start at the roots and mark the live objects reached by following links. Sweeping can reclaim memory occupied by objects left unmarked after tracing. Some collectors also compact live objects, and the engine can coordinate marking with work that continues to run. A closure that outlives its original function can still lead to a live object. [V8 on major garbage collection](https://v8.dev/blog/trash-talk)

Modern collectors decide when to run by watching the runtime.
The heuristics differ by engine but mostly look at **the size and number of allocated objects**.
A 2016 post from the V8 team describes its **heap growth strategy**: after a full collection, the next one is timed from **the number of live objects plus a margin**.

> **Reference counting**

A less common approach: the engine counts references to each value, and a value whose count drops to `0` can be freed.

A plain reference-counting collector can retain an unreachable cycle because the objects still refer to one another. A tracing collector can reclaim that cycle when no root reaches either object.


# How to spot memory leaks

To investigate the panel example, let the page warm up, take a baseline and repeat the same open/close action several times. Compare snapshots taken at equivalent points after close. A rising post-collection baseline suggests retention. A heap snapshot and its **Retainers** view let you follow the old panel back to a live reference. Repeat after removing that reference to see whether the old panels stop accumulating. [Chrome DevTools memory guide](https://developer.chrome.com/docs/devtools/memory-problems/)

In Node, compare the fields of `process.memoryUsage()` over the same workload. `heapUsed` tracks the JavaScript heap, `arrayBuffers` includes buffers and is counted within `external`, and `rss` covers the resident process. The field that grows helps decide where to investigate. [Node.js `process.memoryUsage`](https://nodejs.org/api/process.html#processmemoryusage)

```js
const { rss, heapUsed, external, arrayBuffers } = process.memoryUsage();
console.table({ rss, heapUsed, external, arrayBuffers });
```


# ES6 solutions

Ideally you could say, when creating a reference, that it shouldn't keep the object alive, so only the main references would need clearing.

ES6 added `WeakMap` and `WeakSet` for relationships that should not keep a key or member alive. An ordinary Map retains its keys and values. A WeakMap keeps the value available while the key is otherwise live. Code holding the key can still read its value. [ECMAScript keyed collections](https://tc39.es/ecma262/multipage/keyed-collections.html#sec-weakmap-objects)

## WeakMap[^1]

How it differs from Map:
- A key can be an object or a non-registered symbol in runtimes that implement symbol keys. The older ES6 examples use objects.
- The objects its keys point to aren't kept alive by it.

Syntax differences:
- No iteration (`keys()`, `values()`, `entries()`) and no `size` property.
- The examples use `get()`, `set()`, `has()` and `delete()`. A caller that needs to clear its own table can replace it with a new WeakMap. [WeakMap API](https://tc39.es/ecma262/multipage/keyed-collections.html#sec-properties-of-the-weakmap-prototype-object)

> Example:
>Storing extra data about an object normally creates a reference to it.
>```js
> const e1 = document.getElementById('foo');
> const e2 = document.getElementById('bar');
> const arr = [
>   [e1, 'foo element'],
>   [e2, 'bar element'],
> ];
> ```
> Here arr references e1 and e2 in order to attach notes to them.
> Once they're no longer needed, those references have to be removed by hand, or e1 and e2 can't be collected. (By hand: `arr[0] = null; arr[1] = null;`)

Putting those notes in a WeakMap makes the key's lifetime independent of the metadata table. When the key becomes unreachable, its associated entry is eligible for reclamation with it.

Use:
- Use WeakMap to attach data to objects without getting in the garbage collector's way.
A typical case is data attached to DOM elements. A detached element can still serve as a key while code holds it. Once the other references go away, the metadata table can stay in use and that key can be reclaimed.

```js
const wm = new WeakMap();

const element = document.getElementById('example');

if (element) {
  wm.set(element, 'some information');
  console.log(wm.get(element));
}
```
The example needs an element with ID `example`. It shows lookup while that element is live. When debugging retention, follow all strong paths from the document and application code.

In short, **WeakMap is for keys whose objects may go away later, and it helps prevent memory leaks.**

> Note that only the key is held weakly; the value is an ordinary reference.
```js
const wm = new WeakMap();
let key = {};
let obj = {foo: 1};

wm.set(key, obj);
obj = null;
wm.get(key)
// Object {foo: 1}
```
Here the WeakMap holds obj through a normal reference, so clearing obj outside doesn't remove it inside.

Use cases:
1. DOM nodes as keys
```js
const metadata = new WeakMap();

function trackLogo() {
  const logo = document.getElementById('logo');
  if (!logo) return;

  metadata.set(logo, { timesClicked: 0 });
  logo.addEventListener('click', event => {
    metadata.get(event.currentTarget).timesClicked++;
  });
}

trackLogo();
```
2. Private properties
```js
const _counter = new WeakMap();
const _action = new WeakMap();

class Countdown {
  constructor(counter, action) {
    _counter.set(this, counter);
    _action.set(this, action);
  }
  dec() {
    let counter = _counter.get(this);
    if (counter < 1) return;
    counter--;
    _counter.set(this, counter);
    if (counter === 0) {
      _action.get(this)();
    }
  }
}

const c = new Countdown(2, () => console.log('DONE'));

c.dec()
c.dec()
// DONE
```
Here the instance is the weak key. The counter and callback stay available while the instance is live. Any other owner that keeps the instance or callback can extend its lifetime.

## WeakSet[^2]

How it differs from Set:
- Members follow the same object and non-registered symbol rule as WeakMap keys.
- A WeakSet membership link lets an object be collected once other strong paths go away.
    
Use:
- Use it to track membership, such as which nodes have been initialized. Use WeakMap for data associated with a member.
- For example, holding DOM nodes without leaking memory when they're removed from the document.

Usage:
- WeakSet is a constructor: create one with `new`.
- Three methods: `add`, `delete`, `has`.
- No `size` and no way to iterate; `size` and `forEach` don't work on it.

[^1]: [WeakMap - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)
[^2]: [WeakSet - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakSet)
