---
title: HTTP1.x, HTTP2.0 and HTTPS, No More Mixing Them Up
description: 
published: true
date: 2026-09-30T13:35:19.000Z
tags: network, http, https
editor: markdown
dateCreated: 2026-09-30T13:35:19.000Z
---

**English** · [中文](/zh/technology/network/http.md)

A browser opening `https://example.net/` needs two agreements. The client and server agree on how to exchange HTTP messages, for example with HTTP/1.1 or HTTP/2. They also establish TLS to authenticate the server and protect the exchange in transit. This page follows a request from connection reuse through multiplexing and then explains what TLS adds.

*The first English version summarized two articles also cited in the Chinese page. The specifications are linked beside each mechanism below.*

# Main differences between HTTP1.0 and HTTP1.1

## Persistent connections

HTTP/1.1 keeps a connection open by default unless an endpoint signals that it will close it. A browser can fetch an HTML document and then reuse that TCP connection for another request, avoiding a new TCP handshake. HTTP/1.0 typically closes after each response, though implementations used a keep-alive extension. HTTP/1.1 also permits pipelining, meaning a client can send another request before the preceding response arrives. The server still sends those responses in request order. [RFC 9112, connection management](https://www.rfc-editor.org/rfc/rfc9112.html#section-9)

## How does HTTP1.1 deal with HTTP's head-of-line blocking problem?

Imagine two pipelined requests on one connection. If the first response needs a slow lookup, the ready second response cannot pass it. This is HTTP-level head-of-line blocking. Additional TCP connections give each connection its own queue. Sites historically used several subdomains to open more connections when browser limits applied. This spreads work across connections, with more handshakes and more connections competing for bandwidth. [RFC 9112, pipelining](https://www.rfc-editor.org/rfc/rfc9112.html#section-9.3.2) · [Original HTTP comparison](https://juejin.cn/post/6844903489596833800) (Chinese)

# How HTTP2.0 improves on HTTP1.x (performance)

## 1. Header compression

HTTP/1.1 can use `Content-Encoding` for the content, while its header fields are transmitted as text. In HTTP/2, HPACK compresses field blocks. An encoder can reference fields from a fixed table and from a dynamic table updated by earlier field blocks in that direction. Indexing trades connection-scoped state for fewer transmitted bytes when fields recur. HPACK defines a separate prefix encoding for integers and optional Huffman coding for literal strings. A field such as `:method` or `:status` carries information that appeared in the HTTP/1.1 start line. [RFC 7541, HPACK](https://www.rfc-editor.org/rfc/rfc7541.html#section-2) · [RFC 9113, pseudo-header fields](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.3)

<img src="/technology/network/http/compressheader.png" alt="Selected entries in the fixed HPACK table, including index 2 for GET" width="70%">

## 2. Multiplexing

HTTP/2 splits messages into binary frames. `HEADERS` starts a field block, `CONTINUATION` can extend it, and `DATA` carries message content. A request and its response use the same stream identifier. Frames from different streams can interleave in the ordered TCP byte stream. The receiver reads the stream identifier to route each frame and follows the ordering rules for that stream. An unfinished field block is one case where continuation frames must follow consecutively.

The ready second response from the earlier example can now progress while the first response waits on its lookup. If a TCP segment is lost, later bytes can still wait for retransmission across all streams on the connection. Multiplexing removes the rule that one HTTP response has to finish before the next response can begin. TCP retains its own ordering rules. [RFC 9113, framing and streams](https://www.rfc-editor.org/rfc/rfc9113.html#section-4)

## 3. Setting request priority

The frame header has nine bytes. Its three-byte payload length is followed by a type byte, a flags byte, and four bytes containing one reserved bit plus the 31-bit stream ID. Stream ID zero is for connection-level use. Initiators use increasing IDs of their assigned parity within a connection. The client uses odd IDs for new request streams. [RFC 9113, frame layout](https://www.rfc-editor.org/rfc/rfc9113.html#section-4.1) · [RFC 9113, stream identifiers](https://www.rfc-editor.org/rfc/rfc9113.html#section-5.1.1)

<img src="/technology/network/http/binarystream.png" alt="Frame layout with one reserved bit next to the 31-bit stream identifier" width="65%">

A client's initial `HEADERS` opens a request stream. When either endpoint sets the `END_STREAM` flag on its last message frame, that direction completes and the peer can still send its response or remaining data. `END_HEADERS` separately marks the end of the field block. The picture depicts the client finishing first. [RFC 9113, stream states](https://www.rfc-editor.org/rfc/rfc9113.html#section-5.1)

<img src="/technology/network/http/request&amp;response.png" alt="Client and server open a stream, close their sending sides in turn and then close the stream" width="50%">

A client may express a preference such as serving a stylesheet before a large image. The recipient's scheduler decides how to use it. The original HTTP/2 dependency-tree signal and `PRIORITY` frame are deprecated. RFC 9218 defines a `Priority` header field and priority updates. [RFC 9113, priority](https://www.rfc-editor.org/rfc/rfc9113.html#section-5.3) · [RFC 9218](https://www.rfc-editor.org/rfc/rfc9218.html)

## 4. Server Push

HTTP/2 defines `PUSH_PROMISE`, which allows a server to offer a resource associated with an existing request. For example, a server returning HTML could also provide a referenced stylesheet on a separate push stream if the client permits push. Chrome disabled HTTP/2 push by default starting with version 106. Browser support is a separate condition from the feature's presence in the protocol. [RFC 9113, server push](https://www.rfc-editor.org/rfc/rfc9113.html#section-8.4) · [Chrome's removal announcement](https://developer.chrome.com/blog/removing-push)

# HTTPS

For an `https` URL, TLS adds server authentication, confidentiality and integrity to HTTP in transit. Client authentication is optional. A browser and server can negotiate whether to carry HTTP/1.1 or HTTP/2 inside TLS, so either version can serve an `https` URL. The following example assumes a new TLS 1.3 connection with certificate-based server authentication. [RFC 8446, TLS 1.3 overview](https://www.rfc-editor.org/rfc/rfc8446.html#section-2) · [RFC 9113, HTTP/2 for HTTPS](https://www.rfc-editor.org/rfc/rfc9113.html#section-3.2)

## Solving possible eavesdropping on content: encryption

In a full handshake using ephemeral Diffie–Hellman, the client and server exchange public key shares and independently derive a shared secret. TLS derives traffic keys from that secret and the handshake. After the handshake, the endpoints use efficient symmetric authenticated encryption to send application data. The public key in the server certificate has a separate role in proving the server's identity. [RFC 8446, key exchange](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2.8) · [RFC 8446, key schedule](https://www.rfc-editor.org/rfc/rfc8446.html#section-7.1)

## Solving possible tampering with messages: digital signatures

During the handshake the server signs the handshake transcript through `CertificateVerify`. The client checks that signature with the public key from the server certificate, confirming the server has the corresponding private key and has signed this handshake. When application data starts to flow, authenticated encryption protects each TLS record. The receiver rejects a record whose authentication check fails. [RFC 8446, CertificateVerify](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.3) · [RFC 8446, record protection](https://www.rfc-editor.org/rfc/rfc8446.html#section-5.2)

## Solving possible impersonation of the communicating parties: digital certificates

A certification authority, or CA, issues a signed certificate that binds a public key to one or more service names. To visit `example.net`, the client validates a path from the presented certificate to a trust anchor, checks validity, and matches the expected name with the certificate's subject alternative names. A certificate for a different name can have a valid signature and still fail that last check. Successful validation plus the handshake proof of private-key possession authenticates the server for the requested name. [RFC 9525, service identity](https://www.rfc-editor.org/rfc/rfc9525.html#section-6) · [RFC 5280, path validation](https://www.rfc-editor.org/rfc/rfc5280.html#section-6)

The original diagram illustrates legacy RSA key transport. In that TLS handshake, the client encrypts a premaster secret with the server's RSA public key. Use the TLS 1.3 flow above when following a modern certificate-based handshake. [Original diagram](/technology/network/http/httpsflow.png) · [Original HTTPS article](https://github.com/ljianshu/Blog/issues/50) (Chinese) · [RFC 5246, RSA key exchange](https://www.rfc-editor.org/rfc/rfc5246.html#section-7.4.7.1)

# Summary

| Question | What to check |
| --- | --- |
| Do requests share a connection? | HTTP/1.1 reuses persistent connections. HTTP/2 can run several exchanges at once over one connection. |
| Why can a response be waiting? | On a pipelined HTTP/1.1 connection, an earlier response can hold it up. On HTTP/2, TCP loss can delay data across streams. |
| Are the bytes protected in transit, and which server answered? | For an `https` URL, check TLS and the identity the client validated. Then check the negotiated HTTP version to understand how messages move. |
