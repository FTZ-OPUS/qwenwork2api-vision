# 千问办公反代 · 识图透传补丁（Vision Patch）

> 本仓库是 [`jianhx189/qwenwork2api`](https://github.com/jianhx189/qwenwork2api) 的 fork，
> 在原项目基础上**补上了图像识别透传**——这是 GitHub 上少数能把
> 千问办公（QwenWork）额度反代成 OpenAI 兼容 API **且保留识图能力**的项目。
>
> 原项目的 chat 转发只透传文本：OpenAI 请求里的图片会被静默丢弃。
> 本 fork 的改动只有 **+20 行**，位于 `lib/chat.mjs`。

## 为什么原项目看不到图

直接看原代码 `lib/chat.mjs` 的两处关键：

```js
// ① 上游协议本来就有 imageUrls 字段——但原项目写死 null
chat_context: { text, features: [], ..., imageUrls: null },

// ② 模型声明本身就是视觉模型（is_vl: true）
model_config: { ..., is_vl: true, ... },
```

**结论：千问办公上游网关完全支持图片，原项目只是没实现透传。**

## 上游「看到图」需要同时满足两个条件

（来自 [`zcode-qwenwork-connect`](https://www.npmjs.com/package/zcode-qwenwork-connect)
与 [`dsh-qwenwork-connect`](https://github.com/AlaIchhe/dsh-qwenwork-connect)
的实测注释，我们按同一结论实现）

1. `chat_context.imageUrls` **非空**（标注本轮有图）
2. `messages[].content` 是**含 `image_url` 的数组**——不能把 content 塌缩成纯文本

**任何一条缺失，模型都会回复「我没有看到您上传的图片」。**

## 补丁内容（`lib/chat.mjs`，+20 行）

在 `buildRequest()` 里新增图片收集逻辑：

```js
// 收集最后一条 user 消息里的图片
const imageUrls = Array.isArray(lastUser?.content)
  ? lastUser.content
      .filter(part => part && typeof part === 'object' && (part.type === 'image_url' || part.type === 'image'))
      .map(part => {
        if (part.type === 'image_url') {
          const u = typeof part.image_url === 'string' ? part.image_url : (part.image_url?.url ?? null)
          return typeof u === 'string' && u !== '' ? u : null
        }
        if (typeof part.data === 'string' && part.data !== '') {
          const mime = typeof part.mimeType === 'string' && part.mimeType !== '' ? part.mimeType : 'image/png'
          return `data:${mime};base64,${part.data}`
        }
        return typeof part.url === 'string' && part.url !== '' ? part.url : null
      })
      .filter(u => u !== null)
  : []
```

并把 payload 里的 `imageUrls: null` 改为：

```js
imageUrls: imageUrls.length ? imageUrls : null,
```

三种图片来源都能识别：

| 客户端传法 | 说明 |
|---|---|
| `{type:'image_url', image_url:{url}}` | OpenAI 标准（`url` 可以是公网 URL 或 `data:image/...;base64,...`） |
| `{type:'image_url', image_url: '<url 字符串>'}` | 部分客户端的简化写法 |
| `{type:'image', data:'<base64>', mimeType:'image/png'}` | DSH / 其他 harness 的内部形态 |

## 两个实现要点（踩过的坑）

**① 只取最后一条 user 消息的图。**
`chat_context.imageUrls` 语义是「当前这轮要处理的图」。
把历史消息里的图一并塞进去，模型会**重复分析旧图**。

**② `messages[].content` 原样透传，不要塌缩。**
本仓库的 `buildRequest()` 用 `{...message}` 浅拷贝消息，`content` 数组引用原样保留——
这正好满足条件 ②。如果你自己改代码，注意别在中间把数组 content 拼成字符串。

**③ 图片大小限制**（上游约束，参考 dsh 插件）：
单次请求 ≤ 32 张、总字节 ≤ 6 MiB、单张 ≤ 1 MiB、像素预算 2048×2048。
超限时上游会拒绝或静默忽略，建议客户端先压缩。

## 实测数据

测试图：一张代理客户端设置截图（小字密集）。

```
✓ 准确读出：Clash 类客户端 / 订阅流量 / 日本节点 / TUN 虚拟网卡已开启 / 全局代理模式
✓ 模型：qwen4-max（千问办公套餐档位）
✓ 文字耗时 3.4s / 识图耗时 4.4s（HK 服务器 → 国内上游）
```

识图线路已接进生产网站（`MW_LLM_QW2API_*` + `vision=True`），
与「默认不识图」的其它线路同级参与故障转移。

## 部署

原 README 的部署流程不变（clone → 提取 wasm → `node server.mjs`）。
本 fork 只是多了这一个文件改动，**没有新增任何依赖**。

服务器上跑成 systemd 服务的参考（Node 用现成运行时即可，≥ 18.17）：

```ini
# /etc/systemd/system/qwenwork2api.service
[Unit]
Description=QwenWork2API - 千问办公积分转 OpenAI 兼容 API
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/qwenwork2api
Environment=PORT=4021
Environment=HOST=0.0.0.0
Environment=PANEL_PASSWORD=<改成你自己的强密码>
ExecStart=/usr/bin/node server.mjs
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload && systemctl enable --now qwenwork2api
curl http://127.0.0.1:4021/health   # {"ok":true,"wasm":true,...}
```

然后打开 `http://<服务器>:4021/admin` → 「添加账号」设备授权 → 「密钥」页新建 `sk-qw-...`。

## 验证识图（一条 curl）

```bash
curl -X POST http://127.0.0.1:4021/v1/chat/completions \
  -H "Authorization: Bearer sk-qw-..." \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen4-max",
    "messages": [{"role":"user","content":[
      {"type":"text","text":"这张图里是什么？一句话"},
      {"type":"image_url","image_url":{"url":"data:image/jpeg;base64,..."}}
    ]}],
    "max_tokens": 300
  }'
```

## 致谢与许可

- 原项目与协议层：[`jianhx189/qwenwork2api`](https://github.com/jianhx189/qwenwork2api)（MIT），协议层来自 [`tianyn1990/qwenwork-magpie`](https://github.com/tianyn1990/qwenwork-magpie)
- 图片透传的协议结论参考：[`zcode-qwenwork-connect`](https://www.npmjs.com/package/zcode-qwenwork-connect) 与 [`AlaIchhe/dsh-qwenwork-connect`](https://github.com/AlaIchhe/dsh-qwenwork-connect) 的实现注释
- 本 fork 的识图改动：FTZ-OPUS，同样以 MIT 发布

**千问办公没有公开 API**，本项目与上游均属账号自助接入，请遵守千问办公服务条款，风险自担。
