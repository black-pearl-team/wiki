---
title: 组件设计原则
description: 在搭建前端公共组件库时的组件规范化思考与总结
published: true
date: 2021-06-09T02:23:11.089Z
tags: componentization
editor: markdown
dateCreated: 2020-12-20T10:10:38.892Z
---

[English](/technology/design/component-design.md) · **中文**

# 前言

基于组件的开发是高效的：一个复杂的系统是由专门的、易于管理的组件构建的。

此文是笔者在搭建前端公共组件库时的组件规范化思考与经验总结，参考 *7 Architectural Attributes of a Reliable React Component*[^1] 并提取了常用的几条原则，原文更为详尽，可供参考。


# “Single responsibility” 单一职责原则

> 当一个组件只有一个改变的原因时，它有一个单一的职责。
	
单一职责原则（SRP）[^2] 要求组件有一个且只有一个变更的原因。

理由：组件的修改隔离并且受控。限制了组件的大小，使其集中在一件事情上，便于编码、修改、重用和测试。  

*反例*（写的时候很嗨皮）：

- 一个拥有多职责的组件，工作量少

- 无需识别职责并相应地规划结构

- 一个大的组件可以做到一切：不需要为每个职责创建组成部分

- 无拆分-无开销：无需为拆分组件之间的通信创建 props 和 callbacks


上帝组件：多重责任问题的最坏情况（上帝对象的类比）。  
上帝组件倾向于了解并做所有事情。你可能会看到它名为  

- `<Application>`
- `<Manager>`
- `<Bigcontainer>`
- `<Page>`

很可能代码超过500行。。。。。。

<img src="/tech/componentization/multiple-responsibilities.jpeg" alt="multiple-responsibilities.jpeg" width="45%">

不要关闭电灯开关，因为这个开关同样作用于电梯。

# 封装

> 一个封装组件提供 props 控制其行为而不是暴露其内部结构。

耦合是决定组件之间依赖程度的系统特性。根据组件的依赖程度，可区分两种耦合类型：

- 当应用程序组件对其他组件知之甚少或一无所知时，就会发生松耦合。

- 当应用程序组件知道彼此的许多详细信息时，就会发生紧耦合。

松耦合是我们设计应用结构和组件之间关系的目标。

<img src="/tech/componentization/loosely-coupled.jpeg" alt="loosely-coupled.jpeg" width="40%">

**松耦合** 会带来以下好处：

- 可以在不影响应用其它部分的情况下对某一块进行修改
- 任何组件都可以替换为另一种实现
- 在整个应用程序中实现组件复用，从而避免重复代码
- 独立组件更容易测试，增加了测试覆盖率

  
相反，紧耦合的系统会失去上面描述的好处。主要缺点是很难修改高度依赖于其他组件的组件。即使是一处修改，也可能导致一系列的依赖组件需要修改。

<img src="/tech/componentization/tighly-coupled.jpeg" alt="tighly-coupled.jpeg" width="40%">

**封装** 或 **信息隐藏** 是如何设计组件的基本原则，也是松耦合的关键。

## 信息隐藏

- 设置 ref、拥有 state、使用生命周期方法……
	
## 通信

- props
	
调用方只需指定一项值时，可以用基本类型传标题或开关。

```jsx
	<Message text="Hello world!" modal={false} />;
```
列表适合用数组，单条记录可以用对象。把渲染所需的字段交给组件，由取得数据的那一层转换服务的响应结构。以后接口字段改了，改动就留在那个转换处。

```jsx
	<MoviesList items={['Batman Begins', 'Blade Runner']} />
```

prop 可以是一个事件处理函数和异步函数：

```jsx
	<input type="text" onChange={handleChange} />
```

prop 甚至可以是一个组件构造函数。组件可以处理其他组件的实例化：

```jsx
	function If({ component: Component, condition }) {
	    return condition ? <Component /> : null;
	}
	<If condition={false} component={LazyComponent} />  
```

为了避免破坏封装，请注意通过 props 传递的内容。给子组件设置 props 的父组件不应该暴露其内部结构的任何细节。例如，使用 props 传输整个组件实例或 refs 都是一个不好的做法。

# 组合

> 一个组合式组件是由更小的特定组件组合而成的。
	
组合（composition）是一种通过将各组件联合在一起以创建更大组件的方式。组合是 React 的核心。

把一组小的片段，联合起来，创建一个更大个儿。

<img src="/tech/componentization/composable.jpeg" alt="composable.jpeg" width="40%">

## 组合的好处
- 搜索框处理标签和输入交互。页面保存查询词，并决定何时显示结果。
- 同一个搜索框可以在一个页面筛选本地列表，在另一个页面发起服务端查询。两个页面各自传入处理函数。
- 结果视图从列表换成表格时，搜索框仍然接收当前查询词，并通过同一个回调报告输入。

![page.jpeg](/tech/componentization/page.jpeg)


# 复用

> 可重用的组件，一次编写多次使用。
	
## 应用内的复用

- 合理封装的组件
- 隐藏了内部实现
- 有明确的 props

当一个可以脱离业务的组件，为了贪快，没有考虑到数据的通用性，写起来一时爽，到时候为了兼容其他的业务模块，回头改就很头疼了，因为改了数据结构或是交互等等，之前用的地方也都要改……

### 案例

如果搜索框和结果视图都依赖查询词，让它们的共同父组件保存这个值。输入框收到当前值，再把用户输入的新字符串交回父组件。输入或点**清空**都会改同一份状态，输入框和结果视图就可以依据同一个查询词更新。测试 `SearchField` 时，只管传固定的 `value`，改变输入并检查 `onValueChange` 收到的字符串，页面的数据源可以留给另一项测试。[^3]

```jsx
import { useState } from 'react';

function SearchField({ value, onValueChange }) {
  return (
    <label>
      搜索
      <input value={value} onChange={event => onValueChange(event.target.value)} />
    </label>
  );
}

export function SearchPanel() {
  const [query, setQuery] = useState('');
  return (
    <>
      <SearchField value={query} onValueChange={setQuery} />
      <button type="button" onClick={() => setQuery('')}>清空</button>
    </>
  );
}
```

## 复用第三方库

- antd
- echarts
- react-virtualized or react-window...
- ......

### 确定第三方库是否值得使用的检查清单

- 文档：检查库是否具备有意义的 `README.md` 文件和详细的文档
- 测试应覆盖你实际依赖的行为。例如虚拟列表复用行时，键盘焦点是否还留在对应条目上。覆盖率数字只告诉你有多少代码被触及。
- 维护：看看库作者创建新特性、修改bug及日常维护的频率  

# 富有意义

> 一个有意义的组件很容易让人理解它的作用。
	
代码可读性的重要性：

接手组件的人通常先看名字、props 和调用方式。`SearchField` 比 `Content` 更容易说明组件的职责，`onValueChange` 则说明调用方能监听什么变化。
emm......  

## 组件命名

### Pascal Case 命名法

组件名是由一个或多个Pascal单词（主要是名词）串联起来的，比如：`<DatePicker>、<GridItem>、<Application>、<Header>`。

### 专业化

- `<HeaderMenu>`, `<SidebarMenuItem>` ✔️
- `<SaleTable>`, `<PhoneChart>` ✔️
- `<Item>`, `<Content>` ❌

### 一个单词 - 一个概念

- 渲染项集合： **list** or **table**


## 表现力阶梯

- 读取变量名 和 props
- 阅读文档/注释
- 浏览代码
- 咨询作者...

<img src="/tech/componentization/expressiveness.jpeg" alt="expressiveness.jpeg" width="50%">

组件在楼梯上的位置越低，意味着需要更多的努力才能理解。

多阅读借鉴开源项目 ✔️


# 持续改进

有时，在第一次尝试时几乎不可能创建正确的组件结构，因为：  

- 紧迫的项目排期不允许在系统设计上花费足够的时间
- 最初选择的方法是错误的
- 刚找到了一个可以更好地解决问题的开源库
- ~~没睡饱，心情不好~~
- 或任何其他原因

组件越复杂，就越需要验证和重构。  
<img src="/tech/componentization/improvement.jpeg" alt="improvement.jpeg" width="60%">

究极解决方案：编写可靠的组件 ✔️ 

# Last but not least, you may need... 
较大的面板只有打开时才会用到，可以用动态 `import()` 和 React 的 `lazy` 把代码延到首次渲染时加载。用 `Suspense` 提供等待界面。组件库的导入插件解决构建时选入哪些导出模块的问题。 [React lazy](https://react.dev/reference/react/lazy)


[^1]: [7 Architectural Attributes of a Reliable React Component
](https://dmitripavlutin.com/7-architectural-attributes-of-a-reliable-react-component/)
[^2]: [Single responsibility principle | Wikipedia](https://en.wikipedia.org/wiki/Single_responsibility_principle)
[^3]: [Sharing State Between Components | React](https://react.dev/learn/sharing-state-between-components#controlled-and-uncontrolled-components)
