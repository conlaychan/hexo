---
title: nginx 路径匹配规则
date: 2026-12-10 18:00:00
tags:
  - nginx
categories: 运维
description: nginx 中 location、proxy_pass、alias、root 指令的路径匹配规则
---

## 一、location 结尾的斜杠

一句话结论：**`location` 的斜杠决定"匹配到哪一段"，`proxy_pass` 的斜杠决定"这段要不要被替换掉"。**

`location` 是前缀匹配，斜杠决定匹配的**边界**：

| 写法 | 匹配 `/api` | 匹配 `/api/foo` | 匹配 `/apixyz` |
|---|---|---|---|
| `location /api`  | ✅ | ✅ | ✅（因为只是字符串前缀） |
| `location /api/` | ❌ | ✅ | ❌ |
| `location = /api`（精确） | ✅ | ❌ | ❌ |

注意 `location /api` 会连 `/apixyz` 一起吃掉，因为它是纯字符串前缀，不认路径分段边界；`location /api/` 才把范围收在 `/api/` 之下。

## 二、proxy_pass 结尾的斜杠（核心）

判断标准只有一条：**`proxy_pass` 后面有没有带 URI（路径部分）**。

- **不带路径**：`proxy_pass http://backend;`
  → 原始请求 URI **原样**转发，不做任何替换。
- **带了路径**（哪怕只有一个 `/`）：`proxy_pass http://backend/;`
  → 用这个 URI **替换掉 location 匹配到的那段前缀**。

举例，`location /api/` 下请求 `/api/users`：

| 配置 | 转发到后端的 URI |
|---|---|
| `proxy_pass http://backend;`   | `/api/users`（原样） |
| `proxy_pass http://backend/;`  | `/users`（`/api/` 被 `/` 替换） |
| `proxy_pass http://backend/v1/;` | `/v1/users`（`/api/` 被 `/v1/` 替换） |

## 三、对照表（`location /api/` + 请求 `/api/users`）

| location | proxy_pass | 后端收到 |
|---|---|---|
| `/api/` | `http://backend`   | `/api/users` |
| `/api/` | `http://backend/`  | `/users` |
| `/api/` | `http://backend/v1/` | `/v1/users` |

## 四、两个常见的坑

**1. 两边斜杠不一致 → 出现双斜杠 `//`**

```nginx
location /api {            # 没斜杠
    proxy_pass http://backend/;   # 有斜杠
}
```

请求 `/api/users`：匹配前缀是 `/api`，替换成 `/`，剩下 `/users`，拼出 `//users`。后端对 `//` 宽容就没感觉，对路径敏感的接口（签名、路由匹配）就会 404 或校验失败。

**2. 正则 / 命名 location 里 proxy_pass 不能带 URI**

```nginx
location ~ ^/api/(.*)$ {
    proxy_pass http://backend/$1;   # ❌ 会直接报错
}
```

`proxy_pass` 带路径只能用在普通前缀 location 里；正则 location 或命名 location 中带路径，nginx 启动即报 `proxy_pass cannot have URI part...`。这类场景要么用 `rewrite ... break`，要么改用 `$1` 在无 URI 的形式里另行处理。

## 五、实践建议

- **要么都带斜杠，要么都不带**，两边对齐最省心：
  ```nginx
  location /api/ { proxy_pass http://backend/; }   # 去掉前缀，后端从根路径接
  location /api/ { proxy_pass http://backend;  }   # 保留前缀，后端自己带 /api
  ```
- 想"去掉 /api 前缀"用 `location /api/` + `proxy_pass http://backend/;`；
- 想"原样透传"用不带路径的 `proxy_pass http://backend;`；
- 拿不准就打一条请求看后端 access log 收到的真实 URI，比猜快。

## 六、补充示例：匹配 `/api/` 或 `/open/` 开头的请求

`location` 是**一个**前缀只能写**一个**，没法写成 `location /api/ /open/`。要"任一开头"命中，有两种写法。

**方案一：两个前缀 location（最直白）**

```nginx
location /api/ {
    proxy_pass http://backend;
}

location /open/ {
    proxy_pass http://backend;
}
```

原文前缀原样透传，后端自己带 `/api`、`/open`。两个块配置不同时（比如 `/open/` 要去前缀）也方便各自调整。

**方案二：正则 location（一个块搞定）**

```nginx
location ~ ^/(api|open)/ {
    proxy_pass http://backend;   # 不带 URI，原样转发
}
```

`^/(api|open)/` 表示路径以 `/api/` 或 `/open/` 开头。注意正则 location 里 `proxy_pass` **不能带路径**（见第四节坑 2），想"去前缀"得改用 `rewrite`：

```nginx
# ❌ 正则 location 里 proxy_pass 带 URI，nginx 启动报错
location ~ ^/(api|open)/(.*)$ {
    proxy_pass http://backend/$2;
}

# ✅ 原样转发（前缀保留），backend 自己带 /api、/open
location ~ ^/(api|open)/ {
    proxy_pass http://backend;
}

# ✅ 去前缀：rewrite 改写后再原样转发，backend 收到 /users
location ~ ^/(api|open)/(.*)$ {
    rewrite ^/(api|open)/(.*)$ /$2 break;
    proxy_pass http://backend;
}
```

**关于匹配优先级**（防止被别的正则抢走）

nginx 的匹配顺序是：`=` 精确 → `^~` 前缀（命中即停，不再看正则）→ 正则 `~`/`~*`（按出现顺序，首个命中即用）→ 普通前缀（最长匹配）。

所以如果文件里还有别的 `location ~` 正则，方案二的正则可能被更早的正则截胡。前缀写法更可控时，可加 `^~` 锁死：

```nginx
location ^~ /api/  { proxy_pass http://backend; }
location ^~ /open/ { proxy_pass http://backend; }
```

`^~` 命中后直接采用该前缀块，跳过所有正则 location——多个模块拆文件维护时尤其实用。

## 七、静态资源的 root 与 alias

`proxy_pass` 是转发给后端，`root` / `alias` 是**在 nginx 本地按磁盘路径找文件**。两者对"路径如何拼接"的处理完全不同：

- **`root`**：`最终路径 = root + 完整 URI`（location 匹配到的部分**保留**）
- **`alias`**：`最终路径 = alias + URI 去掉 location 前缀后的剩余部分`（location 匹配到的部分**被替换**）

对应到前面的话：`root` 像"不带路径的 `proxy_pass`"（原样拼），`alias` 像"带路径的 `proxy_pass`"（替换前缀）。

**root 示例**

```nginx
location /static/ {
    root /data/www;          # 命中 /static/a.png → /data/www/static/a.png
}
```

请求 `/static/js/app.js`，实际读 `/data/www/static/js/app.js`。注意这要求磁盘上是 `/data/www/static/...`，多一层 `static` 目录。

**alias 示例**

```nginx
location /static/ {
    alias /data/www/;        # 命中 /static/a.png → /data/www/a.png
}
```

请求 `/static/js/app.js`，实际读 `/data/www/js/app.js`。磁盘上就是 `/data/www/js/app.js`，没有多余的 `static` 层——URL 前缀和磁盘目录**解耦**，这是 alias 最大的用处。

**对照表**（磁盘准备 `/data/www/js/app.js`，请求 `/static/js/app.js`）

| 指令 | 配置 | 实际读取 |
|---|---|---|
| root  | `root /data/www;` | `/data/www/static/js/app.js` |
| root  | `root /data/www/static;` | `/data/www/static/js/app.js` |
| alias | `alias /data/www/;` | `/data/www/js/app.js` |

**两个必知的坑**

1. **alias 结尾斜杠必须和 location 对齐**
   ```nginx
   location /static/ { alias /data/www;  }   # ❌ 少个 /，读到 /datawwwjs/app.js
   location /static/ { alias /data/www/; }   # ✅
   ```
   `location` 带尾斜杠，`alias` 就必须带尾斜杠；`location` 不带，alias 也不带。不对齐会拼出错误路径，而且不报错，只是 404。

2. **alias 只能写在 location 里，且正则 location 要配合捕获**
   ```nginx
   location ~ ^/img/(.*)$ {
       alias /data/img/$1;     # 正则 location 用 alias 要自己用 $1 捕获
   }
   ```
   `root` 在 `server`/`http`/`location` 都能写；`alias` 只能在 `location` 内使用。

**实践建议**

- URL 前缀和磁盘目录**不一致**（如 `/static/` 映射到 `/data/www/`），用 **alias**；
- 磁盘目录天然带同样的层级（`/data/www/static/`），用 **root**，更不容易踩斜杠坑；
- 拿不准时 `curl -I` 看返回码，再 `nginx -T` 看最终生效配置，比猜快。

------
![福利](/images/骚图/三国杀/小乔.jpg)
