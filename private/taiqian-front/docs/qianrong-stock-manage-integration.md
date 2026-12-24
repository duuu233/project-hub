# qianrong 库存管理对接接口（2026-12-21 ssh dev/2338c60）

用户：解质押台账分页列表对接；计划入库、计划出库、实际入库、实际出库、提货、出入库台账后端已写完，在 dev 接口文档「业务管理」分组里找对应接口联调。12-16 的静态页面（[qianrong-stock-manage-static.md](qianrong-stock-manage-static.md)）全部改为调接口，`static-data.js`、`static-list.js`、`form-rules.js` 已删。

## 接口对照（dev swagger「业务管理」分组，2026-12-21 只读拉取）

| 页面 | 接口 |
| --- | --- |
| 计划入库列表 / 新增 | GET `/stock/inPlan/list`（keyword、inboundType、warehouseId、assetId）；POST `/stock/inPlan/add`；GET `/stock/inPlan/detail/{id}`（新增实际入库时带出） |
| 实际入库列表 / 新增 / 详情 | GET `/stock/in/list`；POST `/stock/in/add`；GET `/stock/in/detail/{id}` |
| 计划出库列表 / 新增 | GET `/stock/outPlan/list`（keyword、outboundStatus、outboundType）；POST `/stock/outPlan/add`；GET `/stock/outPlan/detail/{id}` |
| 实际出库列表 / 新增 / 详情 | GET `/stock/out/list`；POST `/stock/out/add`；GET `/stock/out/detail/{id}`；GET `/stock/out/availableSku/{stockOutPlanId}` |
| H5提货列表 / 详情 | GET `/stock/pickup/list`（keyword、pickupStatus）；GET `/stock/pickup/detail/{id}`（`/stock/pickup/add`、`/available` 是 H5 用的，PC 未接） |
| 出入库台账 | GET `/stock/inoutLedger/list`（keyword、projectCode、orgId、assetId）；GET `/stock/inoutLedger/detail/list?ledgerId=`（批次 / 库位明细） |
| 解质押台账 | POST `/ledger/pledgeRelease/list`（body：financeOrgName、assetBizNo、keyword；menuPerm 放 query，同质押管理） |

封装在 `api/stock/index.js`；列表共用 `views/stock-manage/list.js`（`stockGridOptions` + `useStockList`），取值 / 明细 / 提交参数在 `model.js`（纯函数，测试直接引用）。

## 口径与取舍（接口是上限）

- **列表走列字段配置**：去掉 `policyColumns / responseColumns: false`，`whenListColumnsReady` + `withMenuPerm`，同其他已对接列表。新菜单（2595–2616）的列表占位还没配列字段时，strict 模式下页面只剩序号和操作列——需要在菜单管理给 7 个列表占位配列字段，字段编码见下表。
- **查询条件**：接口没有单号 / 企业名称 / 资产编号这类具体字段，统一改为「关键字」传 `keyword`（实际匹配哪些字段由后端决定，待联调确认）；保留接口支持的下拉：计划入库 / 实际入库按入库类型，计划出库按出库状态，实际出库按出库类型，H5 提货按提货状态，出入库台账按产业项目（字典 industry_project）。计划入库列表原来的「计划入库状态」筛选接口不支持，去掉。解质押台账两个输入框正好对应 financeOrgName、assetBizNo。
- **枚举**：入库类型 0 采购入库 / 1 移库入库；出库类型接口注释写「0采购，1移库」，按原型显示 0 正常出库 / 1 移库出库；计划入库 / 计划出库 / 提货状态 0 待（未）、1 已。没有后端字典，写在 model.js。
- **日期**：表单日期选择器 `value-format="x"`，计划入库日期、实际入库日期、实际出库日期按毫秒时间戳提交（本模块日期口径）；列表 / 详情的「XX日期」只显示年月日。
- **查看实际单**：计划单列表没有实际单 id，点击时按同一资产（assetId）查实际入库 / 出库列表，用 stockInPlanId / stockOutPlanId 对上再进详情；对不上提示未找到。
- **新增计划入库**：乾链资产流水号按 sourceSysNo 远程搜资产（手工资产没有乾链流水号时显示乾融资产流水号），选中后调资产详情带出项目、资产编号、企业、核心企业和明细；明细数量默认「资产数量 − 累计计划入库数量」并以此为上限；货主用 OrgSelect（核心企业 + 融资企业）；监管仓库取启用的监管仓（status=0），监管方随仓带出。必填：入库类型、计划入库日期、资产、货主。
- **新增实际入库**：计划入库单下拉按 keyword 远程搜，列表接口不能按入库状态查，前端只留 inboundStatus=0 的；DTO 只有计划单 id、实际入库日期、明细（assetDetailId + 数量）、附件，所以入库类型、货主、监管仓等随计划单只读带出，原型的批次号 / 库位补录接口不收，去掉。
- **新增计划出库**：H5 提货单按 pickupStatus=0 查；DTO 只有提货单 id、出库类型、附件；明细只读。提货单是否已生成过计划出库单接口不返回，由后端校验。
- **新增实际出库**：选 outboundStatus=0 的计划出库单，同时取计划详情和 availableSku：availableSku 只给计划出库明细 id，按它对回计划明细上的 assetDetailId；数量默认计划出库数量、上限为 SKU 入库可用数量；批次 / 库位只展示可出批次（系统按批次创建时间拆分）。原型的出库类型可选、出库人必填 DTO 不收，出库类型改为随计划单只读，出库人去掉。
- **出入库台账**：列表按 SKU 汇总，没有仓库 / 库位 / 批次，加「明细」弹窗调台账明细分页（批次、库位、已入库、入库可用、出库在途、已出库）。明细按钮没有单独权限。
- **原型有、接口没有而去掉的**：乾链推送时间（实际入库 / 出库新增与详情）、H5 提货列表与详情的关联计划出库单号、计划出库新增的货主与监管方、实际出库的出库人。
- 附件 fileInfoList 只传 fileName / fileSuffix / fileUrl（fileType / sourceType 接口没说明取值，不传）。

## 列字段编码（给列表占位配列字段用）

| 列表占位 | 字段 |
| --- | --- |
| 计划入库单列表 stock:planIn:list | orderNo、orgName、coreOrgName、projectName、assetBizNo、inboundType、ownerName、inboundOperator、warehouseName、regulatorOrgName、inboundStatus、plannedInDate |
| 实际入库单列表 stock:stockIn:list | orderNo、orgName、coreOrgName、projectName、stockInPlanOrderNo、assetBizNo、inboundType、ownerName、inboundOperator、warehouseName、regulatorOrgName、actualInDate |
| 计划出库单列表 stock:planOut:list | orderNo、orgName、coreOrgName、projectName、assetBizNo、stockPickupOrderNo、outboundType、warehouseName、outboundStatus、plannedOutDate |
| 实际出库单列表 stock:stockOut:list | orderNo、orgName、coreOrgName、projectName、stockOutPlanOrderNo、assetBizNo、outboundType、warehouseName、actualOutDate |
| H5提货申请列表 stock:h5Pickup:list | orderNo、orgName、projectName、assetBizNo、coreOrgName、warehouseName、plannedOutDate、createTime、pickupStatus |
| 出入库台账列表 stock:ledger:list | orgName、assetBizNo、projectName、skuCode、skuName、unit、assetTotalQuantity、stockQuantity、notStockQuantity、availableStockQuantity、transitOutQuantity、outQuantity |
| 解质押台账列表 stock:pledgeLedger:list | financeOrgName、assetBizNo、skuCode、skuName、unit、quantityAssetTotal、quantityPledge、quantityRelease、quantityDetention、quantityAvailableRelease |

## 待联调

- 无登录凭据，未调用任何业务接口，字段取值、keyword 匹配范围、权限（后端校验的权限字符是否就是前端拟定的 stock:*）都没核对。
- 7 个列表占位的列字段配置；出库类型 0 的叫法（正常出库 / 采购出库）。
- 新增实际入库的计划单下拉每次取 50 条再滤待入库，待入库单多时可能搜不全，需要的话请后端给列表加 inboundStatus 查询。

## 验证

`tests/stock-manage.test.mjs` 改写为 13 项（菜单声明、接口地址与方法、查询参数、枚举与日期、计划入库余量、实际出库 SKU 对回资产明细、明细校验、提交参数、详情取值、合计、列表走接口、新增 / 详情调接口、按钮权限都已声明），全过。借用 Node v22 全量 452 项 426 通过，26 项失败与改动前（446 项 420 通过）逐条相同，原静态数据的 5 条用例随文件删除。17 个 vue 文件模板标签配平、script 语法 `node --check` 通过，`git diff --check` 通过。无 node_modules，未构建、未在浏览器看页面。

## 2026-12-21 补充：dev 只读联调 + 列字段脚本（dev/07c0911）

用户给了 dev 登录凭据（只在当次命令的环境变量里用，未落盘）。只发查询请求，没调任何新增接口：

- 账号是 admin（全部权限），后端校验的权限字符无法从这个账号看出来。
- 6 个库存列表（计划 / 实际入库、计划 / 实际出库、提货、出入库台账）dev 上都是 0 条，详情、可出 SKU、台账明细没有数据可核；带不带 menuPerm 都是 200。
- 解质押台账 3 条：financeOrgName 返回空串、部分行 unit 为 null；按 financeOrgName / assetBizNo 筛选生效，**keyword 不生效**（随便传也返回全部，页面本来就没用它）。id 等长整型以字符串返回，页面都按字符串比较，不受影响。
- 资产详情返回 industryProject / assetBizNo / financingOrgName / coreOrgName / sourceSysNo 和 items（id、quantity、totalPlannedInQuantity 齐全）；资产列表 sourceSysNo 是模糊匹配；启用的监管仓 1 个。新增计划入库要用的数据都对得上。
- 7 个列表占位菜单都在（2598 / 2602 / 2605 / 2609 / 2612 / 2614 / 2616，isList=1），policyColumns 全部返回 0 个字段——现在打开页面只有序号和操作列。

列字段脚本 `scripts/add-qianrong-menu-columns.mjs` 加了 7 个库存列表（stock-plan-in、stock-in、stock-plan-out、stock-out、stock-pickup、stock-ledger、stock-pledge-ledger，共 169 个字段）：页面展示的列按页面顺序、标题配可见；页面要读的 id、assetId（计划单查实际单）、stockInPlanId / stockOutPlanId（对上计划单）配可见的辅助字段；其余按接口文档配不可见。测试 menu-columns-script 同步（声明 19 个列表、接口文档字段、模拟后端加库存菜单与解质押台账 POST 列表、新增「显示列与页面一致」用例），36/36 通过。

**口径（用户 2026-12-21 明确）：动态列字段由后端用脚本写入，前端不负责写，只维护映射关系（页面列的 field / 标题 + 上表与脚本里的字段声明）和页面代码。**

对 dev dry-run（`--only` 上面 7 个 key）：7 个菜单都找到，计划新增 169 个字段，无报警。**用户决定先不写**，没有执行 `--execute`。需要时：设置 QR_TOKEN 后执行
`node scripts/add-qianrong-menu-columns.mjs --execute --only stock-plan-in,stock-in,stock-plan-out,stock-out,stock-pickup,stock-ledger,stock-pledge-ledger`，或在菜单管理逐个配。

验证：全量 453 项 427 通过，26 项失败与改动前相同。

## 2026-12-21 补充：「为什么看不到」核对 + 权限标识改为后端定稿（dev/7cbdc25）

用户问 O03 新增的菜单和几个详情菜单为什么看不到、详情有没有开发；给了 dev admin 登录 token（只在当次命令环境变量里用，未落盘），只读核对：

- **dev 菜单都在**：目录 2595 + 21 个子菜单；admin 的 getRouters 返回「库存管理」及 7 个列表页，排在数字监管之后（库存管理与额度与账本 orderNum 都是 6）。dev 前端当天 15:48 重新部署，主包含 stock-manage 全部 14 个页面（已是接接口版）。
- **详情都开发了**：原型只有 3 个详情（入库详情、出库详情、H5提货详情），14 个页面与原型 14 屏一一对应；计划入库 / 计划出库 / 两个台账原型没有详情页（台账是「明细」弹窗）。详情是隐藏菜单，不进侧栏，只能从列表行的「详情」「查看实际单」进；dev 上 6 个库存列表都是 0 条，所以看不到入口。
- **test 环境没有**：test-qianrong 前端最后部署 12-17、主包里没有 stock-manage；test 分支（12-04）也没有库存代码；菜单脚本只在 dev 跑过。用户的 token 在 test 401，test 菜单没查到。
- **权限标识被后端改了**：dev 菜单上是 stock:inPlan:* / stock:in:* / stock:outPlan:* / stock:out:* / stock:pickup:* / stock:inoutLedger:list（解质押台账 stock:pledgeLedger:list 不变），页面 v-hasPermi 还是前端拟定的 stock:planIn / stockIn / planOut / stockOut / h5Pickup / ledger。admin 有 `*:*:*` 不受影响，其他角色即使勾了菜单也看不到新增 / 详情 / 查看实际单按钮；菜单脚本带 `--only 库存管理` 跑会把权限改回去。
- **列字段**：后端已给 6 个库存列表写了列字段（字段编码与页面一致；没配监管方 regulatorOrgName、计划出库的 stockPickupOrderNo、台账的 projectName，也没配 id 等辅助字段——实测列表接口不按配置裁字段，id 仍返回）；解质押台账仍 0 个字段，有 3 条数据但页面只显示序号列。
- 12-17 有人不加 `--only` 跑出了重复的「监管仓」（2620–2623），本次核对期间已被删除，dev 现只有「监管仓管理」2534。

用户确认在 dev 上改：5 个列表页 v-hasPermi、`scripts/add-qianrong-routes.mjs` 声明、`scripts/add-qianrong-menu-columns.mjs` 的 menuPerm 与其测试全部换成后端定稿（planIn→inPlan、stockIn→in、planOut→outPlan、stockOut→out、h5Pickup→pickup、ledger:list→inoutLedger:list）。对 dev dry-run `--only 库存管理`：22 个菜单都在，需要更新权限标识 0 个。上文「列字段编码」表里的列表占位权限按此对应。

验证：stock-manage + menu-columns-script 49/49；全量 454 项 428 通过，26 项失败与 HEAD 基线（git archive 到 .codex-tmp 跑）逐条相同。未构建、未看浏览器。

## 2026-12-24 补充：台账列固定（dev/3fe54ea）

- 需求（用户）：解质押台账前 4 列不需要固定，序号永远在左边第一个。
- 原因：页面给融资企业、资产编号、SKU编号、SKU名称写了 `fixed: 'left'`，序号没写；vxe 先排左固定列，序号被挤到后面。后端列字段只改标题和顺序，不带固定。
- 改动：去掉这 4 列的固定，序号改为固定在左侧；出入库台账有同样问题（企业、资产编号固定），序号一并固定，那两列仍固定。
- 验证：库存测试 14/14，全量 435/461，26 条既有失败数量不变；未构建、未看浏览器。
- 注意：用户以前保存过列设置的，可能仍按旧设置显示，需在列设置里点「重置」。
- 追加（用户）：出入库台账的融资企业、资产编号也取消固定，只留序号固定在最左；`596098a` 已推送。库存测试 14/14，全量 435/461，失败数不变；未构建、未看浏览器。
