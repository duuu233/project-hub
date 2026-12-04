# qianrong 认证管理对接接口

2026-12-04 ssh dev/cfbb9b7（用户明确）：认证管理（列表 + 详情）从静态页面改为对接接口。菜单位置不变（数字监管 / 认证管理，组件仍为 `supply-chain/certification/index`、`detail`）。

## 接口（系统管理分组 / 认证管理，dev swagger 只读核实）

| 用途 | 接口 | 说明 |
| --- | --- | --- |
| 列表 | GET /system/orgAuth/list | 查询 `keyword`（查询关键字，匹配范围以后端为准）、`pageNum` / `pageSize`，另有 `previewRoleId`（列表预览）；返回 rows：`id`、`serialNo` 认证流水号、`authType` / `authTypeName`、`authObject` 认证对象、`idNumber` 证件号码、`createTime`、`authStatus` / `authStatusName` |
| 详情 | GET /system/orgAuth/detail/{id} | data：上述字段 + `orgCode`、`orgName`、`socialCreditCode`、`legalName`、`legalIdNumber`、`legalPhone`、`actualControllerName`、`psnMobile` |

`authType`、`authStatus` 在 swagger 里没有取值说明（字符串 / 整数），页面只显示接口给的名称。

## 页面改动

- `api/system/orgAuth.js` 新增；`static-data.js` 删除，改为 `model.js`（名称取值、个人 / 企业判断、状态配色、列表参数、详情字段）。
- 列表：去掉 `policyColumns: false / responseColumns: false`，与其它标准列表一样 `whenListColumnsReady` + `withMenuPerm`；列改为接口字段（认证流水号、认证类型 authTypeName、认证对象、证件号码 idNumber、创建时间、认证状态 authStatusName）；查询「认证对象」改为「关键字」（接口只有 keyword）；副标题去掉「按创建时间倒序排列」（排序由后端定）。
- 详情：按 id 请求（同资产详情的加载 / 回到页签重查写法）；头卡「认证编号」改「认证流水号」；企业认证 8 项（企业名称、信用代码为空时用认证对象、证件号码兜底），个人认证 4 项（姓名 = 认证对象、身份证号码 = idNumber、手机号 = psnMobile）。
- 测试：新增 `tests/certification-model.test.mjs`；`policy-columns.test.mjs` 静态列表名单清空，标准列表 27 → 28。

## 自行决定（可改）

- 个人 / 企业：类型名称或编码含「个人 / PSN / PERSON」为个人、含「企业 / ORG / ENTERPRISE / COMPANY」为企业，都不含时看有没有企业字段。
- 状态配色按名称：成功 / 已认证绿、失败 / 过期红、认证中 / 待…橙，其余灰。
- 查询框标签写「关键字」，提示「认证对象等，模糊匹配」。

## 待联调

- 列表走动态列（strict）：菜单「认证列表」（certification:record:list）的列字段若没配置，列表只剩序号 / 操作列，需在菜单管理配列字段；列字段的 responseKey 需与页面 field（authTypeName、authStatusName 等）一致。
- authType / authStatus 实际取值、keyword 匹配范围。

## 验证

dev 只读：拉取 swagger 分组（系统管理），未调用列表 / 详情接口（无登录凭据）。无 Node：测试与构建未运行；括号配平、模板标签、测试正则 Python 核对通过。CodeGraph 本机未安装，未同步索引。

## 补充（同日）：权限字符改为 system:orgAuth:*

- 用户：服务端认证列表权限字符改为 `system:orgAuth:list`，认证详情为 `system:orgAuth:detail`（原 `certification:record:list / detail`）。
- 改法（dev/c88b61e）：列表「详情」按钮 `v-hasPermi` 改 `system:orgAuth:detail`；菜单声明 `scripts/add-qianrong-routes.mjs` 照服务端现状改两项并更新说明；`route-script.test.mjs` 断言同步，`list-button-perms.test.mjs` 对照表新增认证列表（有新、无旧）。列表的 menuPerm 运行时按路由从菜单数据匹配，未写死，不用改。
- 无 Node，测试未运行。

