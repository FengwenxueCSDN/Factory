# Deno OpenAI-Compatible Proxy (Zeabur Ready)

这是一个使用 Deno 的 OpenAI 兼容代理，已为 **Zeabur** 部署做了适配：
- 动态监听 `PORT`（Zeabur 注入）
- 提供 `deno task start` 启动命令
- 使用 `.env`（本地开发）及 `Deno.env`（线上）读取配置

## 目录结构
- `main.ts`：服务入口，支持 `/v1/chat/completions` 等端点
- `deno.json`：Deno 任务与格式设置
- `.env.example`：环境变量示例（复制为 `.env` 供本地使用）

## 需要的环境变量
- `FACTORY_API_KEYS`：Factory AI 的 API Key（支持多个，用空格/逗号/分号隔开）
- `PROXY_ACCESS_KEYS`：可选，若设置则要求客户端请求头中携带 `X-Proxy-Key: <某个值>`
- `PROXY_KEY_HEADER`：可选，默认 `X-Proxy-Key`

## 本地运行
```bash
cp .env.example .env  # 填好变量
deno task start
# 或者：deno run -A main.ts
```

## 部署到 Zeabur
1. 将此目录推送到 GitHub。
2. 在 Zeabur 新建服务并选择该仓库。
3. Build 命令留空；Start 命令填：`deno task start`（或 `deno run -A main.ts`）。
4. 在 Variables 面板填好上面的环境变量（Zeabur 会自动注入 `PORT`）。
5. 部署完成后访问日志可见启动端口与 API 端点。
