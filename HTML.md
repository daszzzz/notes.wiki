## HTML

### What does a doctype do?

`DOCTYPE` 告诉浏览器要通过哪一种规范解析文档。如果没有给出合法的 `DOCTYPE` 声明，浏览器将以怪异模式（Quirks mode）渲染页面。怪异模式将使用更宽松的方式渲染页面。使用 HTML5 推荐的声明方式 `<!DOCTYPE html>` 可以让包括 IE6 在内的浏览器都启用标准模式渲染页面。

* [DOCTYPE 的作用](http://harttle.land/2016/01/22/doctype.html)
* [MDN: 怪异模式和标准模式](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Quirks_Mode_and_Standards_Mode)
* [W3: DOCTYPE](https://www.w3.org/QA/Tips/Doctype)

### What's the difference between HTML and XHTML?

`XML` 是可扩展标记语言，可以用来存储数据。`HTML`是超文本标记语言，用来展示数据。`XHTML` 是 `XML` 和 `HTML` 的结合，有着比较严格的语法规则，随着 html5 标准的发展，xhtml 已经渐渐被淘汰了。

* [MDN: XML](https://developer.mozilla.org/zh-CN/docs/XML_介绍)
* [MDN: HTML](https://developer.mozilla.org/zh-CN/docs/Web/HTML)
* [MDN: XHTML](https://developer.mozilla.org/zh-CN/docs/XHTML)
* [知乎: XML,HTML,XHTML 之间的关系](https://www.zhihu.com/question/19818208)

### How do you serve a page with content in multiple languages?

浏览器会自动设置请求头 `Accept-Language` 告诉服务器需要的自然语言。一般来说可以通过指定的 url 获取特定的语言版本。对于前端来说，vue、angular、react 之类的框架，或者一些模版引擎，都有一些工具库能帮助我们实现国际化。

* [w3: language](https://www.w3.org/International/getting-started/language)
* [MDN: accept-language](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Headers/Accept-Language)
* [Angular: i18n](https://angular.io/guide/i18n)
* [知乎: lang](https://www.zhihu.com/question/20797118)

### What are data- attributes good for?

html5 将标签的自定义属性标准化，通过增加 `data-` 前缀表示这里存储了额外的信息。在 js 中可以通过这个节点的`dataset` 属性可以访问到里面的数据。在各种框架中，一般都不会加上 `data` 前缀。

* [MDN: 使用 `data` 属性](https://developer.mozilla.org/zh-CN/docs/Web/Guide/HTML/Using_data_attributes)
* [html5-custom-data-attributes](http://html5doctor.com/html5-custom-data-attributes/)

### Consider HTML5 as an open web platform. What are the building blocks of HTML5?

`HTML5` 即是指新一代的 `HTML` 语言标准，也是指一系列的技术的合集。它的特点是:

* 语义化：`HTML` 新增加一些语义化的标签，便于搜索引擎和开发人员理解。
* 连通性： 使用 `websocket` `webRTC` 等技术，能让客户端和服务端更好的通信。
* 离线 & 存储: 离线存储增加客户端的离线访问功能。
* 多媒体: `video` `audio`, 直接在网页中嵌入视频和音频。
* 3D, 图像 & 效果: `canvas` `svg` 可以绘制图像。
* 性能 & 集成: `webworker` 让网站有更好的性能。
* 设备访问: 触控事件，地理位置api。
* 样式: css3

* [MDN: HTML5](https://developer.mozilla.org/zh-CN/docs/Web/Guide/HTML/HTML5)

### Describe the difference between a cookie, sessionStorage and localStorage.

它们都可以存储数据，`cookie` 容量小，可以通过 `http` 请求发送和设置，可以跨域发送，可以设置过期时间。 `localStorage` 容量大，不会随请求发送，永久储存。 `sessionStorage` 在标签页关闭后清除，不可以跨标签。

* [MDN: http cookie](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Cookies)
* [MDN: storage](https://developer.mozilla.org/zh-CN/docs/Web/API/Storage)

### Describe the difference between `<script>`, `<script async>` and `<script defer>`.

* `<script>` 会暂停 html 解析，script 被下载并且立即执行，所以一般放在 html 文件末尾。
* `<script async>` 表示脚本可以异步执行，在 script 下载的时候 html 解析不会被暂停，适用于没有依赖关系的独立文件。（使用 document.createElement 创建的 script 默认是异步的）
* `<script defer>` 表示脚本需要延迟执行，会被放在 html 完全解析后执行。通常将 script 放在末尾也能达到同样的效果。

* [Asynchronous vs Deferred JavaScript](https://bitsofco.de/async-vs-defer/)
* [async vs defer attributes](http://www.growingwiththeweb.com/2014/02/async-vs-defer-attributes.html)
* [浏览器的渲染：过程与原理](https://zhuanlan.zhihu.com/p/29418126)

### Why is it generally a good idea to position CSS `<link>s` between `<head></head>` and JS `<script>s` just before `</body>`? Do you know any exceptions?

`<link>` 放在 `<head>` 里面是 html 的规范。大概是因为 html 在解析的时候，需要样式表。`<script>` 标签放在`</body>` 前面是因为 `<script>` 将会停止 html 解析，直到 script 执行完毕。

* [浏览器工作原理](https://www.html5rocks.com/zh/tutorials/internals/howbrowserswork/#The_order_of_processing_scripts_and_style_sheets)
* [性能优化建议](https://developer.yahoo.com/performance/rules.html)
* [从 chrome 源码，查看浏览器渲染进程](https://zhuanlan.zhihu.com/p/30558018)

### Why you would use a srcset attribute in an image tag? Explain the process the browser uses when evaluating the content of this attribute.

srcset 可以使 img 标签，在不同的分辨率或者不同尺寸的屏幕下，提供与之相适应的图片。而如果通过 css 或者 js 实现会有个预加载的过程，体验并不好。（sizes 媒体查询）

* [怎样创建自适应的图片](https://developer.mozilla.org/zh-CN/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images)

### Have you used different HTML templating languages before?

pug，lodash template，Handlebars，artTemplate 等等。在 vue，angular，react 大行其道的今天，我们已经不太需要使用模版引擎了，简单使用的话，直接用 es6 的模版字符串代替了。

### 模版引擎实现原理

大概是用正则表达式替换，用 new Function 将字符串解析成函数

* [知乎：实现一个前端模板引擎](https://zhuanlan.zhihu.com/p/26269716)
* [只有20行Javascript代码！手把手教你写一个页面模板引擎](http://blog.jobbole.com/56689/)

### 如何实现浏览器内多个标签页之间的通信?

使用 `localStorage`，`localStorage` 改变时会触发一个 `storage` 事件，通过监听该事件可以实现多个标签之间的通信。github 就是采用这种方式，localStorage 里有一个值标记是否登录，然后当登录状态改变时，这个值会改变，然后触发 storage 事件，然后就可以进行操作了。源码是：

```
    window.addEventListener('storage', function(n) {
    if (n.storageArea === localStorage && 'logged-in' === n.key && n.newValue !== a) {
        a = n.newValue
        var r = (0, t.query)(document, '.js-stale-session-flash')
        r.classList.toggle('is-signed-in', 'true' === a),
        r.classList.toggle('is-signed-out', 'false' === a),
        r.classList.remove('d-none'),
        window.addEventListener('popstate', function(e) {
            null != e.state.container && location.reload()
        }),
        (0, e.on)('submit', 'form', function(e) {
            e.preventDefault()
        })
    }
    })
```

此外，也可以通过轮询cookie，或者 webSocket，SharedWorker。

* [MDN: 通过 StorageEvent 响应存储的变化](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API#通过_StorageEvent_响应存储的变化)
* [SharedWorker](https://developer.mozilla.org/zh-CN/docs/Web/API/SharedWorker)
* [编写 WebSocket 客户端应用](https://developer.mozilla.org/zh-CN/docs/Web/API/WebSockets_API/Writing_WebSocket_client_applications)
* [HTTP cookies](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Cookies)

### 页面可见性（Page Visibility API） 可以有哪些用途？

可以用来检测是否在后台运行，然后进行优化，暂停更新之类的。

```
var doVisualUpdates = true;

document.addEventListener('visibilitychange', function(){
  doVisualUpdates = !document.hidden;
});

function update() {
  if (!doVisualUpdates) {
    return;
  }
  doStuff();
}
```

* [Background Tabs in Chrome 57](https://developers.google.cn/web/updates/2017/03/background_tabs?hl=pt-br)

### HTML5的离线储存

使用 ServiceWorker 和 Cache Storage 缓存页面

* [google: 第一个pwa](https://codelabs.developers.google.com/codelabs/your-first-pwapp/#8)
* [github: 使用 service worker 离线访问](https://github.com/facebook/create-react-app)
* [MDN: Progressive Web Apps\(PWA\)](https://developer.mozilla.org/zh-CN/Apps/Progressive)

### What is progressive rendering?

渐进式渲染是一系列用于提高用户对页面加载的感知的技术。关键在于逐步呈现内容，让用户看到屏幕上的东西正在不停的增量加载，而不是给个白屏。可以用以下技术进行优化：

* 延迟图像的加载
* 将可见的内容分模块，按优先级加载
* 异步插入 html
* 提供一个骨架页面
* 使用 service worker 缓存页面

* [Async Fragments: Rediscovering Progressive HTML Rendering with Marko](https://www.ebayinc.com/stories/blogs/tech/async-fragments-rediscovering-progressive-html-rendering-with-marko/)
* [淘宝首页性能优化实践](https://github.com/wagnlinzh/wagnlinzh.github.io/wiki/淘宝首页性能优化实践)
* [饿了么的 PWA 升级实践](https://huangxuan.me/2017/07/12/upgrading-eleme-to-pwa/)
* [Reactive Web Design: The secret to building web apps that feel amazing](https://medium.com/@owencm/reactive-web-design-the-secret-to-building-web-apps-that-feel-amazing-b5cbfe9b7c50)
* [Progressive Rendering: A killer \(and under appreciated?\) feature of the Web](https://medium.com/ben-and-dion/progressive-rendering-a-killer-and-under-appreciated-feature-of-the-web-97c789b608c1)
* [google: PWA 入门](https://developers.google.cn/web/updates/2015/12/getting-started-pwa)
* [google: APP Shell](https://developers.google.cn/web/fundamentals/architecture/app-shell?hl=zh-cn)
* [google: Web App manifest](https://developers.google.cn/web/fundamentals/web-app-manifest/?hl=zh-cn)

### 介绍一下你对浏览器内核的理解？

浏览器内核主要是指浏览器的渲染引擎，负责解析 HTML 和 CSS 内容，并将解析后的内容显示在屏幕上。现在的渲染引擎主要有：webkit，blink，事实标准。

* [浏览器的工作原理](https://www.html5rocks.com/zh/tutorials/internals/howbrowserswork/#The_browser_high_level_structure)
* [browser refarch](http://grosskurth.ca/papers/browser-refarch.pdf)

### html 标签

在 `HTML4` 中只有 inline 和 block 的区别，在 `HTML5` 标准中没有这种说法了，HTML5 中元素大致被分为七大类：

* Metadata，如：link, meta, script, style
* Flow，除了少数 metadata 元素以外的大部分元素都是 metadata
* Sectioning，如：article, aside, nav, section
* Heading，标题元素，h1，h2，h3...
* Phrasing，\(if it can be inside a sentence, it's phrasing content.\)，可以理解为行内元素，如 span, img, i
* Embedded，嵌入外部资源的元素，audio, video, img, canvas, svg, iframe
* Interactive，所有与用户交互有关的元素，包括a, input, textarea, select

根据以上分类， HTML5 还规定了每个元素的内容模型\(content model\)，就是指对于该元素来说合法的子元素类型。

* [MDN: content categories](https://developer.mozilla.org/zh-CN/docs/Web/Guide/HTML/Content_categories)
* [元素分类与内容模型](http://blog.shaochuancs.com/w3c-html5-content-model/)
* [知乎：a 标签为什么能够包含块级元素？](https://www.zhihu.com/question/34952563)
* [stackoverflow：What is the difference between phrasing content and flow content?](https://stackoverflow.com/questions/30233447/what-is-the-difference-between-phrasing-content-and-flow-content)
* [HTML5 标准：kinds of content](https://html.spec.whatwg.org/multipage/dom.html#kinds-of-content)

### 简述一下你对HTML语义化的理解?

语义化的核心在于让机器能够理解内容。html 语义化让内容用更合理的语义表述出来，减少了机器处理的难度。带来的好处是，利于seo，便于开发。

* [如何理解 Web 语义化？](https://www.zhihu.com/question/20455165)
