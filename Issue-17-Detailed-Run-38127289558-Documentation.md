<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38127289558) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38127289558](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127289558)

# 文档交付与验收


## MOD-01 · 供应商适配（模拟 Gutendex）

## 文档交付

- docs/adapter-simulator.md：模拟供应商的 fixture 位置、字段映射表、失败计数配置、如何新增模拟页

验收：
- 按文档可以找到 fixtures/gutendex/page1.json 并解释其中 3 条记录的 externalId 差异
- 文档中的失败计数配置说明与代码配置键一致

## MOD-02 · 同步应用、批次与持久化

## 文档交付

- docs/sync-api.md：接口列表、请求响应示例、错误码表、状态码语义
- docs/data-model.md：表结构、唯一约束、部分唯一索引与种子数据说明

验收：
- 按 sync-api.md 中的 curl 示例可在测试环境得到与示例字段一致的响应
- data-model.md 中的唯一约束与迁移脚本一致，文档指出 running 唯一索引的作用

## MOD-03 · 运营同步界面与交付

## 文档交付

- docs/sync-operator-guide.md：运营操作步骤、截图占位（待生成）、常见错误与处理
- docs/integration-scenarios.md：MS-01 四个集成场景的前置、步骤与预期结果，附执行记录模板
- docs/release-rollback.md：发布清单、环境变量、迁移执行、验证步骤、回滚与数据影响说明
- docs/config.md：运行配置项清单与默认值

验收：
- 运营按 sync-operator-guide.md 能在测试环境完成正常闭环而不需要开发者解释
- integration-scenarios.md 中每个场景都有明确 expected，且与 MS-01 集成测试一致
- release-rollback.md 明确应用回滚与数据保留策略，并标注不可自动逆转的步骤