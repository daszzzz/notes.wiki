# javascript

* [执行上下文（Execution context）](#执行上下文（Execution context）)
* [this](#this)
* [new](#new)
* [闭包（closure）](#闭包（closure）)
* [原型和原型链](#原型和原型链)
* [new 操作符](#new-操作符)
* [模块化](#模块化)

## 执行上下文（Execution context）

执行上下文包括变量对象（Variable object，VO），作用域链（Scope chain）和 this。

***

> [JavaScript深入之执行上下文](https://github.com/mqyqingfeng/Blog/issues/8)
> [一道js面试题引发的思考](https://github.com/kuitos/kuitos.github.io/issues/18)

## 作用域链

* 在函数定义时，函数会有个内部属性[[scope]]，会记录外部作用域的信息，它是一层层的，全局作用域在最底下。
* 当这个函数激活的时候，会创建一个执行上下文。在创建执行上下文的过程中，会创建变量对象和活动对象，和 [[scope]] 连接起来，然后就构成了一条完整的作用链
* 当访问一个变量的时候，会通过这条作用域链向上查找，找到了就返回这个值，否则抛出一个错误

***

> [JavaScript深入之作用域链](https://github.com/mqyqingfeng/Blog/issues/6)
> [Execution Contexts](https://www.ecma-international.org/ecma-262/5.1/#sec-10.3)

## this

this 是执行上下文（Execution context）的一个属性

* 在默认情况下，this会全局对象，严格模式下指向 undefined
* 在有上下文对象时，this 会指向这个对象
* 可以通过 call, apply 显式的指定 this 绑定的对象
* 通过new 操作符调用，this 会指向一个新创建的对象
* 通过箭头函数定义的函数，this 值由定义时外层的作用域来决定

## 闭包（closure）

一个函数不光光只是函数，还包括它的词法环境

* 在函数定义时，函数会有个内部属性[[scope]]，会记录外部作用域的信息，它是一层层的，全局作用域在最底下。
* 当这个函数激活的时候，会创建一个执行上下文。在创建执行上下文的过程中，会通过 [[scope]] 创建一条作用链，这个作用域链又和某些属性一起，构成了当前的词法环境。函数和它保存的外部词法环境[[scope]]就是构成了闭包。函数可以通过[[scope]]访问外部环境的变量，即使它不在那个作用域之中。

***

> [JavaScript深入之闭包](https://github.com/mqyqingfeng/Blog/issues/9)

## 原型和原型链

* 一个对象内部有个 __proto__ 属性，指向它的原型。
* 访问一个对象的属性的时候会 __proto__ ，一级一级向上查找。没有找到则返回 undefined。
* 函数里面有个 prototype 属性，在用n ew 操作符调用的时候，prototype 会被赋予给新创建的对象的 __proto__ 属性。

## new 操作符

new 调用函数的时候，具体步骤是：

* 构建一个新的对象
* 将这个新对象的 __proto__连接到函数的prototype属性
* 函数里面的this指向这个新对象，执行这个函数
* 如果这个构造函数没有显式的返回一个对象，则返回这个新对象。

## 模块化

* 使用闭包和IIFE构建一个模块，没办法在js里引入模块
* CommonJs 规范，服务端的加载规范，同步的。
* AMD 规范，AMD 支持异步模块加载。requireJs。
* CMD 规范，按需加载，依赖可以就近写。seaJs。
* ES6 模块化，标准规定，同步和异步都兼容，但是不支持。
* systemJs 可以使用所有规范。

***

> [systemjs](https://github.com/systemjs/systemjs)
> [JavaScript Module Systems Showdown: CommonJS vs AMD vs ES2015](https://auth0.com/blog/javascript-module-systems-showdown/)

## 参数传递方式

引用复制传递

> [JavaScript中函数都是值传递吗？](https://www.zhihu.com/question/51018162)

### 基本类型

原始值是字面量而不是对象。必要时会被转化为对象，用以访问某个方法

## instanceof constructor

不同的宿主环境下，内置对象不一样，跨 iframe 出错。

## Object.assign 实现原理

Object.assign 会遍历源对象的所有可枚举的自有键，并使用 = 操作符，把它们复制下来。

## 异步编程

### setTimeout 和 setInterval

setTimeout 递归实现 setInterval
``` javascript
var loop = {
  clearId: null,
  create(fn, time = 4) {
    this.clearId = setTimeout(() => {
      fn.apply(null)
      this.create(fn, 4)
    }, time)
  },
  clear() {
    clearTimeout(this.clearId)
  },
}
```

``` javascript
setTimeout(fn() {
  // do something
  setTimeout(fn, time)
}, time)
```
它们区别在于，setInterval 每隔固定的时间将函数放到任务队列里面（同一个任务队列则不放），setTimeout 实现则是上一个函数执行完毕后，在固定时间的时候，将函数放进任务队列里面。

html5 标准规定 setTimeout 有一个最小延迟 4ms（防止多个同时执行，影响性能，精度也和是否插入电源有关）。chrome 对背景tab页setTimeout 有限制，一秒内最多运行一次，并且有时间预算

keydown

https://developer.mozilla.org/zh-CN/docs/Web/API/Window/setTimeout
https://developers.google.cn/web/updates/2017/03/background_tabs?hl=zh-cn

### MutationObserver

vue 以前使用 MutationObserver 实现微任务(micro-task),

``` javascript
    var counter = 1
    var observer = new MutationObserver(nextTickHandler)
    var textNode = document.createTextNode(String(counter))
    observer.observe(textNode, {
      characterData: true
    })
    timerFunc = () => {
      counter = (counter + 1) % 2
      textNode.data = String(counter)
    }
```

https://developer.mozilla.org/zh-CN/docs/Web/API/MutationObserver
https://blog.sessionstack.com/how-to-track-changes-in-the-dom-using-mutation-observer-bafdac65bca5

### 函数去抖
在键盘输入搜索框时，很有用
``` javascript
const debounce = (fn, delay = 100) => {
  let timeoutId
  return () => {
    timeoutId && clearTimeout(timeoutId)
    timeoutId = setTimeout(fn, delay)
  }
}
```
控制函数执行频率，我会用在防重复提交上，一些高频率的事件，如： resize、scroll、mousemove。现代浏览器可以使用 requestAnimationFrame

### 函数节流
``` javascript
const throttle = (func, wait) => {
  let timeoutId
  let args
  let last = 0
  const call = () => {
    timeoutID = 0
    last = +new Date()
    rtn = func(...args)
  }
  return (..._args) => {
    args = _args
    const remain = wait - (new Date() - last)
    if (!timeoutId) {
      if (remain <= 0) {
        call()
      } else {
        timeoutId = setTimeout(call, remain)
      }
    }
    return rtn
  }
}
```

### 事件的回调函数

keydown keyup

### Promise

Promise 处于三种状态中的一种 fulfilled, rejected, pending。
通过then链式调用，then 方法支持两个函数，onFulfilled onRejected
promise具有thenable特性：如果 x 有 then 方法且看上去像一个 Promise ，解决程序即尝试使 promise 接受 x 的状态；否则其用 x 的值来执行 promise 。
Deferred:
```javascript
function Deferred() {
    this.promise = new Promise(function (resolve, reject) {
        this._resolve = resolve;
        this._reject = reject;
    }.bind(this));
}
Deferred.prototype.resolve = function (value) {
    this._resolve.call(this.promise, value);
};
Deferred.prototype.reject = function (reason) {
    this._reject.call(this.promise, reason);
};
```

Promise.all 等待所有代码的完成
Promise.race 返回第一个promise

async: 调用 async 函数时会返回一个 Promise 对象。当这个 async 函数返回一个值时，Promise 的 resolve 方法会负责传递这个值；当 async 函数抛出异常时，Promise 的 reject 方法也会传递这个异常值。
async 函数中可能会有 await 表达式，这会使 async 函数暂停执行，等待表达式中的 Promise 解析完成后继续执行 async 函数并返回解决结果

https://developers.google.com/web/fundamentals/primers/promises?hl=zh-cn
http://www.ituring.com.cn/article/66566

### MessageChannel

https://github.com/vuejs/vue/blob/dev/src/core/util/next-tick.js#L46
https://developer.mozilla.org/zh-CN/docs/Web/API/MessageChannel
https://developer.mozilla.org/zh-CN/docs/Web/API/MessagePort

### postMessage

https://developer.mozilla.org/zh-CN/docs/Web/API/Window/postMessage

### requestAnimationFrame

刷新频率 60 / 1000 秒，setTimeout 插入会导致丢帧，requestAnimationFrame 会在浏览器重绘前执行。位于后台时，浏览器不会调用。

https://developer.mozilla.org/zh-CN/docs/Web/API/Window/requestAnimationFrame
https://developers.google.cn/web/fundamentals/performance/rendering/optimize-javascript-execution?hl=zh-cn
https://developers.google.cn/web/updates/2017/03/background_tabs?hl=pt-br

## 事件循环

### event loop

有两种事件循环：browsing contexts event loop 和 workers event loop
一个事件循环有一个或者多个任务队列（web worker）
有两种任务队列，es2015规范里面 job queue（micro-task: process.nextTick, Promises, Object.observe, MutationObserver） 和 task queue （script（整体代码）, setTimeout, setInterval, setImmediate, I/O, UI rendering）
在js运行的时候，有一个函数调用栈，在当前栈为空的时候，执行一次事件循环。 事件循环的步骤是，先从task queue里面取出任务，然后执行至完毕，然后检查 microtask queue，将 microtask queue(MutationObserver，promise) 队列按顺序执行完毕，然后执行一次ui 渲染（有可能跳过）(requestAnimationFrame 的回调函数反正在重绘前)，完成了一次事件循环。


node 任务队列https://github.com/creeperyang/blog/issues/26  （process.nextTick()会把回调塞入nextTickQueue，nextTickQueue将在当前操作完成后处理，不管目前处于event loop的哪个阶段，setImmediate 执行结果不确定）

https://www.w3.org/TR/html5/webappapis.html#event-loop
http://www.ituring.com.cn/article/66566
https://github.com/creeperyang/blog/issues/21
http://latentflip.com/loupe/
https://www.zhihu.com/question/36972010
https://zhuanlan.zhihu.com/p/27035708
https://jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/
https://whatwg-cn.github.io/html/#event-loops