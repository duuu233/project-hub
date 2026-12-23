# 供金修改记录

## 2026-12-01｜Work｜启用私人留痕

供金以 `gongjin` 登记到 Work 环境。后续开发改动和验证结果记入本流水，具体约定见项目专用规则。本次接入未修改业务源码。

## 2026-12-01｜ssh｜接入 ssh

ssh 工作副本就绪：分支 master（8ee0bf5，与 GitHub 一致），专用规则与本流水已挂载到项目根目录。本次接入未修改业务源码。ssh 上没有项目文档（`AGENTS.md`、`AI_CONTEXT.md`、`docs/` 只在 work 本机）与 CodeGraph 索引。

## 2026-12-01｜ssh｜master｜第一批需求（一～八）

按产品八项需求改动，业务 `f4d339f` 已推送。逐项状态、接口约定与待办见 [需求清单](2026-12-01-需求清单.md)（后续改动按序号对号入座）。
- 已做：一-1 管理方列、二 注册资本(万)、三-1 上海银行营业收入 / 合作柜数提示、四-1 放款时间、五 价税合计金额改名、六 商品重量 / 数量合计、七 建行平台云贷普惠贷展示。
- 已做·待后端：一-2 导出、四-2 结清日期、四-3 操作类型、八 融资明细结清日期。
- 待修改：三-2、三-3 编辑时实控人 / 法人 / 地址变更提示（等接口）。
- 验证：无 node，未跑 type-check / build，未在浏览器核对；静态核对与 `git diff --check` 通过。

## 2026-12-01｜ssh｜master｜三-2、三-3 编辑时企业信息变更提示

经销商准入详情接口已返回 `orgInfoChanged`。编辑提交时为 true 则按银行弹框：上海银行「企业信息变更，请联系银行」，建设银行「预授信合同内容变更，请联系技术更改预授信状态后重新准入」；取消关闭、确认继续，不拦截。业务 `00d221c` 已推送，细节见 [需求清单](2026-12-01-需求清单.md) 三-2 / 三-3。
- 验证：无 node，未跑 type-check / build，未在浏览器核对；静态核对与 `git diff --check` 通过。

## 2026-12-01｜ssh｜master｜四、八按接口对齐

货柜列表接口给出参数：放款日期 `createStartTime` / `createEndTime`、结清 `settleStartTime` / `settleEndTime` 与前端一致未改；操作类型 `operationType` 改为接口数字 1–8（尾款付汇、报关、发票、海关放行、提货、移库申请、入库单、出库单），新增「提货」。融资明细结清日期入参改为 `settleStartTime` / `settleEndTime`（用户称「问题九」，即清单八）。业务 `5dbb04c` 已推送，细节见 [需求清单](2026-12-01-需求清单.md) 四、八。
- 待联调：两页结清日期的返回字段名（仍按 `settleDate`）、融资明细结清日期的时间格式（沿用本页 YYYY-MM-DD HH:mm:ss）。
- 验证：无 node，未跑 type-check / build，未在浏览器核对；静态核对与 `git diff --check` 通过。

## 2026-12-17｜ssh｜dev｜第二批：导出常显、上海银行金额万元、价税合计补漏、结清日期、预警项目名查询

用户要求在 dev 开发提交；本地 dev 由 master 建出，`pull --ff-only origin dev` 快进到 b410c39。五项分别对号入座到 [需求清单](2026-12-01-需求清单.md) 一-2、三-4、五、八、七，业务 `969aa64` 已推送。
- 一-2：导出 12-01 已写好，看不到是权限码 `access-manage:supervised-warehouse:download` 后台未配；去掉权限限制，未选列时 exportFields 传空。
- 三-4：上海银行 Arg3 / Arg4 及资产总额 / 营业收入 / 净资产按万元录入（6 位小数），提交换回元；三-1 的 500 万判断按万元。
- 五：补工作台资产审批发票表列名。七：搜索下拉值转回「建行平台云贷」。八：已结清取 txDate 年月日，其余 `--`。
- 验证：无 node，未跑 type-check / build，未在浏览器核对；静态核对与 `git diff --check` 通过。

## 2026-12-17｜ssh｜dev｜三-4 详情页同改万元

用户要求详情页也按万元展示，业务 `e2cb7fe` 已推送，细节见 [需求清单](2026-12-01-需求清单.md) 三-4。
- 验证：无 node，未跑 type-check / build，未在浏览器核对；静态核对与 `git diff --check` 通过。

## 2026-12-17｜ssh｜dev｜三-4 撤回，恢复按元

用户取消元改万元：经销商准入表单、提交换算与 PC / 移动端详情 4 个文件恢复为改动前内容（与 b410c39 一致），业务 `3850d2f` 已推送。一-2、五、七、八保留。移动端详情风控 Arg3 随之恢复旧版是否题标签（既有问题，未另改）。
- 验证：撤回后这 4 个文件与 b410c39 无差异；`git diff --check` 通过。无 node，未跑 type-check / build。

## 2026-12-17｜ssh｜dev｜监管仓准入列表地区取 provincialAreas

PC、移动端监管仓库准入列表「地区」改取 `provincialAreas`（原 PC 取 `registerAddress`，移动端 `registerAddress || provincialAreas`），贸易商、增信方列表不变。业务 `d23e76b` 已推送，记在 [需求清单](2026-12-01-需求清单.md) 一-1 下。
- 验证：无 node，未跑 type-check / build，未在浏览器核对；静态核对与 `git diff --check` 通过。

## 2026-12-17｜ssh｜dev｜货柜列表结清日期取 actualRepayDate

货柜状态标签含「结清」时「结清日期」列取 `actualRepayDate`（为空退回 `settleDate`），其他状态仍按 `settleDate`。业务 `ed8b496` 已推送，记在 [需求清单](2026-12-01-需求清单.md) 四-2 下。
- 验证：无 node，未跑 type-check / build，未在浏览器核对；静态核对与 `git diff --check` 通过。

## 2026-12-17｜ssh｜dev｜货柜列表结清判断改为 financeStatus = 15

用户明确 `financeStatus` 为 15 即已结清：结清日期列的结清判断改看行的 `financeStatus`，不再按货柜状态字典标签含「结清」。业务 `3d5c3ec` 已推送。
- 验证：无 node，未跑 type-check / build，未在浏览器核对；静态核对与 `git diff --check` 通过。

## 2026-12-21｜ssh｜dev｜库存管理四个列表货柜号固定在左、排第一列

用户要求在 dev 开发提交；本地 dev `pull --ff-only` 快进到 a87dd33（含 v2.5.7 合并）。计划入库、实际入库、计划出库、实际出库四个列表的列都由 `stock-manage/_shared/stockColumns.ts` 的 `buildPlanColumns` / `buildActualColumns` 给出，只有这四页在用：货柜号挪到序号后第一列并 `fixed: 'left'`。ProTable 的序号列本身固定在左，货柜号紧随其后。两张计划单列表原来固定的计划单号仍固定，排第二。业务 `d23b4e4` 已推送。
- 验证：无 node_modules，未跑 type-check / build，未在浏览器核对；静态核对与 `git diff --check` 通过。

## 2026-12-22｜ssh｜dev｜融资详情商品信息合计小数位与列一致

上海银行融资详情 - 资产信息 - 商品信息，合计的货物重量、数量会丢掉末尾的 0（`sumColumnText` 取整后又转回 Number）。改为直接用取整结果，小数位跟随该列数据的最大位数；该组件各银行融资详情共用，一起生效。业务 `da78629` 已推送，记在 [需求清单](2026-12-01-需求清单.md) 六下。
- 排查其他合计：融资详情 / 发起融资审批的集装箱货柜价值（含移动端）、商品货物金额、融资服务费、还款日历本金，列与合计都固定两位，已一致，未改。
- 验证：借用 Node 单独跑该函数 8 组样例符合预期；未跑 type-check / build，未在浏览器核对；`git diff --check` 通过。

## 2026-12-23｜ssh｜dev｜经销商准入列表注册资本去掉末尾 0

`dealerShared.ts` 的 `formatRegisteredCapitalWan` 原来固定 6 位小数，改为取 6 位后去掉末尾的 0（500.000000 → 500，123.456700 → 123.4567）。该函数只有这个列表在用，详情、表单不受影响。业务 `a7d720e` 已推送，记在 [需求清单](2026-12-01-需求清单.md) 二下。
- 验证：借用 Node 跑格式化样例 9 组符合预期；未跑 type-check / build，未在浏览器核对；`git diff --check` 通过。

## 2026-12-23｜ssh｜dev｜经销商新增 / 编辑注册资本支持小数

用户管理 - 经销商的 `DealerForm.vue`（新增、编辑共用）注册资本原来 `precision=0` 只能填整数。去掉 precision，失焦时四舍五入到 6 位；不用 `precision=6`，它会把 500 显示成 500.000000。提交万元转元保留到分，避免 1.1 × 10000 之类的浮点误差。业务 `3301a99` 已推送。
- 未改：经销商详情的注册资本仍固定显示 2 位小数；准入表单的注册资本只读，但提交时按整元取整（`dealerShared.ts` 的 `Math.round`），带角分的会被抹掉。
- 验证：借用 Node 跑 7 组样例和 100 万次随机往返换算，无误差；未跑 type-check / build，未在浏览器核对，未联调；`git diff --check` 通过。

## 2026-12-23｜ssh｜dev｜海关放行、入库单与融资时信息不一致提示

货柜管理列表融资类型为一级在途融（`S87`）时，两个页面提交前核对，不一致用提示语替换原确认弹框，点确定照常提交。多项不一致在同一个弹框逐条列出。逻辑在 `container-assets/financingConsistency.ts`。业务 `26b7d86` 已推送。
- 融资时信息：后端指定 `/inclusive/finance/AssetDetail`，冷库取 `inWarehouseInfo.inWarehouseName`，商品取 `goodsInfoList` 的 `goodsId` / `goodAmount` / `goodWeight`。
- 入参按用户说明：`id` 传货柜列表主键（资产 ID），`containerId` 传详情里的货柜号。融资详情页调同一接口传的是融资 ID，资产 ID 是否支持待后端确认；不支持时每次都会提示未获取到融资时信息。
- 列表跳转这两个页面时带上 `bankType`、`financeType`；不带参数直接打开海关放行页且接口不返回融资类型时不会核对。
- 同一商品编码多行按合计比；数量净重只比两边都有的编码；没取到融资时信息时弹框说明无法核对，也不拦截。
- 移库入库单同样核对，冷库本就会变，会出现提示。
- 工作台海关放行审批已有同类提示，未改。
- 验证：借用 Node 跑比对与取数分支样例（接口为模拟数据）通过；未跑 type-check / build，未在浏览器核对，未联调；`git diff --check` 通过。
- 追加（用户更正接口，`c269ffe` 已推送）：融资时信息改取 `/asset/container/container/detail/{id}`，`id` 仍是资产 ID，不再需要货柜号；冷库取 `inWarehouseInfo.inWarehouseName`，商品取 `goodsDetails` 的 `goodsId` / `goodAmount` / `goodWeight`。上面关于 `AssetDetail` 的取数与入参说明作废。接口文档把 `inWarehouseInfo` 标为「现货入库信息」，一级在途融是否有值待联调确认。样例重跑通过。
