---
title: 错误码索引
description: 按请求阶段分类的浏览器网络错误码索引，以及网络层错误与 HTTP 状态码的区分方式。
---

当浏览器无法打开通过 LoliaFRP 暴露的网页服务时，页面通常会显示一条形如 `ERR_*` 的网络错误提示。本目录按照浏览器建立连接的四个先后阶段组织排查文档，您可以先根据页面报错名称定位到对应分类：

1. **[域名解析](/troubleshooting/web/browser-error/dns)**：浏览器无法通过 DNS 获取节点 IP 地址。
2. **[连接节点](/troubleshooting/web/browser-error/connection)**：浏览器已获得 IP 地址，但在与节点建立 TCP 连接或传输数据时失败。
3. **[TLS 与证书](/troubleshooting/web/browser-error/tls)**：TCP 连接已建立，但在 HTTPS 握手或证书校验阶段失败。
4. **[本机与浏览器](/troubleshooting/web/browser-error/local)**：请求在本地浏览器被拦截，或在应用响应与协议解析阶段异常。

:::note
不同浏览器展示错误名称的方式略有差异。Chrome、Edge 等 Chromium 内核浏览器通常直接显示 `ERR_*` 错误码，而 Firefox 或 Safari 会展示对应的中文或英文错误描述。您可以按实际现象归入上述对应阶段排查。
:::

:::tip
如果浏览器返回了 `404 Not Found`、`502 Bad Gateway` 或 `503 Service Unavailable` 等 HTTP 状态码，这表明域名解析、节点连接以及 TLS 握手均已正常通过。此时请重点核对隧道是否处于在线状态、隧道绑定的访问域名是否与实际访问一致，以及本地 Web 服务是否正常响应。
:::

## 域名解析

- [ERR_NAME_NOT_RESOLVED](/troubleshooting/web/browser-error/dns#err_name_not_resolved)：域名解析失败
- [ERR_NAME_RESOLUTION_FAILED](/troubleshooting/web/browser-error/dns#err_name_resolution_failed)：DNS 解析出错
- [ERR_DNS_TIMED_OUT](/troubleshooting/web/browser-error/dns#err_dns_timed_out)：DNS 查询超时
- [ERR_DNS_SERVER_FAILURE](/troubleshooting/web/browser-error/dns#err_dns_server_failure)：DNS 服务器返回失败

## 连接节点

- [ERR_CONNECTION_REFUSED](/troubleshooting/web/browser-error/connection#err_connection_refused)：连接被拒绝
- [ERR_CONNECTION_TIMED_OUT](/troubleshooting/web/browser-error/connection#err_connection_timed_out)：连接尝试超时
- [ERR_TIMED_OUT](/troubleshooting/web/browser-error/connection#err_timed_out)：操作超时
- [ERR_CONNECTION_CLOSED](/troubleshooting/web/browser-error/connection#err_connection_closed)：连接被关闭
- [ERR_CONNECTION_RESET](/troubleshooting/web/browser-error/connection#err_connection_reset)：连接被重置
- [ERR_CONNECTION_ABORTED](/troubleshooting/web/browser-error/connection#err_connection_aborted)：连接中断
- [ERR_ADDRESS_UNREACHABLE](/troubleshooting/web/browser-error/connection#err_address_unreachable)：IP 地址不可达
- [ERR_INTERNET_DISCONNECTED](/troubleshooting/web/browser-error/connection#err_internet_disconnected)：本机网络已断开
- [ERR_NETWORK_CHANGED](/troubleshooting/web/browser-error/connection#err_network_changed)：网络已切换

## TLS 与证书

- [ERR_SSL_PROTOCOL_ERROR](/troubleshooting/web/browser-error/tls#err_ssl_protocol_error)：TLS 协议错误
- [ERR_SSL_VERSION_OR_CIPHER_MISMATCH](/troubleshooting/web/browser-error/tls#err_ssl_version_or_cipher_mismatch)：没有共同的 TLS 版本或密码套件
- [ERR_SSL_UNRECOGNIZED_NAME_ALERT](/troubleshooting/web/browser-error/tls#err_ssl_unrecognized_name_alert)：服务端发送 `unrecognized_name` 告警
- [ERR_SSL_KEY_USAGE_INCOMPATIBLE](/troubleshooting/web/browser-error/tls#err_ssl_key_usage_incompatible)：证书密钥用途与密钥交换不匹配
- [ERR_CERT_COMMON_NAME_INVALID](/troubleshooting/web/browser-error/tls#err_cert_common_name_invalid)：证书域名不匹配
- [ERR_CERT_DATE_INVALID](/troubleshooting/web/browser-error/tls#err_cert_date_invalid)：证书过期或未生效
- [ERR_CERT_AUTHORITY_INVALID](/troubleshooting/web/browser-error/tls#err_cert_authority_invalid)：证书签发者不受信任
- [ERR_CERT_REVOKED](/troubleshooting/web/browser-error/tls#err_cert_revoked)：证书已被吊销
- [ERR_CERT_INVALID](/troubleshooting/web/browser-error/tls#err_cert_invalid)：证书无效
- [ERR_SSL_CLIENT_AUTH_CERT_NEEDED](/troubleshooting/web/browser-error/tls#err_ssl_client_auth_cert_needed)：服务端要求客户端证书
- [ERR_BAD_SSL_CLIENT_AUTH_CERT](/troubleshooting/web/browser-error/tls#err_bad_ssl_client_auth_cert)：客户端证书无效或缺失

## 本机与浏览器

- [ERR_BLOCKED_BY_CLIENT](/troubleshooting/web/browser-error/local#err_blocked_by_client)：请求被客户端阻止
- [ERR_TOO_MANY_REDIRECTS](/troubleshooting/web/browser-error/local#err_too_many_redirects)：重定向次数过多
- [ERR_EMPTY_RESPONSE](/troubleshooting/web/browser-error/local#err_empty_response)：服务端未返回数据就关闭连接
- [ERR_CONTENT_LENGTH_MISMATCH](/troubleshooting/web/browser-error/local#err_content_length_mismatch)：响应长度与 `Content-Length` 不符
- [ERR_INCOMPLETE_CHUNKED_ENCODING](/troubleshooting/web/browser-error/local#err_incomplete_chunked_encoding)：分块响应未正常结束
- [ERR_HTTP2_PROTOCOL_ERROR](/troubleshooting/web/browser-error/local#err_http2_protocol_error)：HTTP/2 协议错误
- [ERR_UNSAFE_PORT](/troubleshooting/web/browser-error/local#err_unsafe_port)：浏览器禁止访问该端口
