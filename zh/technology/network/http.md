---
title: HTTP1.x、HTTP2.0、HTTPS 傻傻也要分清楚
description: 
published: true
date: 2021-01-17T10:14:15.722Z
tags: network, http, https
editor: markdown
dateCreated: 2020-11-30T15:34:57.219Z
---

[English](/technology/network/http.md) · **中文**

浏览器打开 `https://example.net/` 时，客户端和服务器需要达成两项约定。第一项是怎样收发 HTTP 报文，例如用 HTTP/1.1 或 HTTP/2。第二项是建立 TLS，验证服务端身份并保护传输。下面先从同一条连接上的两个请求讲起，再说明 TLS 握手和后续的数据保护。

# HTTP1.0 和 HTTP1.1 的主要区别

## 长连接

HTTP/1.1 默认复用连接，除非一端声明要关闭。浏览器拿到 HTML 后，可以沿用同一条 TCP 连接请求其他资源，省去再次建立 TCP 连接的成本。HTTP/1.0 通常在每次应答后关闭连接，有些实现另用了 keep-alive 扩展。HTTP/1.1 还能用流水线（pipelining）提前发出后续请求。服务器仍须按请求顺序发送应答。[RFC 9112 连接管理](https://www.rfc-editor.org/rfc/rfc9112.html#section-9)

## HTTP1.1 如何解决 HTTP 的队头阻塞（head-of-line blocking）问题？

假设同一条连接上有两个流水线请求。即使第二个应答已准备好，也得等还在查询的第一个应答先发。这就是 HTTP 层的队头阻塞。多开 TCP 连接相当于把请求分到不同的队列，早期站点也曾用多个子域名绕开浏览器按域设置的连接数限制。多条连接能分摊等待，也会多做几次握手、共同争用带宽。[RFC 9112 流水线](https://www.rfc-editor.org/rfc/rfc9112.html#section-9.3.2) · [原文参考](https://juejin.cn/post/6844903489596833800)

# HTTP2.0 相对于 HTTP1.x 的改进（性能方面）

## 一、头部压缩

HTTP/1.1 可以用 `Content-Encoding` 表示对报文内容所用的编码，头字段以文本发送。HTTP/2 用 HPACK 压缩字段块。编码器可以引用固定表中的条目，也可以引用此前同向字段块更新过的动态表。反复出现的字段因此能少发一些字节，代价是双方需要维护这条连接上的表状态。整数有自己的前缀编码，字面字符串才可选 Huffman 编码。HTTP/1.1 起始行中的方法和状态码等信息在 HTTP/2 中由 `:method`、`:status` 等伪头字段传递。[RFC 7541 HPACK](https://www.rfc-editor.org/rfc/rfc7541.html#section-2) · [RFC 9113 伪头字段](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.3)

<img src="/technology/network/http/compressheader.png" alt="HPACK 固定表的部分条目，例如索引 2 表示 GET" width="70%">

## 二、多路复用

HTTP/2 将报文拆成二进制帧。`HEADERS` 开始一个字段块，必要时用 `CONTINUATION` 续传。`DATA` 帧携带报文内容。一个请求和相应应答使用同一个流标识符。不同流的帧可以在 TCP 字节流中交错传输，接收端凭流标识符把帧交给对应的流，再按该流的规则组装报文。一个字段块尚未传完时，后续的 `CONTINUATION` 帧需要连续发送。

回到前面的两个请求，第二个应答现在可以趁第一个应答仍在查询时先发出自己的帧。如果 TCP 丢了一个段，后续字节仍可能等重传，连带延迟同一连接上的多个流。多路复用改变的是 HTTP 应答之间的顺序约束，底层 TCP 继续按字节排序交付。[RFC 9113 分帧与流](https://www.rfc-editor.org/rfc/rfc9113.html#section-4)

## 三、设置请求优先级

HTTP/2 的帧头有 9 个字节。前三个是帧的负载长度，接下来各有一个字节分别表示帧类型和标志位，最后四个字节由一个保留位和 31 位流标识符组成。流编号 0 留给连接级用途。发起方在同一连接内按指定奇偶性递增编号，客户端新开的请求流用奇数。[RFC 9113 帧格式](https://www.rfc-editor.org/rfc/rfc9113.html#section-4.1) · [RFC 9113 流标识符](https://www.rfc-editor.org/rfc/rfc9113.html#section-5.1.1)

<img src="/technology/network/http/binarystream.png" alt="HTTP/2 帧头中一个保留位加 31 位流标识符占四字节" width="65%">

客户端发出 `HEADERS` 打开请求流。任一端可以在自己最后一个报文帧中设置 `END_STREAM` 标志，结束这个方向的发送，另一端仍可继续发送应答或剩余的数据。`END_HEADERS` 标志用来结束字段块。下图展示客户端先结束发送的流程。[RFC 9113 流状态](https://www.rfc-editor.org/rfc/rfc9113.html#section-5.1)

<img src="/technology/network/http/request&amp;response.png" alt="客户端打开请求流，两端依次结束单向发送后关闭流" width="50%">

客户端可表达调度偏好，例如希望样式表先于大图传输，收到提示的一方自行决定怎样调度。HTTP/2 早期用依赖树和 `PRIORITY` 帧表达优先级，这套机制已废弃。RFC 9218 定义了 `Priority` 字段和优先级更新。[RFC 9113 优先级](https://www.rfc-editor.org/rfc/rfc9113.html#section-5.3) · [RFC 9218](https://www.rfc-editor.org/rfc/rfc9218.html)

## 四、服务器推送（Server Push）

HTTP/2 定义了 `PUSH_PROMISE`，服务器可据此预告某个请求的关联资源。例如服务器发回 HTML 时，如果客户端允许，就能在另一条推送流中提供 HTML 引用的样式表。Chrome 从 106 起默认关闭了 HTTP/2 推送。能否使用这项功能还要看客户端支持情况。[RFC 9113 服务器推送](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.4) · [Chrome 下线说明](https://developer.chrome.com/blog/removing-push)

# HTTPS

访问 `https` URL 时，TLS 用来验证服务器身份，并保护 HTTP 数据的机密性和完整性。也可以按需验证客户端。客户端和服务器能协商在 TLS 内使用 HTTP/1.1 或 HTTP/2，所以两种 HTTP 版本都可以服务 `https` URL。下面以新建一条使用证书验证服务端的 TLS 1.3 连接为例。[RFC 8446 TLS 1.3 概览](https://www.rfc-editor.org/rfc/rfc8446.html#section-2) · [RFC 9113 通过 HTTPS 使用 HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html#section-3.2)

## 解决内容可能被窃听的问题——加密

进行使用临时 Diffie–Hellman 的完整握手时，客户端和服务器交换公开的密钥份额，各自在本地算出共享秘密。TLS 根据共享秘密和握手记录派生传输密钥。握手结束后，双方用高效的对称认证加密保护应用数据。服务器证书中的公钥用于证明服务器身份。[RFC 8446 密钥协商](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2.8) · [RFC 8446 密钥派生](https://www.rfc-editor.org/rfc/rfc8446.html#section-7.1)

## 解决报文可能遭篡改问题——数字签名

握手时，服务器通过 `CertificateVerify` 对握手记录签名。客户端用服务器证书上的公钥验证签名，确认对方持有对应的私钥，并签署了这一次握手。开始传输应用数据后，每条 TLS 记录由认证加密保护。接收端会拒绝未通过认证校验的记录。[RFC 8446 CertificateVerify](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.3) · [RFC 8446 记录保护](https://www.rfc-editor.org/rfc/rfc8446.html#section-5.2)

## 解决通信方身份可能被伪装的问题——数字证书

证书颁发机构（CA）签发证书，把公钥和一个或多个服务名绑定。访问 `example.net` 时，客户端校验从服务器证书到本地信任锚的证书链，同时检查有效期，并核对证书的主题备用名称是否匹配目标主机名。另一域名的证书即使签名有效也会匹配失败。通过这些检查，再结合服务器对握手记录的签名，客户端才能确认对方是该名称对应的服务器。[RFC 9525 服务身份](https://www.rfc-editor.org/rfc/rfc9525.html#section-6) · [RFC 5280 证书路径校验](https://www.rfc-editor.org/rfc/rfc5280.html#section-6)

旧版流程图画的是早期 TLS 的 RSA 密钥传输，客户端用服务器的 RSA 公钥加密预主秘密。阅读 TLS 1.3 的证书握手时，可按本节上述步骤理解。[旧版流程图](/technology/network/http/httpsflow.png) · [原文参考](https://github.com/ljianshu/Blog/issues/50) · [RFC 5246 RSA 密钥交换](https://www.rfc-editor.org/rfc/rfc5246.html#section-7.4.7.1)

# 总结

| 想确认的问题 | 从哪里看 |
| --- | --- |
| 请求是否共用连接？ | HTTP/1.1 可复用长连接。HTTP/2 可在同一条连接上并行处理多个请求和应答。 |
| 为什么某个应答还在等？ | HTTP/1.1 流水线可能在等前面的应答。HTTP/2 仍可能因 TCP 丢包而同时延迟多个流。 |
| 传输有没有保护，响应来自哪个服务器？ | 先看 `https` 连接的 TLS 和客户端验证的服务身份。再看协商出的 HTTP 版本，理解报文如何传递。 |
