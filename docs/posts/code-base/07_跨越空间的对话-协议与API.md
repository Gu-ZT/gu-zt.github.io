---
title: 【编程基础】07.跨越空间的对话-协议与API
sidebar: 07.协议与API
date: 2026-02-03
tags: [ 网络协议, HTTP, API, JSON, 编程基础 ]
---

# 跨越空间的对话：HTTP 协议与 API

前面写的程序都能算逻辑、能存数据，但如果不上网，它就像一台断了网的单机计算器——不知道今天北京多少度，也不能验证用户是不是真的付了款。想要和其他服务互通数据，程序就得学会通过网络发请求。

---

### 一、HTTP 协议：大家共同遵守的通信规则

两台电脑隔着网络通信，如果我按自己的格式乱发一通、你按你的格式乱拆，谁也听不懂谁。于是 Web 世界约定了一套通用规则，最常见的就是 **HTTP**（以及加密后的 **HTTPS**）。

一次 HTTP 通信本质上就是“一问一答”：客户端先发一个**请求（Request）**，服务端处理完再返回一个**响应（Response）**。

:::code-group

```text [HTTP Request]
GET /weather?city=Beijing HTTP/1.1
Host: api.weather.com
Accept: application/json
```

:::

顺手记几个最常见的方法和状态码，平时看浏览器控制台或排查接口全靠它们：

* **常用请求方法**：`GET`（查/拿数据）、`POST`（提交/新建数据）、`PUT`（更新数据）、`DELETE`（删除数据）。
* **常见响应状态码**：`200`（成功）、`401`（没登录或令牌失效）、`403`（登录了但没权限）、`404`（路径不对，找不到资源）、`500`（对方服务器内部报错了）。

---

### 二、API：对方暴露给你的调用窗口

你用微信支付或者在软件里查天气，并不需要知道人家后台服务器用了什么数据库、跑了几台机器，你只需要照着对方提供的**接口文档**发 HTTP 请求就行。这个对外开放的调用入口和约定，就是 **API（应用程序接口）**。

比如在前端 JavaScript 里用 `fetch` 调一个天气接口：

:::code-group

```javascript [weather.js]
const response = await fetch("https://api.weather.com/v1/beijing");
const data = await response.json();

console.log("当前温度：", data.temp);
```

:::

有了 API，不同语言、不同公司写的系统就能互相拼装起来：自己不用从头训练大模型、不用自建地图数据，直接按接口文档调现成服务即可。

---

### 三、JSON：两边都看得懂的数据格式

对方服务器如果直接丢回一段杂乱无章的纯文本，你的程序还得自己写一堆规则去拆字符串。为了让 Java、Python、JavaScript 都能轻松读写，现在绝大部分 Web API 都采用 **JSON** 格式来打包数据。

它其实就是用键值对和大括号组织的文本，人眼扫一眼也能看懂：

:::code-group

```json [response.json]
{
  "status": "success",
  "data": {
    "city": "Beijing",
    "temp": 25,
    "unit": "Celsius",
    "forecast": "Sunny"
  }
}
```

:::

几乎所有主流编程语言都有内置或成熟的库，一行代码就能把这段文本转成程序里的对象或字典。

---

### 四、API Key 与 Token：接口的门禁卡

公开的免费接口很少，绝大多数服务（比如大模型 API、对象存储、用户系统）都要算钱或者涉及隐私，不可能谁发请求都给过。调用前通常要注册账号拿到一串密钥——常见的就是 **API Key** 或 **Token**，放在 HTTP 请求头（Header）里一起传过去。

下面对比一下 Java 标准库 `HttpClient` 不带令牌和带上令牌的区别：

:::magic-code-group

```java [ApiRequest.java]
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://api.weather.com/data"))
        .GET()
        .build();

// 没带令牌，大概率收到 401 Unauthorized
HttpResponse<String> res = client.send(request, HttpResponse.BodyHandlers.ofString());
```

```java [ApiRequest.java (带 Token)]
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://api.weather.com/data"))
        .header("Authorization", "Bearer YOUR_TOKEN_HERE") // 加上令牌
        .GET()
        .build();

// 验证通过，返回 200 OK 和数据
HttpResponse<String> res = client.send(request, HttpResponse.BodyHandlers.ofString());
```

:::

> **安全提醒**：千万不要把真实的 API Key 或 Token 直接硬编码在源码里推到公开的 GitHub 仓库！一旦泄露，很快就会被爬虫扫走刷光额度。正确做法是放在本地环境变量或被 `.gitignore` 忽略的配置文件里。

---

程序学会联网后，一个新问题很快会冒出来：网络请求往往要等几十到几百毫秒（甚至几秒），如果程序在这期间傻傻卡住不动，用户点按钮没反应、同时有几千个请求进来就会直接卡死。下一篇来看怎么让程序在等待时不浪费时间：**[08. 异步与并发](/posts/code-base/08_时间管理大师-异步与并发)**。

---
*(本文整理自《程序员的入场券》系列教程)*
