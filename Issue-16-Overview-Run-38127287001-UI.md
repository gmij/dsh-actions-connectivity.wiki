<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-Run-38127287001) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-16-Overview-History)

来源：[Issue #16](https://github.com/gmij/dsh-actions-connectivity/issues/16) · [DSH run 38127287001](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38127287001)

# 界面与交互设计


## MOD-01 · 同步服务

## 前端与界面设计

页面由 MOD-02 承担。
本模块无前端职责；前端通过 MOD-01 的 HTTP 契约访问。

## MOD-02 · 运营界面与交付

## 前端与界面设计

本模块承担 Web 运营页面。
页面由同源静态资源提供，路由 /sync。布局为居中紧凑单列，宽度约 720px。状态：loading 时禁用同步按钮并显示进度；empty 时提示无书目；error 时显示可读错误与重试按钮；success 时显示批次计数与书目列表。轮询 GET /api/batches/{batchId} 间隔 1 秒，终态停止。可访问性：按钮有文字标签，状态区使用 aria-live=polite，键盘可完成全部操作。

### UI-01 · 供应商同步

路由：/sync

布局与组件：
页面居中紧凑单列，宽度约 720px。顶部标题；中部供应商下拉框与同步按钮同一行；下方批次状态卡片展示 status、successCount、failedCount、hasMore；底部书目列表分页展示 externalId、title、authors，每页 20 条。

原型依据：本次拟定，尚未生成或确认原型。

#### 操作与数据流

- 打开页面自动加载供应商列表
- 选择供应商后点击同步
- 同步中观察状态并可等待终态
- 终态后翻页查看书目
- 错误时点击重试重新提交同步

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- GET /api/suppliers → [{supplierId,name,status}]
- POST /api/sync {supplierId} → 202 {batchId,status}；已有运行批次时 200 同一 batchId
- GET /api/batches/{batchId} → {batchId,supplierId,status,successCount,failedCount,hasMore,pagesApplied}
- GET /api/batches/{batchId}/books?page&pageSize → {items,total}

#### 界面验收

- 选择 gutendex-mock 点击同步后，状态区在终态显示 successCount=2、failedCount=1、status=partial_failed
- 书目列表显示 2 条合法书目
- POST 失败时显示错误文本与重试按钮，重试成功后进入批次状态
- 无供应商或无书目时显示空状态文案