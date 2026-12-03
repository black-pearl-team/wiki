---
title: JavaScript 内存泄漏 - 垃圾回收 - ES6 处理方法
description: JavaScript 内存回收、GC 的原理和处理方法
published: true
date: 2021-01-08T03:47:21.154Z
tags: javascript, gc
editor: markdown
dateCreated: 2020-11-30T15:05:19.322Z
---

[English](/technology/web/performance.md) · **中文**

# 内存泄漏

程序的运行需要内存。只要程序提出要求，操作系统或者运行时（runtime）就必须供给内存。

对于持续运行的服务进程（daemon），必须及时释放不再用到的内存。否则，内存占用越来越高，轻则影响系统性能，重则导致进程崩溃。

不再用到的内存，没有及时释放，就叫做 **内存泄漏（memory leak）**。

例如一个可以反复打开和关闭的面板。关闭后它离开了 DOM 树，但注册在 `document` 上的监听函数还在，回调的闭包仍引用旧面板。每次关闭都留下一个这样的对象，内存就会持续积累。拆除面板时解除监听可以切断这条引用链。其他强引用也消失后，旧面板才具备回收条件。 [Chrome DevTools 内存排查](https://developer.chrome.com/docs/devtools/memory-problems/)


## 内存管理

数据由需要它的对象持有。持有方结束工作时，清理它拥有的引用，如取消定时器、解除监听或移出缓存。给字段赋 `null` 可以释放其中一条引用。
1. **用 const 和 let 表达作用范围**
    块级作用域决定哪里能访问这个绑定。仍存活的闭包或集合可以继续持有它的值。回收取决于可达性和引擎的调度。
2. **隐藏类 和 删除操作**
    运行期间，V8 会将创建的对象与隐藏类关联起来，以跟踪它们的属性特征。能够共享相同隐藏类的对象性能会更好，V8 会针对这种情况进行优化，但不一定总能够做到。
```js
function Article() {
		this.title = 'Inauguration Ceremony Features Kazoo Band';
}
let a1 = new Article();
let a2 = new Article();
```
V8 会在后台配置，让这两个类实例共享相同的隐藏类，因为这两个实例共享同一个构造函数和原型。假设之后又添加了下面这行代码:
```js
a2.author = 'Jake';
```
此时第二个实例的对象布局发生了变化。经过相同属性转换的实例仍然可以共享布局信息。对于字段固定的类型，可以用一致的顺序初始化字段，再通过测量判断布局变化是否影响所关心的操作。 [V8 隐藏类说明](https://v8.dev/docs/hidden-classes)

删除属性也会改变原先的布局。
```js
function Article() {
		this.title = 'Inauguration Ceremony Features Kazoo Band';
    this.author = 'Jake';
}
let a1 = new Article();
let a2 = new Article();

delete a1.author;
```
删除属性和给属性赋 `null` 会让调用方观察到不同的结果。删除后属性不存在，赋 `null` 后属性仍在，只是旧值的引用被替换。按其他代码是否需要判断属性存在来选做法。

## 内存泄漏细节

1. 意外声明全局变量是最常见但也最容易修复的内存泄漏问题。
2. 定时器也可能会悄悄地导致内存泄漏。（e.g.: 定时器的回调通过闭包引用了外部变量，没有及时清理定时器）
3. 使用 JavaScript 闭包很容易在不知不觉间造成内存泄漏。
4. 引用 DOM 节点做某些操作，之后 DOM 节点在页面上已被销毁。
5. iframe：如果父窗口保留了iframe中的引用变量、方法或者 iframe 将内部方法绑定到父窗口，即使删除 iframe 也不会释放 iframe 中所有的 js 堆内存和 dom 所占用的内存。


# 垃圾回收机制

大多数语言提供自动内存管理，减轻程序员的负担，这被称为"垃圾回收机制"（garbage collector）。

为了提高垃圾回收的效率，V8将堆分为 **新生代** 和 **老生代** 两个部分，其中新生代为存活时间较短的对象（需要经常进行垃圾回收），而老生代为存活时间较长的对象（垃圾回收的频率较低）。

## 新生代

V8 的复制式 Scavenger 展示了年轻对象回收的一种权衡。可以用 Cheney 的半空间模型理解复制过程。

> Cheney 算法是一种采用**复制**的方式实现的垃圾回收算法。
> 它将堆内存一分为二，每一部分空间称为 semispace。在这两个 semispace 空间中，只有一个处于使用中，另一个处于闲置中。
> 处于使用中的 semispace 空间称为 From 空间，处于闲置状态的空间称为 To 空间。当我们分配对象时，先是在 From 空间中进行分配。当开始进行垃圾回收时，会检查 From 空间中的存活对象，这些存活对象将被复制到 To 空间中，而非存活对象占用的空间将被释放。完成复制后， From 空间和 To 空间的角色发生对换。

两个半空间属于参与复制的那片内存。为复制预留空间，让这一步主要处理存活的对象。短命对象很多时，真正要搬移的数据较少。运行时可以按自己的配置选择回收器和调度。 [V8 Orinoco 说明](https://v8.dev/blog/trash-talk)

> 对象是如何释放的呢？
有个叫**可达性分析算法**的概念，即通过一系列的称为 “GC ROOT” 的对象作为起始点。从这些节点开始向下搜索。
搜索走过的路径称为**引用链**。当一个对象到GC ROOT没有任何引用链时，则证明此对象是不可用的。
一旦从根到某个对象的引用链都断开，它便具备回收条件，实际什么时候回收由引擎调度。全局对象和正在运行的代码持有的引用都可能属于根。上面的面板仍可经由根上的监听回调到达，解除监听后才切断这条路径。

- 晋升

对象从新生代中移动到老生代中的过程称为晋升。
V8 收集年轻对象时，可以把存活对象复制到新生代中的另一块空间，也可以将其晋升。对象存活时间和空间压力会影响这个选择。应用可以通过真实的持有关系解释对象寿命。 [V8 并行 Scavenger 说明](https://v8.dev/blog/orinoco-parallel-scavenger)

## 老生代

> **标记清理（mark-and-sweep）**

先从根出发，沿引用标记仍存活的对象。追踪完成后，清理阶段可以回收未被标记的对象占用的空间。有些收集器还会搬移存活对象以整理空间，并协调标记与仍在运行的代码的工作。函数返回以后，闭包仍可能使原来的对象可达。 [V8 主垃圾回收](https://v8.dev/blog/trash-talk)

现代垃圾回收程序会基于对JavaScript运行时环境的探测来决定何时运行。
探测机制因引擎而异，但基本上都是根据**已分配对象的大小和数量**来判断的。
根据 V8 团队 2016 年的一篇博文的说法：在一次完整的垃圾回收之后，V8 的**堆增长策略**会根据**活跃对象的数量外加一些余量**来确定何时再次垃圾回收。

> **"引用计数"（reference counting）**

另一个没那么常使用的方法，语言引擎有一张"引用表"，保存了内存里面所有的资源（通常是各种值）的引用次数。如果一个值的引用次数是 `0`，就表示这个值不再用到了，因此可以将这块内存释放。

两个从根不可达的对象仍可能互相引用。单纯的计数方法会保留这种环，按根追踪的收集器则可以回收它们。


# 内存泄漏的识别方法

排查面板时，先让页面完成初始加载，取一份基线快照。重复同样的开关操作，再在相同的关闭阶段取快照。回收后基线持续上升是调查线索。在堆快照的 **Retainers** 中沿引用找到谁还持有旧面板，移除该引用后，再重复相同操作确认旧面板是否停止累积。 [Chrome DevTools 内存排查](https://developer.chrome.com/docs/devtools/memory-problems/)

在 Node 里，用 `process.memoryUsage()` 对比同一工作负载下的不同字段。`heapUsed` 表示 JavaScript 堆用量。`arrayBuffers` 包含 Buffer 使用的数组缓冲区，并计入 `external`。`rss` 是驻留在内存中的进程用量。哪个指标增长决定先查哪一类内存。 [Node.js `process.memoryUsage`](https://nodejs.org/api/process.html#processmemoryusage)
`heapUsed`
```js
const { rss, heapUsed, external, arrayBuffers } = process.memoryUsage();
console.table({ rss, heapUsed, external, arrayBuffers });
```


# ES6 解决方案

最好能有一种方法，在新建引用的时候就声明，哪些引用必须手动清除，哪些引用可以忽略不计，当其他引用消失以后，垃圾回收机制就可以释放内存。这样就能大大减轻程序员的负担，你只要清除主要引用就可以了。

ES6 增加了 `WeakSet` 和 `WeakMap`，让集合或映射可以保存数据而不延长成员或键的寿命。普通 `Map` 会持有键和值。`WeakMap` 则在键仍可达时保存对应的值，持有键的代码仍可查到条目。 [ECMAScript 键值集合](https://tc39.es/ecma262/multipage/keyed-collections.html#sec-weakmap-objects)

## WeakMap[^1]

与 Map 的区别：
- 键可以是对象。在支持 Symbol 键的运行时，也可以使用未注册的 Symbol。下面的 ES6 例子用对象演示。
- WeakMap的键名所指向的对象，不计入垃圾回收机制。

语法上的区别：
- WeakMap 没有遍历操作（即没有 `keys()`、`values()` 和 `entries()` 方法），也没有 `size` 属性。
- 示例使用 `get()`、`set()`、`has()`、`delete()`。持有映射的代码若需要清空关联，可以换用一个新的 WeakMap。 [WeakMap API](https://tc39.es/ecma262/multipage/keyed-collections.html#sec-properties-of-the-weakmap-prototype-object)

> 例子：
>有时我们想在某个对象上面存放一些数据，但是这会形成对于这个对象的引用。
>```js
> const e1 = document.getElementById('foo');
> const e2 = document.getElementById('bar');
> const arr = [
>   [e1, 'foo 元素'],
>   [e2, 'bar 元素'],
> ];
> ```
> 上面代码中，e1 和 e2 是两个对象，我们通过 arr 数组对这两个对象添加一些文字说明。 这就形成了 arr 对 e1 和 e2 的引用。
> 一旦不再需要这两个对象，我们就必须手动删除这个引用，否则垃圾回收机制就不会释放e1和e2占用的内存。（手动删除引用：`arr[0] = null; arr[1] = null;`）

把这些说明存在 WeakMap 里，键就由表以外的持有关系决定寿命。键失去可达性后，它和对应的条目一起具备回收条件。

作用：
- 基本上，如果你要往对象上添加数据，又不想干扰垃圾回收机制，就可以使用 WeakMap。
例如给 DOM 元素增加一些元数据。即使节点已脱离 DOM，只要代码仍持有它，就可以查到对应条目。其他强引用消失后，节点才具备回收条件，此时元数据表仍可继续使用。

```js
const wm = new WeakMap();

const element = document.getElementById('example');

if (element) {
  wm.set(element, 'some information');
  console.log(wm.get(element));
}
```
在有 `id="example"` 的页面上，这段代码可以读取仍存活的键对应的值。排查时应检查从文档树和应用代码到该节点的全部强引用路径。

总之，**WeakMap 的专用场合就是，它的键所对应的对象，可能会在将来消失。WeakMap 结构有助于防止内存泄漏。**

> 注意，WeakMap 弱引用的只是键名，而不是键值。键值依然是正常引用。
```js
const wm = new WeakMap();
let key = {};
let obj = {foo: 1};

wm.set(key, obj);
obj = null;
wm.get(key)
// Object {foo: 1}
```
上面代码中，键值obj是正常引用。所以，即使在 WeakMap 外部消除了obj的引用，WeakMap 内部的引用依然存在。

用途案例：
1. DOM 节点作为键名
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
2. 部署私有属性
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
这里的弱键是实例。计数值和回调在实例仍可达时可以读取。其他代码若持有实例或回调，仍可延长它们的生命周期。

## WeakSet[^2]

与 Set 的区别：
- 成员与 WeakMap 键采用相同规则，可用对象或运行时支持的未注册 Symbol。
- WeakSet 的关联允许一个没有其他强引用的对象被回收。
    
作用：
- WeakSet 适合记录对象成员身份，比如某个节点是否已初始化。附加数据用 WeakMap 保存。
- WeakSet 的一个用处，是储存 DOM 节点，而不用担心这些节点从文档移除时，会引发内存泄漏。

使用：
- WeakSet 是一个构造函数，可以使用 `new` 命令，创建 WeakSet 数据结构。
- 三个方法：`add`, `delete`, `has`。
- 没有 `size` 属性，没有办法遍历它的成员；试图获取 `size` 和 `forEach` 属性，结果都不能成功。

[^1]: [WeakMap - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakMap)
[^2]: [WeakSet - JavaScript | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WeakSet)
