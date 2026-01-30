第一部分：HTTP 的本质 —— 它是建立在 TCP 之上的
首先要明白位置：HTTP 属于 应用层 (Application Layer) 协议。 它并不负责“怎么把数据包从网线传过去”（那是 TCP/IP 的事），它只负责**“定义传输内容的格式”**。

1. TCP vs HTTP 的关系（通俗比喻）
TCP (传输控制协议)：是电话线。负责拨号（三次握手）、保证声音清晰不断线（可靠传输）、挂断（四次挥手）。

HTTP：是电话里的对话内容。规定了对话必须先说“你好”（Request），然后对方回“收到”（Response）。

关键知识点： 一个 HTTP 请求，通常需要先建立一个 TCP 连接。

HTTP/1.0：打一次电话，说一句话，挂断。再说话，再拨号。（效率低）

HTTP/1.1 (Keep-Alive)：打通电话，说一句话，别挂，继续说第二句。（复用连接，效率高）

HTTP/2 (多路复用)：打通电话，两个人同时说话，互不干扰。（并发极高）

第二部分：庖丁解牛 —— HTTP 报文的显微镜
当您在 UniApp 里写下 uni.request，或者在终端敲下 curl 时，通过网线发送出去的其实是一长串格式化的文本。

让我们把这个文本“切开”看看：

1. 请求报文 (Request) —— 客户端发给服务器的信
HTTP

POST /api/v1/health/upload?debug=true HTTP/1.1
Host: localhost:3001
User-Agent: curl/7.64.1
Content-Type: application/json
Authorization: Bearer eyJhbGciOi...
Accept: */*
Content-Length: 45

{"userId": 1, "heartRate": 120, "device": "AppleWatch"}
① 请求行 (Start Line): POST /api/v1/health/upload?debug=true HTTP/1.1

Method (动词): POST。告诉服务器我要提交数据。（还有 GET, PUT, DELETE 等）。

URI (路径): /api/v1...。告诉服务器要去哪个房间。注意：这里包含 Query String (?debug=true)。

Version: HTTP/1.1。目前的通用标准。

② 请求头 (Headers): 这是给服务器看的“元数据”。

Host: 必须有。告诉服务器我想访问哪个域名（因为一个服务器可能托管了多个网站）。

Content-Type: 极其重要。告诉 NestJS：“我发给你的是 JSON，请用 JSON 解析器解析”。如果是图片，这里就是 image/png。

Authorization: 门票。JWT Token 通常放在这里。

User-Agent: 自报家门。是浏览器？还是 Curl？还是爬虫？

③ 空行: 必须有一个空行，用来分割头和体。

④ 请求体 (Body):

真正的数据载荷：{"userId": 1...}。

注意：GET 请求通常没有 Body，数据都放在 URL 的 ? 后面。

2. 响应报文 (Response) —— 服务器的回信
HTTP

HTTP/1.1 201 Created
Date: Mon, 26 Jan 2026 12:00:00 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 28
X-Powered-By: Express

{"status":"queued","id":101}
① 状态行: HTTP/1.1 201 Created

Status Code (状态码): 201。这是计算机看的结果。

Reason Phrase (原因): Created。这是给人看的结果。

② 响应头 (Headers):

Content-Type: 告诉浏览器/UniApp：“我回给你的是 JSON，请解析成对象”。

Set-Cookie: 如果服务器想在浏览器种 Cookie，就在这里写。

Access-Control-Allow-Origin: CORS 核心。告诉浏览器：“我允许 localhost:5173 这个前端访问我”。

③ 响应体 (Body):

{"status":"queued"}。NestJS return 出来的对象，自动被序列化成了 JSON 字符串。

第三部分：状态码 —— 服务器的情绪表达
作为后端，您必须精准控制状态码。除了常见的 200/404/500，还有很多细节：

2xx (成功)

200 OK: 最通用。GET 成功、PUT 修改成功。

201 Created: POST 创建成功（比如心率数据入库）。

204 No Content: DELETE 删除成功，不需要返回任何内容。

3xx (重定向)

301 Moved Permanently: 永久搬家（浏览器会记住，下次直接去新家）。

302 Found: 临时搬家（下次还得来问旧地址）。

304 Not Modified: 前端缓存神器。服务器告诉浏览器：“文件没变，你直接用缓存里的吧，别浪费流量下载了”。

4xx (客户端错误 - "你错了")

400 Bad Request: 参数格式不对（比如 Body JSON 缺个括号）。

401 Unauthorized: 未登录。没带 Token 或 Token 过期。

403 Forbidden: 权限不足。登录了，但是普通用户想进管理员后台。

404 Not Found: 路径写错了。

405 Method Not Allowed: 用 GET 去请求一个只允许 POST 的接口。

429 Too Many Requests: 刷太快了，被限流了。

5xx (服务端错误 - "我错了")

500 Internal Server Error: 代码抛异常了（空指针、数组越界）。

502 Bad Gateway: Nginx 报错专用。Nginx 还没连上 NestJS，或者 NestJS 挂了。

504 Gateway Timeout: Nginx 连上了 NestJS，但 NestJS 处理太慢（比如查大表），超时了。

第四部分：无状态与 Cookie/Session/Token
您可能听说过 “HTTP 是无状态的”。 这意味着：如果您发了两个请求，服务器默认是不知道这两个请求来自同一个人的。

为了解决这个问题，衍生出了两种方案：

Session/Cookie 方案 (传统 Web)

服务器发给客户端一个 JSESSIONID (通过 Set-Cookie 头)。

浏览器自动把这个 ID 存在 Cookie 里。

下次请求，浏览器自动把 Cookie 带在 Header 里发回去。

缺点：不适合 App/小程序（它们处理 Cookie 很麻烦），也不适合分布式服务器（Session 默认存在内存里，多台服务器不共享）。

Token 方案 (现代 App/前后端分离) —— 我们 VitalFlow 用的方案

登录成功，服务器返回一个加密字符串 (JWT)。

前端把 JWT 存在 localStorage 或 uni.setStorage 里。

下次请求，前端手动在 Header 里加一行：Authorization: Bearer <token>。

优点：服务器不需要存状态（无状态化），只需要解密 Token 就知道你是谁。非常适合 NestJS 微服务。

第五部分：HTTPS (给 HTTP 穿上防弹衣)
HTTP 就像寄明信片，中间经过的任何路由器（Wi-Fi、运营商）都能看到您的心率数据、密码。

HTTPS = HTTP + SSL/TLS。

握手：在传数据前，先通过非对称加密（公钥/私钥）交换一个“临时密码”。

传输：之后的所有 HTTP 报文，都用这个“临时密码”进行对称加密。

结果：中间人截获了数据包，也只能看到一堆乱码。

前端注意：在 iOS/Android 和小程序中，强制要求所有请求必须是 HTTPS。虽然我们本地开发用 HTTP，但上线必须配 SSL 证书。