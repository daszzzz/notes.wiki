### 同源策略

如果协议，端口（如果指定了一个）和域名对于两个页面是相同的，则两个页面具有相同的源。

* 通常允许进行跨域写操作（Cross-origin writes）。例如链接（links），重定向以及表单提交。
* 通常允许跨域资源嵌入（Cross-origin embedding）。如：`<script>` `<link>` `<img>` `<video>` `<audio>` @font-face iframe （img 在改变src 时，即可发起调用，而不需要添加到dom）
https://developer.mozilla.org/zh-CN/docs/Web/Security/Same-origin_policy
* 通常不允许跨域读操作

### 跨域

* 主域相同的使用 document.domain 设置相同的域名
* window.name 同一个窗口跨域
* JSONP 跨域，原理是通过 script 标签跨域，只能进行读操作
* postMessage 在不同页面当中通讯
* location.hash iframe 里面改变url hash值
* WebSocket 跨域
* nginx 跨域，服务端没有跨域限制
* cors 跨域 https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Access_control_CORS

## get 和 post 的区别

最大的区别还是语义上的区别，get 是获取资源，post 是资源进行处理。get 在URL里，可以被缓存，可以添加历史记录，前进后退。

## HTTP2

HTTP/1.x 客户端需要使用多个连接才能实现并发和缩短延迟；HTTP/1.x 不会压缩请求和响应标头，从而导致不必要的网络流量；HTTP/1.x 不支持有效的资源优先级，致使底层 TCP 连接的利用率低下。

## 什么是 https

https http的加密认证和完整性保护。加密是采用公开密钥加密和共享密钥加密实现的。通过公开密钥传递用于共享密钥的密钥。服务器会将公钥给一个可信赖的第三方机构做一个数字签名然后绑定一个证书。然后客户端可以用机构的公钥对证书的数字签名进行认证。
