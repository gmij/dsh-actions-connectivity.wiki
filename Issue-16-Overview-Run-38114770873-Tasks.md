<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38114770873) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38114770873](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38114770873)

# 任务输入输出与执行契约

## TASK-01 · 领域模型与约束定义

明确 Supplier、Book、SyncBatch、SyncItemResult 的边界、状态与唯一性约束，形成后续设计的统一语义基础。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| business_requirements | BusinessRequirementSet | Issue正文中的业务描述 | True | 必须包含供应商同步、分页、幂等更新、批次状态与成功/失败数量五项核心诉求；不包含实现代码或真实API依赖。 |
| tech_stack | TechStackDescriptor | Issue正文中的技术约束 | True | 必须为 .NET 8 / C# / PostgreSQL。 |
| scope_constraints | ScopeConstraintSet | Issue正文中的范围说明 | True | 必须确认不下载正文、不接真实API、不写实现代码。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| domain_model_spec | DomainModelSpec | TASK-02,TASK-03,TASK-04 | 提供后续适配层、编排层和存储层共享的统一业务概念与约束定义。 |
| uniqueness_rules | UniquenessRuleSet | TASK-04 | 明确 supplierId + externalId 的唯一性与幂等更新规则。 |

### 处理步骤

1. 解析业务需求，抽取 Supplier、Book、SyncBatch、SyncItemResult 的实体与状态。
2. 定义每个实体的职责边界、核心字段、可空性与业务不变量。
3. 确定唯一约束与幂等语义，尤其是 supplierId + externalId。
4. 产出供后续模块引用的统一领域模型说明。

### 验收条件

1. 能清晰说明 Supplier、Book、SyncBatch 的职责边界。
2. 能明确 supplierId + externalId 的唯一约束及其业务意义。
3. 能指出哪些字段属于待确认而非臆造。

### 测试场景

1. Given 需求包含多供应商同步；When 读取领域模型说明；Then 可找到与供应商、书目、批次对应的实体与约束。
2. Given 外部输入未定义删除语义；When 查看模型；Then 设计默认不包含删除流程。

### 异常、重试与幂等

- 场景：业务需求缺少关键字段定义，如书目最小字段集不明确；行为：在设计文档中标记为待确认，不擅自扩展字段集合；列出影响范围。；重试：不重试，因为这是需求澄清问题而非运行时错误。；幂等：重复生成设计结果时保持同一组假设，避免不同版本模型语义漂移。
- 场景：对删除语义、历史保留语义无明确要求；行为：默认不设计删除流程，仅支持覆盖式 upsert。；重试：不重试。；幂等：同一假设下输出保持一致。

设计决策：直接实现，无额外设计模式

## TASK-02 · 供应商适配层与统一页 DTO 设计

定义供应商原始响应到统一内部同步输入的转换边界，支持 Gutendex 与未来异构供应商。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| domain_model_spec | DomainModelSpec | TASK-01.domain_model_spec | True | 必须包含 Supplier 与 Book 的字段约束，作为映射目标。 |
| uniqueness_rules | UniquenessRuleSet | TASK-01.uniqueness_rules | True | 必须明确 supplierId + externalId 作为映射后的书目唯一键。 |
| supplier_protocol_assumptions | SupplierProtocolAssumptionSet | Issue正文中的供应商差异说明与当前假设 | True | 必须允许不同供应商在分页语义、字段命名和终止条件上不同。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| supplier_page_dto_spec | SupplierPageDtoSpec | TASK-03 | 定义同步编排层可消费的统一分页结果结构。 |
| supplier_adapter_contract | ISupplierAdapterContract | TASK-03 | 定义供应商实现如何产出统一页 DTO，而不泄漏原始协议细节。 |

### 处理步骤

1. 分析 Gutendex 作为首个供应商的协议差异，提炼统一分页抽象。
2. 定义统一页 DTO：页内容、下一页信息、来源供应商标识、原始元数据保留位。
3. 定义适配器接口及职责边界：协议解析、字段映射、分页终止信号归一化。
4. 说明未来新增供应商时只需新增适配器实现与少量配置，不改同步主流程。

### 验收条件

1. 能给出统一页 DTO 的概要字段及其用途。
2. 能说明 Gutendex 与未来供应商如何通过适配器接入。
3. 能解释为什么不直接在同步编排层解析原始协议。

### 测试场景

1. Given Gutendex 页响应；When 经过适配；Then 产出统一页 DTO，且同步层不依赖 Gutendex 原始字段名。
2. Given 未来供应商使用游标分页；When 设计检查；Then 统一 DTO 仍能表达继续分页所需信息。

### 异常、重试与幂等

- 场景：供应商分页协议无法提供页码而只能提供游标；行为：统一 DTO 以可选 cursor/hasNext 表达，不强制页码字段为必填。；重试：不属于运行时重试问题，属于协议建模问题；在设计阶段通过可选字段解决。；幂等：同一协议映射规则对同一原始页输出相同统一 DTO。
- 场景：供应商字段缺失或命名不一致；行为：在适配器内做显式字段映射，缺失字段按可空字段或默认值处理；必要时标记该条失败。；重试：对映射失败条目不自动重试映射，除非原始数据重新拉取。；幂等：重复适配同一原始页不得改变输出结构。

设计决策：DEC-01

## TASK-03 · 同步编排、分页循环与批次状态设计

定义定时同步的主流程、分页推进、批次状态机以及成功/失败统计语义。

依赖：TASK-01、TASK-02

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| domain_model_spec | DomainModelSpec | TASK-01.domain_model_spec | True | 必须提供 SyncBatch、SyncItemResult 的状态与统计字段。 |
| supplier_page_dto_spec | SupplierPageDtoSpec | TASK-02.supplier_page_dto_spec | True | 必须提供分页终止条件和书目条目集合字段。 |
| supplier_adapter_contract | ISupplierAdapterContract | TASK-02.supplier_adapter_contract | True | 必须允许同步编排层通过统一接口拉取分页结果。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| sync_orchestration_spec | SyncOrchestrationSpec | TASK-04 | 定义批次状态推进、页级处理顺序、失败继续策略和统计规则。 |
| batch_state_machine | BatchStateMachineSpec | TASK-04 | 定义 Pending/Running/Succeeded/Failed/PartiallySucceeded 的状态转换语义。 |

### 处理步骤

1. 定义批次启动条件、Running 进入条件与结束条件。
2. 定义分页循环：拉取页、处理条目、判断下一页、更新统计。
3. 定义批次状态机：各状态的允许转移与终态条件。
4. 说明条目失败继续与页失败中断的边界。

### 验收条件

1. 能说明一次批次从 Pending 到终态的状态推进。
2. 能说明分页循环与统计字段如何更新。
3. 能明确页失败与条目失败的不同处理方式。

### 测试场景

1. Given 一个含两页数据的供应商；When 同步编排执行；Then 批次统计应反映两页及各条结果。
2. Given 第二页拉取失败；When 进入 failure_handling；Then 批次应进入失败相关终态并保留已处理统计。

### 异常、重试与幂等

- 场景：页级拉取失败；行为：该页可标记为批次失败候选；是否重试与上限留给详细设计，但概要默认允许重试同一页。；重试：暂定最多 3 次，若仍失败则终止本批次；该上限需在详细设计中可配置化细化。；幂等：同一页重放不应导致重复书目，依赖 TASK-04 的唯一约束。
- 场景：单条书目处理失败；行为：记录失败原因，继续处理后续条目，不阻断整页。；重试：默认不自动重试单条映射/持久化失败，除非失败原因属于临时性基础设施问题；该分类待详细设计明确。；幂等：重复处理同一失败条目时不应产生重复写入。

设计决策：DEC-02

## TASK-04 · 存储、唯一索引与幂等落库设计

定义 PostgreSQL 表结构、upsert 语义、事务边界与批次统计落库方式，保证重复同步不会产生重复书目。

依赖：TASK-01、TASK-03

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| domain_model_spec | DomainModelSpec | TASK-01.domain_model_spec | True | 必须包含 Book 与 SyncBatch 的字段、状态与统计定义。 |
| sync_orchestration_spec | SyncOrchestrationSpec | TASK-03.sync_orchestration_spec | True | 必须包含页级处理顺序与失败继续策略。 |
| batch_state_machine | BatchStateMachineSpec | TASK-03.batch_state_machine | True | 必须提供批次终态与状态转换语义，用于设计数据库状态字段。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| persistence_contract | PersistenceContract | 后续详细设计/实现任务 | 定义书目 upsert、批次状态更新、统计落库的接口与事务边界。 |
| index_and_constraint_spec | IndexAndConstraintSpec | 后续详细设计/实现任务 | 定义 supplierId + externalId 唯一索引及批次相关约束。 |

### 处理步骤

1. 设计 Book 表、SyncBatch 表及必要的唯一索引。
2. 定义 upsert 语义：按 supplierId + externalId 覆盖更新元数据。
3. 定义事务粒度：页级或条目级提交的推荐边界与原因。
4. 说明统计字段在批次记录中的累加方式与终态写入方式。

### 验收条件

1. 能明确书目唯一索引与 upsert 规则。
2. 能说明批次统计如何与持久化数据保持一致。
3. 能明确页/条目重复处理不会插入重复书目。

### 测试场景

1. Given 同一 supplierId + externalId 连续两次同步；When 运行落库设计；Then 仅保留一条书目记录且字段按最新数据覆盖。
2. Given 批次统计写入失败；When 重放同一批次完成操作；Then 状态应保持一致且不重复累计成功数。

### 异常、重试与幂等

- 场景：重复同步导致同一书目多次到达落库层；行为：通过唯一索引和 upsert 保证最终仅一条本地书目记录。；重试：重复请求可安全重放，不需要额外业务重试上限；基础设施异常可在编排层按页重试。；幂等：以 supplierId + externalId 作为幂等键，确保写入结果稳定。
- 场景：批次状态更新与书目写入部分成功；行为：在同一事务边界内优先保证统计与数据的一致性；若无法同事务完成，则需在详细设计中给出补偿或幂等回写规则。；重试：若事务失败则整页重试；若仅状态回写失败则按批次重放设计处理。；幂等：批次完成写入需可重入，避免多次完成覆盖异常。

设计决策：直接实现，无额外设计模式
