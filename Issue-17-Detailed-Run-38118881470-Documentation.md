<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

# 文档交付与验收


## MOD-01 · 供应商适配

## 文档交付

- docs/adapters/gutendex-mock.md：模拟供应商字段映射表、FixtureSet 取值含义、缺 id 记录如何表示、如何新增模拟数据集。

验收：
- 读者按文档可解释 id 缺失记录在 BookPageDto 中的形态，且能说明 mixed-3 的记录分布。
- 文档明确声明不访问真实供应商、不下载正文。

## MOD-02 · 同步与持久化

## 文档交付

- docs/api-sync.md：六个接口的请求/响应示例、错误码表、字段可空性与状态机图。
- docs/config-and-migration.md：连接串、FixtureSet、迁移顺序、suppliers 种子、启动续跑说明。

验收：
- 依据 API 文档可用 curl 完成启动、查询批次与书目，并核对错误码。
- 文档明确部分唯一索引与 sync_pages 主键的作用，并与 DEC-02 一致。

## MOD-03 · 运营同步界面

## 文档交付

- docs/user-guide-sync.md：操作步骤截图占位说明、四种状态的含义、如何重试。

验收：
- 运营按文档可在页面完成同步并解释 partial_failed 的含义。
- 文档与 UI-01 的文案一致，不包含未实现的功能说明。

## MOD-04 · 验收与交付

## 文档交付

- docs/test-scenarios-ms01.md：五个集成场景的完整步骤、前置、种子、预期与报告模板。
- docs/release-rollback-ms01.md：构建产物清单、迁移顺序、配置项、冒烟验证、回滚步骤与数据影响。

验收：
- 测试人员按场景手册可在干净环境复现五个场景，并能对照预期判定通过或失败。
- 回滚手册说明 running 批次的处理方式与 books 数据保留策略，并经负责人确认。