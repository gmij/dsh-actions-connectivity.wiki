<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-actions-connectivity/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-Run-38129771299) · [版本记录](https://github.com/gmij/dsh-actions-connectivity/wiki/Issue-17-Detailed-History)

来源：[Issue #17](https://github.com/gmij/dsh-actions-connectivity/issues/17) · [DSH run 38129771299](https://github.com/gmij/dsh-actions-connectivity/actions/runs/38129771299)

[打开本轮交互原型](http://gmij.win/dsh-actions-connectivity/previews/issue-17/runs/38129771299/)

![桌面界面](http://gmij.win/dsh-actions-connectivity/previews/issue-17/runs/38129771299/desktop.png)

[查看手机界面图](http://gmij.win/dsh-actions-connectivity/previews/issue-17/runs/38129771299/mobile.png)

# 界面与交互设计


## MOD-01 · 供应商适配

## 前端与界面设计

本模块无页面职责，由 MOD-03 承担同步管理页展示。
本模块不包含前端。页面中的供应商名称与模式由 MOD-02 的 API-01 提供。

## MOD-02 · 同步与持久化

## 前端与界面设计

页面由 MOD-03 承担；本模块只提供接口。
本模块不包含前端。UI-01 对本模块接口的绑定见 delivery.bindings。

## MOD-03 · 运营同步界面

## 前端与界面设计

本模块承担运营同步页面。
### 路由与布局
- 路由 /sync；居中单列卡片，最大宽约 880px，紧凑间距；390px 下统计区两列。
- 区块顺序：标题与说明；供应商选择、模拟场景选择（混合非法记录、API 失败、空数据）与同步按钮；批次状态卡片（状态、成功、失败、页数、是否还有下页）；书目结果表格与分页；错误明细区。

### 状态
- loading：同步按钮禁用并显示「同步中…」，状态区显示加载文字。
- empty：书目为空时显示「暂无书目」，统计仍显示。
- error：显示 code 与 message，显示「重试」按钮，保留上一次书目并标注未更新。
- success：显示批次状态与计数，书目列表更新。

### 表单验证
- 未选择供应商时同步按钮禁用，并提示「请选择供应商」。

### 可访问性
- 所有控件有 label；状态文本区域 aria-live=polite；表格含表头；按钮焦点可见。

### 数据流
- 同步成功后以 API-02 返回的 batchId 作为 API-03、API-04、API-05 的路径参数。

### UI-01 · 供应商同步管理

路由：/sync

布局与组件：
整体居中单列，最大宽约 880px，内边距 20px，白色卡片、浅灰背景，紧凑行距。区块自上而下：1）标题「供应商同步」与说明；2）操作行：供应商下拉、模拟场景下拉（混合非法记录 / API 失败 / 空数据）、同步按钮；3）批次状态卡片：状态文字与 batchId，下方四格统计（成功、失败、页数、是否还有下页）；4）书目结果卡片：表格（externalId、书名、作者、语言）与分页按钮；5）错误明细卡片：按钮「查看错误明细」与折叠列表。手机 390px 时统计区两列，操作行换行，页面不横向溢出。

原型依据：本轮 delivery.prototype_html，发布后由可信流水线回填 Pages 链接与截图

#### 操作与数据流

- 页面加载→供应商下拉自动加载并默认选中 gutendex-sim
- 选择模拟场景→点击同步→按钮禁用并显示同步中→成功后显示批次状态与书目
- 同步失败（502）→显示错误与重试按钮→点击重试再次同步
- 批次运行中（409）→显示 batchId→点击查看状态刷新
- 点击查看错误明细→显示 rawIndex、错误码与说明
- 书目分页→切换页码加载 API-04 数据

#### 界面状态

- loading
- empty
- error
- success

#### API/任务契约映射

- API-01 GET /api/suppliers：页面加载填充下拉
- API-02 POST /api/sync：同步按钮
- API-03 GET /api/batches/{batchId}：查看状态与刷新
- API-04 GET /api/batches/{batchId}/books：书目表格与分页
- API-05 GET /api/batches/{batchId}/record-errors：错误明细

#### 界面验收

- 默认首屏可见供应商下拉、同步按钮、批次状态区、两条示例书目与查看错误明细入口
- 点击同步后 loading 状态按钮禁用；成功后显示 partial_failed、成功 2、失败 1、页数 2
- API-02 返回 502 时显示 UPSTREAM_UNAVAILABLE 与重试按钮，重试后可进入成功状态
- 书目为空时显示「暂无书目」，统计仍显示
- 390px 宽度下无横向滚动条

## MOD-04 · 验收与交付

## 前端与界面设计

页面由 MOD-03 承担；本模块只通过浏览器验证页面行为。
本模块不包含前端实现。集成验收通过浏览器操作 MOD-03 的页面。

[逐接口契约](Issue-17-Detailed-Run-38129771299-APIs) · [页面请求与响应映射](Issue-17-Detailed-Run-38129771299-Bindings)
