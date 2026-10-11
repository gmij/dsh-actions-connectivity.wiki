<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38118881470) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38118881470](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38118881470)

## MOD-01 供应商适配
- 职责：把模拟 Gutendex 供应商页转换为内部 BookPageDto，保留记录级缺失字段供持久化校验，不做落库或批次决策。
- 边界：不访问真实供应商；不下载正文；不持久化数据。
- 接口：ISupplierAdapter.FetchPageAsync(SupplierPageRequest) → BookPageDto。
- 数据所有权：无。
- 前端：不适用，界面由 MOD-03 承担。后端：适用。

## MOD-02 同步与持久化
- 职责：供应商列表、启动同步、续跑、批次查询与书目查询的 HTTP API；同步应用、批次状态机、页幂等账本、书目 upsert；进程启动时续跑 running 批次；同源静态页托管。
- 边界：只消费 IAdapter 输出，不解析供应商协议；不渲染界面。
- 接口：GET /api/suppliers；GET /api/suppliers/{supplierId}/latest-batch；POST /api/sync；POST /api/batches/{batchId}/resume；GET /api/batches/{batchId}；GET /api/books。
- 数据所有权：suppliers、sync_batches、sync_pages、books、import_errors。
- 关键规则：页事务同提交；sync_pages (batch_id, page_id) 主键去重；部分唯一索引保证单供应商单 running 批次；供应商抓取每页最多 3 次尝试，间隔固定 1 秒与 2 秒；resume 仅允许 failed 批次。
- 前端：不适用，页面由 MOD-03 承担。后端：适用。

## MOD-03 运营同步界面
- 职责：页面 UI-01（路由 /sync）完成供应商选择、同步、批次状态轮询、失败重试与书目结果展示。
- 边界：只通过 MOD-02 API 交互，不直接计算批次状态。
- 接口消费：上述 MOD-02 接口；不新增后端端点。
- 数据所有权：无（仅前端会话状态）。
- 前端：适用（UI-01）。后端：不适用，静态文件由 MOD-02 宿主托管。

## MOD-04 验收与交付
- 职责：MS-01 集成测试场景设计与执行规范；使用、接口、运行配置、发布与回滚文档。
- 边界：不拥有运行时数据，不实现业务代码。
- 接口：无运行时接口，只消费 MOD-02 API 契约与 MOD-03 页面产物。
- 数据所有权：无。
- 前端：不适用。后端：不适用，集成与文档任务归本模块。

## 里程碑
- MS-01：MOD-01~MOD-04 共同交付的唯一 MVP 增量，四类任务齐全。第二供应商与定时调度列为后续路线图（MS-02 起），不在本概要的 MVP 范围内。