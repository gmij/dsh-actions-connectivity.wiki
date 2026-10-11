<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118091664) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118091664](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118091664)

# 文档交付与验收


## MOD-01 · 供应商接入与同步编排

## 文档交付

- docs/api/suppliers-and-sync-batches.md：供应商列表与启动批次接口说明、状态码、示例
- docs/modules/provider-orchestration.md：模拟 Gutendex 适配器、pageId 派生、重试与串行规则
- docs/configuration/sync-provider-settings.md：模拟供应商配置项与种子模式说明

验收：
- 文档明确写出 pageId 稳定派生公式、供应商重试固定上限 2 次、批次启动 202 响应示例
- 开发与测试人员仅阅读文档即可构造合法启动请求并理解为何混合非法记录不应在适配器层被整页拒绝

## MOD-02 · 书目持久化与批次状态

## 文档交付

- docs/api/batch-status-and-books.md：批次详情与书目列表接口、分页字段、错误体
- docs/data/sync-schema.md：表结构、唯一键、事务边界、幂等规则
- docs/runbooks/replay-and-recovery.md：同页重放、终态重放、提交后崩溃恢复说明

验收：
- 文档明确写出 `(batch_id,page_id)` 与 `(supplier_id,external_id)` 两个关键唯一键
- 文档能解释为何记录级非法数据会进入 rejected_book_records 而不是导致整页失败
- 文档包含提交后崩溃恢复和终态重放不重复累计的操作说明

## MOD-03 · 运营界面与交付文档

## 文档交付

- ui.md：同步管理页路由、布局、交互、状态、API 绑定与验收
- documentation.md：使用、接口、运行配置、集成验证、发布与回滚文档清单
- docs/runbooks/mvp-sync-release.md：发布前检查、部署步骤、人工验证、回滚说明
- docs/testing/mvp-sync-integration.md：测试环境、种子、场景步骤、预期结果

验收：
- ui.md 明确写出供应商选择、同步按钮、批次状态、书目列表以及 loading/empty/error/success 四态
- documentation.md 包含文档路径、用途与验收标准，而不是笼统写“补充文档”
- 发布与回滚文档说明前后端产物、数据库迁移/种子/配置和不可简单逆转的数据影响