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

## 待后端（字段为前端按原型拟定）

产业配置新增、编辑、详情、`common/industryProjectConfigList` 需要：`coreOrgId`、`coreOrgName`、`sceneList: [{id, financeScene, financeTarget, taiqianDigitalSupervise}]`、`h5Domain`、`userGroupIds`、`realNameAuth`、`selfAccess`、`selfCredit`（0 / 1）。提交时同时把首个场景写回 `financeScene / financeTarget` 兼容现有接口。后端字段名定了以后改 `project-list/constants.js` 与 `handleDetail.vue`。银行批复选项的 `scene` 后端注明「按产业项目带出、表单不可修改」，多场景产品要后端放开。

## 菜单

H5 菜单见 [qianrong-h5-menus.md](qianrong-h5-menus.md) 末节（dev 新增 2590–2594）。

## 验证

借用服务器只读 Node v22 + `.codex-tmp` 的 fuse.js 桩跑 qianrong 全量：384 项 361 通过，23 项失败与改动前（git archive 出的 HEAD 副本同法跑）完全相同；新增 / 改写的 industry-config-optional（7）、bank-policy-v091（3）、enterprise-legal-phone（2）、finance-scheme-actions（8）、h5-menu-script（5）全部通过。无 node_modules，未构建、未在浏览器看页面；新字段未联调。
