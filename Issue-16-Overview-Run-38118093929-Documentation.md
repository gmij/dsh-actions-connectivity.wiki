<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118093929) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118093929](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118093929)

# 文档交付与验收


## MOD-01 · 供应商同步与持久化服务

## 文档交付

- docs/api/sync-api.md：供应商列表、启动同步、批次查询、书目查询接口说明与示例
- docs/domain/sync-model.md：批次、页、书目、失败明细、幂等键与状态机说明
- docs/runbook/replay-and-recovery.md：同页重放、事务边界、崩溃恢复说明

验收：
- 接口文档能支持前端按字段直接绑定，无未定义必需字段
- 领域文档明确 pageId 生成、唯一键、事务边界、终态规则与重试上限
- 恢复文档能解释为何同页重放不重复累计以及崩溃后如何得到稳定结果

## MOD-02 · 运营同步管理体验

## 文档交付

- docs/ui/ui.md：同步管理页路由、布局、状态、API 绑定与界面验收说明
- docs/ui/state-flow.md：前端状态机、轮询节奏、错误恢复与可访问性说明

验收：
- UI 文档足以让开发实现 `/sync` 页面而无需补猜字段或状态
- 状态流文档明确 loading/empty/error/success 的入口、退出条件与按钮禁用规则

## MOD-03 · 集成验收与交付文档

## 文档交付

- docs/documentation.md：文档清单总览与验收矩阵
- docs/runbook/ms-01-usage.md：运营使用说明
- docs/runbook/ms-01-integration-test.md：集成验收场景、种子、步骤、预期与数据库核对
- docs/runbook/ms-01-release.md：发布步骤与验证
- docs/runbook/ms-01-rollback.md：回滚步骤、数据影响与恢复原则

验收：
- 文档总览能把使用、接口、运行配置、集成验证、发布与回滚串成单一阅读路径
- 集成验收文档包含真实用户入口、环境前提、种子、操作步骤、UI/API/数据库预期
- 发布与回滚文档明确前后端产物、迁移/种子、配置项和不可简单逆转时的处理原则