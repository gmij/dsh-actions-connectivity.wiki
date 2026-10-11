<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

## 模块章节（概要同步）

### MOD-01 供应商适配
- 职责：读取模拟 Gutendex 页元数据，映射为统一 BookPageDto，保留记录级缺失字段。
- 边界：不访问数据库，不做记录合法性拒绝，不下载正文。
- 接口：ISupplierAdapter.FetchPage（内部）。
- 数据所有权：无持久化数据；拥有夹具文件 App_Data/fixtures/gutendex-sim/。
- 里程碑：MS-01。

### MOD-02 同步与持久化
- 职责：批次生命周期、单写者租约、页提交事务、供应商列表与批次/书目/错误查询。
- 边界：不解析供应商协议，不渲染页面。
- 接口：API-01 GET /api/suppliers；API-02 POST /api/sync；API-03 GET /api/batches/{batchId}；API-04 GET /api/batches/{batchId}/books；API-05 GET /api/batches/{batchId}/record-errors。
- 数据所有权：sync_batches、sync_pages、books、batch_books、record_errors。
- 里程碑：MS-01。

### MOD-03 运营同步界面
- 职责：同步管理页 UI-01，展示供应商、批次状态、书目与错误明细，并绑定 API-01 至 API-05。
- 边界：不直接访问数据库，不保存业务状态，不直接访问外部供应商。
- 页面：/sync（UI-01）。
- 里程碑：MS-01。

### MOD-04 验收与交付
- 职责：MS-01 集成验收执行与证据汇总、部署与回滚手册、使用与接口文档。
- 边界：不承担业务代码实现，不定义新业务接口。
- 里程碑：MS-01。

### 共享约定
- 所有接口为同源 JSON；错误结构统一为 code、message、batchId（可为空）。
- 批次状态枚举：running、succeeded、partial_failed、failed。
- 后续路线图（不纳入 MS-01）：第二供应商、定时调度、正文下载。