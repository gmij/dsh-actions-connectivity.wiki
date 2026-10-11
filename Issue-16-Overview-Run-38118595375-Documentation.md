<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38118595375) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38118595375](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118595375)

# 文档交付与验收


## MOD-01 · 供应商同步服务

## 文档交付

- docs/sync-api.md：五个接口的请求/响应示例与错误码
- docs/sync-config.md：数据库连接、模拟供应商开关、超时/重试/页上限等配置项说明
- migrations/001_sync_mvp.sql 与 seed/gutendex_sim.sql：表结构与种子说明（设计产物，尚未执行）

验收：
- 按 docs/sync-api.md 可构造请求并得到与示例一致的字段结构
- 按 docs/sync-config.md 可在测试环境切换模拟故障开关并观察 paused 状态

## MOD-02 · 运营同步界面

## 文档交付

- docs/sync-ui.md：页面操作步骤、状态说明与错误提示含义
- 截图或说明文字不作为设计交付物；实际截图仅在实现后补充

验收：
- 按 docs/sync-ui.md 可在浏览器完成选择供应商、同步、查看计数与书目的完整操作

## MOD-03 · 验收与交付

## 文档交付

- docs/ms-01-integration.md：四个集成场景的测试环境、种子、步骤与预期
- docs/ms-01-release.md：前后端产物、迁移、种子、配置、部署步骤与回滚说明
- docs/README.md：文档索引与运营入口

验收：
- 集成场景文档包含正常闭环、混合非法记录、API 失败界面重试、同页重放、页提交后崩溃恢复五类内容，且每项预期具体
- 发布文档包含回滚对数据影响的说明，且与 MS-01 rollback_plan 一致