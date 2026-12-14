# 客观题训练系统

- 沿用本仓库 `master` 分支。后端在 `source/xzs`，管理端和学生端只用 `frontend/apps/admin`、`frontend/apps/student` 的 Vue 3 + Vite，不恢复 Vue 2 入口。
- 保留历史小程序源码 `source/wx/xzs-student` 与后端 `/api/wx/**`。除非明确要求重启该产品线，不开发、构建、部署或验收小程序。
- 结构索引见 [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md)。目录职责变化更新 `docs/project-structure/`，清单变化更新索引。题库以 `docs/question-bank/` 为准。上游 `docs/guide/`、`docs/assets/` 和 `docs/index.html` 只供历史参考。过期计划和报告归档或并入维护文档。

## 开发与验证

- 本地与 Fly 均连接 Neon `test`，真实配置在被忽略的 `.env.neon-test`。禁止输出或提交密钥、密码、完整连接串和 secrets。Fly 部署使用 `scripts/deploy-fly-neon-test.ps1`。
- 本地用 `scripts/start-local-neon.ps1` 构建、同步并启动，`-UseExistingService` 只校验现有服务。脚本可生成 `XZS_AI_CONFIG_SECRET`，已运行的后端须重启才能读取新值。
- 修改任一 Web 前端必须通过 `scripts/verify-web-static-consistency.ps1` 或启动、全量构建脚本中的同等校验。仅确认后端直读 Vite 产物时可用 `-AllowMissingRuntimeStatic`，验证运行服务不得跳过 HTTP。
- Neon 优先给 `SPRING_DATASOURCE_URL` 原始 URL，由后端转换并处理 channel_binding。Hikari 默认最大 3、最小空闲 1，提高前检查连接数、冷启动和查询耗时。

## 生产与灾备

- 树莓派生产使用 Compose 内本地 PostgreSQL 18。运维前核实实际部署方式。Docker 查 [镜像部署](docs/container-image-deployment.md)、[Docker 说明](docker/README.md) 和 `docker/docker-compose.yml`。仅 systemd/Jar 直部署用 [树莓派说明](docs/raspberry-pi-deployment.md)。
- 生产目录 `/opt/apps/gesp-csp-quiz`。连接 `my-rp` 使用 `scripts/sync-raspi-production-env.ps1` 的 Cloudflare TCP 隧道和 Paramiko 认证，只读排查沿用同一方式。密码从本机 `.env` 的 `MY_SSH_KEY` 读取，不放入命令行、临时脚本、日志或文档。
- Neon `production` 仅作回滚来源和灾备目标。除确认过的只读排查、回滚与灾备外不接入。刷新仅用 `NEON_DR_DIRECT_URL`，验证连接、目标隔离、首次人工刷新恢复且稳定观察满 7 天前不得启用 `xzs-neon-dr-refresh.timer`。
- 从 production 重建或重置 test 会丢失测试写入，先确认无数据需保留。历史 Fly 数据库 `xzs-pg-cb867393296` 仅作迁移和回滚参考，销毁 App 或 Volume 必须获用户明确确认。
