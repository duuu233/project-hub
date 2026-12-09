# qianrong 资产管理对接接口；菜单调整后的模块核对

2026-11-13 ssh（用户明确切到 dev）：检查菜单调整后此前新增的三个模块，再把资产管理从静态页面改为对接接口。

## 菜单调整核对

- 同事 349f118（kimi 自动同步，2026-11-12）用 `scripts/add-qianrong-routes.mjs` 重组侧栏：认证管理从「供应链金融运营」挪到「数字监管」，额度账本挪到新一级目录「额度与账本」（`quota-ledger`），资产管理仍在数字监管。脚本对这三个菜单「照服务端现状声明、不改」，组件路径不变。
- dev 后端 getRouters（只读）确认：`/digital-supervision/asset`（Asset）、`/digital-supervision/certification`（组件仍为 supply-chain/certification/index）、`/quota-ledger/credit-ledger`（组件仍为 supply-chain/credit-ledger/index）。
- 结论：**文件不用挪**（组件路径没变，侧栏按路由名称归组）。同事对三个模块的改动只是格式化。
- 问题：认证管理列表「详情」与详情「返回」写死 `/supply-chain/certification…`，挪目录后实际是 `/digital-supervision/certification…`，点了找不到页面。已改为按路由名称跳转（`Certification/detail`、`Certification`），资产管理的跳转同样改用名称（`Asset/add`、`Asset/detail`、`Asset`）。额度账本无页面跳转。

## 资产接口（业务管理 / 资产管理）

| 用途 | 接口 | 说明 |
| --- | --- | --- |
| 列表 | GET /finance/asset/list | 查询：sourceSysNo 乾链资产流水号、financingOrgName 企业名称、assetBizNo 资产编号（模糊）、financingStatus；分页 pageNum / pageSize；带 menuPerm |
| 详情 | GET /finance/asset/detail/{id} | 含 candidateProducts、items（FinanceAssetDetail，有 totalAmount）、financing（financeId / loanNo / loanAmount / loanDate / productName） |
| 新增 | POST /finance/asset/add | 必填：sourceSysNo、assetFormTime、pushTime、assetType、industryProject、assetBizNo、coreOrgName、importServiceName、financingOrgName、candidateProductIds（多选）、currencyCode、items（skuCode / skuName / category / unit / quantity / unitPrice） |

字典与下拉（dev 只读核实）：

- 单据类型 = 字典 `asset_type`（货柜(质押)/货柜(监管)/提单/仓单/购销合同/应收账款确认书）〔2026-11-18 起后端改为字段 `assetBillType`、字典 `asset_bill_type`，见文末〕；资产编号标签：货柜→货柜号、提单→提单号、仓单→仓单号、购销合同→业务合同号，其余「资产编号」。
- 产业项目 `industry_project`（ldqx/lsrq/gtzq）；融资状态 `asset_financing_status`（7 值，列表 dict-tag，详情头卡配色）。
- 进口服务商、核心企业：`/system/org/selectList?type=0`（org_type 0 = 核心企业）；ID 是长整型，按字符串处理。
- 融资企业 + 可申请金融产品：`/credit/financeOrg/list?creditStatus=2`（已生效）逐页拉全，按 orgId 归并、产品去重。
- 币种：`/currency/selectList`；编码是自定义的（dev 只有 c001 人民币），人民币按名称认。
- 品类：没有合适的字典 / 接口（large_category 是家电），明细里改为文本输入。

## 页面改动

- `api/asset/index.js` 新增；`static-data.js` 改为 `model.js`（字段口径、下拉整理、列表参数、新增负载；静态数据删除）。
- 列表：去掉 `policyColumns: false / responseColumns: false`，`whenListColumnsReady` + `withMenuPerm`；列改接口字段，新增「融资状态」列；查询「购销合同号」改为「资产编号」（接口 assetBizNo 对所有单据类型模糊匹配）。
- 新增：资产形成时间、乾链推送时间改为可选的日期时间（接口必填；原静态页标为「源于乾链推送」只读）；申请金融产品改多选；名称随 ID 提交；日期按本项目口径传毫秒时间戳；外币时人民币价值按外币 × 汇率回填；成功后回列表。
- 详情：按 id 请求；新增「乾融资产流水号」；融资信息改为借据号 / 融资金融产品 / 放款金额 / 放款日期。
- 测试：新增 `tests/asset-model.test.mjs`；`policy-columns.test.mjs` 增加「静态列表」名单（目前只有认证管理），标准列表仍为 27（HEAD 时因同事新增列表已对不上：28 个标准 / 26 个动态）。

## 自行决定（可改）

- 进口服务商与核心企业都从核心企业（org_type 0）里选；融资企业只取授信已生效（creditStatus 2）。
- 两个时间放开手填（手工新增没有乾链推送来源）。
- 品类改文本输入。
- 「购销合同号」查询改为通用「资产编号」。

## 验证

- dev 只读：getRouters、字典、企业 / 币种 / 授信下拉、资产列表（当前 0 条）。未调用新增接口，未写任何数据。
- 无 Node：构建与测试未运行；模板标签配对、括号配平、测试正则对源码 Python 核对通过；CodeGraph 本机未安装，未同步索引。

## 补充（同日）：可申请金融产品改用「授信通过的金融产品下拉」

- 用户指定：新增资产「申请金融产品」数据来源 `GET /credit/financeOrg/productOptions?orgId=`（该融资企业审批通过、已生效且在有效期内的金融产品，同一产品多条授信保留期限最晚的一条；productId 写入 candidateProductIds）。
- 改法：`api/credit/financeCredit.js` 新增 `financeCreditProductOptions(orgId)`；选融资企业时清空已选产品、按企业调该接口（带加载态，迟到的旧企业结果不覆盖）；选项名称为产品名，右侧灰字显示银行与授信期限；`financeOrgOptionsOf` 只负责企业列表（仍来自授信已生效列表），不再从授信行归并产品；`productOptionsOf` 整理下拉（ID 按字符串、同产品去重）。
- dev 只读：测试融资企业调用返回 `data: []`（该企业目前没有在有效期内的授信产品），页面提示「该企业暂无授信通过的金融产品」。
- 无 Node，测试未运行；`asset-model.test.mjs` 同步改期望并补接口断言。

## 补充（2026-11-18）：单据类型改读 assetBillType

- 起因：对接 H5 资产时重新拉 dev swagger（业务管理分组），资产列表行、详情、新增参数里的单据类型都已是 `assetBillType`（字典 `asset_bill_type`），旧的 `assetType` 不见了；新增参数把 `assetBillType` 列为必填。PC 仍读写 `assetType` 时，列表 / 详情单据类型为空、资产编号标签退回「资产编号」，新增大概率被后端校验拦下（未实测）。
- 用户：PC 也改成读 assetBillType（切到 dev 改）。
- 改法：资产列表列字段、详情单据类型与资产编号标签、新增表单字段 / 校验 / 提交负载全部改 `assetBillType`，三个页面字典改 `asset_bill_type`；`identifierLabel` 的编码表（container_pledge 等）不变。银行政策「底层资产」的 `assetType` / `asset_type` 是另一个字段，未动。
- 测试：asset-model.test.mjs 负载断言 assetBillType、不再带 assetType；接入位置测试加三个页面用 asset_bill_type、不出现 assetType。
- 待核对：`asset_bill_type` 字典的编码是否与旧 `asset_type` 一致（未登录读不到字典）；不一致时资产编号标签会退回「资产编号」，H5 的内置映射同样要改。
- 验证：无 Node，测试与构建未运行；新加的两条源码正则用 Python 对源码核对通过。

## 补充（2026-11-23）：新增校验提示写明是哪几项；人民币新增被后端要求外币价值

- 反馈：新增资产时提示「请先完善标红的必填项」，用户认为都填了，要求给明确提示。
- 改法：`model.js` 新增 `invalidFieldsText(invalidFields, { assetBillType })`，把 `validate()` 拒绝时的 invalidFields 转成具体文字——必填提示原样（请输入… / 请选择…），「需大于 0」补字段名，商品明细带行号（「商品明细第 2 行：单价需大于 0」），资产编号按单据类型称呼（提单号等）；最多列 3 项，多出写「等 N 项未完善」；拿不到字段时退回原句。`add.vue` 提示显示 5 秒。测试 `asset-model.test.mjs` 补用例。
- 同轮问答（未改代码）：选人民币后接口报 `请输入资产价值(外币)`（400）。前端按名称「人民币」/ 编码 CNY 认人民币，人民币时不传 assetValueFx、exchangeRate；dev 人民币编码是自定义 c001，Swagger 里 assetValueFx 非必填、汇率注明「外币币种必填」，推断后端只认 CNY、把 c001 当外币。建议后端按 c001 / 名称认人民币或把编码改为 CNY；前端兜底（传外币价值 = 人民币价值、汇率 1）会写入伪数据，未采用，待用户决定。币种接口需登录，未核到当前编码；后端源码不可见。
- 验证：无 Node，测试与构建未运行；`invalidFieldsText` 逻辑用 Python 等价实现核对 4 个用例输出一致。

## 补充（2026-12-04）：申请金融产品期限只到日期；资产编号不重复显示

- 用户反馈：① 新增资产选择「申请金融产品」时，下拉右侧授信期限带时分秒，只要年月日；② 资产列表、详情「资产基本信息」里资产编号重复，列表「资产业务编号」下面直接显示编号（如 12041148），不要「资产编号 12041148」。
- 原因：① `productOptionsOf` 原样拼接 startDate / endDate（后端给到时分秒）；② 列表单元格在编号前加单据类型标签，通用类型时标签就是「资产编号」；详情标签写成 `资产编号（${标签}）`，通用类型时成了「资产编号（资产编号）」。
- 改法（dev/cfbb9b7）：model 新增 `dateOnly`（字符串取年月日、10 / 13 位时间戳按本地日期），期限用它；列表该列只显示编号（去掉 identifierRender 插槽与样式，页面兜底标题改「资产业务编号」）；详情标签只用 `identifierLabel`（货柜号 / 提单号 / 仓单号 / 业务合同号 / 资产编号），与新增页一致。没有单独的编辑页，下拉只在新增页。
- 测试：`asset-model.test.mjs` 补期限与编号显示用例。无 Node，未运行。

## 补充（2026-12-09）：资产详情「可申请金融产品」；H5 融资状态颜色跟后台字典

- 用户：资产详情的「申请金融产品」改为「可申请金融产品」（PC 与 H5）；H5 资产列表第一行右侧的融资状态按后台样式颜色同步着色。
- PC（dev/056adf5）：只改资产详情 `detail.vue` 的标签。未动：资产列表列名、新增页表单项与校验文案仍叫「申请金融产品」；融资详情资产页签 `ASSET_BASE_FIELDS` 的「申请金融产品」（没有候选产品时取最近一次融资的产品，含义不完全相同）。`asset-model.test.mjs` 补一条源码断言。
- H5（master/2286938）：后台「样式」按字典 `asset_financing_status` 的回显样式 `listClass` 理解（PC 资产列表状态列的 dict-tag 就按它上色）。`DictionaryRepository.options` 带出 `listClass / cssClass`（与 `labels` 共用一次请求与缓存）；资产列表与详情解析时把状态对应的 `listClass` 记到 `AssetSummary.statusStyle`；`AssetPalette.toneOfStyle` 映射到 H5 状态色（primary 蓝 / success 绿 / warning 橙 / danger 红 / info、default 灰），认不出或字典取不到按原内置口径。`cssClass` 只解析不使用（H5 没法套 PC 的 CSS 类）。
- 待核：dev / test 字典 `asset_financing_status` 各值实际配的回显样式（未登录读不到）；没配样式的值在 H5 上保持原颜色。
- 验证：无 Node / Flutter，测试、analyze、build-web 均未运行；H5 build/web 未重建。

