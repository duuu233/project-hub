# qianrong 额度账本对接接口

2026-11-20 ssh dev/6de9a29（用户明确：先把 test 同步到 dev，再对接额度账本）。页面：`views/supply-chain/credit-ledger/`（路由 `/quota-ledger/credit-ledger`），原 2026-11-11 静态页面见 [新增模块静态页](qianrong-new-modules-static.md)。

## 同步 dev

- test 原有 6 个提交（fc6570b…60c062f）未进 dev；按同事惯例 `Merge branch 'test' into dev`，dev/a98015a。
- 冲突 3 处：index.html 与 dynamicTitle.js（dev 上同事已改为「泰乾数字金融管理系统」/「乾融 - 页面名」），按用户最新要求取 test 的「乾融系统」固定页签；listGrid.js 两边合并（dev 的 `columnRules` + test 的 `fitHeight`）。login.vue 的 `useDynamicTitle('登录')` 参数被忽略，页签仍为系统名。

## 接口（业务管理 / 额度总览，dev swagger 2026-11-20 只读）

| 用途 | 接口 | 参数 | 返回 |
| --- | --- | --- | --- |
| 额度总览统计 | GET /quota/count | 无 | quotaTotal 授信总额度；projectCountList：projectCode / projectName / bankNumber / bankQuotaTotal / financeTypeNumber / productNumber / assetValue / assetQuantity / assetUnit / quotaFrozen / quotaUsed / quotaAvailable |
| 资金维度视图 | GET /quota/queryFundDimView | projectCode（必填） | 银行列表：bankOrgId / bankName / bankQuota / assetValue / quotaFrozen / quotaUsed / quotaAvailable / startDate / endDate / usageRate(%) / productQuotaList（productName / productQuota / quotaFrozen / quotaUsed / quotaAvailable / assetValue） |
| 企业维度视图 | GET /quota/queryEnterpriseDimView | projectCode、financeOrgName（模糊）、financeOrgId、bankOrgId、pageNum、pageSize（默认 5） | 企业 + 银行卡片：financeOrgId / financeOrgName / bankOrgId / bankName / quotaTotal / quotaUsed / quotaFrozen / quotaAvailable / startDate / endDate / rows（第一页明细）/ total |
| 企业维度视图分页 | GET /quota/queryEnterpriseQuotaRecordPage | 同上 | 明细：financeSerialNo / financeProductName / financeMaterStatus（字典 mater_status）/ recordTime / quotaChangeType（字典 quota_change_type）/ quotaChangeAmount / quotaAvailableAfter |

所有金额单位为元。

## 页面改法

- `api/quota/index.js` 新增四个接口；`static-data.js` 改为 `model.js`（接口字段整理、元→万、日期兼容字符串 / 时间戳、分页响应兼容），静态数据删除。
- 顶部：进页调 count；胶囊 = 产业项目名-bankNumber家银行，默认选第一个；总授信 = quotaTotal（接口顶层，不随胶囊变）；6 张统计卡取所选项目；资产标的说明 = assetQuantity + assetUnit。失败时胶囊位置提示 + 重试。
- 资金维度：按所选项目调 queryFundDimView；银行卡片去掉「批复版本」标签（接口无此字段）；logo 取银行名首字；产品明细表头补「(万)」。
- 企业维度：按所选项目 + 企业名称（服务端模糊）调 queryEnterpriseDimView，pageNum 1 / pageSize 5 取每张卡片第一页明细；翻页、改每页条数按卡片调 queryEnterpriseQuotaRecordPage（financeOrgId + bankOrgId + projectCode）；默认展开第一张；明细加载失败卡片内错误条 + 重试。融资状态、额度动作类型按字典显示名称，时间 / 金额标签按状态名称（融资处理中 / 待放款 / 融资已取消 / 待还款 / 已结清）切换，其余显示「记录时间 / 调整额度」。
- 每次请求带序号，切项目或连续搜索时旧响应不覆盖新结果。
- 测试：新增 `tests/credit-ledger-model.test.mjs`。

## 自行决定（可改）

- 单位：额度类指标（总授信、统计卡、银行指标、产品明细、企业卡片额度）按原型以万展示（元 ÷ 10000，两位小数），原型里没写「(万)」的已用 / 可用 / 资产标的价值也统一补上；使用明细金额保持元（与原型示例 527,432.80 一致）。
- 用信率按卡片展示数值计算（冻结 + 已用）/ bankQuota，银行额度缺失才用接口 usageRate（按百分数 ÷ 100）。
- 分页接口 swagger 声明 `R<List>`（无 total），页面兼容 `rows / total`；只有数组时 total 沿用企业卡片的 total。
- 导出没有接口，按钮保留，点击提示「导出接口尚未提供」。

## 待确认

- 字典 `mater_status` 的名称是否与原型状态名一致（不一致时时间 / 金额标签退回「记录时间 / 调整额度」）；`quota_change_type` 字典值。
- usageRate 是百分数还是小数；企业维度 pageNum / pageSize 是否确实作用于明细而非企业列表。
- financeOrgId / bankOrgId 为 int64，request 未做大整数处理，超过 2^53 会失精（全局既有情况）。

## 验证

- 只读拉取 dev swagger（业务管理分组）核对接口与字段；本轮没有登录 Token，未调用接口、未看真实数据。
- 无 node：构建、测试、浏览器均未运行；模板标签配对、导入使用、括号配平用 Python 核对通过；信息隔离 grep 无命中。CodeGraph 本机未安装 / 无索引，未同步。

## 2026-11-25 总授信位置调整（dev/d061a1e）

- 用户指出：原型（F04 V0.1.1 头部 `ov-top`）中「额度总览」(BR-01) 与「总授信(万)：285,000.00」同在最上方一行，总授信是所有产业项目下各银行额度之和；页面原先把它放在项目胶囊行右端，看起来像所选项目的数据。
- 改法：总授信移入 `ListPageHeader` 标题右侧（紧挨标题、基线对齐，与原型 gap 16px 一致），胶囊行只留胶囊；数据仍取 count 顶层 quotaTotal，加载中 / 失败显示 `--`。
- `ListPageHeader` 新增可选插槽 `title-extra`：传入时标题与插槽包在 `.qr-page-header-title`（flex，可换行），不传时仍是原 h1，其他页面不受影响。
- 验证：无 Node，未构建、未在浏览器看效果；模板与样式改动人工核对，信息隔离 grep 无命中。

## 2026-12-09 维度 Tab 不再贴左（dev/666a833）

- 用户反馈：「资金维度视图 / 企业维度视图」Tab 贴到左侧，很难看。
- 原因：全局 `list-page.scss` 的 `.qr-list-page > .el-tabs` 把整个 el-tabs 画成一张白卡，表头没有内边距，「资金维度视图」贴在白卡左边框上；视图里本身又是一张张银行 / 企业卡片，边框和外框挤在一起。
- 改法（只改本页 scoped 样式，不动全局）：`.qr-list-page > .qr-ledger-tabs` 去边框、圆角、背景；`.el-tabs__header` 单独一条白卡（`--qr-border-card` 边框、`--qr-radius-card`、`--qr-surface`、`--qr-shadow-card`），左右内边距 20px（与上方统计卡片一致），下边距 `--qr-card-gap`；去掉 `.el-tabs__nav-wrap::after` 灰线；Tab 高 48px。
- 测试：`credit-ledger-model.test.mjs` 补样式断言。
- 验证：无 Node，测试、构建未运行，未在浏览器看效果；信息隔离 grep 无命中。

## 2026-12-11 企业卡片展开 / 收起各自独立（dev/b5917b8）

- 用户反馈：企业维度视图有两张企业卡片时，点一张的「展开 / 收起」，两张一起展开、一起收起。
- 原因：卡片的展开状态、明细分页都存在 `state[item.key]`，而 `enterpriseOf` 的 key 只由「融资企业 ID（或名称）@ 银行 ID（或名称）」组成。接口按企业 + 银行出卡片，同一企业在同一银行有两张卡片（如不同授信期限）时 key 相同：后一张覆盖前一张的状态，两张卡片读写同一个对象，展开 / 收起、翻页都会联动，v-for 的 `:key` 也重复。大整数 ID 已由 request 的 protectBigInts 保护，不是精度问题。
- 改法：key 改为「企业@银行@授信起始日@序号」，与资金维度 `bankOf` 的写法一致，同一次加载内必然唯一；每次加载仍按新列表重建状态（默认展开第一张），不依赖 key 跨次保留。`credit-ledger-model.test.mjs` 补「同企业同银行两张卡片 key 不同」断言。
- 遗留：明细翻页接口只带 financeOrgId + bankOrgId + projectCode，若同企业同银行确有两张卡片，后端无法区分是哪张，第 2 页起两张卡片的明细会相同；需后端确认卡片还有哪个区分字段（如授信 / 额度记录 ID），再补进翻页参数。
- 验证：无 Node，测试、构建未运行，未在浏览器看效果；本轮无凭据，未看真实接口数据确认两张卡片的 ID 组合。

## 2026-12-11 冻结释放显示「解冻金额」（dev/4c4d7d1）

- 用户要求：企业维度视图使用明细里，额度动作类型为「冻结释放」时，「放款金额」改为「解冻金额」。
- 背景：金额标签原来只按融资状态切换，而 financeMaterStatus 是该笔融资的当前状态；融资变成「待还款」后，它的冻结释放记录也显示「放款金额」，名不副实。
- 改法：`recordLabels(statusLabel, actionLabel)` 增加动作类型参数（按 quota_change_type 字典显示名称匹配「冻结释放」），只在按状态得出「放款金额」时改为「解冻金额」，返回新对象不改共享的 RECORD_LABELS；时间标签不变。EnterpriseView 金额标签传入 `actionLabel(row)`。
- 未改：融资已取消 + 冻结释放仍为「申请金额」（原型示例如此）；已结清 + 冻结释放仍为「还款本金」，冻结 / 已用等记录随状态的标签也未动。字典里「冻结释放」若名称不同（如多空格、别名）则不会命中。
- 测试：credit-ledger-model 补一条（待还款 + 冻结释放 → 解冻金额；已用 / 不传仍为放款金额；融资已取消 + 冻结释放仍为申请金额；模板传入动作类型）。
- 验证：借用服务器只读 Node v22 跑 credit-ledger-model 11/11 通过；未构建、未在浏览器看效果，无凭据未看真实字典值。
