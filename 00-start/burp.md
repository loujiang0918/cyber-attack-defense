# 0.3 Burp Suite 入门

## 为什么学这个

Burp Suite 是 Web 渗透里最常用的工具。它是一个拦截代理：浏览器不再直接连服务器，而是先把请求交给 Burp，由 Burp 转发给服务器，再把响应转回来。你站在了浏览器和服务器中间，经过的每一个请求都看得见，也改得动。

这也是你第一次处在"中间人"的位置上。HTTPS 本来是用来防中间人的，Burp 能看到内容，是因为你让浏览器信任了它。弄懂这一点，后面学中间人攻击时会轻松很多。

## 先备概念

- [ ] HTTP 请求和响应的结构（0.2）。
- [ ] 代理：替浏览器转发请求的中间程序。

## 学习材料

官方，英文：

- [下载 Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)：免费版，够用。只从这个地址下载。
- [入门教程](https://portswigger.net/burp/documentation/desktop/getting-started)，按顺序做前五节：
  1. [Download and install](https://portswigger.net/burp/documentation/desktop/getting-started/download-and-install)
  2. [Intercept HTTP traffic with Burp Proxy](https://portswigger.net/burp/documentation/desktop/getting-started/intercepting-http-traffic)
  3. [Modifying HTTP requests with Burp Proxy](https://portswigger.net/burp/documentation/desktop/getting-started/modifying-http-requests)
  4. [Set the target scope](https://portswigger.net/burp/documentation/desktop/getting-started/setting-target-scope)
  5. [Reissue requests with Burp Repeater](https://portswigger.net/burp/documentation/desktop/getting-started/reissuing-http-requests)
- [Burp's browser](https://portswigger.net/burp/documentation/desktop/tools/burps-browser)：Burp 自带的浏览器，代理和证书都已经配好。
- [Managing CA certificates](https://portswigger.net/burp/documentation/desktop/tools/proxy/manage-certificates)：想让别的浏览器走 Burp 时再看。
- [Web Security Academy 入门](https://portswigger.net/web-security/getting-started)：阶段 1 的主教材，先认识一下。

中文辅助：暂无经过核实的中文教程，可以用浏览器翻译。

## 实验任务

- [ ] 安装并启动 Burp Suite Community Edition，启动时选"临时项目"（Temporary project）即可。
- [ ] 按"Intercept HTTP traffic"一节，用 Burp 的浏览器拦截一个请求，点 Forward 放行。然后关掉拦截，在 HTTP history 里找到刚才的请求。
- [ ] 按"Modifying HTTP requests"一节，改掉请求里的一个参数再放行。这一节需要先注册 PortSwigger 账号（免费），它会带你打下第一个实验。
- [ ] 按"Set the target scope"一节，把实验的站点加入范围，并在 HTTP history 里只显示范围内的请求。
- [ ] 按"Reissue requests with Burp Repeater"一节，把一个请求发到 Repeater，改参数后点 Send 重放，比较几次响应的差别。
- [ ] 把你拦截、修改、重放的这一次请求复制到笔记第 3 节，逐行加注释。
- [ ] 在笔记第 4 节写：HSTS 和证书固定（certificate pinning）分别在防什么。

## 完成标准

- 拦截一次自己发出的请求，修改后重放。
- 能解释看到的每一行。
- 能说出 Burp 在浏览器和服务器之间扮演什么角色。

## 自测题

1. 打开拦截后网页一直转圈，是哪里卡住了？
2. Burp 为什么能看到 HTTPS 的内容？浏览器为什么愿意信任它？
3. 一个陌生人用同样的办法拦截你和银行网站之间的通信，会在哪一步失败？
4. Repeater 适合做什么？和直接改地址栏相比，它强在哪里？
5. 拦截关掉以后，HTTP history 还会记录请求吗？

## 卡住了怎么办

卡住超过 20 分钟：向 AI 要提示（不要答案）→ 仍不行再看官方解法 → 把"我为什么没想到"写进笔记的实验记录。
