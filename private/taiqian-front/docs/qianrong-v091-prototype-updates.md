# qianrong 按 V0.91 原型升级（2026-12-16 ssh dev/7919aeb）

用户：按 Hub `private/taiqian-front/V0.91` 原型（C01 项目制金融方案、C02 银行与政策、s04 企业用户、S11 产业配置）对比现有页面改；没有的页面就新增，并按菜单脚本调接口建菜单（dev 后端，用户给了临时 token，未写入任何文件）。用户中途补充：接口还没开发的页面先用静态数据，对接时再删。

## 差异来源

- s04：V0.9 → V0.91 的 git diff，只有 V0.6.1「法人手机号」一项。
- C01：变更记录 V0.1.1（2026-12-14）：步骤 1 核心企业改为按所选产业项目自动带出、恒只读（去掉选核心企业反推产业项目）。
- S11：原型注释 V4 / V4b（12-04）多金融场景块、金融场景必填，V5 / V5b（12-10）核心企业单选必填、编辑锁定，V6b（12-10）是否泰乾做数字监管随场景块、默认否、编辑块内锁定，V7（12-14）H5域名，V7b / V7c（12-15）关联用户组必填多选；另有融资H5配置下「是否开启实名认证 / 是否自行准入 / 是否自行授信」（默认否，V4b）。
- C02：没有变更记录，逐字段对比现有组件：基本信息缺「部分还款是否恢复额度」，场景组件的金融场景原型为「下拉单选，选项为所选产业项目下的金融场景」。其余组件字段与现有一致。
- 四个模块都是在现有页面上改字段，没有新页面，PC 不需要新菜单。

## 改动

- 企业用户（S04）：`EnterpriseBusinessFields` 法人信息加「法人手机号」`legalPhone`（后端已有字段），选填，非空须 `1[3-9]` 开头 11 位，编辑回显的脱敏值 `138****5678` 放行；只读时前 3 后 4 脱敏（沿用组件原有 phone 脱敏）；提交 trim。
- 产业配置（S11，`config-audit/project-list`）：核心企业（OrgSelect 核心企业类型，必填，编辑 / 详情锁定）；金融场景改为场景块（金融场景、融资对象、是否泰乾做数字监管，三项必填，同一金融场景不可重复，最多 3 块，编辑页已有块的数字监管锁定）；H5域名（≤100，需 http / https 开头，可空）；关联用户组（必填多选，选项取用户组分页全部）；是否开启实名认证 / 是否自行准入 / 是否自行授信（默认否）。列表金融场景、融资对象按 `sceneList` 以「、」聚合，无 `sceneList` 时按旧字段。
- 项目制金融方案（C01，`SchemeDialog`）：选产业项目时按产业配置的 `coreOrgId / coreOrgName` 带出核心企业并只读；产业配置还没返回核心企业时（后端未上线）过渡为可手选、选别的项目不清空已选，编辑 / 批复变更仍锁定。
- 银行与政策（C02）：基本信息加「部分还款是否恢复额度」`partialRepayRestore`（后端已有，是 / 否，选填）；场景组件金融场景改为下拉，选项 = 所选产业项目在产业配置里的场景（`sceneList[].financeScene`，旧数据取 `financeScene`；0 应收 / 1 存货 / 2 预付 映射 receivable / stock / prepay），批复带出的场景始终保留在选项里，未选批复时禁用。

## 待后端（字段为前端按原型拟定；12-17 已按接口对接，以末节为准）

产业配置新增、编辑、详情、`common/industryProjectConfigList` 需要：`coreOrgId`、`coreOrgName`、`sceneList: [{id, financeScene, financeTarget, taiqianDigitalSupervise}]`、`h5Domain`、`userGroupIds`、`realNameAuth`、`selfAccess`、`selfCredit`（0 / 1）。提交时同时把首个场景写回 `financeScene / financeTarget` 兼容现有接口。后端字段名定了以后改 `project-list/constants.js` 与 `handleDetail.vue`。银行批复选项的 `scene` 后端注明「按产业项目带出、表单不可修改」，多场景产品要后端放开。

## 菜单

H5 菜单见 [qianrong-h5-menus.md](qianrong-h5-menus.md) 末节（dev 新增 2590–2594）。

## 验证

借用服务器只读 Node v22 + `.codex-tmp` 的 fuse.js 桩跑 qianrong 全量：384 项 361 通过，23 项失败与改动前（git archive 出的 HEAD 副本同法跑）完全相同；新增 / 改写的 industry-config-optional（7）、bank-policy-v091（3）、enterprise-legal-phone（2）、finance-scheme-actions（8）、h5-menu-script（5）全部通过。无 node_modules，未构建、未在浏览器看页面；新字段未联调。

## 按接口对接（2026-12-17 ssh dev/7b88298）

用户：S11 产业配置（金融场景、H5配置参数、新增时关联核心企业）、C01 核心企业随产业项目带出、C02 场景组件金融场景下拉，dev 后端已有接口，按原型对接。只读拉取 dev swagger 三个分组核对，快照用后即删。

### 接口字段（业务管理 / 产业配置、系统管理 / 公共、业务管理 / 产品工厂）

- 产业配置新增 / 编辑（同一参数）、详情：`coreOrgId` / `coreOrgName`；`financeSceneList: [{ id, projectConfigId, financeScene(0/1/2), financeTarget(0/1/2), regulatorOrgId, regulatorOrgName }]`；`h5Url`；`groupsList: [{ id, projectConfigId, groupId, groupName }]`；`isRealNameAuth` / `isSelfAccess` / `isSelfCredit`（0 / 1）。场景、用户组、PC 配置三个列表都说明「不传保留，空列表清空」，前端全量提交。顶层 `financeScene` / `financeTarget` 已不在接口里。
- 分页列表行带 `financeSceneList`（只有 financeScene / financeTarget）；`common/industryProjectConfigList` 带 `coreOrgId` / `coreOrgName`，不带场景。
- `product/approval/options` 每个批复带 `financeSceneList: [{ scene(receivable/stock/prepay), sceneName }]`，原来的顶层 `scene` / `sceneName` 已没有。

### 改动

- 产业配置：上一轮拟定的字段全部换成接口名（h5Domain → h5Url、userGroupIds → groupsList、realNameAuth 等 → is 前缀、sceneList → financeSceneList），场景与用户组带 `projectConfigId`，已有行带原 `id`；用户组下拉不在分页里时用详情返回的 `groupName` 兜底名称。
- 场景块第三项：原型是「是否泰乾做数字监管」（是 / 否），接口只有监管方。用户 12-17 决定按接口改为「监管方」下拉（OrgSelect 企业类型 = 监管方 `ORG_KIND.SUPERVISOR`），沿用原规则：必填、编辑页已有块锁定；「是否泰乾做数字监管」去掉。
- 产业配置列表：金融场景 / 融资对象列加 `responseKey: ['financeSceneList', <原字段>]`——行里已没有顶层字段，不加会被按接口返回字段隐藏列的逻辑过滤掉。
- 项目制金融方案（C01）：核心企业恒只读（去掉过渡期手选），切换产业项目按 `coreOrgId` / `coreOrgName` 刷新，未配置时清空并提示「所选产业项目未配置核心企业，请联系主数据维护」；未选产业项目时占位「请先选择产业项目，系统将自动带出核心企业」，下方提示「由所选产业项目自动带出 · 只读不可修改」。原型 BR-06「带出后默认填运营方 / 担保方 / 借款人」不在本次需求里，未做。
- 银行与政策（C02）：金融场景选项改取所选批复的 `financeSceneList`（不再读产业配置），未选批复禁用，只有一个场景时自动带出，已保存的场景不在选项里时仍保留；批复无场景时提示「所选银行批复政策版本未配置金融场景」。`projectSceneKeys` 删除。

### 验证

借用服务器只读 Node v22 跑 qianrong 全量：355 项 332 通过，23 项失败与改动前完全相同（缺依赖导入等既有失败）；改写的 industry-config-optional（8）、bank-policy-v091（2）、finance-scheme-actions（8）全过。未构建、未在浏览器看页面，无登录凭据未调用接口。
