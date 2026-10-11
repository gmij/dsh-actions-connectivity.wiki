<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38115050536) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38115050536](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38115050536)

# 概要模块章节修订稿

以下章节按本次需求重新拟定，不声称修改了仓库中任何已存在但未读取的概要文件。

## 模块划分

### MOD-01 供应商适配与分页归一化
**职责**：从不同供应商读取分页书目数据，并归一化为统一 `BookPageDto`。首家支持 Gutendex，同时保留未来接入协议不同供应商的扩展点。

**不负责**：书目写库、页结果落库、批次状态汇总、正文下载、调度系统。

**边界与所有权**：拥有供应商协议映射、分页控制字段、稳定 `pageId` 生成规则。输出 `BookPageDto` 供 MOD-02 使用。

**接口关系**：
- 输入：`supplierId`、`SupplierPageRequestDto`、`SupplierConfigDto`
- 输出：`BookPageDto`
- 依赖：供应商配置与适配器实现

**里程碑**：
- M1：完成 Gutendex 适配与页标识规则。
- M1+：新增第二家协议不同供应商时仅新增适配器，不改下游契约。

### MOD-02 幂等持久化
**职责**：对 `BookPageDto` 进行字段预校验、按 `supplierId + externalId` 幂等 upsert、并在短事务内持久化页结果。

**不负责**：供应商协议解析、批次终态汇总、外部 API 读取。

**边界与所有权**：拥有书目表写入逻辑、页结果表写入逻辑、非法记录计数与错误摘要。输出 `PersistResultPageDto` 供 MOD-03 使用。

**接口关系**：
- 输入：`BookPageDto`、`batchId`
- 输出：`PersistResultPageDto`
- 依赖：书目仓储、页结果仓储、数据库事务

**里程碑**：
- M2：完成单页 upsert 与页结果稳定持久化。
- M2+：完成重放同页不改变统计结果的验证。

### MOD-03 批次汇总
**职责**：消费 `PersistResultPageDto`，基于 `batchId + pageId` 唯一应用页结果，累计批次计数并在最后一页时切换终态。

**不负责**：分页读取、书目 upsert、字段归一化。

**边界与所有权**：拥有批次状态、累计计数、已应用页记录与终态判定。输出 `BatchProgressDto` 给上层编排器或调用方。

**接口关系**：
- 输入：`PersistResultPageDto`
- 输出：`BatchProgressDto`
- 依赖：批次仓储、已应用页仓储、数据库事务

**里程碑**：
- M3：完成批次累计与终态判定。
- M3+：完成提交后崩溃、确认前崩溃与并发重放恢复验证。

## 模块间接口与数据所有权

- `BookPageDto`：MOD-01 生产，MOD-02 消费。所有权属于 MOD-01 在协议归一化层定义的字段结构。
- `PersistResultPageDto`：MOD-02 生产，MOD-03 消费。所有权属于 MOD-02 的页级持久化结果。
- `BatchProgressDto`：MOD-03 生产并供编排器或上层调用方读取。所有权属于批次汇总层。

## 关键约束

1. 采用单体应用内的供应商适配器、同步编排和持久化服务，不引入消息队列。
2. 复合唯一键为 `supplierId + externalId`，用于书目幂等更新。
3. 以 `batchId + pageId` 约束页结果与已应用页，防重复累计。
4. 批次事务采用短事务，不将整批导入包入单一长事务。
5. `pageId` 由供应商 ID 与请求页码/游标稳定派生；`BookPageDto` 必须携带 `pageId`、`hasMore`、`nextPageToken`。
6. `PersistResultPageDto` 必须携带 `pageId`、`hasMore`，以便 MOD-03 正确判断是否终态。

## 任务与里程碑

- **M1 / TASK-01**：供应商分页拉取与归一化，输出 `BookPageDto`。
- **M2 / TASK-02**：页级幂等持久化与结果稳定化，输出 `PersistResultPageDto`。
- **M3 / TASK-03**：批次汇总与终态判定，输出 `BatchProgressDto`。

## 修订理由

本次拆分的直接原因是职责天然分离：供应商协议差异、书目幂等持久化、批次状态汇总分别对应不同的数据所有权、事务边界和重试语义。若合并为单模块，会使适配、落库与汇总耦合在一起，导致错误恢复、重放与测试边界不清晰。当前三模块划分可以让每个任务独立实现、独立测试，并且各自只暴露下一环节所需的最小 DTO。