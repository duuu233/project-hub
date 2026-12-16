# qianrong 菜单管理：企业端H5 菜单树

2026-11-25 ssh dev/9b64539（用户明确，给了临时 token，写 dev 后端 https://dev-qianrong.ftechain.com/api-qianrong）：按 H5 页面级在菜单管理新增单独的 H5 树，包括 H5 的 4 个 Tab 和里面的详情页。

## 依据

- 4 个 Tab：原型 `V0.9/V16 乾融企业端H5.html` 底部 tab-bar（首页 home / 融资 finance / 资产 assets / 我的 mine）。H5 仓库（tq-plus-h5 master，只读）目前只实现了首页、资产、我的 3 个 Tab，融资 Tab 未实现。
- 二级页面归属按原型跳转关系：首页「近期待还」还款按钮 → 支付密码 / 重置支付密码；融资列表卡片按状态 → 预申请、授权书、授信结果、融资申请、签署提示、E签宝签署、提交成功、融资详情（待还款 / 部分还款）、申请还款、还款确认、还款结果、还款记录、申请解押；资产列表 → 资产详情、质押/解押信息、发起提货；我的 → 企业信息、企业实名认证（esign）、新增H5登录用户。
- 不建：登录页（不在 Tab 下）、原型 `pre-apply-2`（原型标注「不再途经，待裁决删除」）。

## 结果（dev 后端，menuId 2552–2578）

- 2552 企业端H5（M，path h5，routeName H5，o=8，**隐藏**）：PC 侧栏 siderMenu / TopNav / firstAccessiblePath 都跳过 hidden，所以 PC 看不到；菜单管理、角色授权树照常显示。
- Tab（C，显示）：2553 首页 home、2556 融资 finance、2571 资产 assets、2575 我的 me。
- 二级页（C，隐藏，路径挂在 Tab 路径下）：2554–2555 首页下；2557–2570 融资下（路径 finance/<原型页面>，部分还款用 finance/repay-detail-partial）；2572–2574 资产下（assets/:assetId、/pledge、/pickup，与 H5 路由一致）；2576–2578 我的下（me/enterprises/:enterpriseId、/certify、/operators，与 H5 路由一致）。
- component 为空（后端返回 Layout，不会去找 PC 视图）、perms 为空；routeName 统一 H5 前缀（后端已按 routeName 返回），避免与 PC 路由重名覆盖。

## 写法（学同事 add-qianrong-routes.mjs + route-script.test.mjs）

- `scripts/add-qianrong-h5-menus.mjs`：H5_TREE 声明 + dry-run 默认、--execute 写入、QR_TOKEN；只建缺的（同一上级同名即已有），字段差异只提示，不移动不删除；执行前备份到 scripts/.backup/；执行后校验菜单字段与 /getRouters（hidden、routeName 唯一）。
- `tests/h5-menu-script.test.mjs`：解析声明块，校验树形、H5 已实现页路径、routeName 前缀 / 唯一 / 不与 PC ROUTE_TREES 重名、无组件无权限、不在 ROOT_SEQUENCE、buildSiderModel 与 firstAccessiblePath 不出现 H5。
- PC 脚本 add-qianrong-routes.mjs dry-run：企业端H5 只出现在「不在 ROOT_SEQUENCE 里，不会被调整」提示里，其余 0 变更。
- 用户说 test 分支有菜单测试写法：origin/test 没有 dev 以外的提交（dev 已合入 test），dev 上的 route-script.test.mjs 是最新写法。

## 坑

- 后端菜单不保存 remark：POST、PUT 带 remark 都返回成功但读回为 null。脚本里的 remark 只作声明说明，不再提交。（对 2572 试过一次 PUT，其余字段未变。）

## 验证

- 借用服务器只读 Node（/home/cc/sdk 下 v22）跑测试；无 node_modules，用 .codex-tmp 里的 fuse.js 桩加载器：h5-menu-script 5/5、route-script 12/12 通过，sider-menu 搜索 2 条因桩失败（与本次无关）。
- dry-run → execute 新建 27 个、失败 0；校验通过；再 dry-run 0 待建。未在浏览器看菜单管理页面、未构建。token 未写入任何文件。

## 2026-12-03 ssh dev/52e49ac：test 环境补权限标识与列表占位

用户明确：在**测试环境**（https://test-qianrong.ftechain.com/api-qianrong，不是 dev）给「企业端H5」下所有菜单补权限标识，格式 XX:XX:XX，固定以 `:H5` 结尾作标识；每个一级菜单（Tab）下加一个「列表」占位，方便只勾选列表，参考其它数据同样处理。给了临时 token（未写入任何文件）。

- 参考写法：PC 列表占位（如 资产管理 → 资产列表 asset:info:list）是 菜单类型 C、路径 `/`、隐藏、是否列表 = 1、排序 0、routeName 空（getRouters 里名字是 `/`），页面本身 perms 为空、列表权限挂在占位上。H5 占位照此，但 routeName 起 H5 前缀名（H5HomeList / H5FinanceList / H5AssetsList / H5MeList），H5 要靠路由名称区分。
- test 上 H5 树与 dev 同一批 menuId（2552–2578）；改前 资产 2571 = `finance:asset:list`、资产详情 2572 = `finance:asset:query`（不是脚本建的，来源未知，可能是后端给 H5 资产接口 `finance/asset/list` 用的），其余 perms 为空。
- 取舍（未问用户）：根目录「企业端H5」是 M 目录，与其它目录一样不带 perms；列表权限挂到新占位，资产 Tab 改成 `finance:asset:view:H5`，占位 资产列表 = `finance:asset:list:H5`，资产详情 = `finance:asset:query:H5`（沿用 finance:asset 前缀）；其余 Tab 用 h5:home / h5:finance / h5:me 前缀，第三段取页面路由名去掉 H5 的小驼峰。占位类型按参考数据用 C（用户说「按钮级别」，权限表里与按钮同列显示）。
- 结果：新建 2586 首页列表、2587 融资列表、2588 资产列表、2589 我的列表；26 个菜单 PUT 只改 perms（menuId、类型、上级、排序不变，已授权角色不受影响，重新登录后拿到新标识）。改前完整菜单备份在 tq-plus `scripts/.backup/menus-before-h5-2026-12-03T08-07-30-724Z.json`（gitignore）。

| Tab | Tab perms | 列表占位 | 二级页面 |
| --- | --- | --- | --- |
| 首页 2553 | h5:home:view:H5 | 2586 h5:home:list:H5 | 支付密码 h5:home:payPassword:H5、重置支付密码 h5:home:payReset:H5 |
| 融资 2556 | h5:finance:view:H5 | 2587 h5:finance:list:H5 | h5:finance:preApply / authTip / preResult / apply / signTip / esignSign / applySuccess / repayDetail / repayInput / repayConfirm / repayResult / repayDetailPartial / repayRecords / unpledge（均 :H5） |
| 资产 2571 | finance:asset:view:H5 | 2588 finance:asset:list:H5 | 资产详情 finance:asset:query:H5、质押/解押信息 finance:asset:pledge:H5、发起提货 finance:asset:pickup:H5 |
| 我的 2575 | h5:me:view:H5 | 2589 h5:me:list:H5 | 企业信息 h5:me:enterpriseInfo:H5、企业实名认证 h5:me:certify:H5、新增H5登录用户 h5:me:operators:H5 |

- 风险：资产原 `finance:asset:list` / `finance:asset:query` 若是后端接口鉴权用的，改名后 H5 角色调资产列表 / 详情会被拒，需后端把校验改成 `:H5` 版本；新占位默认没有任何角色勾选，要在角色管理里勾上。
- 脚本：H5_TREE 声明加 perms 与 listEntry；已有菜单只在 perms 不同时 PUT 改 perms，其它字段差异只提示；比较字段加 isList；子菜单排序跳过显式 order（占位 0，其余仍 1..n）；校验含 perms。用法：`node scripts/add-qianrong-h5-menus.mjs --base https://test-qianrong.ftechain.com [--execute]`，默认地址仍是 dev。
- 测试：h5-menu-script.test.mjs 改为校验 Tab 下第一个是列表占位、perms 都是 XX:XX:XX:H5 且不重复、不与 PC 重名；借用服务器 Node v22 + `.codex-tmp/stub` 的 fuse.js 桩跑 h5-menu-script 与 route-script 共 17/17 通过。
- 验证：dry-run → execute 新建 4、改 26、失败 0；脚本校验通过（getRouters 里 4 个占位均为隐藏、名称唯一）；另拉菜单列表对比改前：264 → 268 条，只有这 26 条的 perms 变化，其它菜单无变化。未在浏览器看菜单管理和角色授权表。
- 未做：dev 环境没有改（用户只要 test）；dev 上 2571 / 2572 的 perms 现状未核对。


## 2026-12-16 ssh dev/7919aeb：dev 新增 H5 企业信息补充、准入 / 授信管理菜单

用户：按原来的标准在 dev（https://dev-qianrong.ftechain.com/api-qianrong）新增菜单（临时 token 只在 dev 有效，test 返回 401，test 未改）。H5 新页面见 H5 master/81e753b。

- dry-run 发现 dev 上资产详情 2572 的权限标识是 `asset:info:detail:H5`（与 H5 代码 `H5Perms.assetDetail` 一致），脚本声明还是 12-03 的 `finance:asset:query:H5`，直接执行会把服务端改回去；改脚本声明对齐服务端，不改服务端。
- 声明在「我的」下追加 5 个隐藏二级页（C、无组件、路径与 H5 路由一致），execute 新建 5 个、改 0 个，菜单 268 → 273，校验通过，再跑 0 待建；改前备份 `scripts/.backup/menus-before-h5-2026-12-16T06-20-01-193Z.json`。

| menuId | 菜单 | 路径 | routeName | 权限标识 |
| --- | --- | --- | --- | --- |
| 2590 | 企业信息补充 | me/enterprises/:enterpriseId/supplement | H5EnterpriseSupplement | h5:me:enterpriseSupplement:H5 |
| 2591 | 准入管理 | me/admissions | H5Admissions | h5:me:admissions:H5 |
| 2592 | 准入详情 | me/admissions/:admissionId | H5AdmissionDetail | h5:me:admissionDetail:H5 |
| 2593 | 授信管理 | me/credits | H5Credits | h5:me:credits:H5 |
| 2594 | 授信详情 | me/credits/:creditId | H5CreditDetail | h5:me:creditDetail:H5 |

- 注册页不在 Tab 下，按约定不建菜单；发起提货沿用 2574。
- 新菜单默认只有超级管理员可见，企业角色需在角色管理勾选，否则 H5「我的」不显示两个入口、直接访问进 /forbidden。test 环境要建时换 test 的 token 跑 `--base https://test-qianrong.ftechain.com`。
- 测试：h5-menu-script 5/5（期望路径加 5 页）。
