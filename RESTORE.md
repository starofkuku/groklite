# 从镜像还原说明

本目录由运行中/公开镜像 `puritan3116/groklite8:latest`（约 1.2.24）完整抽出。

## 还原方式

```bash
cid=$(docker create puritan3116/groklite8:latest)
docker cp "$cid":/app/. .
docker rm "$cid"
```

## 本地改动（相对镜像）

1. **重登并发**：去掉 local 模式 `workers = min(workers, 2)` 硬限制  
   - `register_lite_app.py`  
   - `static/admin/accounts.html` tooltip
2. **重登过盾对齐**：启动重登时按**强力模式过盾浏览器数**对齐 `captcha_slots` + solver  
   （不再按重登线程硬开 N 个 Camoufox；有效并发=`min(worker,过盾槽,solver)`；进度展示四者）
3. **重登/注册 SSO→OAuth 代理**：`sso_to_token` 接受 job proxy；此前 device-flow 只读 env，  
   UI 代理池被忽略，只能靠 Clash TUN 全局接管才能过
4. **包管理**：新增 `pyproject.toml`，用 **uv** 管理依赖  
5. **启动脚本**：`start.sh` 优先 `uv sync` + `.venv`

## 用 uv 启动

```bash
cd /home/github/groklite
uv sync
# 首次过盾浏览器（可选；Docker 镜像已烘焙，本地需下载）
# uv run python -m camoufox fetch
./start.sh
```

管理台：http://127.0.0.1:8788/admin/accounts

数据目录默认：`./data/register_lite/`

## 目录结构

```text
grok-register-lite/
  register_lite_app.py      # FastAPI 主程序
  register_lite_store.py    # SQLite / 配置 / 远端同步
  register_lite_config.py
  grok_build_adapter.py     # 注册/重登协议适配
  moemail.py / proxy_pool.py / sso_to_auth_json.py
  static/admin/             # 管理台前端
  grok-build-auth/          # xAI 协议客户端（vendored）
  turnstile-solver/         # 本地 Camoufox 过盾
  scripts/                  # 浏览器缓存 / 发布脚本
  Dockerfile / docker-compose.yml / entrypoint.sh
  pyproject.toml            # uv 依赖（本还原新增）
```
