# 0.2 HTTP 最小集

## 为什么学这个

Web 上的攻击，到最后几乎都落在"改一个 HTTP 请求"上：把参数换成别的值、加一个头、换一条路径。阶段 1 的每个漏洞，都要在请求和响应里看出来，Burp 给你看的也是这些文本。

学完这一课，打开任意一次请求和响应，你都能说出每一行的作用。

## 先备概念

- [ ] 客户端和服务器：浏览器发出请求，服务器返回响应。
- [ ] URL 的组成：协议、主机名、路径、查询参数。

## 学习材料

官方，都是中文：

- [HTTP 概述](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Overview)
- [HTTP 消息](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Messages)：请求和响应的结构
- [HTTP 响应状态码](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Status)
- [HTTP Cookie](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Cookies)

中文辅助：上面的材料已经是中文。

## 实验任务

- [ ] 读完上面四篇，重点看"HTTP 消息"里的请求示例和响应示例。
- [ ] 用浏览器抓一次请求。Chrome 或 Edge 里按 F12，切到"网络"（Network）面板，勾选"保留日志"，刷新页面，点列表里的第一条请求，查看"标头"（Headers）和"响应"（Response）。
- [ ] 把这一次请求和响应完整复制到笔记第 3 节，逐行加注释：这一行是什么，谁发的，起什么作用。请求行、Host、User-Agent、Cookie、Accept 都要说清楚，状态码要说出它属于哪一类。
- [ ] 找一个登录后会记住你的网站，观察响应里的 Set-Cookie 和后面请求里的 Cookie。在笔记第 3 节写清：这个 Cookie 在帮服务器记住什么。
- [ ] 在笔记第 4 节写：Cookie 带上 HttpOnly 和 Secure，分别是在防什么。

## 完成标准

- 能逐行解释一次请求和响应。
- 能说出 200、301、302、401、403、404、500 各表示什么。
- 能说清 Cookie 的作用：它从哪里来，为什么要随每一次请求带回去。

## 自测题

1. GET 和 POST 的请求体有什么不同？登录为什么通常用 POST？
2. HTTP 是无状态的，服务器怎么知道两次请求来自同一个人？
3. 收到 302 之后，浏览器通常会做什么？
4. 把请求里的 Cookie 头删掉再发出去，服务器会怎样对待这个请求？
5. Host 头的作用是什么？User-Agent 可以没有吗？

## 卡住了怎么办

卡住超过 20 分钟：向 AI 要提示（不要答案）→ 仍不行再看官方解法 → 把"我为什么没想到"写进笔记的实验记录。
