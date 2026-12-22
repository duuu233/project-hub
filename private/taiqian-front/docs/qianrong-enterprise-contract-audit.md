# 企业用户新增/编辑契约核对

核验日期：2026-10-19，work，业务起点master/b3c1c73。首次仅核对；用户随后明确“直接改代码”，已实施用户组契约及证件类型修复，未请求真实新增/编辑。实施与验证见[同日记录](history/2026-10-19-work-enterprise-group-contract.md)。

修复已发布到当前master/4c5f6f2，显式同名pull后push，远端一致且干净；不是仅本地待提交。

## 结论

首次核对时企业表单仍提交旧用户组对象，不是新增/编辑URL或HTTP方法错误。用户提供的请求包含`sysOrgGroups: { userGroupId: "0" }`，但没有最新要求的`userGroupIds`，能够解释后端“请至少选择一个用户组”的反馈。本轮已改多选数组、回填和编辑省略/清空保护，并补证件类型；隔离验证通过，没有后台日志或真实写入验证，不将编译通过等同于落库联调成功。

依据：用户指定的 [新增接口页面](https://dev-qianrong.ftechain.com/api-qianrong/doc.html#/default/%E4%BC%81%E4%B8%9A%E5%9F%BA%E7%A1%80%E4%BF%A1%E6%81%AF%E7%AE%A1%E7%90%86/tenantInsertUsingPOST) 及同站只读获取的 [Swagger JSON](https://dev-qianrong.ftechain.com/api-qianrong/v2/api-docs)。本次 JSON SHA-256 为 D73691035EB38512721D6ECA734B1DC726DB19EE845493E46B381C4D5176957D，快照仅留在忽略的临时目录。10/15 的单用户组对象及无银行列表结论已过时。

## 新增与编辑

| 项目 | 最新契约 | 当前实现 |
| --- | --- | --- |
| 新增 | POST /api-qianrong/system/org/insert，tenantInsertUsingPOST | API 包装一致 |
| 编辑 | POST /api-qianrong/system/org/update，updateOrgUsingPOST | API 包装一致 |
| 请求模型 | 两者均为“企业信息基础表” | 共用 handleDetail.vue 的提交白名单和序列化 |
| 用户组 | 顶层 userGroupIds，array[integer/int64]；编辑不传保留，不允许空列表 | 已改多选，兼容新旧回填；新增/改组发数组，编辑未改则省略，清空已有组阻断；旧对象仅兼容读取、不写回 |
| 银行 | bankList，array[SysOrgBank对象]；编辑不传保留，空列表清除 | 本轮未新增银行CRUD界面，始终省略未编辑字段，保留后台银行信息、不误发空数组 |
| 法人证件类型 | legalIdType，integer；0身份证/1护照/2港澳通行证 | 已补三选项、回填和保存，0保留，缺失不强设默认 |

Swagger body 本身声明 required，但模型没有 required 数组；这不等于没有服务端业务校验。新增至少选择一个用户组的要求也由用户提供的实际业务反馈佐证。其它审计、认证、删除标记等未进入前端白名单的服务端字段，不因模型中存在就都改成用户可编辑项。

正确结构应为 `userGroupIds: [实际用户组ID]`，不是 `sysOrgGroups` 对象，也不是对象数组或逗号字符串。数值0在文档中没有被 minimum/enum 禁止，不能仅凭“0”就认定它是假ID；必须核对用户组列表实际选项。若0确为合法组，可表示为 `userGroupIds: [0]`，但此例只解释结构，不承诺该组在真实服务中存在/可用。不要将 int64 ID 无条件转换为不安全的 JavaScript Number。

## 2026-10-26 ssh：移除超级管理员信息

用户要求新增、编辑、详情三页去掉「超级管理员信息」分组（管理员手机号码、管理员昵称）。三页共用 `template/handleDetail.vue`，删除该分组及其手机号输入过滤函数，详情副标题改为「查看企业资料及用户组信息」。契约中 orgAdminName/orgAdminPhone 均为非必填，提交白名单仍保留这两个字段：新增不再填写即不发送；编辑时详情回读的原值原样带回，不清空后台已有管理员数据。本机无 Node，构建与浏览器验证未运行，未真实新增/编辑。

## 首次核对源码位置（修复前行号）

- apps/qianrong/src/api/system/enterprise-users.js：新增和编辑包装直接传 data，未转换用户组字段。
- apps/qianrong/src/views/system/enterprise-users/template/handleDetail.vue:32：单选字段及必填校验仍使用 sysOrgGroups.userGroupId。
- 同文件:215：详情回填仍初始化旧对象。
- 同文件:221：白名单包含 sysOrgGroups，缺少 userGroupIds/bankList/legalIdType。
- 同文件:236：显式组装旧对象，新增/编辑共用，因此两者都受影响。

详情GET /system/org/detail/{id}仍只声明通用R，不能据其它DTO断言所有响应都已改为data.sysOrg。修复后平铺data.id优先，若实际存在data.sysOrg.id则兼容读取；两者都没有则停止保存。真实形态仍需联调，不替换成单一猜测包裹层。

## 当前修复范围

统一多用户组选择、初始值、详情回填、校验和最终请求序列化；纯函数放在enterprise-groups.js。保留未知/既有关联，编辑不改组时遵循不传保留，显式修改不得发送空组；缺失列表项仅标明未返回，不删除关联。法人证件类型已补齐，银行本轮不做新CRUD、更不发送空数组误清账户。原企业字段、附件、地区、管理员、权限及保存流程继续保留（管理员表单项已于2026-10-26按用户要求移除，见上）。

## 实际操作与边界

首次核对无源码改动；本轮获明确修复授权后重新pull两仓并sync索引，CodeGraph定位目标后改3个qianrong企业文件，不改qianlian/共享包。49项隔离回归、7项真实浏览器隔离场景、双尺寸和生产构建通过；未调用真实企业新增/编辑、未登录读取业务资料、未部署。业务按当前master提交、再次pull后push；维护记录按统筹main同样提交同步。真实落库和大ID绑定边界见同日实施记录，不宣称已完成真实联调。

## 2026-10-27 ssh 列表调整

- 企业用户管理列表去掉“所属用户组”列（原读 `userGroups[].userGroupsName` 拼接），用户组仍在新增/编辑/详情维护，接口与请求参数不变。
- “企业用户类型”列改按字典 `org_type` 映射 `orgType`（与新增/编辑表单同一字典，Swagger 字段说明亦为“参考字典org_type”），不再用 `org_user_type`。OrgSelect 的 `type` 筛选仍按 `org_user_type`，未改。
- 本机无 Node，未构建、未浏览器验证；字典值与真实 `orgType` 的对应以联调为准。


## 2026-10-28 ssh dev/4de0886：成立日期、注册资本、所属用户组列

- 成立日期（`EnterpriseBusinessFields` 的 `notAfterToday`）：日期选择器禁选今天之后；另加表单校验「成立日期不能晚于当前日期」，挡住详情回填或带入的未来日期。新增 / 编辑生效，详情只读。
- 注册资本（万元）：`el-input-number` 加 `precision: 2`，输入四舍五入到两位小数，显示也为两位。
- 列表恢复「所属用户组」列（10-27 曾按 `userGroups` 去掉）：现取列表返回的 `userGroupNames` 字符串数组，用「、」拼接，空显示「—」，放在企业名称后。
- 本机无 node，未构建、未浏览器、未联调。


## 2026-10-28 ssh dev/56e5aa6：银行信息 bankList

- 参照正矿 `system/enterprise-users` 的「银行信息」区块：折叠卡右上「添加银行信息」，表格三列 银行名称 / 开户行 / 银行账号 + 删除；详情只读、无按钮与操作列。新组件 `components/EnterpriseBankList.vue`。
- 与正矿的差别：银行名称取字典 `sys_bank`（正矿是银行管理列表 + 开户行联动下拉），开户行、银行账号都是手动输入。选中银行时 `bankName` = 字典标签、`bankCode` = 字典值。
- 提交 `bankList`：每行只传 `bankCode`、`bankName`、`bankBranchName`、`bankAccount`，已有行再带 `id`、`orgId`；空值不传，整行空的忽略；有内容的行必须选银行、填账号，开户行可空；账号去空白。
- 接口口径「编辑时不传保留，空列表清除」：编辑时详情回了 `bankList`（数组）就按当前表格整份提交（删光即传空数组清除）；详情没回 `bankList` 且没新增则不传，避免误清后台已有账户。新增无行时不传。
- ⚠️ `bankCode` 接口文档暂未列出，用户说明后续接口补上，前端先传。详情回填若只有 `bankName` 没有 `bankCode`，按字典标签反查补上以便下拉回显。
- 本机无 node，未构建、未浏览器、未联调。


## 2026-10-29 ssh dev/80cfcf6：实控人身份证号 18 位格式校验

- 需求（用户）：新增 / 编辑企业用户时，实控人身份证号要校验 18 位身份证格式。
- 契约：`actualControllerIdNumber` 为 string、非必填（见 qianrong-v08-contract-matrix.md），因此仍选填，留空不校验；填了才校验。
- 改法：`EnterpriseBusinessFields.vue` 给该字段加 `rules`（blur 触发）与 `maxlength: 18`。格式为 6 位地区码（首位非 0）+ 出生日期（18/19/20 开头年份、01–12 月、01–31 日）+ 3 位顺序码 + 末位数字或 X/x，去首尾空白后判断，错误提示「请输入18位有效身份证号」。未做 ISO 7064 校验位计算和月份天数精确判断，避免测试用的虚构号码被拦；如需更严再加。
- 模板 `:rules` 改为 `field.notAfterToday ? notAfterTodayRules : field.rules`，其余字段 `rules` 为空，行为不变；`maxlength` 只透传给普通 el-input。提交走父表单 `formRef.validate()`，校验失败不提交。详情只读走脱敏显示，不受影响。
- 法人证件号未改（证件类型含护照 / 港澳通行证，不能一律按身份证校验）。
- 本机无 node，未构建、未浏览器、未联调；正则用 python 对 9 个样例核对（合法 / 末位 x / 位数不对 / 月份 13 / 日期 32 / 首位 0 / 末位 Y）结果符合预期。

## 2026-12-22 ssh dev/a2b82ca：企业类型支持多选

- 需求（用户）：新增 / 编辑 / 详情的企业类型改多选，值用逗号拼接传递。替代原 `org_type` 单选口径。
- 契约（dev swagger 系统管理分组，当日只读核对）：`orgType` 已是 string，「企业类型编码，多个编码用英文逗号分隔，参考字典 org_type」，新增、编辑、详情、列表一致。
- 改法：`enterprise-types.js` 的 splitOrgTypes / joinOrgTypes 负责拆分与拼接；表单内为字符串数组，必填校验改数组，提交不再转 Number（否则 "0,3" 变 NaN）。旧的单个值（含数字 0）照常回显。详情展示全部已选标签，不折叠。
- 列表 `dict-tag` 原本就按逗号拆开显示，只把列最小宽度加到 160。
- 验证：新增 enterprise-org-types 3 项通过；全量 434/460，26 项失败与改动前相同；脚本语法检查通过。未构建、未在浏览器看、未实际提交接口。
