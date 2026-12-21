# qianrong 库存管理（O03，静态页面）与 dev 菜单（2026-12-16 ssh dev/1032abd）

> 2026-12-21 dev/2338c60 起各页已改调接口、静态数据删除，见 [qianrong-stock-manage-integration.md](qianrong-stock-manage-integration.md)；下文「页面（静态数据）」一节只作历史。
> 2026-12-21 dev/7cbdc25：下表权限标识已按后端定稿改为 stock:inPlan / in / outPlan / out / pickup / inoutLedger（解质押台账不变），见 integration 文档末节。

用户：V0.91 漏了 `V68 乾融-O03-库存管理-原型.html`，按它在 dev 新增菜单（同日临时 token，只在 dev 有效，未写入文件）。现有系统没有库存管理，按「没有的就新增」+「接口未开发的页面先用静态数据，对接时再删」处理：新增页面 + 菜单。dev Swagger 没有出入库 / 台账接口。

## 原型页面 → 菜单

| 原型 | 页面 / 菜单 | 路径（routeName） | 权限 |
| --- | --- | --- | --- |
| O03-F07 计划入库列表 | 计划入库列表（列表占位「计划入库单列表」） | plan-in（Plan-in） | stock:planIn:list |
| O03-F09 新增计划入库 | 隐藏 | plan-in/add | stock:planIn:add |
| O03-F01 实际入库列表 | 实际入库列表（占位「实际入库单列表」） | stock-in | stock:stockIn:list |
| O03-F02 新增实际入库 / F03 入库详情 | 隐藏 | stock-in/add、stock-in/detail?id=实际入库单号 | stock:stockIn:add / detail |
| O03-F08 计划出库列表 / F10 新增计划出库 | 计划出库列表（占位「计划出库单列表」）+ 隐藏新增 | plan-out、plan-out/add | stock:planOut:list / add |
| O03-F04 实际出库列表 / F11 新增 / F05 详情 | 实际出库列表（占位「实际出库单列表」）+ 隐藏新增、详情 | stock-out、stock-out/add、stock-out/detail | stock:stockOut:list / add / detail |
| O03-F12 H5提货列表 / 详情 | H5提货列表（占位「H5提货申请列表」）+ 隐藏详情 | h5-pickup、h5-pickup/detail | stock:h5Pickup:list / detail |
| O03-F06 出入库台账 | 出入库台账（占位「出入库台账列表」） | stock-ledger | stock:ledger:list |
| O03-F13 解质押台账 | 解质押台账（占位「解质押台账列表」） | pledge-ledger | stock:pledgeLedger:list |

- 新顶级目录「库存管理」（path stock-manage，组件 `stock-manage/<页面>/index|add|detail`），按原型侧栏放在数字监管之后（自行决定，可在菜单管理拖动）；页面菜单名沿用原型侧栏文字，列表权限放在列表占位上（同资产管理、合同列表）。权限字符为前端拟定，后端定稿后同步改脚本与页面 `v-hasPermi`。
- dev 执行：`node scripts/add-qianrong-routes.mjs --only 库存管理 --execute`，新建 22 个（menuId 2595 目录 … 2616），菜单 273 → 295，额度与账本 6→7、配置与审计 7→8，校验通过、再跑 0 待建；改前备份 `scripts/.backup/menus-before-add-routes-20261216T070736Z.json`。
- 为什么加 `--only`：不加限制 dry-run 时脚本要新建「项目与批复 / 监管仓」4 个菜单。更正（同日核对）：dev 并不缺，服务端页面叫「监管仓管理」（menuId 2534，path supervision-warehouse，下有新增监管仓 2535、监管仓详情 2537、列表占位监管仓列表 2539 supervise:warehouse:list），脚本 ROUTE_TREES 声明的名称是「监管仓」（11-12 同事批量同步时写入），脚本按「同一上级同名」找菜单，名字对不上就当成缺失；不加 `--only` 执行会建出一套重复的「监管仓」。是否把声明改成「监管仓管理」待用户定。`--only` 只处理指定根目录的新建 / 移动 / 转换 / 改权 / 排序同步 / 字段提示与校验，不删 RETIRED_MENUS，根目录顺序照常。
- H5 菜单声明的根目录排序改为 9（PC 根目录变 8 个，测试要求 H5 排在后面）；dev 上「企业端H5」实际 orderNum 仍是 8（与配置与审计并列，隐藏不影响侧栏），下次跑 H5 脚本校验会提示 8≠9，需要时在菜单管理改成 9。
- 新菜单只有超管可见，其他角色要在角色管理勾选。

## 页面（静态数据，`views/stock-manage/static-data.js`）

- 列表 7 个：用标准 vxe 列表（`withListGridStyle` + `policyColumns / responseColumns: false`，同 11-11 静态模块），`static-list.js` 在前端筛选分页（每页 10，可选 10/20/50/100）。筛选与列按原型：计划入库 / 计划出库多一个状态筛选；已入库 / 已出库的计划单操作列「查看实际单」跳实际单详情，待入库 / 待出库显示 --；实际出入库列表无状态列（12-14 裁决）；H5 提货列表只读、带关联计划出库单号列；两个台账冻结前几列，按原型公式：未入库 = 总数 - 已入库，入库可用 = 已入库 - 已出库 - 出库在途；在押 = 质押 - 已解押，解押可用 = max(0, 已解押 - 已出库 - 出库在途)。
- 新增 4 个：计划入库（选乾链资产流水号带出项目 / 资产 / 企业 / 核心企业与明细，数量可改，货主必填，计划入库日期必填）；实际入库（选待入库的计划入库单号带出，数量可改、批次号 / 库位补录）；计划出库（选未出库且未生成计划的 H5 提货流水号，全部只读带出）；实际出库（选待出库的计划出库单号带出，出库类型 / 出库人必填，库位补录）。附件用 AttachmentUpload（pdf/jpg/jpeg/png/xlsx/doc/docx，20MB，10 个，会真实上传）。「确定」只校验并提示「校验通过（静态页面，接口对接后保存）」，不落数据。
- 详情 3 个：入库详情、出库详情（四区：乾链系统信息 / 基本信息 / 明细含按单位合计 / 附件）、H5 提货详情（三区）。
- 共用组件：`components/StockItemsTable.vue`（明细表，可切换数量 / 批次 / 库位可编辑，合计按计量单位分组）、`StockFiles.vue`；`form-rules.js` 明细校验。

## 对接接口时

删 `static-data.js` 里的行数据，列表改走接口 + `whenListColumnsReady` / `withMenuPerm` 并去掉两个 false；新增页提交改调接口；字典（入库 / 出库类型、状态）改取后端字典。

## 验证

`tests/stock-manage.test.mjs` 7 项（菜单声明、台账公式、静态数据关联一致、合计、分页、明细校验）通过；route-script / h5-menu-script 相关项通过（route-script 第 19 项为既有失败）；全量 391 项 368 通过，23 项失败与改动前相同。无 node_modules，未构建、未在浏览器看页面。
