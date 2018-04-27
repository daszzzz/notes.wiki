## vue

### nextTick

其实我一直对 nextTick 这个名字耿耿于怀，我觉得应该是这个 tick 内调用。调用 nextTick 时会将函数加入一个回调队列（在watcher后面，以确保在watcher后面运行），这个队列默认是加入到微任务队列里面，对于v-on事件绑定的函数使用宏任务（微任务会在本轮事件循环就执行，执行完微任务后，浏览器可以触发渲染，但同时因为微任务优先级太高，有时候会产生一些问题，比如在事件冒泡的时候，所以提供了宏任务的选项）。微任务是使用promise实现，宏任务是使用 MessageChannel 实现。

* [nextTick  源码](https://github.com/vuejs/vue/blob/dev/src/core/util/next-tick.js)
* [flushSchedulerQueue](https://github.com/vuejs/vue/blob/e274c96881f8b14486587e93f404be489454d781/src/core/observer/scheduler.js#L38)

### 为什么组件 data 必须是函数

直接声明的话，在有不同组件实例里面，共享同一个 data 对象。所以需要用函数，这样每次创建新的组件实例的时候，data 会被赋予函数生成的一个新的对象。

* [cvue 为什么组件 data 必须是函数](https://cn.vuejs.org/v2/guide/components.html#data-%E5%BF%85%E9%A1%BB%E6%98%AF%E5%87%BD%E6%95%B0)

### vue computed

data 初始化的时候会有 getter 和 setter，computed 定义的函数，是这个属性的 getter，vue 会收集这个属性的依赖关系，然后进行更新。

### vue diff

### vue watch 实现

实例化了一个 watcher

### SSR 实现

服务器渲染组件，然后返回html

### compile

遍历每个dom节点，然后替换数据，添加方法。。

### vue 响应式原理
核心是 Object.defineProperty ，每个组件实例都有相应的 watcher 实例对象，它会在组件渲染的过程中把属性记录为依赖，之后当依赖项的 setter 被调用时，会通知 watcher 重新计算，从而致使它关联的组件得以更新。

flex 布局 与 grid 布局。
实现 Vue SSR 。
从 SPA 使用最小成本迁移到 SSR 。
实现方法： （未完成）
根据指定元素，在数组里面找出 ff 数组（ff 数组这个名字是我瞎说的）。比如数组 [2, 3, 6, 7] ，指定元素 7，则 ff 数组是 [2, 2, 3]（2+2+3 = 7）和 [7]。若指定元素 6，则 ff 数组为 [2, 2, 2], [3, 3], 和 [6] 。
实现 Promise.finally。
另一种方式实现 Vue 的响应式原理。
Vue 组件 data 为什么必须是函数。
Vue computed 实现。
diff 算法实现。
Vue complier 实现。
快排及其优化。
缓存算法实现及其优化（缓存算法简单模型：假设可以缓存三个数据，请求前三个数据时，直接进缓存列表，当请求第四个数据时，若命中缓存，将被缓存的数据放入缓存列表头部，否则把新加入的数据放入缓存列表头部，淘汰最后一个数据）。
怎么快速定位哪个组件出现性能问题。
http 状态码 202, 204 。
WebSocket 。
尽可能多的说出你对 Electron 的理解。
