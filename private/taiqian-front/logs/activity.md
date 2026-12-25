# 泰乾超级实施记录

## 2026-12-25 ssh｜角色关联系统只取用户组返回的系统（dev）

- 需求（用户）：角色新增 / 编辑的关联系统，只显示选了用户组后 menuTreeList 返回的系统（示例只有「运营系统」systemId 0）。
- 原因：可选系统是「系统列表全部 + 用户组返回」合并的（10-29 口径）；且系统编号 0 被 validId 当无效丢弃，运营系统显示不出来，保存也会被拦。
- 改动（dev/fd4c76d，已推送）：新增 groupSystemSources / validSystemId / revokedSystemNames；角色表单与配置权限页同口径；未选组、无系统时给提示；原有但不在组内的系统保存前确认移除，详情页仍显示。README 同步。
- 验证：角色测试 21/21；全量 437/463，26 条失败与改动前相同；未构建、未看浏览器、未联调。

## 2026-12-24 ssh｜解质押台账取消前 4 列固定，序号固定最左（dev/3fe54ea）

- 需求（用户）：解质押台账前 4 列不需要固定，序号永远在左边第一个。
- 原因：页面给融资企业、资产编号、SKU编号、SKU名称写了 `fixed: 'left'`，序号没写；vxe 先排左固定列，序号被挤到后面。后端列字段只改标题和顺序，不带固定。
- 改动：去掉这 4 列的固定，序号改为固定在左侧；出入库台账有同样问题（企业、资产编号固定），序号一并固定，那两列仍固定。
- 验证：库存测试 14/14，全量 435/461，26 条既有失败数量不变；未构建、未看浏览器。
- 注意：用户以前保存过列设置的，可能仍按旧设置显示，需在列设置里点「重置」。
- 追加（用户）：出入库台账的融资企业、资产编号也取消固定，只留序号固定在最左；`596098a` 已推送。库存测试 14/14，全量 435/461，失败数不变；未构建、未看浏览器。

## 2026-12-22 ssh｜企业用户企业类型支持多选（dev/a2b82ca）

用户：新增 / 编辑 / 详情的企业类型改多选，逗号拼接传递。dev 干净已最新（1847779）；dev swagger 只读核对 orgType 已是逗号分隔字符串。改共用表单 handleDetail.vue，新增 enterprise-types.js 与测试。全量 434/460，失败与改动前相同；未构建、未看浏览器、未联调。详见 docs/qianrong-enterprise-contract-audit.md 末节。

## 2026-12-22 ssh｜菜单 Web 端 / H5 端页签 + 资产币种与合计金额（dev/9aebe8b）

- 参照：正矿菜单管理列表标题旁的「Web 端 / 小程序」页签（按根菜单划分、带条数）。正矿的权限配置树本身没有页签，靠左侧关联系统区分；用户说的是「菜单权限 tree」，所以菜单管理和权限配置树两处都加了。
- 分端：`utils/menuClient.js`，顶级「企业端H5」（routeName H5 / path h5 / 名称）及下级归 H5 端，不写死 menuId；PC 的 H5 提货页仍属 Web 端。角色授权树只有名称可认，改了「企业端H5」的名称会认不出。
- 菜单管理：搜索时另取一次全量菜单判断归属；H5 端点「新增」默认上级为企业端H5；根级拖拽仍按两端合在一起编号，避免序号撞上。
- 权限树：同时含两端菜单才显示页签；全选 / 展开 / 搜索只作用当前页签，另一端勾选保留。
- 资产：合计变化或切换币种时自动填入，之后仍可手改（合计再变会覆盖）；人民币汇率固定 1、只读，payload 由不传改为传 1；切换币种清空外币汇率；详情人民币资产显示币种「人民币」、汇率 1。没有编辑页（接口也只有新增）。
- 追加 dev/1847779：资产列表、融资详情也改「币种」；列表标题会被后端列字段名称覆盖，用 columnRules.titles 固定。资产测试本机缺 dayjs 一直没真正跑，本次用临时替身补跑，9/9 通过。
- 验证：431/457，26 条失败与改动前相同（多为缺 vue / dayjs / fuse.js）；脚本语法检查通过；未构建、未在浏览器看。

## 2026-12-21 ssh｜库存管理「为什么看不到」核对 + 权限标识改为后端定稿（dev/7cbdc25）

- 核对（admin token 只读）：dev 菜单 22 个都在、getRouters 返回、前端已部署；3 个详情是隐藏页，只能从列表行进，dev 列表无数据所以看不到；test 环境没有库存管理。后端已把权限改成 stock:inPlan / in / outPlan / out / pickup / inoutLedger，并给 6 个库存列表写了列字段（解质押台账仍空）。
- 改动（用户确认在 dev）：5 个列表页 v-hasPermi、菜单脚本、列字段脚本与测试换成后端定稿；dry-run 0 改动。dev/7cbdc25 已推送。测试 49/49，全量失败与基线相同。详见 docs/qianrong-stock-manage-integration.md 末节。

## 2026-12-21 ssh｜库存管理 dev 只读联调 + 列字段脚本（dev）

用户给了 dev 登录凭据（只在当次命令环境变量里用，未落盘）。只读调用：6 个库存列表 dev 上都没有数据；解质押台账 3 条，keyword 不生效，按企业 / 资产编号筛选正常；资产详情、监管仓下拉的数据和新增页对得上；7 个列表占位的 policyColumns 都是空的，页面只会剩序号和操作列。把 7 个库存列表加进 add-qianrong-menu-columns.mjs（169 个字段）并补测试，dev/07c0911 提交，再 pull 已最新后 push。对 dev dry-run 通过；问用户是否写入，用户决定先不写，未执行。menu-columns-script 36/36，全量 427/453，26 项失败与改动前相同。详见 docs/qianrong-stock-manage-integration.md 末节。

## 2026-12-21 ssh｜库存管理对接接口（dev）

用户：解质押台账分页列表对接；计划入库、出库、实际入库、出库、提货、出入库台账后端已写完，在 dev 接口文档「业务管理」里找对应接口联调。dev 干净，pull 快进到 e551b2e。只读拉 dev swagger「业务管理」分组，7 个模块共 20 个接口（PC 用 18 个，提货新增 / 可提货查询是 H5 用的）与现有 14 个页面一一对上。新增 api/stock、list.js、model.js，7 个列表改调接口（列字段配置 + menuPerm，查询改 keyword + 接口支持的下拉），4 个新增页改为真实下拉与提交（日期时间戳），3 个详情按 id 取数，出入库台账加批次库位明细弹窗；删静态数据。dev/2338c60 提交，再 pull 已最新后 push。stock-manage 13/13；借用 Node v22 全量 426/452，26 项失败与改动前相同；未构建、未看浏览器、无凭据未调接口。7 个列表占位待配列字段。详见 docs/qianrong-stock-manage-integration.md。

## 2026-12-17 ssh｜S11 / C01 / C02 按接口对接（dev）

用户：产业配置（金融场景优化、H5配置参数、新增时关联核心企业）、项目制金融方案核心企业随产业项目带出、银行与政策场景组件金融场景下拉，dev 已有接口，按原型对接。dev 干净已最新（1032abd）。只读拉 dev swagger 核对：产业配置字段与上一轮拟定的不同（financeSceneList / groupsList / h5Url / is 前缀开关），场景项没有「是否泰乾做数字监管」只有监管方，问用户后按接口改监管方下拉；批复 options 带 financeSceneList。dev/7b88298 提交，再 pull 已最新后 push。借用 Node v22 全量 332/355，失败 23 项与改动前相同；未构建、未看浏览器、未调接口。详见 docs/qianrong-v091-prototype-updates.md 末节。

## 2026-12-16 ssh｜按 O03 原型新增库存管理静态页面 + dev 菜单（dev）

用户：V0.91 漏了 O03 库存管理原型，按它在 dev 新增菜单。Hub pull 到含新原型；dev 干净已最新（7919aeb）。系统没有库存管理、Swagger 无接口，按约定新增 14 个页面（静态数据）+ 菜单。dry-run 发现不加限制会顺带新建 dev 缺失的监管仓 4 个菜单，给脚本加 --only，只建库存管理 22 个（2595–2616），两个根目录顺延。dev/1032abd 提交，再 pull 已最新后 push。stock-manage 测试 7/7，全量 368/391（23 项既有失败不变）；未构建、未看浏览器。详见 docs/qianrong-stock-manage-static.md。

## 2026-12-16 ssh｜按 V0.91 原型升级四个后台模块 + dev 新增 H5 菜单（dev）

用户：按 V0.91 原型对比现有页面改，没有的页面新增，并调接口按原标准建菜单（临时 token，dev）；中途补充：无接口的页面先用静态数据，并确认菜单要建在 dev。dev 干净，pull 到 0af6b1e。差异：s04 法人手机号；C01 核心企业随产业项目带出；S11 核心企业 / 多场景 + 数字监管 / H5域名 / 关联用户组 / 三个开关；C02 部分还款是否恢复额度、金融场景下拉。四个模块都在现有页面上改，PC 无新页面、未建 PC 菜单。H5 菜单脚本声明「我的」下加 5 页并把资产详情权限对齐服务端，dev 新建 2590–2594。dev/7919aeb 提交，再 pull 已最新后 push。借用 Node v22 + fuse 桩全量 361/384，失败 23 项与改动前相同；新增测试全过。未构建、未看浏览器；S11 新字段与 C01 自动带出待后端。详见 docs/qianrong-v091-prototype-updates.md。

## 2026-12-11 ssh｜额度账本冻结释放金额标签改「解冻金额」（dev）

用户：根据文档，额度账本企业维度视图里额度动作类型为「冻结释放」时，「放款金额」改为「解冻金额」。dev 干净，pull 已最新（2d56283）。金额标签原只按融资状态（待还款 → 放款金额）。改 credit-ledger/model.js 的 recordLabels 增加动作类型参数，EnterpriseView 金额标签传入 actionLabel(row)，credit-ledger-model 测试补一条；dev/4c4d7d1 提交，再 pull 已最新后 push。借用服务器只读 Node v22 跑 credit-ledger-model 11/11 通过；未构建、未看浏览器，未看真实字典值。融资已取消 / 已结清下的冻结释放仍为申请金额 / 还款本金。详见 docs/qianrong-quota-ledger-integration.md 末节。

## 2026-12-11 ssh｜登录页过滤「H5系统」（dev）

用户：根据文档，qianrong 登录页过滤掉「H5系统」。dev 干净，pull 到 fd141c1（同事 test 合入 dev）。匿名 loginSystemList 在 test / dev 都含 H5系统（id 1，test 排第一被默认选中）。只改 Login/identity-model.js 的 normalizeSystems 按名称过滤，login-presentation 测试加一条；dev/2d56283 提交，再 pull 已最新后 push。借用 Node v22 + 临时 vue 桩跑 login-presentation、identity-display 10/10 通过，真实返回核过；未构建、未看浏览器。切换系统身份树未过滤。详见 docs/qianrong-web-login.md 末节。

## 2026-12-11 ssh｜额度账本企业卡片展开 / 收起各自独立（dev）

用户：额度账本企业维度视图下，两张企业卡片的展开 / 收起同步，应各自独立。dev 已最新（666a833）。原因是 `enterpriseOf` key 只有「企业@银行」，同企业同银行多张卡片 key 重复，`state[item.key]` 共用一份状态。只改 credit-ledger/model.js 的 key（加授信起始日与序号，同 bankOf），credit-ledger-model 测试补断言；dev/b5917b8 提交，再 pull 已最新后 push。无 Node，测试未运行、未看浏览器；无凭据，未看真实数据。翻页参数无法区分同企业同银行卡片，待后端确认。详见 docs/qianrong-quota-ledger-integration.md 末节。

## 2026-12-09 ssh｜额度账本资金 / 企业维度 Tab 不再贴左（dev）

用户：额度账本「资金维度视图 / 企业维度视图」Tab 贴到左侧很难看。dev 已最新。原因是全局 `.qr-list-page > .el-tabs` 把 el-tabs 画成白卡且表头无内边距。只改 credit-ledger/index.vue scoped 样式：el-tabs 透明无边框，表头单独白卡（左右 20px、去底部灰线、Tab 高 48px），credit-ledger-model 测试补断言。dev/666a833 提交，再 pull 已最新后 push。无 Node，测试未运行、未看浏览器。详见 docs/qianrong-quota-ledger-integration.md 末节。

## 2026-12-09 ssh｜资产详情「可申请金融产品」（dev）

用户：资产详情的「申请金融产品」改为「可申请金融产品」，H5 资产列表融资状态按后台样式着色。dev 已最新（84e5d9c）。只改 asset/detail.vue 标签，asset-model 测试补断言；dev/056adf5 提交，再 pull 已最新后 push。无 Node，测试未运行。H5 部分见 H5 日志；详见 docs/qianrong-asset-integration.md 末节。

## 2026-12-09 ssh｜资产融资状态部分解质押；「XX日期」只显示年月日（dev）

用户：qianrong 在 dev 上改——资产列表融资状态 partially_released 显示「部分解质押」；检查详情与列表页面（含 H5），label 是「XX日期」的不要时分秒，只有「XX时间」才显示时分秒。dev 干净，pull 到 5a99131（同事 kimi 12-07~08 融资相关提交）。新增 utils/dateLabel.js（mergePolicyColumns 按接口列名套用）与 utils/assetFinancingStatus.js；资产放款日期、融资还款 / 交易日期、预警日期、个人中心创建日期改为只到日，操作日志兜底列名改「操作时间」并按列名格式化；资产列表 / 详情、融资详情资产融资状态共用 partially_released 改名。README 与新测试 date-label.test.mjs。dev/84e5d9c 提交，再 pull 已最新后 push。无 Node，测试与构建未运行；字典、接口列名未核（无凭据）。详见 docs/qianrong-date-label-asset-status.md。

## 2026-12-04 ssh｜认证管理权限字符改为 system:orgAuth:*（dev）

用户：服务端认证列表权限字符改为 system:orgAuth:list、认证详情 system:orgAuth:detail。dev 已最新（cfbb9b7）。列表详情按钮 v-hasPermi、add-qianrong-routes.mjs 菜单声明与说明、route-script 测试同步改，list-button-perms 对照表加认证列表；menuPerm 运行时从菜单匹配，不用改。dev/c88b61e 已推送。无 Node，测试未运行。

## 2026-12-04 ssh｜认证管理对接接口；资产申请金融产品期限与资产编号显示（dev）

用户给了认证管理列表 / 详情接口文档地址（qianrong）。dev 干净、pull 已最新（52e49ac）。拉 dev swagger 系统管理分组核对：列表 GET /system/orgAuth/list（keyword、分页），详情 GET /system/orgAuth/detail/{id}。新增 api/system/orgAuth.js 与 certification/model.js，删 static-data；列表改走动态列 + withMenuPerm，详情按 id 请求；新增 certification-model 测试，policy-columns 标准列表 27 → 28。过程中用户追加资产两处：申请金融产品期限只到年月日（dateOnly）；列表只显示资产编号、详情标签不再「资产编号（资产编号）」。dev/cfbb9b7 提交，再 pull 已最新后 push。无 Node，未构建 / 未跑测试；未调用业务接口（无凭据）。详见 docs/qianrong-certification-integration.md、docs/qianrong-asset-integration.md 末节。

## 2026-12-03 ssh｜test 环境企业端H5菜单补权限标识与列表占位（dev）

用户要求在 test 后端（不是 dev）给「企业端H5」下所有菜单补 XX:XX:XX:H5 权限标识、每个 Tab 加列表占位，给了临时 token。dev 已最新（9b64539）。扩展 add-qianrong-h5-menus.mjs（perms、listEntry、PUT 只改 perms）与测试，17/17 通过；对 test dry-run 后 execute：新建 2586–2589、改 26 个 perms、失败 0，校验通过，对比改前只有这 26 条 perms 变化。资产原有 finance:asset:list / query 改成 :H5 版本，后端鉴权需同步。dev/52e49ac 已推送。详见 docs/qianrong-h5-menus.md 末节。

## 2026-11-25 ssh｜菜单管理新增企业端H5菜单树（dev）

用户给临时 token，要求按 H5 页面级在菜单管理单独维护 H5 树（4 个 Tab + 详情页），都在 dev，后端 dev-qianrong。tq-plus dev 已最新，H5 仓库 master 只读。学 add-qianrong-routes.mjs / route-script.test.mjs 写了 add-qianrong-h5-menus.mjs 与 h5-menu-script.test.mjs；dry-run 后 execute 新建 27 个（2552–2578），校验通过；后端不存 remark。dev/9b64539 已推送。详见 docs/qianrong-h5-menus.md。

## 2026-11-25 ssh｜额度账本总授信移到「额度总览」标题右侧（dev）

用户要求切 dev（本就在 dev，干净，pull 已最新 816dccb）。按 F04 原型头部（BR-01「额度总览」+ T05 总授信同行），总授信从胶囊行右端移到页标题右侧；ListPageHeader 加可选 title-extra 插槽（不传不变）。dev/d061a1e 提交，再 pull 已最新后 push。无 Node，未构建、未看浏览器效果。

## 2026-11-23 ssh｜资产新增：校验提示写明具体字段；人民币被要求外币价值（dev）

用户要求切 dev（本就在 dev，干净，pull 已最新 6de9a29）。问答：人民币新增报「请输入资产价值(外币)」——前端人民币不传外币价值，dev 人民币编码为 c001，推断后端只认 CNY，建议后端改，未改代码。随后用户反馈「请先完善标红的必填项」不明确：新增 invalidFieldsText，提示列出具体未完善项（明细带行号、需大于 0 补字段名、最多 3 项），add.vue 显示 5 秒；测试补用例。无 node，未跑测试 / 构建 / 浏览器，逻辑 Python 等价核对。停在 dev。

## 2026-11-20 ssh｜test 合并到 dev；额度账本对接接口（dev）

用户要求同步到 dev 后对接额度账本四个接口。test 干净，checkout dev 后 pull --ff-only 已到 53ef6d4；merge test 冲突 3 处（index.html / dynamicTitle.js 取「乾融系统」固定页签，listGrid.js 合并 columnRules + fitHeight），dev/a98015a 已 push。额度账本：新增 api/quota，static-data.js 改 model.js，统计 / 资金维度 / 企业维度 / 明细分页全部走接口，额度按万、明细按元，状态与动作类型按字典 mater_status / quota_change_type；新增 credit-ledger-model 测试。dev/6de9a29 已 push。无 Token 未调接口；无 node，未跑测试 / 构建 / 浏览器。停在 dev。

## 2026-11-20 ssh｜页签标题改为乾融系统、刷新不闪（test）

用户反馈刷新时页签有时显示「泰乾德邦数字金融管理系统」，要改成「乾融系统」且不闪。test 干净，同名 pull 已最新（25fc12b）。原因：静态 <title> 为旧名，路由守卫随后改为「链数融亁 - 页面名」，硬刷新时动态路由注册后才改，先旧名后跳变。index.html、三个 env 统一为「乾融系统」，dynamicTitle 不再拼页面名；新增 tab-title 测试。test/60c062f 已 push；未同步 dev。无 node，未跑测试 / 构建 / 浏览器。停在 test。

## 2026-11-19 ssh｜部分列表高度很小（test）

用户反馈部分列表很矮、问是否写死，口径为主流屏幕适配即可。test 干净，同名 pull 已最新（79954e4）。原因：c3cde54 的外框按祖先底边差计算，左右分栏页右栏被树拉伸，形成正反馈缩到 360；菜单管理写死 innerHeight − 280。改为只算底内边距、边框和表格后面的元素；菜单去掉写死高度；测试同步。test/25fc12b 已 push；未同步 dev。无 node，未跑测试 / 构建 / 浏览器。停在 test。

## 2026-11-19 ssh｜主内容区高度与实际顶栏不符，底部留白被裁（test）

用户反馈 c3cde54 后日志页底部仍贴屏幕。test 干净，同名 pull 已最新（c3cde54）。根因：AppMain 沿用若依 calc(100vh - 50/84px)，qianrong 顶栏 60 + 标签栏 48 = 108，.app-main 超出可视区 24px，被 .main-container overflow:hidden 裁掉。改为 60 / 108（fixed-header padding 同步）；新增 app-main-height 测试。test/79954e4 已 push；未同步 dev。无 node，未跑测试 / 构建 / 浏览器。停在 test。

## 2026-11-19 ssh｜日志页标签卡片底部贴边（test）

test 干净，同名 pull 已最新（ec7119f）。原因：首屏限高只扣了 .app-main 底部内边距，没扣 el-tabs.log-workspace 卡片在表格下方的空间。listGrid.js 加 bottomFrame / frameLevels，逐层扣掉外层容器在表格下方的部分（左右并排的容器只扣自身内边距和边框），并入 bottomGap；测试补用例。test/c3cde54 已 push；未同步 dev。无 node，未跑测试 / 构建 / 浏览器。停在 test。

## 2026-11-19 ssh｜列表超出首屏固定表头（test）

test 干净，同名 pull 已最新（fc6570b）。listGrid.js：withListGridStyle 加 fitHeight（默认开，页面自带 height / maxHeight 不接管），v-list-grid 按 .app-main 剩余高度写 gridOptions.maxHeight（最小 360），父容器尺寸变化与窗口缩放时重算；25 个列表绑定改为 { grid: gridRef, options: gridOptions }；新增 list-fit-height 测试。test/ec7119f 已 push；未同步 dev。无 node 未跑测试 / 构建 / 浏览器；vxe maxHeight 是否包含分页待浏览器确认。停在 test。

## 2026-11-19 ssh｜字典数据页已选条件清空即返回字典管理（dev → test）

用户要求切到 test：dev 干净，checkout test，同名 pull 已最新（13d3023）。data.vue handleSearch 在上下文就绪且字典名称（dictType）为空时，调用已有 handleClose（closeOpenPage → /config-audit/dict）；重置先恢复默认字典类型，不受影响；共享 TableSearch 未改。test/fc6570b 已 push；未同步 dev。无 node，未跑测试 / 构建 / 浏览器；信息隔离自查通过。停在 test。

## 2026-11-18 ssh｜资产管理单据类型改读 assetBillType（test → dev）

用户要求切到 dev 改：test 干净，切 dev 同名 pull 已最新（7d98187）。资产列表、详情、新增的单据类型字段改 assetBillType、字典改 asset_bill_type（后端 swagger 已改名，新增必填）；model.js 负载与 asset-model 测试同步。银行政策 assetType 未动。无 node 未跑测试 / 构建 / 浏览器，未联调；asset_bill_type 编码是否同旧字典待核对。停在 dev。

## 2026-11-12 ssh｜组织与权限空值统一显示「-」（test → dev）

test 干净，同名 pull 快进到 685fcd7（含合并提交）。新增 utils/emptyCell.js；listGrid 加 emptyCell 选项（只包无插槽数据列，动态列同样生效）；四个列表开启并改插槽列；DetailHeaderCard 加 emptyText、AreaCascader 加 placeholder、企业三个子组件加 emptyText；四个详情页只读 placeholder 用 ph()；越界弹窗与权限预览改「-」；新增 org-empty-cell 测试。test/d1a49dc push；dev 同名 pull 后 cherry-pick 为 d5960b3 push，回到 test。无 node 未跑测试 / 构建 / 浏览器；信息隔离自查通过。

## 2026-11-12 ssh｜操作日志详细改调详情接口（test → dev）

test 干净同名 pull 已最新（4847276）。operlog.js 加 getOperlog；operlog/index 详细弹窗按 operId 取详情（占位、loading、失败重试、防迟到）；log-payload 测试补用例。test/2987018 push；dev cherry-pick 为 af9f98f push，回到 test。无 node 未跑测试 / 构建 / 浏览器，未联调。

## 2026-11-12 ssh｜菜单列表加菜单类型、是否显示（test → dev）

test 干净同名 pull 已最新（b0e9531）。menu/index 加两列与 sys_show_hide 字典；新增 menu-list-columns 测试。test/4847276 push；dev 同名 pull 后 cherry-pick 为 dev/8268c1d push，回到 test。无 node 未跑测试 / 构建 / 浏览器。

## 2026-11-12 ssh｜账户管理去部门树、所属部门取 deptName（test → dev）

test 干净同名 pull 已最新（cd2fec5）。user/index 删左侧部门树与相关代码，部门列改 deptName；测试补一条。test/b0e9531 push；切 dev 同名 pull 后 cherry-pick 为 dev/8973d51 push，回到 test。无 node 未跑测试 / 构建 / 浏览器；信息隔离自查通过。

## 2026-11-12 ssh｜账户列表翻页参数、角色越界提醒（dev）

test 干净；按默认切 dev 同名 pull 已最新（1bb7c16）。user/index getList 追加分页器页码；核对 19 个 vxe 接口分页列表与 el-pagination / 本地切页页面无同类问题。dev Swagger 只读核对 notice 契约与 unreadNoticeCount；新增 RoleNoticeDialog、两个 API、越界标记列与查看越界按钮、测试。dev/95a30a5 提交后再次同名 pull 并 push；用户追问 test 后切 test 同名 pull，cherry-pick 为 test/cd2fec5（无冲突）并 push。无 node 未跑测试 / 构建 / 浏览器；信息隔离自查通过。

## 2026-11-12 ssh｜账户 / 企业表单按原型收字段，账户与角色列表去分配类功能（test → dev）

test 干净同名 pull 已最新（174b694）。user/index 删分配角色与不可达旧弹窗，authRole 页 / 路由 / API 删除；user 表单按 S06 收为 10 项（新建初始密码手机号后 6 位、类型变更确认）；企业表单按 S04 去 6 类字段、加法人信息区块；角色列表去三按钮，authUser / selectUser / RoleDataScopeDialog 及 5 个 API 删除。三个测试按有意改动改写。test/7d409c2 push；切 dev 同名 pull 后 `merge --no-ff test`（1bb7c16，无冲突）push，回到 test。无 node 未跑测试 / 构建 / 浏览器；信息隔离自查通过。

## 2026-11-11 ssh｜操作日志详细改版（test）

test 干净同名 pull 已最新（9bfa240）。operlog 详情改为摘要头 + 信息格 + 并排参数面板；新增 LogPayload.vue（字段 / JSON 切换、复制）；log-content.js 加 parseLogContent / logFieldRows 与大整数保精度；新增 log-payload 测试，README 同步。test/174b694 提交后再次同名 pull 并 push。无 node 未跑测试 / 构建，未浏览器核对；信息隔离自查通过。

## 2026-11-11 ssh｜分配用户页分页被遮挡、弹窗分页与按钮重叠（test）

test 干净同名 pull 已最新（244f3bc）。list-page.scss 把 ListTablePanel 分页容器与分页条改回文档流（压过全局 ruoyi 的限高 + 绝对定位）；authUser.vue 删除不生效的 scoped padding；新增 native-pagination-style 测试。test/9bfa240 提交后再次同名 pull 并 push。无 node 未跑测试 / 构建，未浏览器核对；信息隔离自查通过。

## 2026-11-11 ssh｜产业配置非必填、右上角显示当前系统、合同模板 docx 预览（test）

test 干净同名 pull 已最新（7f55b3b）。handleDetail 去掉 H5 / PC 必填并过滤空 PC 块；IdentitySwitcher 加系统标签、identityNeedsNames 缺系统名也补；新增 DocxViewer + /file-preview 路由，合同模板详情弹窗加宽内嵌预览；package.json 加 docx-preview@0.3.7。README 与测试同步。test/244f3bc 提交后再次同名 pull 并 push。无 node 未跑测试 / 构建；信息隔离自查通过。

## 2026-11-05 ssh｜多个字段拼成的列任一字段可见就显示

dev 干净同名 pull 已最新（c8e5279）。mergePolicyColumns 加多字段列规则（place / inPlaced / visibleFormatter），地区并入同一套。policy-columns 新增用例、README 同步。dev/8efe678 提交后再次同名 pull 并 push。无 node 未跑测试；信息隔离自查通过。

## 2026-11-04 ssh｜发新版后自动刷新、列表最小列宽与操作列固定右侧

dev 干净同名 pull 已最新（1fd9b8a）。新增 chunkReload.js 并在 main.js 安装；listGrid.styleColumns 数据列 minWidth 下限、操作列默认 fixed right。新增两份测试、README 同步。dev/c8e5279 提交后再次同名 pull 并 push。无 node 未跑测试；信息隔离自查通过。

## 2026-11-04 ssh｜列表省市区编码合成一列「地区」

dev 干净同名 pull（拉入同事 99fa8ba / 4110fbc / 683859d：角色权限面板、金融方案弹框，与本次无关）。mergePolicyColumns 合并三个编码为一列、areaText 显示名称；applyColumns 有编码才 loadAreaNames。README、policy-columns 测试同步（原「区域」标题断言改「地区」并注明）。dev/1fd9b8a 提交后再次同名 pull 并 push。无 node 未跑测试；信息隔离自查通过。

## 2026-11-04 ssh｜准入列表动态列按当前类型的列表权限查询

dev 干净同名 pull 已最新（3662e27）。withListGridStyle 加 menuPerm，applyPolicyColumns 指定了就直接查；AdmissionTable 传 meta.perms.list；开发环境打印 menuPerm 来源。README、policy-columns 测试同步。dev/a1959a1 提交后再次同名 pull 并 push。无 node 未跑测试（Python 核过正则）；信息隔离自查通过。

## 2026-11-04 ssh｜右上角公告信息改用独立权限

dev 干净同名 pull 已最新（02e32d8）。Navbar canViewNotice 改 system:notice:headertopright；README、policy-columns 测试同步。dev/3662e27 提交后再次同名 pull 并 push。无 node 未跑测试（Python 核过）；信息隔离自查通过。

## 2026-11-04 ssh｜账户管理走动态列、系统启停改调更新状态接口

dev 干净同名 pull 已最新（4aa6f70）。user/index 去掉两个关闭项、首次加载改 whenListColumnsReady；system.js 新增 changeSystemStatus，all-system 状态开关改调它。README、policy-columns、system-status-switch 测试同步。dev/02e32d8 提交后再次同名 pull 并 push。无 node 未跑测试（Python 核过断言）；信息隔离自查通过。changeStatus 请求方法按 POST，Swagger 未收录。

## 2026-11-04 ssh｜按钮权限按第二版菜单数据再核对

dev 干净同名 pull 已最新（b5fe1ce）。角色配置权限 configPerm、数据权限 permission（含配置权限页行级保存）、分配用户 user（含路由与页内三个按钮）、企业用户启停 org:status、币种修改 currency:edit；README、list-button-perms 测试同步。dev/4aa6f70 提交后再次同名 pull 并 push。无 node 未跑测试（Python 核过断言）；信息隔离自查通过。

## 2026-11-04 ssh｜401 页去掉返回上一页

dev 干净同名 pull 已最新（b498bf3）。401.vue 删除返回上一页按钮与 canGoBack / goBack，README、route-access 测试同步。dev/b5fe1ce 提交后再次同名 pull 并 push。无 node 未跑测试（Python 核过断言）；信息隔离自查通过。

## 2026-11-04 ssh｜角色列表按钮权限按新菜单数据更新

dev 干净同名 pull 已最新（e0f8b99）。对照用户补充后的菜单数据，角色列表详情 / 配置权限改 system:role:query（含路由），列字段配置及列字段编辑改 system:roleColumn:edit；账户 / 部门详情、用户组编辑页面原本已对上。README、list-button-perms 测试同步。dev/b498bf3 提交后再次同名 pull 并 push。无 node 未跑测试（Python 核过断言）；信息隔离自查通过。

## 2026-11-02 ssh｜配置权限「功能权限」接真实数据

dev 同名 pull 已最新。排查用户反馈「配置权限菜单没按角色 / 用户组展示」：功能权限标签一直是前端示例模型。按用户选的方案 1 改为与编辑页同口径（menuTreeList?userGroupsId=角色 userGroupId ∩ 启用菜单、roleSystems 回显、updateRole 保存），删除 permission-workspace-model.js，改两处测试。无 Node，测试 / 构建 / 浏览器均未运行。

## 2026-10-30 ssh｜角色表单用户组 id=0 视为有效

dev 干净同名 pull 已最新（ef20279）。角色表单 loadGroups 用 validId 滤掉了 id=0 的平台运营组；role-model 加 validGroupId，下拉 / 回显 / 菜单树 / 提示四处改用，测试补用例。dev/e8bea29 提交后再次同名 pull 并 push。无 node 未构建、未跑测试；信息隔离自查通过。

## 2026-10-30 ssh｜权限全景方案评审修订

dev 同名 pull 至 ef20279，只读核对角色数据权限、菜单/角色列字段、预览与用户组继承实现后，修订 Hub private 下 qianrong 权限全景方案（结论见其第 0 节）。未改业务代码。

## 2026-10-29 ssh｜打包失败（账户表单合并冲突）+ 账户类型平台大于企业

dev 干净同名 pull 由 d2a01cf 快进至 ea81b0f（同事 test 合并，45 文件）。定位打包失败为 ea81b0f 解坏 user/template/handleDetail.vue 模板，merge-file 重算修复；userProfile 加 assignableUserTypes，账户类型按登录账户过滤。dev/9613bb3 提交后再次同名 pull 并 push。无 node 未构建、未跑测试；信息隔离自查通过。

## 2026-10-29 ssh｜账户管理列表用户类型列

dev 干净同名 pull 已最新。user/index.vue 加用户类型列（userTypeLabel 映射，映射不到显示原值），列显隐追加 key 7。无 node 未构建、未联调；信息隔离自查通过。

## 2026-10-29 ssh｜配置权限列级输入框无限变宽

dev 干净同名 pull 已最新。定位到 RoleColumnPanel 的 grid 没有列模板、grid 子项没有 min-width:0，el-table 与 TableSearch 按宽度调整的内容撑宽列；改为 minmax(0,1fr)。公共组件、全局样式未改，只给出建议。无 node / 浏览器，未构建、未复现；信息隔离自查通过。

## 2026-10-29 ssh｜角色新增/编辑用户组下拉

dev 干净同名 pull 由 2c9ea2e 快进至 0b12e0f（同事版本对比等 22 文件）。api 加 getUserGroupsListByOrgId；role handleDetail.vue 所属企业后加用户组下拉（必选、按企业加载、换企业清空），menuTreeList 改传 userGroupsId，换组重建菜单树并保留范围内勾选，草稿多记 userGroupId。无 node 未构建、未联调；信息隔离自查通过。

## 2026-10-28 ssh｜账户用户密码 Base64

dev 干净同名 pull 快进至 66f66ab（同事合并 12 文件）。user/template/handleDetail.vue 加用户密码输入框，password 提交 Base64、回填解码、编辑留空不传，详情 readonly 保留眼睛。dev/5ad9753 提交后再次同名 pull 并 push。无 node 未构建、未联调；信息隔离自查通过。

## 2026-10-28 ssh｜企业用户银行信息

dev 干净同名 pull 已最新；正矿 feature-v1.8.5 同名 pull 已最新（只读参考 system/enterprise-users 银行信息）。新增 EnterpriseBankList 组件并接入新增/编辑/详情，bankList 提交四字段。dev/56e5aa6 提交后再次同名 pull 并 push。bankCode 待接口补。无 node 未构建、未联调；信息隔离自查通过。

## 2026-10-28 ssh｜企业成立日期、注册资本、所属用户组列

dev 干净同名 pull 快进（同事 7 文件）。EnterpriseBusinessFields 成立日期禁选未来并加校验、注册资本 precision 2；列表加所属用户组列取 userGroupNames 用「、」拼接。dev/4de0886 提交后再次同名 pull 并 push。无 node 未构建、未联调；信息隔离自查通过。

## 2026-10-28 ssh｜企业银行类型、日志分页、角色所属企业、账户类型

dev 干净先同名 pull 已最新。四项：监管仓库去银行类型；操作/登录日志改 vxe-grid 补分页与样式；角色所属企业进页加载 /system/org/list 下拉（修主键 id 被按 orgId 滤掉）；账号加账户类型 userType。dev/787dbff 提交后再次同名 pull 并 push。无 node 未构建、未联调；信息隔离自查通过。详见 docs/qianrong-four-fixes-2026-10-28.md。

## 2026-10-28 ssh｜负责模块日期统一传时间戳

dev 干净先同名 pull 已最新。按 git 重命名追踪把 13 模块映射到 config-audit/、organization/ 新路径后逐个核对提交体：企业成立日期选择器改 value-format x 并回填/提交转时间戳；菜单、用户整份回传的 Time/Date 字段提交前转；操作/登录/接口日志查询 beginTime/endTime 转时间戳。新增 utils/timestamp.js。dev/ffeb87b 提交后再次同名 pull 并 push。无 node 未构建、未联调；信息隔离自查通过。详见 docs/qianrong-date-timestamp.md。

## 2026-10-28 ssh｜默认开发分支改为 dev

用户明确今后默认在 dev 开发。tq-plus 当前即 dev、工作区干净，显式 pull --ff-only origin dev 由 987df92 快进至 1b930cd，无本地改动。规则已写入 AGENTS.md 与 Hub 项目上下文。

## 2026-10-26 work｜角色配置权限四Tab静态版

master/8b163cd干净先同名pull，原型与300路径Swagger核对后，按用户追加“先做静态页面”和行级去掉规则状态表交付。新增四Tab演示工作区，五档范围、字段三态/批量/脱敏、权限与合成数据预览、撤销查询确认、未保存离开及关闭重置；保留真实编辑/数据权限/字段入口，不改API。55项回归、21.20秒构建、CUA隔离浏览器及1280/600/390宽度检查通过，演示请求记录为空，索引最新。无真实权限写入或部署。默认提交master，push前再次显式同名pull；详见docs/history/2026-10-26-work-role-permission-workspace.md。

## 2026-10-23 work｜菜单表单跨页面重复请求修复

业务master/8b163cd已再次显式同名pull后push origin，真实远端一致且工作区干净，索引最新。

master/d08dab3干净同名pull后修复菜单表单缓存监听：限定活动路由、校验ID、捕获参数及丢弃过期响应，保留成功草稿和失败重试，保护离开后的保存清理。新增10组行为测试，全量50项通过；真实组件隔离浏览器验证跨四页面请求数不变及重试/草稿/缺ID/新增，两尺寸截图检查通过，无运行时异常或外部业务请求；生产构建15.84秒通过，保留既有告警。未真实菜单写入或部署。按默认规则提交，再次同名pull后push；详见docs/history/2026-10-23-work-menu-route-lifecycle.md。

## 2026-10-22 home｜菜单权限表按截图更正

业务master/d08dab3已提交11文件，再次显式同名pull成功后push，远端一致且工作区干净；从9975d7f实施，正矿feature-v1.8.5/f24127be只读。系统、组、角色恢复“权限名称 / 操作权限”两列表格，修正旧弹窗组件选取；补类型传递、停用反选、筛选交集与表单宽度保护。40项回归、27组隔离浏览器/13张四尺寸截图和3.69秒生产构建通过，未真实授权写入或部署。已按默认规则交付，具体实施见docs/history/2026-10-22-home-permission-table-alignment.md。

## 2026-10-21 home｜角色列字段与三类日志

两仓干净当前同名分支先pull成功，业务master/122cae1起步。恢复角色基础/六个字段接口，三类日志接正式路径、动态留存与分类清理，修正真实scopeList key/value和配置msg月数适配。12项契约、15项角色/17项日志隔离场景、768/1280/1920及生产构建通过；索引已同步。用户授权后查重新增第三方日志菜单2465，动态路由回读通过；其余真实业务写入未执行。第三方服务del_flag缺失、空可选菜单树及待真实联调详见docs/qianrong-role-logs.md。本轮明确直接提交推送，不沿用旧不push例外；master/f21cff3已提交21文件，再次显式同名pull后push成功，临时令牌已删除。

## 2026-10-20 work｜本地后端与新认证响应（仅本地）

两仓干净先同名pull成功；按用户最终口径先连局域网后端并适配新data.token/userType，不实施新增角色必填。业务master/c3bba2d提交5文件、干净，保留原本地两提交，共领先远端三提交，不push。00默认授权可空系统/用户组，待授权刷新类型及会话清理覆盖，登录1–3直达和4/5双入口保持。76项隔离、17浏览器及5.90秒构建通过，真实Vite代理读取本地Swagger/匿名系统列表成功，索引与差异/隔离完成；无真实账号认证授权或部署，需重启本地服务由用户验收。当前契约与边界见docs/history/2026-10-20-work-local-login-response.md。

## 2026-10-20 work｜登录直达与双切换入口修正

用户追加明确登录只走1–3、不需要独立身份过渡页，4/5在个人中心切换系统，顶部入口也保留。两仓先同名pull保留原本地提交，业务master/16013c9本地提交7文件并干净；删除过渡页/路由，授权失败仅原登录页提示并支持第3步重试，顶部与个人中心共用切换弹窗。59项隔离、12项本轮浏览器、10.67秒生产构建、索引/差异/隔离通过，未真实授权或部署。当前口径与验收见docs/qianrong-web-login.md及入口修正history；本轮仍不push，初版历史保留但不再作为交互要求。

## 2026-10-20 work｜Web登录与身份授权重构

业务master/1de3f62已本地提交18文件，工作区干净，仅领先origin/master一提交，不push；最终构建4.59秒、59项/15场景复跑及CodeGraph sync/status与隔离检查通过。

两仓干净先同名pull，业务master/4439466；按用户提供文档与实时Swagger编号1–5实施认证/默认授权分离、共用身份树及顶部切换、待授权刷新和资料/权限/动态路由清理。旧loginType、企业角色预查、TypeLogin及ProjectSelect/setCache退出；仅qianrong，不改SSO或共享包/另一应用。59项隔离、15项真实浏览器场景及生产构建通过，未真实认证/授权/部署，当前契约与未验收边界见docs/qianrong-web-login.md及同日history。用户本轮明确不push，业务和维护资料仅本地提交，不沿用旧轮默认推送。

## 2026-10-19 work｜企业用户组新契约修复

交付master/4c5f6f2，提交后再次显式同名pull并push，真实远端一致且干净；维护记录同步main。

核对后用户明确直接改代码，两仓重新先pull；只改qianrong企业3文件，用户组多选数组、新旧回填、零值与大ID保护、编辑未改省略/清空阻断及证件类型，原银行/附件/地区/管理员等业务保持。49项隔离、7项真实浏览器场景、1280/1920及生产构建通过，已有索引同步；不真实写入或部署。按当前master提交并再次同名pull后push，维护记录同步main。详情见docs/history/2026-10-19-work-enterprise-group-contract.md；首次仅核对是下方历史，未改银行CRUD的边界保留。

## 2026-10-19 work｜企业新增/编辑契约核对

两仓干净先同名pull，业务master/b3c1c73无修改。只读获取最新Swagger，确认新增/编辑路径和POST一致，但共用模型已为userGroupIds数组，当前表单、回填、白名单及序列化仍发送sysOrgGroups旧对象，能够解释用户“至少选择一个用户组”反馈；不将0直接断言为无效组。另记录bankList/证件类型新契约，详情响应仍泛型、不猜包裹层。先CodeGraph两次未命中目标后定向核对，未发真实业务请求、未构建或修改业务源码；更新当前契约与核对文档，修复尚未实施。

## 2026-10-16 work｜列字段列表样式续改

业务master/b3c1c73本地提交三文件，开始前两仓同名pull成功，原正矿改动保留。列字段页搜索/页头新增/工具栏/列显隐/行操作/分页复用公共规范，并修正公共窄屏搜索选择器优先级。构建、2Vue编译、实际菜单列表对照及隔离交互通过；真实关键词筛选未过滤的现象单独记为待核查，未真实字段写入或桌面多尺寸验收。延续本轮不push；详情见docs/history/2026-10-16-work-menu-columns-style.md。

## 2026-10-16 work｜菜单列字段独立页与路由注册

- 两仓按当前同名分支同步，原正矿文档原样保留；本轮用户明确不push。
- C页面菜单行列字段设置入口，独立页及七接口共享工作区，菜单切换/权限/类型和旧请求隔离；不改角色、其他模块或后台isList。
- 用户授权后查重创建隐藏路由，真实菜单102列表/详情和刷新直达验证成功；未新增系统/角色授权，未真实增删改列字段。
- 生产构建、4Vue编译、7最新Swagger契约、15隔离交互、CodeGraph及差异检查通过；详细限制和自测步骤见docs/history/2026-10-16-work-menu-columns.md。仅本地交付，不push/部署。

当次改动、来源、验证与边界按日期追加，具体口径以 docs 中当前文档为准。

## 2026-10-15 work｜V0.8接口页面本地交付

- **本地提交**：master/4abbea9，31文件；用户明确先自测不push，本轮未执行推送。原角色表单/PermissionTable/permission-tree原字节保留未提交；关联系统弹窗及勾选组件作为用户组支撑纳入。
- **实现**：菜单列字段7接口、系统menuIds及状态、用户组仅关联系统；对齐部门/字典/企业/账号/日志的已声明字段和交互，原型超出契约能力预留，S05排除。
- **验证**：最终生产构建、27 Vue编译、7新API/核心模型契约、关键隔离交互通过；密码明文展示先复现后修复并复验。1280无横溢出；1920设置未生效未记通过。未真实业务联调/上传/导出/登录或部署。
- **记录**：docs/qianrong-v08-contract-matrix.md、docs/history/2026-10-15-work-qianrong-v08-local.md和最新任务清单。3个原XML保持未提交；没有创建自动任务。

## 2026-10-15 work｜新原型对接调查与用户暂停

- **状态**：用户明确“先暂停任务”，立即停止业务开发；保存docs/qianrong-v08-integration-tasks.md供显式恢复，未安排自动唤醒。
- **同步/保留**：统筹main/7686944已先pull；业务master从9473440快进到a61445b。按本轮授权保护并恢复6个角色/用户组文件及3个XML，原字节核对一致；恢复两处冲突仅涉及远端空行/注释，原实现保留，专用stash已移除。业务原改动暂不提交。
- **核查**：用户登录飞书后初核12个现行原型；旧S02等链接已有替代，旧S11日志链接删除，不能误改当前S11产业配置。最新Swagger从216/150更新为268路径/213定义，菜单列字段7接口和isList已公开；用户明确权限迁移至系统管理，替代旧暂缓口径。
- **后续**：截图标为完成的菜单/系统/用户组/部门/字典对接，其它指定模块先前端，缺契约先预留。清单记录逐模块差异、接口映射、实施顺序、验证及原有文件边界。
- **验证边界**：本轮没有业务源码变更、构建、完整交互验收、真实业务请求/写入或部署；不以旧37场景结果充当本轮验证。当前仅提交维护清单及暂停现场，3个原有XML不纳入提交。

## 2026-10-14 work｜qianrong 现有合并冲突解决

- **交付**：master/9473440 已完成现有 merge，随后显式 pull --ff-only origin master、push origin master 成功；工作区干净，与远端一致，未切分支或设 upstream。
- **范围**：本地 8767573 仅新增锁文件；远端含 dh 79878c2/3904c7a 及同事 kimi 6c9cf15。190 个 dh 负责模块/公共支撑文件逐一保留，同事其它 163 路径变化（含153删除）保留，不恢复其清理内容。
- **冲突**：实际 AA 未合并项只有 pnpm-lock.yaml；20包与23依赖边一致，选择 dh 已推送的9.0格式。最后合并树与远端原树一致，双方历史保留，未安装依赖或迁移workspace。
- **验证**：生产构建9.14秒、1280px下37页面场景、日志详情与脱敏通过；运行错误及真实请求为0。已有构建提示与radio弃用提示保留，CodeGraph614文件最新，diff/冲突标记/信息隔离通过；未真实登录/菜单或权限联调/业务写入/部署。
- **记录**：docs/history/2026-10-14-work-qianrong-merge.md 保存完整现场及脚本校验边界；其它接口契约待确认继续保留。

## 2026-10-14 home｜qianrong静态模块与新接口续接

- **交付**：master/3904c7a已提交，再次显式pull同名master成功并push，业务工作区干净；仅qianrong25文件。
- **范围**：按用户恢复任务补13模块独立静态入口，复用现有列表/表单/权限树，新增接口日志与静态登录，资料内存保存；完成新版服务代理、systemList方法及8处直接地址修正。
- **验证**：最终构建4.19秒，37浏览器场景、日志交互与响应脱敏、资料取消/保存/刷新、登录校验/会话隔离、9请求契约及本地代理、4Vue编译通过；diff/隔离与CodeGraph最新。原radio弃用和全场景一条对象提示保留，未真实业务请求、登录/写入/上传联调或部署。
- **需求边界**：飞书原型本轮要求登录，沿用前13PRD记录，未重读原型/L2全文；权限迁移、角色DTO、旧辅助端点和接口日志后端继续待确认。详见docs/qianrong-static-modules.md和docs/history/2026-10-14-qianrong-static-modules.md。

## 2026-10-13 home｜根开发工具锁文件同步

- **交付**：master / 79878c2 已提交；再次pull同名master并push成功，工作区干净。
- **范围与授权**：用户明确合并提交已有本地改动，纳入原根pnpm锁文件并说明用途；不恢复暂停的qianrong接口调查，不改业务实现。
- **验证**：原锁文件SHA256保持，diff/隔离及CodeGraph通过；未应用构建、真实接口或部署。详情见docs/history/2026-10-13-home-root-lockfile-sync.md。

## 2026-10-12 home｜qianrong 全局列表与详情设计规范

- **交付**：master / 7d3dd63，作者 dh，提交后再次 pull 同名分支成功并已 push；53 文件仅在 qianrong，原根 pnpm-lock.yaml 保留、不提交、SHA256 未变。正矿 feature-v1.8.5 / f152a424 只作参照，工作区干净。
- **范围**：读取正矿 DESIGN_SPEC 与 dh 变更，集中令牌和详情皮肤；34 表单接入顶部标签/容器栅格，7 个负责模块查看头卡/返回，用户组角色左右系统菜单卡与选择草稿，个人资料查看编辑取消、密码清空、头像入口及日志 JSON。公开 UI_DESIGN_SPEC 与接入例子直接放 qianrong。
- **验证**：构建 5.20 秒、44 Vue 编译、268 原业务函数比较、32 脚本一致通过；23 场景 + 容器降格 + 16 页回归 + 公开 demo 八种尺寸/交互通过，diff/信息隔离通过，CodeGraph 最新。全程无 POST 或真实业务请求，未真实保存/权限刷新/图片上传联调，原工具告警和隔离控制台消息如实记录。
- **边界**：菜单权限迁移等待后端，登录鉴权沿用，接口日志暂无独立页面/接口。详细对照 docs/qianrong-design-standard.md，验收 docs/history/2026-10-12-qianrong-design-standard.md；未部署。

## 2026-10-11 home｜qianrong 负责模块与特殊列表

- **交付**：master / 97f1e31，作者 dh，提交后再次 pull 同名分支成功并已推送。根 pnpm-lock.yaml 保留、未提交，SHA256 未变；正矿仅参照 feature-v1.8.5 / f152a42，工作区干净。
- **范围**：负责的 13 个模块 PRD 阅读结论与当前实际口径已记录。现有模块补标题/右侧新增入口，菜单、日志及授权 Element 列表补轻量视觉外壳；部门启用 vxe 树、六个旧编辑表单和分配角色补固定底栏、个人中心补卡片布局。保留原生表格、权限与业务处理，公开示例说明同步更新。
- **验证**：最终构建 4.41 秒，25 个 Vue 文件编译、150 个原业务函数及 83 组按钮绑定比较通过；16 个隔离页面/组件和原 demo 回归、八种尺寸、diff 与信息隔离检查通过，CodeGraph 最新。全程无 POST 或真实业务请求，未真实账号/后端联调、未部署；现有构建及资料 radio 弃用告警如实保留。
- **暂缓**：菜单权限仍留用户组，等待后端后再迁移系统管理；登录鉴权沿用原方案。接口日志暂无独立页面和接口，未虚构接入。当前结论见 docs/qianrong-owned-modules.md；详细记录见 docs/history/2026-10-11-qianrong-owned-module-ui.md。

## 2026-10-11 home｜qianrong 本地测试接口代理

- **交付**：master / dbe5853，作者 dh，提交后再次 pull 同名分支成功并已推送。用户确认保留根 pnpm-lock.yaml，未纳入提交且内容未改。
- **范围**：仅 qianrong Vite 代理 target 指向 https://test-deppon.ftechain.com/api-deppon，移除原 /api-qianrong 请求前缀，保留查询参数；应用 README 补使用说明。
- **验证**：配置加载、五组路径及前缀边界检查通过；生产构建 4.33 秒通过，diff 与信息隔离检查通过，CodeGraph 最新。遵循用户补充要求只修改代码，未启动服务/代理，未请求真实接口或部署。
- 当前配置见 docs/qianrong-local-proxy.md，完整记录见 docs/history/2026-10-11-qianrong-local-proxy.md。

## 2026-10-11 home｜qianrong 列表、搜索和固定底栏

- **交付**：master / 7e1a00a，作者 dh，已推送；用户开启 SSH 密钥写权限后，再次 pull 同名分支成功，再次 push 成功，工作区干净。
- **范围**：41 个 Vue 文件中 42 处 vxe-grid 统一卡片、标题、操作对齐与大屏样式，升级既有 TableSearch 和 BottomFixedBtnsBox；保留原生表格实例与事件，轻量提取配置、标题和行操作，不再套表格引擎。只修改 apps/qianrong。
- **公开示例**：LIST_PAGE_DEMO.md、src/examples/ListPageDemo.vue 及独立 demo:list 入口直接放在 qianrong，供同事运行和复用，不进入正式菜单；维护规则及实施分析保持独立。
- **验证**：最终生产构建 5.64 秒；原有脚本及 576 组业务绑定比较通过；八种桌面尺寸、搜索重置、零值标签、日期、权限、更多操作、删除确认、分页、侧栏、全屏、列设置和底栏验证通过；示例无运行错误、控制台告警或真实接口请求。真实页面使用隔离请求挂载验收，没有真实账号联调或部署。
- **索引**：CodeGraph 最新，740 文件 / 9,500 节点 / 22,259 边；差异及信息隔离检查通过。完整来源、取舍与验证边界见 docs/history/2026-10-11-qianrong-list-style.md。


## 2026-10-12 work｜公司私人关联恢复

沿用 home 的 taiqian-front 与私人文档，补 work 根目录映射；master 从 8d2a8f0 快进至 7d3dd63。五项私人链接建立、再次预检与忽略验证通过，本机索引初始化后最新（745 文件）。未改业务源码、未构建或联调；完整关联记录见 docs/history/2026-10-12-work-association.md。


## 2026-10-13 work｜qianrong 新接口对照暂停

- **状态**：用户要求暂停代码开发，仅记录上下文并提交。业务 master / 7d3dd63 已 pull 成功且没有源码改动；未切换代理、未新增业务提交。
- **已知**：确认 dh 负责的 13 模块；新 Swagger JSON 读取 200 / 216 路径；105 包装对照中 86 路径/方法匹配、1 方法不符、18 未列出。八处导入/导出地址和代理需调整，角色 DTO 与菜单权限迁移仍需契约核对，接口日志仍无独立接口。
- **边界**：只有文档下载与捕获 request/XHR 的隔离检查，未真实业务请求、构建或部署；CodeGraph 当前最新。锁文件仅按授权暂存恢复，Git 换行转换已还原原字节，SHA256 一致，文件仍未跟踪且不提交，本轮 stash 已移除。
- **续接**：docs/qianrong-api-alignment.md 及 history/2026-10-13-qianrong-api-audit-paused.md 保存完整现场；下次按实际环境先 pull、刷新契约后实施，不在暂停期间自动恢复。

## 2026-10-26 ssh｜SSH 服务器私人关联

用户称「超级泰乾-qianrong」，核实 `/home/cc/dh/tq-plus` 即 front 仓库（master / 9975d7f，pull 已最新，origin 为用户 GitHub 的 tq-plus），复用 taiqian-front 与本私人目录。本机无 node，按 setup-links 规则手动建立五项软链接与本地忽略，check-ignore 全部命中、业务工作区干净；无 codegraph，索引未建。未改业务源码、未构建。用户再次明确：本项目和正矿一样走私人配置，文档更新只写本目录，不在业务仓库生成。详见 docs/workspace-association.md。

## 2026-10-26 ssh｜远端口径更正

用户确认本项目远端一直是 GitHub 上的 tq-plus 仓库，之前记录的「企业 Codeup 仓库」是写错的；已从 Hub Context、ssh 说明、关联文档与历史记录中去掉。

## 2026-10-26 ssh｜企业用户移除超级管理员信息

- **范围**：qianrong 企业用户新增/编辑/详情共用的 handleDetail.vue 删除「超级管理员信息」分组与手机号过滤函数，详情副标题同步；提交白名单保留 orgAdminName/orgAdminPhone，编辑原值原样回传、不清空。只改 1 个文件，不动 qianlian 与共享包。
- **验证**：本机无 Node/pnpm、无 codegraph，未构建、未浏览器验证、未真实请求；仅 diff 自查与信息隔离检查。说明见 docs/qianrong-enterprise-contract-audit.md。

## 2026-10-26 ssh｜角色配置权限改独立页面并去掉静态标识

- **同步**：master 536f662 快进至 c96f263（用户新增 permissions.vue 占位页）。
- **范围**：permissions.vue 承接原弹窗内容，dynamicRoutes 登记 `/system/role-permission/index/:roleId`，列表按钮改为跳转，删除 RolePermissionsDialog；四个面板与预览去掉静态/演示/示例标识，样例企业名去「示例」；测试移除弹窗、新增独立页面与无标识断言；README 改为配置页说明并保留未对接接口说明。数据仍为前端模型，保存不落库。
- **验证**：无 Node/codegraph，未构建、未跑 node --test、未浏览器验证；Python 核对新增断言正则命中。详见 docs/qianrong-role-logs.md。

## 2026-10-26 ssh｜角色配置权限页 UI 调整

permissions.vue 改用 DetailHeaderCard 头卡 + 白底区块卡包住四个标签（详情皮肤同令牌），修复迁成页面后没有白底的问题；脚本与面板不变。未构建、未浏览器验证。详见 docs/qianrong-role-logs.md。

## 2026-10-26 ssh｜系统中心页面不再因点列表调详情接口

新增 useOwnRouteLoad，系统中心 9 个页面（系统 / 部门 / 企业用户 / 角色 / 用户组 / 用户表单、菜单列字段、字典数据、配置权限）改为只在本页激活时按本页参数加载；新增 tests/own-route-load.test.mjs。未运行测试、未构建、未浏览器验证。详见 docs/qianrong-menu-route-lifecycle.md。

## 2026-10-26 ssh｜角色配置权限页行级/列级/预览改接现有接口

- **同步**：master 61b359c 已最新；Hub main 快进至 309dd1f。提交 master/3063971，再次 pull 后已 push。
- **改动**：抽出 RoleDataScopeForm、RoleColumnConfig 供列表弹窗与配置页共用；行级去掉选择列表/五档预设并去掉本企业；列级复用列字段配置；预览新增 preview-sources.js（组件路径→列表接口）与 preview-model.js，调接口带 previewRoleId 取最全 3 条；三标签用本页记录的 roleId；演示模型只留功能权限；README 与测试改写。
- **验证**：无 Node，未跑测试/构建/浏览器；previewRoleId 后端是否生效未核实。详见 docs/qianrong-role-permission-workspace.md。


## 2026-10-27 ssh｜菜单管理列字段设置只给名称含“列表”的页面菜单

column-model.js 新增 showColumnSettings（C 类型且 menuName 含“列表”），菜单管理行按钮改用它；新增 tests/menu-column-entry.test.mjs。跳转、权限、独立页与接口不变。无 Node，未跑测试/构建/浏览器。详见 docs/qianrong-menu-column-entry.md。

## 2026-10-27 ssh｜企业用户管理列表去掉用户组列、类型改按 org_type 字典

enterprise-users/index.vue：删“所属用户组”列及其渲染函数；“企业用户类型”dict-tag 改用 org_type。表单、接口不变。无 Node，未构建/浏览器验证。详见 docs/qianrong-enterprise-contract-audit.md。

## 2026-10-27 ssh｜切 dev 分支；登录页背景铺满

- **分支**：远端只有 master；master 7ef890f 同名 pull 已最新，本地 `checkout -b dev`，`pull origin dev` 报远端无此分支；按用户确认从 master 新建并推送 origin/dev。
- **改动**：GeneralLogin.vue 背景改 import 图片 + 绝对定位 img（object-fit cover），外层 min-height max(720px,100vh)，卡片/页脚 z-index 1。根因是后一 style 块 height:auto 覆盖 100vh。
- **验证**：无 Node，未构建/浏览器。详见 docs/qianrong-web-login.md 末节。

## 2026-10-29 ssh｜用户组两处阻断放行

- **需求**：用户组新增/编辑页面不再被「用户组详情未返回菜单授权，已停止保存」和「系统授权菜单暂不可读取，已停止配置」卡住。
- **改动**：group-menu-model.js 中 groupGrants 缺字段时返回 null；systemPermissionScope 把读不到的编号拆成 hiddenIds，不再抛错。handleDetail.vue 在缺授权时跳过一致性核对、默认勾选并显示 warning；hiddenMenuIds 保存时原样追加，并且不进撤权确认。group-menu-contract.test.mjs 断言同步更新。
- **验证**：无 Node，测试与构建未运行，未浏览器/联调；git diff --check 通过。详见 docs/qianrong-group-menu-inheritance.md 末节。

## 2026-10-29 ssh｜角色新增/编辑放行上级用户组菜单不可读

- **需求**：角色新增/编辑的同类阻断也放行。
- **改动**：handleDetail.vue 提交时去掉 unavailable 系统阻断，这类系统原 menuIds 原样提交、不算撤权；提示文案改为原样保留。
- **验证**：无 Node，未构建/浏览器/联调；git diff --check 通过。

## 2026-10-29 ssh｜角色管理关联系统全部可选

- **改动**：role handleDetail.vue 系统选项 disabled 固定 false；menuTreeList 外和停用的系统都可勾，上级读不到的系统为空树。
- **验证**：无 Node，未构建/浏览器/联调；git diff --check 通过。待确认后端是否接受只关联系统、menuIds 为空。

## 2026-10-29 ssh｜企业用户实控人身份证号格式校验

- **需求**：新增/编辑企业用户的实控人身份证号校验 18 位身份证格式。
- **改动**：EnterpriseBusinessFields.vue 给 actualControllerIdNumber 加 blur 校验与 maxlength 18；字段仍选填，留空不校验；模板 rules 兼容 field.rules。
- **验证**：无 Node，未构建/浏览器/联调；正则 python 样例核对、git diff --check、信息隔离自查通过。详见 docs/qianrong-enterprise-contract-audit.md 末节。dev/80cfcf6 已推送。

## 2026-10-29 ssh｜部门、用户、角色所属企业按账户类型

- **需求**：后端口径——部门、用户、角色必须有所属企业，非平台账户取默认登录企业可不选；角色必须选用户组；role/optionselect、GET /system/user/ 新增可选 orgId。
- **改动**：isPlatformUserType；auth/store 新增 loginOrgId；共用 org-options.js；部门、用户表单平台账户加必填所属企业并按企业取上级部门/归属部门/角色/岗位；角色表单非平台隐藏企业、按登录企业取用户组。
- **验证**：无 Node，未构建/测试/浏览器/联调；git diff --check、信息隔离自查通过。dev/4df38d0 已推送。详见 docs/qianrong-org-scope-forms.md。

## 2026-10-29 ssh｜用户组「关联系统与菜单授权不一致」放行

- **需求**：新增/编辑用户组不再被「关联系统与菜单授权不一致，已停止保存，请重新加载」拦住；有删除也没事。
- **改动**：group-menu-model.js 加 reconcileGrants，以关联系统列表为准；handleDetail.vue 去掉 throw，缺授权系统置空待勾选、多出的授权不保留，页顶 warning。
- **验证**：无 Node，测试已加未运行，未构建/浏览器/联调；git diff --check、信息隔离自查通过。

## 2026-10-29 ssh｜企业 id=0 视为有效（所属企业下拉不再过滤 0）

- **需求**：后端初始化的企业 ID=0 也是有效 ID，不要过滤，都放行；顺带确认所属企业下拉没有按 esignAuthStatus 过滤（确认没有）。
- **改动**：新增 validOrgId，企业主键判断全部改用；auth.js 登录企业正则放行 0；准入页两处真值判断改判空。其它主键不变。
- **验证**：无 Node，测试已加未运行，未构建/浏览器/联调；git diff --check、信息隔离自查通过。

## 2026-10-30 ssh｜菜单管理新增全放开 + 部门上级校验误报

- **需求**：1. 菜单管理有些菜单没有新增按钮，不用限制都放开；2. 部门编辑「上级部门」已有有效值仍显示「上级只能选择一级部门」。
- **改动**：菜单列表「新增」去掉按钮类型条件，表单上级树保留按钮；部门表单 load 改为部门树就绪后与 form 同刻赋值，nextTick 清校验。
- **验证**：无 Node，测试已加未运行，未构建/浏览器/联调；git diff --check、信息隔离自查通过。

## 2026-10-30 ssh｜角色 id=0 有效 + 修复 validId 未导入

- **问题**：配置权限页 `ReferenceError: validId is not defined`；角色列表删除（及停用/启用）无效。
- **原因**：d2a01cf 在角色列表与配置权限页把 validId 的导入换成 validOrgId，但仍调用 validId。
- **改动**：用户明确角色 id=0 有效，新增 validRoleId，8 处角色编号校验改用；测试加用例与漏导入守卫。dev 同名 pull 已最新，dev/2bfdd71 提交后再次 pull 并 push。
- **验证**：无 Node，测试未运行、未构建/浏览器/联调；git diff --check、信息隔离自查通过。

## 2026-10-30 ssh｜菜单表单「是否列表」放开按钮

- **需求**：菜单新增/编辑页「是否列表」不加限制，按钮类型也能切为是。
- **改动**：表单开关去掉按钮禁用，删除切类型强制 0 的 watch，回显/提交按原值；列表页 isListMenu 不再排除按钮。dev 同名 pull 带入同事 6 个提交（未涉及该表单），dev/09326e9 提交后再次 pull 并 push。
- **验证**：无 Node，测试已加未运行，未构建/浏览器；git diff --check、信息隔离自查通过。

## 2026-10-30 ssh｜列级列表选项按是否列表过滤

- **需求**：角色配置权限「数据权限·列级」的菜单下拉按是否列表过滤，只列「XX列表」占位（按钮），实际生效为其父级「XX管理」。
- **改动**：新增 roleListMenuOptions，RoleColumnConfig 改用并按父级 getMenu / 传给工作区；文案改为「列表」。dev 同名 pull 已最新，dev/b07b507 提交后再次 pull 并 push。
- **验证**：无 Node，测试已加未运行，未构建/浏览器/联调；git diff --check、信息隔离自查通过。菜单管理列字段设置入口口径待用户确认。

## 2026-10-30 ssh｜列字段设置入口按是否列表显示

- **问题**：准入列表下的「列表」（按钮占位）没有列字段设置按钮——旧规则只认名称含「列表」的 C 页面。
- **改动**：入口改为 isList=1 即显示；按钮类跳父级页面，其余跳自身；独立页不再只认 C；角色列级共用同一目标规则。dev 同名 pull 已最新，提交后再次 pull 并 push。
- **验证**：无 Node，测试已改未运行，未构建/浏览器；git diff --check、信息隔离自查通过。

## 2026-10-30 ssh｜列字段设置改回传自身 menuId

- **需求**：菜单管理点列字段设置传父级 menuId 是错的，改传自身；角色列级经确认一起改。
- **改动**：删除 columnTargetMenuId，openColumns 传 row.menuId；roleListMenuOptions 去掉 targetMenuId（自身或父级授权即可选，父级停用跳过），RoleColumnConfig 直接取选中菜单。dev 同名 pull 已最新，dev/253d116 提交后再次 pull 并 push。
- **验证**：无 Node，测试已改未运行，未构建/浏览器；git diff --check、信息隔离自查通过。

## 2026-10-30 ssh｜标准列表按接口返回字段渲染列

- **需求**：列表初始列配置下，接口返回了 key（值空也算）就展示，没返回的列视为权限隐藏不渲染；菜单管理这类特殊列表不需要。
- **改动**：新增 utils/responseColumns.js；withListGridStyle 的 data 访问器按返回字段重算 columns；listGrid 列重载后重设操作列宽；角色 orgName、准入 areaName 不再补进行数据改为 formatter；派生列 responseKey；部门树关闭；README 公开说明；新增测试。dev 同名 pull 已最新，dev/308a36f 提交后再次 pull 并 push。
- **验证**：无 Node，测试未运行，未构建/浏览器/联调；git diff --check、信息隔离自查通过。

## 2026-10-30 ssh｜角色编辑列字段放开字段名称

- **需求**：菜单和角色配置权限的编辑列字段弹框放开字段名称编辑。
- **改动**：菜单侧本就可编辑未改；角色 RoleColumnForm 字段名称改输入框，payload 去空格、必填、≤30 字。dev 同名 pull 已最新，dev/8d1b2e5 提交后再次 pull 并 push。
- **验证**：无 Node，测试已加未运行，未构建；git diff --check、信息隔离自查通过。

## 2026-11-03 ssh｜列表列设置：显隐、拖拽排序与本地持久化

- **需求**：列表用 vxe 官方列设置控制列显隐；列顺序支持手动拖拽并本地持久化，下次进入保持。
- **改动**：listGrid.js 统一加表头拖拽（整格、无图标、type 列不拖）与原生 customConfig.storage（显隐/顺序/固定/列宽）；存储 id 带登录用户编号（main.js 注入）；24 个标准列表加 id；README 新增「列设置与本地记忆」；新增 list-column-custom 测试。dev 同名 pull 带入 8e2431a，dev/1b09a7c 提交后再次 pull 并 push。
- **验证**：无 Node，测试已加未运行（正则 Python 核过），未构建 / 浏览器；git diff --check、信息隔离自查通过。

## 2026-11-03 ssh｜列表动态列字段、无权限页 401、公告信息权限

- **需求**：③ 404 返回按钮检查（已有），无路由权限应进 401；④ 列表列按 policyColumns 动态渲染（菜单 isList → 路由匹配 menuPerm → 先列后数据）；⑤ 公告信息按 system:notice:list 显示。
- **改动**：policyColumnsModel / policyColumns / routeAccess 新增，listGrid 列状态可替换，24 页首次加载等列就绪，permission store 存 meta.view，守卫加 401 判断，Navbar 公告按权限；README 两节；新增两份测试。dev 同名 pull 已最新，dev/5439e32 提交后再次 pull 并 push。
- **验证**：无 Node，测试已加未运行，未构建 / 浏览器 / 联调；git diff --check、信息隔离自查通过。

## 2026-11-03 ssh｜列表动态列：用户没看到 policyColumns 调用

- **问题**：进入列表页没有 policyColumns 请求；期望每次进入列表页先调它取列字段。
- **改动**：匹配失败是静默跳过的；补 B 类按钮、Layout 占位、perms 为空、路径前缀不同、按标题兜底，菜单列表失败不缓存，开发环境控制台输出原因与候选菜单。dev 同名 pull 已最新，dev/25efecc 提交后再次 pull 并 push。
- **验证**：无 Node，未运行测试 / 构建 / 浏览器；git diff --check、信息隔离自查通过。
- **追加（dev/d5b543b）**：用户明确 isList 菜单是占位、作用在上一级，权限标识为空才取上一级；已改并 push，未运行测试。

## 2026-11-03 ssh｜切换系统处显示当前系统与角色

- **需求**：改切换系统的显示，选了角色需要展示出来。
- **改动**：IdentitySwitcher 显示系统名 + 角色标签；sessionStorage 记当前身份（默认授权 / 切换身份写入，退出清除），缺名称按身份树补；README 新增一节；新增 identity-display 测试。dev 同名 pull 已最新，dev/3b01b30 提交后再次 pull 并 push。
- **验证**：无 Node，测试已加未运行，未构建 / 浏览器；git diff --check、信息隔离自查通过。
- **追加（dev/2e66dd1）**：用户明确无角色保持原样、有角色才显示角色；去掉系统名显示，无角色不再补名。已 push，未运行测试。
- **追加（dev/6cbf64b）**：登录不选角色时默认授权返回的默认角色（context.roleName 有值）也显示；identityDisplay 不再要求 roleId。已 push，未运行测试。

## 2026-11-03 ssh｜角色列字段弹框列表内改策略、列表起止日期拆列

- **需求**：① 角色列字段配置弹框去掉导入、删除、编辑（追加：详情也不要），策略 / 脱敏方式在列表里直接操作；② 列表起止日期的开始列拼了结束日期。
- **改动**：RoleColumnWorkspace 重写为列表内下拉保存，删 RoleColumnForm 与三个接口；融资方案、授信、银行政策快照起止日期拆两列；README 两处；测试 role-contract 改、date-range-columns 新增。dev 同名 pull 已最新，dev/e61d620 提交后再次 pull 并 push。
- **验证**：无 Node，测试 / 构建 / 浏览器未运行；git diff --check、信息隔离自查通过。

## 2026-11-03 ssh｜通知公告「公告内容」露 HTML 标签

- **需求**：通知公告列表「公告内容」显示带 HTML 标签的内容，兼容渲染。
- **改动**：该列是动态列新增的纯文本列；policyCell 加 htmlToText，HTML 值显示成文字；README 一处；policy-columns 测试补一例。dev 同名 pull 已最新，dev/e1d81b2 提交后再次 pull 并 push。
- **验证**：无 Node，测试未运行；git diff --check、信息隔离自查通过。

## 2026-11-03 ssh｜系统管理列表启用 / 停用开关

- **需求**：系统管理列表加启用禁用开关，二次确认，交互同账户管理账号状态；直接调编辑接口传 id 和当前状态。
- **改动**：all-system 状态列改 el-switch + $modal.confirm + editSystem({ id, status })，取消 / 失败切回；新增 system-status-switch 测试。dev 同名 pull 已最新，dev/2f37850 提交后再次 pull 并 push。
- **验证**：无 Node，测试未运行；git diff --check、信息隔离自查通过。

## 2026-11-03 ssh｜菜单管理改 vxe 树形、系统启停权限字符

- **需求**：⑥ 菜单管理树展开有延迟，用户确认改 vxe-table 树形、只支持同级拖拽；⑦ 系统管理启用禁用的权限字符为 system:system:status。
- **改动**：menu/index.vue 重写为 vxe-grid 树形（transform、虚拟滚动、同级拖拽先保存后换位），新增 menu-tree-model.js 与 menu-tree-grid 测试，两个计数测试调整；all-system 开关权限改 system:system:status；README 新增一节、改一处。dev 同名 pull 已最新，dev/004d44f 提交后再次 pull 并 push。
- **验证**：无 Node，测试 / 构建 / 浏览器未运行；git diff --check、信息隔离自查通过。

## 2026-11-03 ssh｜页面切换留白分析、列表只按接口渲染

- **需求**：⑧ 切换页面慢有留白，对比正矿，先不改；⑨ 屏蔽写死兜底列，全按接口渲染（序号、操作不变）供测试。
- **改动**：⑧ 只读对比 qianrong 与正矿 AppMain / transition.scss / 守卫 / 构建配置，结论写入 docs；⑨ strict 模式（main.js、listGrid、policyColumns、policyColumnsModel）、README、测试。tq-plus dev 与 zk feature-v1.8.5 同名 pull 均已最新（zk 未改）；dev/866b4f5 提交后再次 pull 并 push。
- **验证**：无 Node，测试 / 构建 / 浏览器未运行；git diff --check、信息隔离自查通过。
- **追加（dev/bfb7dda）**：按用户选的建议 1 去掉 AppMain 的 out-in 过渡，新增 route-switch-no-transition 测试；已 push，未运行测试。
- **追加（dev/48b77ac）**：按建议 2，列配置与数据并行、等列配置期间 loading（listGrid loading 访问器）；README、测试同步。已 push，未运行测试。

## 2026-11-03 ssh｜列表操作按钮权限字符核对

- **需求**：检查列表操作栏按钮权限字符是否都加上（附全量菜单 perms）。
- **改动**：6 个页面 7 处权限字符修正 / 补齐，新增 list-button-perms 测试；菜单缺权限的 6 处列给用户确认。dev 同名 pull 已最新，dev/3644e86 提交后再次 pull 并 push。
- **验证**：无 Node，测试未运行（Python 核过）；git diff --check、信息隔离自查通过。
- **追加（dev/9b7592a）**：用户追加 401 页优化——重写内容与样式，守卫带 from；README、route-access 测试同步。已 push，未运行测试。

## 2026-11-03 ssh｜顶部角色标签显示不完整

- **需求**：顶部有角色时角色内容太长显示不完整，修复。
- **改动**：IdentitySwitcher 角色由 el-tag（200px、内层不省略被截断）改为自定义标签，最宽 min(420px, 32vw)，名称省略，悬停 el-tooltip 显示完整身份；identity-display 测试同步。dev 同名 pull 已最新，dev/698140c 提交后再次 pull 并 push。
- **验证**：无 Node，测试未运行；git diff --check、信息隔离自查通过。

## 2026-11-03 ssh｜树形结构列表不走动态列配置

- **需求**：树形结构的列表都不使用动态列限制、不调动态列表配置接口，例如菜单管理和账户管理。
- **改动**：listGrid policyColumns 默认 !treeConfig；账户管理显式关闭；部门 / 账户直接加载；README、policy-columns 测试同步。dev 同名 pull 已最新，dev/9361aa7 提交后再次 pull 并 push。
- **验证**：无 Node，测试未运行；git diff --check、信息隔离自查通过。
- **追加（dev/e0f8b99）**：树形列表也去掉按接口返回字段隐藏列（responseColumns 默认 !treeConfig，账户管理显式关）；README、测试同步。已 push，未运行测试。

## 2026-11-06 ssh｜qianrong 列表接口带 menuPerm

- **需求**：列表接口也加参数 menuPerm，取值与列表前调的 policyColumns 相同。
- **改动**：listGrid resolveListMenuPerm / withMenuPerm，main.js 注入 matchRouteMenuPerm；23 个标准列表 getList 包 withMenuPerm(gridOptions, …)；README、policy-columns 测试同步。dev 同名 pull 已最新，dev/0b66c9a 提交后再次 pull 并 push。
- **验证**：无 Node，测试未运行；Python 核源码正则、git diff --check、信息隔离自查通过。列表接口 Swagger 尚未声明 menuPerm，待联调。

## 2026-11-11 ssh｜qianrong 新增额度账本、认证管理、资产管理（静态）

- **需求**：按 V0.9 三个原型、现有样式与交互实现三个模块，先静态页面 + 静态数据；调接口按其他模块规律自动新增菜单。中途追加：新建 test 分支为本次改动前的版本并推送 GitHub。
- **改动**：dev 同名 pull 到 ba4b6dc；接口新增菜单 2507–2517；新增三模块页面（详见 docs/qianrong-new-modules-static.md）。dev/c0beb06 提交后再次 pull 并 push；test 分支建在 ba4b6dc 并 push origin（远端原无 test）。
- **验证**：无 Node，构建 / 测试 / 浏览器未运行；静态核对模板配对、未用导入、信息隔离；getRouters 已返回新路由。

## 2026-11-11 ssh｜test 分支：字典数据页没走动态列

- **需求**：切到 test 分支，检查 /config-audit/dict-data/index/203 为什么没用动态列，缺菜单就补。
- **结论与改动**：dev→test 切换（工作区干净，test 同名 pull 已最新 ba4b6dc）；test 后端菜单 2506 与列配置都在，根因是固定路由匹配不到；data.vue 指定 menuPerm，policy-columns 测试补一条；菜单未改。test/7f55b3b 提交后再次 pull 并 push。
- **验证**：无 Node，测试未运行；按源码规则推演匹配结果、git diff --check、信息隔离自查通过。

## 2026-11-13 ssh｜qianrong 切 dev；菜单调整后核对新增模块；资产管理对接接口

- **需求**：切到 dev，检查菜单被调整后以前新增的模块是否有问题、是否需要挪文件；没问题就对接资产模块（新增 / 详情 / 列表）。
- **同步**：tq-plus 在 test、工作区干净，按用户要求切 dev，同名 pull 到 d9812b9（含同事 349f118 菜单重组）。
- **结论**：文件不用挪（组件路径未变、侧栏按路由名称归组）；认证管理写死 /supply-chain/certification，后端已挪到 /digital-supervision/certification，改按路由名称跳转。
- **改动**：资产管理三页对接 /finance/asset/list、detail/{id}、add；新增 api/asset、model.js 替换 static-data；列表开动态列 + menuPerm；新增表单下拉接真实来源、两个时间可填、产品多选、时间戳提交；详情按 id 请求；新增 asset-model 测试，policy-columns 加静态列表名单。dev/bec80d6 提交后再次 pull 并 push。详见 docs/qianrong-asset-integration.md。
- **验证**：dev 只读查询 getRouters、字典、下拉、资产列表（用户给的登录 Token 只在本轮环境变量里用，未落盘）；未调用新增接口。无 Node，构建 / 测试未运行；静态核对与正则核对通过。

## 2026-11-13 ssh｜qianrong 新增资产：申请金融产品改取授信通过的金融产品下拉

- **需求**：可申请金融产品数据来源改为 GET /credit/financeOrg/productOptions（授信通过的金融产品下拉）。
- **改动**：dev 同名 pull 已最新；新增 financeCreditProductOptions(orgId)，选融资企业后按企业取产品（加载态、旧结果不覆盖、名称旁显示银行与授信期限）；企业列表仍取授信已生效列表；asset-model 测试同步。dev/7d98187 提交后再次 pull 并 push。详见 docs/qianrong-asset-integration.md 末节。
- **验证**：dev 只读调用一次（测试融资企业返回空数组）；无 Node，测试未运行，正则与括号核对通过。

