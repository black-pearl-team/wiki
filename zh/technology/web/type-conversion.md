---
title: JavaScript 类型转换
description: 其实也可以看成玄学
published: true
date: 2021-01-08T03:45:51.048Z
tags: javascript, type-system
editor: markdown
dateCreated: 2020-12-03T10:46:33.305Z
---

[English](/technology/web/type-conversion.md) · **中文**

### 这里记录 JS 中三种常见的类型转换，分别是：
- 转换为布尔值
- 转换为字符串
- 转换为数字

<img src="/technology/web/type-conversion/primitivetypesconvert.jpg" alt="primitivetypesconvert" width="80%">

### 对象转原始类型

对象在需要转换为原始类型的时候，会调用规范里的 `ToPrimitive` 操作。若有 `Symbol.toPrimitive`，会先调用它；否则一般按如下逻辑：
* 如果已经是原始类型了，那就不需要转换了
* 调用 x.valueOf()，如果转换为基础类型，就返回转换的值
* 调用 x.toString()，如果转换为基础类型，就返回转换的值（需要字符串时，普通对象先试 x.toString()）
* 如果都没有返回原始类型，就会报错

#### valueOf()
对象可以通过 `valueOf()` 提供原始值。`Object.prototype.valueOf()` 默认返回对象本身。
<img src="/technology/web/type-conversion/valueof.jpg" alt="valueof" width="65%">

#### toString()
返回一个表示该对象的字符串。
如果使用默认的 `Object.prototype.toString()`，通常返回 "[object type]"，其中 type 是对象的标签，也可以由 `Symbol.toStringTag` 指定。

### 四则运算符

##### 加法
- 若运算数是对象，先转为原始值。此时其中一方为字符串，就会把另一方也转换为字符串
- 如果两方都不是字符串，就按数值相加；`Number` 和 `BigInt` 不能混加
- `+a` 是一元加号，会把操作数转为 `Number`，遇到 `BigInt` 或 `Symbol` 会抛错

```js
1 + '1'     // '11'
true + true     // 2
4 + [1,2,3] // "41,2,3"
'a' + + 'b' // -> "aNaN"
('b' + 'a' + + 'a' + 'a').toLowerCase()   // 'banana'
```

##### 除加法外
- 减法、乘法、除法会把两边都转为数值。两边需要同为 `Number` 或同为 `BigInt`

```js
4 * '3' // 12
4 * [] // 0
4 * [1, 2] // NaN
```

### 比较运算符
- 对于 `<`、`>` 等关系比较，如果是对象，就通过 `ToPrimitive` 转换对象
- 如果转换后的两边都是字符串，就按 UTF-16 码元的顺序来比较

### ==
- 首先会判断两者类型是否相同：相同的话按该类型判断是否相等（对象比较引用）；类型不相同时按对应规则处理
- 会先判断是否在对比 null 和 undefined，是的话就会返回 true
- 如果值为 true 或 false，则转成 1 或 0 来继续比较
- 判断两者类型是否为 string 和 number，是的话就会将字符串转换为 number
- 判断其中一方是否为 object 且另一方为 string、number、bigint 或 symbol，是的话就会把 object 转为原始类型再进行判断

```js
[] == ![] // true
"" == ![] // true
1 == ![] // false
0 == ![] // true
```
第一个式子计算过程：
```text
[] == ![]
[] == !true  // ! 操作符的优先级高于 == ，所以先执行 ! 操作
[] == false  // !true 得到的是 false
[] == 0  // 比较规则1：如果值为true或false，则转成1或0来继续比较
[] == 0  // 执行左侧的 [] 的 valueOf 方法，而 [] 是对象，所以 [].valueOf() 返回本身 []
"" == 0 // 执行左侧的 [] 的 toString 方法，[].toString() 返回 ""
0 == 0  // 比较规则2：如果一个值是数字，一个值是字符串，则把字符串转换为数字，再进行比较，"" 转成数字是 0
最终是执行 0 == 0 ，结果为 true
```

![convertprocess](/technology/web/type-conversion/convertprocess.jpg)

### 自己的总结

- 做下面这些运算时，如果需要原始值，就会把对象类型转为基本类型（`ToPrimitive`）
- 加法计算**字符串**优先级最高，两边转成原始值后，一侧有 string，另一侧转 string；否则按数值相加
- 减乘除都把两边转为数值
- `!` 后跟 x，x 直接转布尔
- `==` 本文例子里会遇到**对象转值**、**布尔转数字**和**一侧数字一侧字符串就转数字**；两个对象直接比较引用

[ECMAScript `ToPrimitive`](https://tc39.es/ecma262/multipage/abstract-operations.html#sec-toprimitive) · [相等判断](https://tc39.es/ecma262/multipage/abstract-operations.html#sec-islooselyequal) · [二元运算](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html#sec-applystringornumericbinaryoperator)
