<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

# 文档交付与验收


## MOD-01 · 供应商适配

## 文档交付

- docs/sync/adapter-gutendex-sim.md：夹具格式、字段映射表、故障注入开关说明

验收：
- 按文档可以说明 page-1 的 3 条记录中哪一条会被标记为缺少 externalId（rawIndex=2）
- 文档字段映射与 TASK-01 输出一致

## MOD-02 · 同步与持久化

## 文档交付

- docs/sync/api.md：五个接口的请求、响应、错误码与示例
- docs/sync/data-ownership.md：表结构、唯一约束、批次状态机与租约规则

验收：
- 按文档调用 API-02 后，可用 API-03、API-04、API-05 复核计数
- 文档中的状态机与 TASK-02、TASK-03 规则一致

## MOD-03 · 运营同步界面

## 文档交付

- docs/sync/ui-operator-guide.md：运营操作步骤、状态含义、错误处理与重试说明

验收：
- 运营按文档可以完成正常闭环与错误重试
- 截图与 Pages 链接由可信流水线发布后回填，本文不伪造链接

## MOD-04 · 验收与交付

## 文档交付

- docs/sync/test-scenarios.md：五个集成场景的操作与预期
- docs/sync/runbook-release-rollback.md：部署、迁移、种子、配置、冒烟与回滚步骤
- docs/sync/README.md：模块索引与文档导航

验收：
- 非作者人员可按 runbook 完成部署与冒烟
- 测试场景与 MS-01 集成场景一一对应
- 回滚步骤包含 running 批次处理与数据影响说明