<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38128528526) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38128528526](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38128528526)

# 文档交付与验收


## MOD-01 · 供应商适配与同步服务

## 文档交付

- docs/sync-api.md：API-01 至 API-04 的请求、响应、错误码与示例，与 delivery.apis 一致
- docs/sync-config.md：数据库连接串、迁移命令、种子数据、租约 300 秒与上游超时 5 秒等运行配置
- docs/sync-recovery.md：批次状态机、续跑方法、崩溃恢复与人工撤销批次的步骤

验收：
- 按 docs/sync-config.md 可在空库中完成迁移与种子，无需改代码
- 按 docs/sync-api.md 的示例调用四个接口，状态码与字段与契约一致
- 按 docs/sync-recovery.md 能复现续跑与终态重放的预期

## MOD-02 · 运营同步界面

## 文档交付

- docs/sync-ui.md：页面入口、操作步骤、四种状态的截图位置说明（截图由流水线生成后回填）

验收：
- 按文档可从 /sync 完成一次正常同步并看到结果
- 文档中的状态与错误提示与 UI-01 的 states 一致

## MOD-03 · 验收与交付

## 文档交付

- docs/sync-usage.md：运营操作指南，含入口、步骤、预期结果与常见错误
- docs/release-ms01.md：MS-01 发布检查表、前后端产物、迁移与种子、配置与回滚步骤

验收：
- 按 docs/release-ms01.md 完成一次预发布检查，所有勾选项有证据
- 运营按 docs/sync-usage.md 能在无开发协助下完成正常闭环与重试