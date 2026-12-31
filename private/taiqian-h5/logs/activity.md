# 泰乾超级-qianrong H5 操作记录

## 2026-12-31 ssh｜库存、提货显示暂无数据（master/b3e4269）

- 需求（用户）：库存、提货改成显示暂无数据，不用静态数据。
- 改动：`ApiAssetRepository.supportsStockAndPickup` 改为 false，删除接口模式的静态库存、可提商品和会话内提货记录；两个 Tab 显示「暂无数据」，「发起提货」入口隐藏，直接打开提货页也显示「暂无数据」。样例数据只留在演示仓库。测试、h5-foundation 同步。
- 未验证：本机无 Flutter，analyze / test 未运行；build/web 未重新构建。

## 2026-12-31 ssh｜准入授信列表和详情按原型调整（master/934c557）

- 需求（用户）：按原型补充准入 / 授信列表与详情，没有的字段或空值显示 `-`，不用假数据、不做模拟按钮。
- 改动：列表标题、状态文案、右侧下拉筛选、输入即搜、首页按钮；准入详情首卡 + 工商信息 / 附件默认收起、附件按 fileType 分三类；授信详情首卡大额度 + 卡内提示 + 系统信息。演示仓库从 lib 移除，只在 `test/support/` 留测试替身。原型没有但保留：准入编号、产业项目、银行名称、授信编号。
- 接口缺：准入详情对客利率与产品类型、两个列表产品类型（显示 `-`，按 `product.finType` / `product.customerRate` 预留读取）；授信列表无 approvalStatus 查询，筛选仍只有生效中 / 已过期。
- 未验证：本机无 Flutter，analyze / test 未运行；build/web 未重新构建；无登录凭据，未联真实数据。

## 2026-12-31 ssh｜登录身份只保留 H5系统；准入授信对照原型核对（master/aae4a93）

- 需求（用户）：身份树有多个系统时只保留 `system:1`「H5系统」，其他过滤。
- 改动：`ApiAuthRepository.fetchIdentities` 用 `h5SystemIdentities` 按 `systemId == '1'` 过滤，登录、注册后进入、切换身份弹层共用；过滤后为空按没有身份提示。补测试，h5-foundation 同步。
- 核对（只看未改）：准入 / 授信列表、详情 4 个接口的路径、参数、返回字段与 dev swagger 一致。页面与 12.15 原型最终生效版本有差异：列表标题、状态文案（准入审批中 / 授信审批中 / 已通过）、筛选为下拉、右上角首页按钮；准入详情首卡为产品 + 状态 + 对客利率、工商信息默认收起、附件按类型显示名称、无底部提示；授信详情先授信卡（大号额度）后系统信息，提示在卡内。缺接口字段：准入详情对客利率、列表产品类型、授信列表 approvalStatus 查询。待用户决定是否按原型调整。
- 未验证：本机无 Flutter，analyze / test 未运行；build/web 未重新构建，线上生效需本机构建后提交。

## 2026-12-30 ssh｜授信列表去掉「审批中」「未通过」筛选（master/f5ef0aa）

- 核对：准入、授信的列表与详情 12-16（81e753b）已接 `access/financeOrg`、`credit/financeOrg`，搜索传 `keyword`，与 dev swagger 一致，无需改。
- 改动（用户要求）：授信列表 swagger 没有 `approvalStatus` 查询参数，先去掉「审批中」「未通过」筛选，留全部状态 / 生效中 / 已过期（`creditStatus` 2 / 3）；卡片和详情的状态显示不变。测试、h5-foundation 同步。
- 未验证：本机无 Flutter，analyze / test 未运行，build/web 未重新构建；无登录凭据，`keyword` 实际匹配哪些字段未知。后端加上审批状态查询后可恢复筛选。

## 2026-12-25 ssh｜企业信息页管理员信息对接核对（master/85cd148）

- 需求（用户）：后端接口已补充管理员信息（企业管理员、管理员联系电话），对接企业信息页。
- 核对（dev swagger 系统管理分组，只读）：`GET system/org/detail/{id}` 的「企业基础信息详情」已有 `orgAdminName`（企业管理员姓名）、`orgAdminPhone`（企业管理员手机号），在 `data` 第一层。H5 企业信息页本来就调这个接口、按这两个字段取值，仓库里已提交的 build/web 也含这两个字段，页面代码无需改。
- 改动（master/85cd148，已推送）：profile_repository_test 补 `orgAdminPhone` 有值的断言，以及缺失 / 空字符串显示「--」。
- 注意：`common/orgDetail` 的 sysOrg 没有这两个字段，H5 企业信息页不用它。
- 验证：无 Flutter，analyze / test 未运行；没有登录凭据，未看真实返回值。

## 2026-12-22 ssh｜排查：企业已认证，贷款合同签署时 e签宝 又要求实名认证（无代码改动）

- 问题（用户）：企业在 H5 显示已认证，走到贷款合同签署节点，又要求实名认证。master 干净，pull 到 67ba4f0。CodeGraph 无 CLI，直接读源码。
- H5 侧：签署页（`financing_sign_page.dart`）本身不判断、不提示实名，只调 `productContract/startSignFlow {contractId, productContactId, redirectUrl}`，拿链接整页跳 e签宝；要求实名的是 e签宝 签署页面。「已认证」只读 `common/orgDetail` 的 `sysOrg.esignAuthStatus == 1`（企业级），不代表签署人个人已实名。
- dev swagger（业务管理，只读）：`productContract/startSignFlow` 没有经办人字段，经办人手机号由后端决定；旧的 `eqb/startSignFlow` 有 `psnAccount`（当前操作人经办人手机号）。企业认证 `eqb/launchOrgAuth {orgId, psnAccount, redirectUrl}` 的 psnAccount 是 H5 当时的登录手机号。产品合同 `signer`：0 个人、1 企业/机构、2 法定代表人认证、3 经办人；认证详情 `system/orgAuth/detail` 有 `psnMobile`（做企业认证的经办人手机号）。
- 判断（按可能性）：① 签署的经办人和当初做企业认证的不是同一个手机号（新增的 H5 操作员，或后端取了法人 / 其他手机号），e签宝 要这个人做个人实名，并可能要企业管理员授权用印；② 贷款合同签署方配了「个人」或「法定代表人认证」，要个人 / 法人本人实名，和企业认证无关；③ 页面其实是 e签宝 的意愿认证（刷脸 / 短信），每次签署都有；④ 系统企业名称 / 信用代码和 e签宝 认证主体不一致、e签宝 环境或应用不一致，或 esignAuthStatus 不是由 e签宝 回调置的。
- 没有 dev 凭据，未调业务接口，无法确认具体是哪一种；前端无法单独修，需要后端 / 配置核对。可选的前端配合：后端给 `productContract/startSignFlow` 加 psnAccount 后，H5 传登录手机号。
- 待用户：e签宝 页面的具体提示（个人实名 / 机构实名 / 意愿认证 / 用印授权）；签署人手机号与认证管理里该企业的 psnMobile 是否一致；该产品贷款合同（bizNode=fin）的签署方配置；后端 startSignFlow 用哪个手机号作经办人、签署方怎么传。

## 2026-12-21 ssh｜注册 / 企业信息补充对接接口、多企业登录自动选择、我的页文案（master/9f8e445）

- 需求（用户）：① 对接 H5 注册（系统管理 / 注册验证管理 registerH5Enterprise）和补充企业信息（企业基础信息管理 supplementH5Enterprise）；② 登录有多个企业时，用户手动选过企业且本地有缓存就用那个企业登录，没有缓存时第一次登录按企业创建时间选最早的；③ 我的页顶部公司名下的「角色 · 用户组」隐藏，切换身份弹层去掉「一个手机号可绑定多个企业身份 / 切换后按所选企业和角色重新加载数据」。master 干净，pull 已最新（81e753b）。
- 接口（只读拉 dev swagger 系统管理分组）：`POST app/register` H5RegisterDTO {code, orgName, phone, projectCode, socialCreditCode 必填, userName 默认手机号}，返回 R<Void>；`GET app/send-code` 有 `scene`（LOGIN 默认 / REGISTER）；`POST system/org/supplement` SysOrgH5SupplementDTO（legalPhone 必填，没有 orgName / socialCreditCode / id，按登录身份的企业保存）。身份树节点没有企业创建时间；`common/orgDetail/{orgId}` 的 sysOrg 有 `createTime`（'yyyy-MM-dd HH:mm:ss'）和 `supplementStatus`（0 未补充 / 1 已补充，后台建的默认 1），企业 ID 随创建时间递增（用 PC admin token 只读查 selectList / orgDetail 核对）。PC 企业表单成立日期按毫秒（value-format="x"），沿用。
- 实现：
  - 注册：`ApiRegistrationRepository`（send-code scene=REGISTER；register 提交 orgName / socialCreditCode / phone / code / projectCode，缺 projectCode 直接报错不发请求；没有查企业接口，`looksUpEnterprise=false`）。`projectCode` 由注册入口链接传入（接口注释「由 H5 注册入口传入」），新增 `RegisterProject`：路由 redirect 与启动时（Uri.base）把查询参数 `projectCode` 记到 localStorage，注册页优先用自己地址上的参数；接口模式缺失时注册页顶部提示、不发验证码不提交。验证码改 4-6 位（与登录一致）。注册不返回 Token，成功后照旧带手机号回登录 → 我的 → 3 秒进补充。
  - 补充：保存改 `system/org/supplement`，只带 DTO 字段，原有省市区编码、营业执照 / 法人证件附件、legalIdType 原样带上；企业名称、信用代码改只读（接口不收）；法人手机号码改必填。资料不全判断优先 `supplementStatus`，没有字段时沿用全空判断。
  - 登录：多个身份时不再先弹选择——`rememberedIdentity`（本机按手机号记住的手动选择，身份没了退到同企业第一个身份）→ 否则并发取各企业 `common/orgDetail` 的 createTime 选最早的，任一取不到改按企业 ID 从小到大，企业内取身份树第一个。只有手动切换成功（切换身份弹层、登录页身份列表）才写缓存 `qianrong_h5_identity_choice`，退出登录不清。自动选中的没有企业端H5权限或切换失败（401 除外）时才切到「选择登录身份」并提示原因。
  - 我的：header 去掉角色 · 用户组行（连同无用的 identity 参数）；切换身份弹层去掉两行说明。
- 测试：login_page_test 改写多身份用例（按创建时间、取不到时间按 ID、缓存优先、缓存失效、别的手机号的缓存、自动选中无权限后手动选并记住、返回表单）；auth_repository_test 加 orgDetail 创建时间、pickLoginIdentity / compareOrgIds、选择缓存；register_page_test 加接口仓库（scene、请求体、缺 projectCode）、RegisterProject、接口模式带 / 不带 projectCode 两条页面用例；profile_repository_test 加 supplement 请求体与 supplementStatus；profile_pages_test / dark_mode_test 改文案断言、补充页改只读与法人手机必填。README、h5-foundation（登录与切换身份、注册、企业信息补充、我的版式、路由表）同步。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建（Jenkins 只发布已提交的 build/web，需本机 `tool\build-web.cmd` 重建后提交）；括号配平、80 列、git diff --check、信息隔离 grep 通过。没有调用注册、发验证码、补充接口（会发短信 / 改数据）。
- 待核对：H5 登录 Token（changeLogin 之前）能否访问 `common/orgDetail`（不能时退到按企业 ID）；注册入口链接是否就是 `?projectCode=` 这个参数名、由谁生成（产业配置的 H5 域名？）；验证码位数；补充接口不传省市区编码时是否清空（现在原样带上）。

## 2026-12-16 ssh｜注册流程、准入 / 授信管理、企业信息补充、发起提货逐行勾选（master/81e753b）

- 需求（用户）：按 Hub `private/taiqian-front/V0.91/乾融H5-12.15更新.html` 完成 ① 登录页新增注册流程 ② 我的新增准入列表、授信列表 ③ 资产新增提货申请、详情库存 / 提货信息页签等。中途补充：接口还没开发的页面先用静态数据，对接时再删。master 干净，pull 到 4634db4。
- 原型核对：Figma 静态画面 118 屏与上一版（仓库原 `docs/乾融H5.html`，b48263e 删除，git 取回）完全相同，差异都在运行时脚本：注册模块（短信注册 → 注册信息弹框 → 我的 3 秒倒计时 → 企业信息补充）、onboarding 模块（准入 / 授信列表、详情、申请），后续补丁把列表去掉了底部申请按钮（申请改从首页，首页 / 融资归合作方）、「我的」入口改名准入管理 / 授信管理、授信筛选简化为审批中 / 生效中 / 已过期 / 未通过；发起提货去掉选择商品弹层，改为商品逐行勾选 + 数量（未选不可提交，超量行内提示），提货记录表带合计。
- 实现：`lib/auth/registration_repository.dart`（只有静态数据 `DemoRegistrationRepository`，不猜接口；注册结果不带 Token，确定后带手机号回登录 `from=register`，登录后进 `/me?handoff=supplement`）；`register_page.dart`；登录页「还没有账号？立即注册」、`initialPhone`。`lib/onboarding/`（ApiOnboardingRepository 对接 PC 同一组 access/financeOrg、credit/financeOrg 列表 / 详情；Demo 静态记录）与 profile 下 admission / credit 列表、详情、`onboarding_widgets.dart`；「我的」加两行入口（按菜单权限显示）、资料不全且未认证时企业信息行「去补充」+ 倒计时；`enterprise_supplement_page.dart`（基本信息 / 工商信息，接口读 system/org/detail、合并后提交 system/org/update，附件只列不上传）。资产：`ApiAssetRepository.supportsStockAndPickup` 改 true，库存 / 可提商品 / 提货记录走静态数据（会话内保存）；`asset_pickup_page.dart` 改逐行勾选。路由 6 个、H5Perms 5 个、上一级登记；对应 dev 菜单 2590–2594（PC 仓脚本）。
- 取舍（未问用户）：授信「审批中 / 未通过」筛选传未声明的 `approvalStatus` 并在前端再过滤；准入 / 授信列表不另传企业条件，靠后端数据范围；注册页企业查询接口模式无（静态目录）；登记状态取字典 regist_status，取不到不可选；资料不全 = 地区 / 地址 / 法人 / 成立日期 / 注册资本 / 实控人 / 经营范围全空。
- 测试：新增 onboarding_test、register_page_test，profile_pages_test 加 3 条，h5_routing_test 路由表与页面用例加 6 页，asset_pages_test 提货用例改写，asset_repository_test 改 supportsStockAndPickup 断言。README、h5-foundation（路由表、注册、企业信息补充、准入管理与授信管理、资产静态数据与提货）同步。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建（Jenkins 只发布已提交的 build/web，需本机 `tool\build-web.cmd` 重建后提交）；括号配平、git diff --check、导入逐个核对、信息隔离 grep 通过。

## 2026-12-11 ssh｜资产详情 SKU明细数量列不带单位（master/fafd532）

- 需求（用户）：根据文档，资产详情-资产明细「SKU明细」表的数量列不要带 KG，数量不用重量单位。master 5a748d7 已最新。
- 核对：模板（`docs/乾融H5.html` Asset SKU table）数量列只写数字（100）；f99cd9d（11-18 对接资产接口）起 H5 把接口 `items[].unit` 拼在数量后（`150.0000 KG`）。
- 实现：`asset_detail_page.dart` 数量单元格只留 `H5Format.quantity(sku.quantity)`（四位小数不变）；`AssetSku.unit` 仍解析，不再显示。演示仓库白虾1 加 `unit: 'KG'` 模拟接口，`asset_pages_test` 展开后断言页面无「KG」；h5-foundation 资产详情一节补一句。
- 未动：融资申请页 SKU明细（本来就不带单位）、还款 / 解押商品行里的「件」等单位。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；git diff --check、信息隔离 grep 通过。
- 追问（同日）：用户再提同一需求。master `fafd532` 已最新，`asset_detail_page.dart` SKU 表数量列只有 `H5Format.quantity`，`lib/pages/asset/` 别处也没有拼 `unit`。线上仍显示 KG 是因为已提交的 build/web 最后由 `82645d6`（12-09）构建，含 f99cd9d 起的拼单位逻辑，而 Jenkins 只发布已提交的 build/web。无代码改动；待用户本机 `tool\build-web.cmd` 重建后提交 build/web 并推送。

## 2026-12-10 ssh｜资产列表搜索框提示改为「搜索资产编号」，与融资列表一致（master/5a748d7）

- 需求（用户）：资产列表顶部搜索输入框的提示词改为「搜索资产编号」，和融资保持一致。master c8adcd1 已最新。
- 核对：模板资产列表静态稿（Figma 1:1544 / 1:1587 / 1:1630 / 1:1673）写的是「资产标识（资产编号）」，H5 原样照搬；融资列表是模板运行时脚本 `qnFinanceList` 把 `#finance-query` 的 placeholder 改成「搜索资产编号」，H5 融资列表已是这句。两边搜的都是资产编号（资产 `assetBizNo` 模糊查询）。
- 实现：`asset_list_page.dart` 的 `H5SearchBar.hintText` 改为「搜索资产编号」；`asset_pages_test` 列表用例断言同步；h5-foundation 资产列表一节补提示文字与来由。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；git diff --check、信息隔离 grep 通过。

## 2026-12-09 ssh｜资产详情按模板：资产信息卡展开 / 收起，内嵌质押 / 解押分段（master/c8adcd1）

- 用户追问：按 `乾融H5.html#/asset-detail?asset=FBIU5835865` 调了吗，顶部没看到三个 Tab，还应有展开功能，下面是质押 / 解押两个 Tab。
- 核对：源码 befc6d6 起已有顶部三个 Tab，但仓库里的 `build/web` 最后一次构建是 82645d6（12-09 09:37，同事提交），`main.dart.js` 里查不到「库存信息」「提货信息」「可申请金融产品」（中文按 `\uXXXX` 转义搜）——之后 0aa3f20～befc6d6 的源码改动都没进构建产物；用户看构建产物 / 部署版就看不到。
- 模板细节：Figma 画面 1:3788 只有三个 Tab + 资产信息 / SKU明细 / 融资信息三块 + 「质押 / 解押信息 查看详情」入口，但模板运行时脚本 `qn14AssetDetail` / `qn14InlinePledge` 会改写：资产信息卡标题行加「展开 / 收起」（默认收起，只留资产编号、资产价值；展开后是 metadata + SKU明细 + 融资信息小节，入口去掉），卡片下方内嵌「质押信息 / 解押信息」分段（`.qn14-pledge-tabs`：底 `--line`、内边距 4、圆角 12，段高 36、圆角 9，选中白底 + `0 1px 4px #1523460a` + 主色），内容克隆自质押 / 解押页（1:4126 / 1:4192）。之前只照 Figma 静态画面做，漏了运行时这两处。
- 实现：`_AssetInfoTab` 一张卡 + `_AssetInfoHeading`（资产信息 + 状态 pill + 右侧展开 / 收起 + 旋转箭头，整行可点）+ `_AssetSubsection`；`_InlinePledgeModule` + `_PledgeSegmentTabs`；展开态、分段、pledge future 放在页面 State（切顶部 Tab 保持）。未融资不请求（演示仓库对未融资会抛错），两段显示暂无；无 `finance:asset:pledge:H5` 不显示模块（新增可选 `session` 参数便于测试）。`asset_pledge_page` 抽出 `AssetPledgeContent` / `AssetUnpledgeContent` 共用，独立页保留。调色板加 `segmentShadow`（蓝白 / 蓝黑同值，模板没给暗色版）。
- 取舍（未问用户）：融资状态 pill 放在「资产信息」后面（模板标题行没有状态，H5 原有，保留）；单据类型、外币价值 / 汇率收起时也显示（属于编号 / 价值本身）；进口服务商、可申请金融产品随 metadata 进展开区。
- 测试：asset_pages_test 改 / 增 5 条（默认收起、展开后 SKU / 融资、分段切换、未融资不请求、已融资解押记录、无权限不显示、复制用例先展开）。README、h5-foundation 同步（顺带修正「接口模式无 Tab」「库存、提货入口暂不显示」两处过期描述）。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；括号配平、80 列、git diff --check、信息隔离 grep 通过。

## 2026-12-09 ssh｜资产详情接口模式也显示三个 Tab，库存 / 提货先暂无数据（master/befc6d6）

- 用户问资产详情为何没有模板的三个 Tab（结论：库存、提货无接口，接口模式原本隐藏 Tab；dev swagger 2026-12-09 仍无资产库存 / 提货接口），选方案 1：库存和提货先显示暂无数据。
- 实现：`AssetDetailPage` 去掉「没有库存 / 提货能力就不显示 Tab」分支，三个 Tab 一直显示（H5PageTabBar）；`supportsStockAndPickup` 为 false 时库存、提货 Tab 用 `_NoDataTab`（H5EmptyState「暂无数据」），不请求、不出发起提货；演示模式不变。列表「发起提货」照旧不显示。
- 未改：质押 / 解押入口仍只在有融资信息时出现（用户未答是否放开）。
- 测试：asset_pages_test 两条接口模式用例改为三个 Tab 可见、点库存 / 提货显示暂无数据且未出现「该功能暂未开放」、无发起提货。docs 同步。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；括号配平、git diff --check、信息隔离 grep 通过。

## 2026-12-09 ssh｜退出登录确认框按 UI 模板调整（master/0bd83f1）

- 需求（用户）：退出登录确认框也按模板调整。master 1da1d84 已最新。
- 模板「退出登录 · 二次确认」20:7054 / 20:7164：遮罩蓝白 rgba(0,0,0,.36)、蓝黑 .54；弹框 350 宽（430 屏左右 40）、圆角 24、内边距 24 且上方多 16；标题 20 粗、说明 14 次要色、间距 8 / 24；按钮 52 高圆角 16，取消描边、确定主色。「取消融资 · 二次确认」也是同一套。
- 实现：调色板新增 `scrim`（light 0x5C000000、dark 0x8A000000，构造 / copyWith / lerp 都补）；`showH5Confirm` 新增 `style: H5ConfirmStyle.template`（默认 standard 不变），只有退出登录用。取消融资、申请解押两处确认框未动。
- 测试：profile_pages_test 加一条（标题 20、取消为 OutlinedButton 且 52 高、遮罩色为 scrim、取消后仍登录）。docs 同步。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；括号配平、git diff --check、信息隔离 grep 通过。

## 2026-12-09 ssh｜切换身份弹层按 UI 模板调整（master/1da1d84）

- 需求（用户）：切换企业弹层也按模板调整。master 73e1fb6 已最新。
- 模板「切换企业 · 底部弹层」1:5542：圆角 28、拖动条区 24（36×4 分隔色）、标题栏 44（18 粗 + 收起 chevron 22）、两行说明 13 次要色（上 4 下 8）、选项行间 8：64 高、内边距 16、圆角 16，左 20 对勾槽 + 企业名 16，当前浅主色底 +「当前」，其余箭头 16；底部 16 + 安全区。
- 实现：`showIdentitySwitchSheet` 关掉主题拖动条、弹层自画；去掉 DraggableScrollableSheet，改为高度随内容（最高 85%，ListView shrinkWrap）；左右 24；标题仍「切换身份」，说明改两行（第一行新增「一个手机号可绑定多个企业身份」，第二行沿用）。`IdentityPicker` 新增 `optionStyle` / `shrinkWrap`（默认不变，登录页仍分组卡片）；`_IdentityOption`：企业名 16（当前中粗）+ 角色 · 用户组 13 次要色（角色单独一个 Text，管理员仍带「无角色」标签），忙碌时转圈。
- 取舍：模板按企业列，这里一个身份一行（同企业多角色时企业名重复、下面一行区分角色），不做企业分组；标题沿用「切换身份」；身份多于 6 个的搜索框保留。
- 测试：profile_pages_test 加弹层样式一条（两行说明、只一个对勾、无分组图标、当前行 ≥64、收起）；原切换流程测试不变。docs 同步。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；括号配平、git diff --check、信息隔离 grep 通过。

## 2026-12-09 ssh｜企业信息页按 UI 模板调整（master/73e1fb6）

- 需求（用户）：企业信息页也按模板调整。master b0ba8e5 已最新。
- 模板「企业信息」1:5682：卡片内边距 20、卡片间 16；企业名 20 粗、图标框 40 圆角 12；信用代码标签 14 / 取值 16 常规，名称与信用代码间 20；管理员 / 法人标题下 12，行高 44（标签 14、取值 16 常规），分隔线上下各 20。
- 改动：`enterprise_info_page.dart` 按上述调整，人员行抽成 `_PersonRow`（H5InfoRow fontSize 16 / labelSize 14 / w400 / verticalPadding 10）；字段与数据来源不变。profile_pages_test 加人员行 44 高断言；docs 同步。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；git diff --check、信息隔离 grep 通过；模板解析临时文件已删。

## 2026-12-09 ssh｜质押 / 解押信息页按 UI 模板调整（master/b0ba8e5）

- 需求（用户）：质押信息和解押信息页也按模板调整。
- 同步：master 0aa3f20 已最新。
- 模板：「质押信息」1:4126、「解押信息」1:4192（蓝白；蓝黑只换颜色，H5Palette 已对齐）。
- 改动：新增 `widgets/h5_page_tab_bar.dart`（`H5PageTabBar`：随页面边距、下方留 12、Tab 高 52、`H5ShortTabIndicator` 32×3 圆角主色）；质押 / 解押页与资产详情（演示模式三 Tab）都换用它。质押：内容顶 32→8、标题下 12、质押商品前 20、商品卡名称 / 规格居中且与数量区间 16。解押：顶 32→8、卡片间 16、标题下 12、还款金额行 32（verticalPadding 1）+ 下方 4、表格前 16，表格 132:98:112、表头 / 正文 / 合计 32 高、合计值 14 中粗。`H5MiniTable` 新增可选 `headerPadding` / `cellPadding` / `emphasizeSummaryTotal`（默认不变，别处不受影响）；资产详情 SKU 表改为表头 32 / 正文 36。
- 取舍：质押流水号（模板没有、现有内容）保留；资产详情 Tab 一并换短指示条（同一模板口径，演示模式才显示）。
- 测试：h5_widgets_test 加 Tab 栏（Tab 高、指示条、下方 12）与表格内边距 / 合计加粗两条。docs 同步。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；括号配平、git diff --check、信息隔离 grep 通过；模板解析临时文件已删。

## 2026-12-09 ssh｜按 UI 模板调整资产列表、资产详情、我的（master/0aa3f20）

- 需求（用户）：参考新加的 `docs/乾融H5.html`（UI 模板），按现有内容优化资产列表、资产详情和「我的」的样式与交互，其它不管；模板有而现在没有的内容不加。
- 同步：master 快进到 880a341（用户提交的 build/web 与模板）。
- 模板：Figma 导出，`window.FIGMA_SCREENS` 118 屏（蓝白 / 蓝黑各一），用到「资产列表」「资产详情 · 资产明细」「我的 · 未认证 / 已认证 / 认证失败」「退出登录 · 二次确认」「切换企业 · 底部弹层」。颜色令牌（qr4-*）与现有 H5Palette 完全一致，差的是间距、行高和结构。
- 改动：
  - 资产列表卡片：首行与资产价值行、资产价值行与信息行之间 8→12，资产价值行 30→32，提货区分隔线上下 12。
  - 资产详情：内容顶部 12→8、卡片间 12→16；资产信息标题下 12，资产价值行高 32（verticalPadding 1），外币 / 汇率之后留 12 再接形成时间等；SKU 表 102:54:70:116 分列（`H5MiniTable.flexes`，新参数，不传仍等宽，别处不受影响）；融资信息标题下 8，分隔线后 44 高入口，「查看详情」13 中粗 + 14 箭头。
  - 我的：切换身份移到顶栏右侧（`H5IdentitySwitchAction`，`H5AppShell` 只在我的 Tab 且已登录时显示；卡片不再可点）；企业卡片内边距 16×24、垂直居中，认证状态紧跟企业名，名称与登录账号间 8；与服务卡片 24、与退出 20；企业信息行已认证显示「查看企业」；新增登录用户行已认证「可管理」、未认证「认证后可用」+ 标题次要色 + 0.52 透明（`H5ListTile.titleColor` 新参数）；图标改 person_outline；退出确认框改「取消 / 确定」（主色，不用红色危险按钮）。
- 取舍（未问用户）：顶栏文案保留「切换身份」（模板是「切换企业」，但这里切的是企业 + 角色，弹层标题也是切换身份）；切换弹层不改（模板只按企业列，内容模型不同）；「新增h5登录用户」文字不改（进去的页面标题同名）；角色行、底部说明保留（现有内容）；帮助入口、库存 / 提货 Tab 内容等模板有而接口模式没有的不加；质押 / 解押信息页、企业信息页不在范围内未动。
- 测试：profile_pages_test 退出改点「确定」、认证后断言「查看企业」「可管理」、新增顶栏切换入口只在我的页 / 卡片不可点；h5_widgets_test 加 flexes。docs/h5-foundation.md 同步。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；括号配平、git diff --check、信息隔离 grep 通过。模板临时解析文件已删。

## 2026-12-09 ssh｜资产融资状态颜色跟后台字典；详情「可申请金融产品」（master/2286938）

- 需求（用户）：资产详情「申请金融产品」改为「可申请金融产品」；资产列表第一行右侧的融资状态值按后台样式颜色同步着色。
- 同步：master feaae95 已最新。
- 理解：后台样式 = 字典 `asset_financing_status` 的回显样式 `listClass`（PC 资产列表状态列 dict-tag 按它给 el-tag 上色）。
- 实现：`DictionaryOption` + `DictionaryRepository.options`（`ApiDictionaryRepository` 的 labels / options 共用一次请求，成功且非空才缓存，失败回内置）；`parseDictionaryOptions` 读 listClass / cssClass；`ApiAssetRepository._statusStyles` 与列表 / 详情请求并发取样式，`parseAssetSummary(statusStyles:)` → `AssetSummary.statusStyle`；`AssetPalette.toneOfStyle`（primary→active、success→positive、warning→warning、danger→danger、info/default→neutral，认不出 null）与 `statusToneOf`（有样式按样式，否则内置 statusTone），`AssetStatusText` 用它，列表与详情都生效。详情标签改「可申请金融产品」。
- 测试：dictionary_repository_test 加三条（解析样式、共用请求、回退不缓存）；asset_repository_test 加列表 / 详情 statusStyle；h5_widgets_test 加映射、回退与卡片胶囊颜色。docs/h5-foundation.md 同步。
- 取舍：用 H5 调色板的同档颜色而不是照抄 PC 色值（深色模式也能用）；cssClass 只解析不用；状态名称仍用内置（含部分解质押），只同步颜色。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；git diff --check、信息隔离 grep 通过。

## 2026-12-09 ssh｜详情页关键字段复制图标（master/feaae95）

- 需求（用户）：H5 详情页的关键字段也加上复制图标（接上一条列表复制）。
- 同步：master 85a72e3 已最新。
- 范围（关键字段 = 编号、流水号类）：资产详情——资产编号（货柜号 / 提单号等）、借据号，演示模式提货记录的预提货流水号与资产编号；质押 / 解押信息——借据号、中登登记编号、质押流水号、每条解押记录的还款 / 预提货流水号；融资详情——资产编号；已放款详情——借据号、资产编号。未加：还款记录页、还款结果页（不是详情页），企业信息页的统一社会信用代码（「我的」里的企业信息，不在业务详情范围）。
- 实现：`H5InfoRow` 加 `copyable`（取值后跟 H5CopyButton，高度取该字号行高，取值空或「—」不显示，不触发整行 onTap）；`InfoRowData` 加 `copyable` 并由 `InfoRows` 传下去；融资详情的局部 `row()` 加 `copyable` 参数；H5CopyButton 加 `height` 参数。提示文案为「<标签>已复制」。
- 测试：h5_widgets_test 加信息行 copyable 一条；asset_pages_test 加 API 模式资产详情仓单号、借据号复制一条（skipOffstage: false 计数）。docs/h5-foundation.md 同步。
- 注意：带复制图标的行，取值右边缘比其它行往左缩 28px（图标占位）。
- 验证：无 Flutter，analyze / test / build-web 未运行，build/web 未重建；git diff --check、信息隔离 grep 通过。

## 2026-12-09 ssh｜列表资产编号复制图标；放款日期只到日；部分解质押（master/85a72e3）

- 需求（用户，与 PC 同一轮）：H5 两个业务数据列表的关键字段旁加小图标，点击复制；详情和列表 label 是「XX日期」的不要时分秒、「XX时间」才显示；PC 资产融资状态 partially_released 显示「部分解质押」。
- 同步：master 干净，pull 到 89a1c4f（同事 kimi 12-07~08 融资提交）。
- 「两个业务数据列表」按资产列表、融资列表理解，关键字段取卡片顶部的资产编号（两张卡片都只有这一个编号类字段）。
- 核对日期：只有资产详情「放款日期」带时分秒（_readDateTime），改为 _readDate；质押登记日期、解押记录还款 / 预提货日期、融资放款日期、首页还款日期、计划出库日期本来就只到日；「资产形成时间」照常带时分秒。
- 实现：新增 `widgets/h5_copy_button.dart`（H5CopyButton：14px copy_rounded、28×26 点击区，InkResponse 吃掉点击不进详情，Clipboard.setData 后提示「X已复制」，空值或「—」不显示）；资产卡片编号旁按单据类型提示（提单号已复制等），融资卡片提示资产编号已复制。AssetDict / FinancingDictionaries 加 partially_released「部分解质押」，资产状态色同部分质押（warning）。测试：h5_widgets_test 加复制图标两条（含卡片点复制不进详情）；asset_repository_test 放款日期带时分秒断言只到日。docs/h5-foundation.md 同步。
- 验证：服务器无 Flutter，analyze / test / build-web 未运行；build/web 未重建（Jenkins 发布已提交的 build/web，需本地 `bash ./tool/build-web.sh` 后提交）。git diff --check、信息隔离 grep 通过。
- 待验：微信内置浏览器里剪贴板写入是否可用（Flutter Web 先走 navigator.clipboard，失败退回 execCommand；失败时提示「复制失败，请稍后重试」）。

## 2026-12-04 ssh｜资产列表传 financingOrgId；修复刷新 /assets 变 /assets/（master）

- 需求：资产列表加 financingOrgId = 当前登录企业 orgId；刷新 /assets 变 /assets/。
- 现场（dev 部署，curl 只读）：/h5/assets → 301 Location http://dev-qianrong.ftechain.com/h5/assets/ → 404（nginx 默认页）；/h5/assets/123 与 /123/pledge 直接 404；/h5/assets/FontManifest.json 200。与仓库 conf/nginx.conf 推演一致：location /h5/ 的 `$uri/`（test_dir）命中构建产物 assets 目录 → 改写为无斜杠 uri → static 模块对目录 301 加 /；`^~ /h5/assets/` 的 try_files $uri 对目录不算命中 → =404。301 的 http scheme 来自容器 nginx 自己的绝对重定向（Ingress 终止 TLS）。
- 实现（master/be2c09e）：
  - asset_repository：构造加 enterpriseId 取值函数（默认 AppSession.instance.enterpriseId），fetchAssets 必带 financingOrgId，空则 401；loan_detail_page 的按编号找资产同样受影响（同一企业，合理）。
  - nginx：`location = /h5/assets { rewrite ^ /h5/index.html last; }`；`^~ /h5/assets/` 改 try_files $uri @h5_asset_route；@h5_asset_route 里带扩展名 return 404，否则 rewrite 到 index.html（走 = /h5/index.html 的防缓存头）。资产文件 NOTICES 无扩展名但是文件，先被 $uri 命中，不受影响。
  - 路由：redirect 开头去掉末尾 /（`/+$`），保留查询参数；浏览器缓存的旧 301 打开 /h5/assets/ 后会回到 /assets。
- 待：服务器 nginx 配置更新（是否随镜像自动下发未知）；build/web 未重建；nginx -t 未跑（本机无 nginx）。
- 验证：无 Flutter，未 analyze / test；web_build_contract_test 的 /h5/assets/ 段正则（no-cache、无 immutable / expires）人工核对仍满足。

## 2026-12-04 ssh｜权限改按 getInfo 的 permissions（:H5 权限字符），不再调 getRouters（master）

- 现象：用户贴的 H5 用户 getRouters 有「企业端H5」根，但 name 为 Home / Finance / Assets / Me / `/` / Assets/:assetId（路由名称为空时按路径首字母大写），对不上 H5MenuNames → landingPath 落空 → /forbidden 显示「当前账号没有企业端H5权限」。
- test 只读核对：菜单 routeName 完好（H5 前缀），超级管理员 token 的 getRouters 名称全对；普通角色那条查询不带 routeName（推断）。getRouters 本就不带 perms，原约定的 `XX:XX:XX:H5` 权限字符用不上。
- 用户决定：改用 getInfo 的 permissions，getRouters 不调。
- 实现（master/5ad563e）：H5Perms 按 test 现状写死权限字符（资产详情是 asset:info:detail:H5），Tab 分组任一命中即有 Tab；parseH5Permissions 只留 `:H5` 结尾与 `*:*:*`；getInfo 的 permissions 在响应顶层（不在 data）；会话字段改 h5Perms，旧 permissions 忽略；AppSession.allowsMenu / allowsAnyMenu → hasPermission / hasAnyPermission，H5ShellTab.menuName → permissions。测试、README、docs 同步。
- 待验：H5 用户 changeLogin 后 getInfo 的 permissions 是否按身份返回；dev 的 H5 菜单 perms 未补。
- 验证：无 Flutter，未 analyze / test / build-web；build/web 未重建。

## 2026-12-04 ssh｜我的页企业信息与认证状态改调 system/org/detail，切换企业重新查（master）

- 需求（用户）：① 我的页点企业信息调 qianrong 的企业详情接口；② 认证状态是否调了 /system/org/detail/{id}（按企业，esignAuthStatus 0 未认证 / 1 已认证），每次切换企业都要调一次取自己的认证状态。
- 同步：master 102db34 已最新。
- 核对现状：认证状态调的是 common/orgDetail/{orgId}（读 data.sysOrg.esignAuthStatus），不是 system/org/detail；企业信息在接口模式下 fetchEnterpriseProfile 直接报「该功能暂未开放」，已认证点企业信息只提示「企业已完成实名认证」；切换身份后「我的」页只 setState 不重新请求，显示的仍是上一家企业的认证状态（缺陷）。
- dev swagger：system/org/detail/{id}（企业基础信息详情）返回 data 为 object 未声明字段；PC 读法为 data 自带 id 即企业本身，否则取 data.sysOrg，H5 照抄。
- 实现（master/129d92e）：ProfileApiPaths.orgDetail 改 system/org/detail；新增 orgOfDetail / enterpriseProfileOfOrg（orgName、socialCreditCode、legalName / legalPhone / legalIdNumber、orgAdminName / orgAdminPhone，缺省「--」）；ApiProfileRepository.fetchEnterpriseProfile 调同一接口；ProfilePage 记 token|enterpriseId，变化即重新 fetchEnterprises（只刷权限不重复）；已认证点企业信息一律进企业信息页（不再按 supportsEnterpriseManagement 只提示）。测试：profile_repository_test 路径改新接口并补平铺数据、企业信息映射用例；profile_pages_test 新增切换企业后重新查询。README、docs/h5-foundation.md 同步。
- 注意：企业信息页路由需「企业端H5」菜单有 H5EnterpriseInfo 权限，没有会进暂无权限页（原有设计）；H5 用户 token 能否访问 system/org/detail 未验证（PC 端接口）。
- 验证：无 Flutter，未 analyze / test / build-web；括号配对、git diff --check、信息隔离 grep 通过。build/web 未重建。

## 2026-12-03 ssh｜去掉 defaultAuthorize，只按 getRouters 判断（master）

- 需求（用户）：H5 不再调 defaultAuthorize，直接用 getRouters 判断：有 `meta.title` 为「企业端H5」的路由才有权限，没有即无权限；里面的数据一一匹配。用户贴了 getRouters 返回（含 test 上新加的 4 个列表占位），H5 树下 31 个路由名与 H5MenuNames 一一对应。
- 同步：master 26244b3 已最新。
- 身份来源：去掉 defaultAuthorize 后没有其它接口给身份，登录恢复原来的身份树流程（同事暗色模式版本 a84e284 的 login_page 为底）：loginIdentityTree → 一个身份直接 / 多个身份选择 → changeLogin → 用新 Token 调 getRouters；没有「企业端H5」提示无权限不进入（多身份时留在选择步骤可换身份）。
- 实现（master/102db34）：删 authorizeDefault、parseDefaultAuthorization、H5Access.systemId；根路由只按 `meta.title == 企业端H5` 找（不再认 name `H5`）；切换弹层不再按 systemId 过滤（是否有权限交给 getRouters）。login_identity.dart 回到同事版本。测试：login_page_test 以同事版本为底，加 getRouters 断言、单身份无 H5、多身份选到无 H5 留在选择步骤再换一个；auth_repository_test 删 defaultAuthorize 两条，getRouters 用例加「name 是 H5 但标题不是」返回 null。README、docs/h5-foundation.md 同步。
- 验证：无 Flutter，未编译、未跑测试；lib / test 已无 defaultAuthorize、systemId 规则残留；git diff --check、信息隔离 grep 通过。

## 2026-12-03 ssh｜合并后打包失败修复（master）

- 问题（用户）：本地 `tool/build-web.cmd` 报错：找不到 `signing_callback_page.dart`、`H5RoutePaths.signingCallback / esign` 不存在、forbidden_page 里 `H5Colors` 未定义。
- 原因：4270204 之后同事在 master 上删了签署回调页、e签宝占位页（签署页自己承接回调），并上了暗色模式（`H5Colors` 换成 `context.h5` 调色板，`dark_mode_test` 扫源码禁止 `H5Colors`）；合并提交 e5ce6d0 保留了我这边对这三处的引用。我写代码时这些改动还没推上来，服务器无 Flutter 也没编译出来。
- 合并另有两处丢失：首页标题栏的主题切换按钮（shell 取了我这边的 build）、h5_shell_test 里同事的「tab highlight fades in place」测试（被我的权限分组替换）。
- 修复（master/26244b3）：router 去掉 signing_callback_page 引用与两条权限映射；ForbiddenPage 改 `context.h5.brandSoft / accent / textSecondary`（同 NotFoundPage）；shell 补回 `if (currentIndex == homeTabIndex) H5ThemeToggleButton()`；测试补回高亮用例；文档去掉「e签宝回调」。
- 另发现：e5ce6d0 里 `build/web` 只剩 26 个文件、没有 `main.dart.js`（像是失败的构建清空后被一起提交），master 现在的 `build/web` 不能发布，需用户本地构建成功后提交。
- 验证：无 Flutter，未编译、未跑测试；按报错逐项核对，lib / test 已无 `H5Colors`、`signingCallback`、`esign` 路由引用；git diff --check 通过。

## 2026-12-03 ssh｜登录后默认身份与企业端H5菜单权限（master）

- 需求（用户）：H5 登录后与 qianrong 一样取菜单：调 defaultAuthorize，`context.systemId` 固定等于 1（与后端约定写死）才有权限；再调 getRouters，只有「企业端H5」的才有权限，后台没勾选没返回即没有该页面权限。
- 同步：master 72e7fdc（上游有一批同事提交：融资、首页、构建脚本、Flutter 3.44.6）。
- 核对：getRouters 只返回 name / path / hidden / meta.title，不带 perms，F 类按钮不返回；所以 H5 按路由名称（H5Home、H5AssetDetail…）判断，`:H5` 权限标识只在管理系统 / 后端用。用 PC token 只读调过 getRouters 看结构；defaultAuthorize 会改 token 的身份，没用用户 token 调。
- 实现（master/4270204）：
  - `auth/h5_permissions.dart`：H5Access（systemId '1'、无权限文案）、H5MenuNames（31 个路由名）、H5Permissions、parseH5Routers（按 name `H5` 或标题「企业端H5」找根，收集整棵树名称，没有根返回 null）。
  - 登录：app/login → defaultAuthorize `{systemId: 1}` → parseDefaultAuthorization（contextSelected 非 true 或 systemId ≠ 1 抛无权限；context 转 LoginIdentity，roleId 空即管理员）→ getRouters → 无「企业端H5」不进入 → signIn 带权限 → 进第一个有权限的 Tab。登录页不再有「选择登录身份」步骤。
  - 切换身份：弹层只列 systemId 1 的身份；changeLogin 后用新 Token 取 getRouters，新身份没有企业端H5则提示并保持原身份。
  - 会话持久化权限；启动时 refreshSessionPermissions 再取一次（失败保留旧值，没有企业端H5则置空）。
  - 路由：H5RouteAccess.byPath（页面 → 菜单名，任一命中即可），redirect 统一拦截到新 `/forbidden`（ForbiddenPage：有可去的 Tab 显示「返回首页」，否则「重新登录」）；refreshListenable = AppSession；`/` 与登录后进第一个有权限的 Tab。底部 TabBar 只显示有权限的 Tab，只剩 1 个时不显示（H5TabBar 断言至少 2 项）。
  - 测试：auth_repository_test +4（接口 + systemId 判断用用户给的样例 + 无 H5 树 + 权限持久化）、login_page_test 改写（无身份步骤，非 1 系统 / 无 H5 树两条）、h5_shell_test +3（只显示有权限 Tab、无权限页跳转与返回、权限清空后重新登录）。README、docs/h5-foundation.md（登录与切换身份、新增「菜单权限」）同步。
- 取舍（未问用户）：defaultAuthorize 请求带 `systemId: 1`（PC 选了系统时也这样传，多系统账号直接落到企业端H5），返回后仍判断 systemId；Tab 只要返回了就显示（勾任一子菜单 Tab 也会返回），列表占位不单独控制 Tab；融资二级页能一一对应的按菜单判断（预申请、授权书、已放款详情、还款记录、申请解押、申请还款 / 确认 / 结果），未放款详情、提交结果、签署、e签宝回调只看融资 Tab；页内入口不隐藏，点进去进暂无权限页；会话里没有权限（演示、测试直接登录、升级前会话未刷新）时不限制。
- 验证：服务器无 Flutter，analyze / test 未运行，build/web 未重新构建（Jenkins 发布的是提交里的 build/web，需本地 `tool/build-web` 后提交）；git diff --check、信息隔离 grep 通过。
- 待核对：H5 登录 token 调 defaultAuthorize / getRouters 是否放行；带 systemId 1 时后端行为；资产接口是否还校验旧的 finance:asset:list / query（test 上已改成 :H5 版本）。

## 2026-11-25 ssh｜新增h5登录用户对接新增用户接口（master）

- 需求（用户）：H5 新增登录用户，直接调 PC（qianrong）新增用户接口，用户类型固定企业用户，新增的都属于当前企业；作为 H5 企业管理员给下属开账号的入口，不用登管理系统。
- 依据：dev swagger `POST /system/user`（SysUser，userType 00/01/02/03）；PC `organization/user/template/handleDetail.vue` 新增时 password = encode(手机号后 6 位)、status 0、nickName = userName、postIds []；校验 userName ≤20 且仅中文字母数字下划线、手机号 1[3-9]。
- 实现（master/bc47784）：ProfileRepository 加 `createsOperators` / `createOperator`；接口模式 fetchOperators 返回空（只新增），逐行 POST system/user（orgId 当前身份企业、userType 03）；页面成功行移出、失败行显示接口原因，全成功后提示并留一空行；名称加字符校验、手机号改 1[3-9]；我的页入口在接口模式放开（仍需企业已认证）。演示模式整表保存不变。测试：payload、请求、页面成功 / 失败各一。
- 前端不按角色拦截，以接口权限为准（用户 2026-11-25 确认）；H5 token 能否调 system/user 未验证。
- 验证：无 Flutter，analyze / test 未运行；括号配平、信息隔离 grep 通过。

## 2026-11-25 ssh｜我的页认证状态改取企业详情（master/215c471）

- 用户问「我的」页认证状态怎么来的：原为 GET system/orgAuth/list 认证记录列表，按认证对象 = 企业名称（找不到取企业类认证）、最新一条的 authStatusName 关键词推断。用户要求改为调企业详情。
- 改为 GET common/orgDetail/{orgId}（orgId 取当前身份，路径编码），读 data.sysOrg.esignAuthStatus：1 已认证，0 / 缺失未认证；删除列表推断逻辑；测试改为 orgDetail 用例；README、docs/h5-foundation.md 同步。
- 核对：dev swagger 企业信息基础表 esignAuthStatus「0未认证，1已认证」；用 PC 临时 token 只读调一次（广东福百盛 esignAuthStatus=1，int，id 为字符串大整数）。H5 用户 token 能否访问该接口未验证。
- 接口模式下不再出现「认证中 / 认证失败」（接口只有 0 / 1）。
- 验证：服务器无 Flutter，analyze / test 未运行，只做括号配平；用户本地自行打包推送。

## 2026-11-23｜ssh｜资产质押 / 解押信息、企业实名认证对接接口

- 同步：master 已最新（f99cd9d）。用户说「dev 分支」，仓库只有 master，询问后用户确认就在 master 上做；接口按 dev 后端 swagger。
- 实现（master/4904ab0）：见 Hub iterations 当日条目。要点：质押页两个接口并发（pledge/{id}、release/{id}），PledgeRecord 可空，解押按 releaseType auto / manual 映射还款 / 预提货；supportsPledgeAndPickup 改为 supportsStockAndPickup，质押入口两种模式都显示；ApiProfileRepository（orgAuth/list 判认证状态、eqb/launchOrgAuth 跳 e签宝，redirectUrl 为本站 /me）；platform/browser 条件导入。
- 取舍：authStatus 取值未注明，按 authStatusName 关键字判断；新增「认证中」状态；接口模式企业信息、操作员暂不可用（提示）；当前窗口跳转 e签宝。
- 待核对：authStatus / authStatusName 实际取值；orgAuth/list 对企业用户是否只返回本企业；launchOrgAuth 的 orgId 是否就是身份树的企业 ID；e签宝回跳是否带参数。
- 另发现（未改）：nginx `location ^~ /h5/assets/` 只找静态文件，H5 资产路由 `/h5/assets/...` 刷新会 404。
- 验证：未运行 analyze / test（本机无 Flutter）；括号配平、git diff --check、信息隔离 grep 通过。

## 2026-11-18｜ssh｜资产列表、详情对接资产接口

- 同步：master 已最新（f71ffa1）；参考仓 tq-plus test 分支已最新，资产对接代码在 origin/dev，只读 git show，未切分支。
- 实现（master/f99cd9d）：见 Hub iterations 当日条目。要点：ApiAssetRepository + parseAssetPage / parseAssetDetail；AssetSummary 改接口字段（id、billType、statusCode、人民币 / 外币价值）；AssetDict 内置单据类型、融资状态名称；supportsPledgeAndPickup 控制库存 / 提货 / 质押入口；列表分页加载。
- 取舍：只接列表、详情两个接口（用户口径）；字典不另请求接口，内置名称；无接口的功能在接口模式隐藏而不是显示演示数据。
- 待核对：字典中文名（尤其 partially_pledged）；assetBillType 与 assetType 哪个是最终字段；列表是否需要 menuPerm。
- 验证：未运行 analyze / test（本机无 Flutter）。

## 2026-11-18｜ssh｜对接短信登录、身份树与切换身份

- 同步：master 已最新（45dee66）；参考仓 tq-plus 当前 test 分支同步已最新，只读。
- 实现（master/f71ffa1）：见 Hub iterations 当日条目。要点：ApiClient 体内 code 判错 + Bearer；login_identity 解析身份树并按企业分组；登录多身份时页内第二步选择；我的页「切换身份」底部弹层；AppSession 持久化（session_storage 条件导入，Web 用 localStorage）。
- 取舍：手机端不画树，按企业分组列表；切换不再弹确认框（点一行即切，失败保持原身份）；验证码 4-6 位。
- 待核对：login / changeLogin 返回的 Token 字段；app/login 后是否已带默认身份。
- 验证：未运行 analyze / test（本机无 Flutter）。

## 2026-11-11｜ssh｜接入 ssh 并实现登录、资产、我的（演示数据）

- 接入：`/home/cc/dh/tq-plus-h5`，从 GitHub 同步 master 已最新（2fcdb27）。手动建立五项挂载与 `.git/info/exclude`，五项 check-ignore 命中。
- 分工：二人协作，用户负责登录、资产模块、我的页面；首页、融资由另一位开发。原型为 Hub `private/taiqian-front/V0.9/V16 乾融企业端H5.html`（login / assets / asset-detail / pledge-info / pickup / mine / esign / ent-info / user-add 九屏）。
- 已有基础：go_router `StatefulShellRoute.indexedStack`、`ApiClient`（同源 `/api/`、统一 `ApiException`）、`AuthRepository` + `DEMO_AUTH` 演示开关、H5 控件封装（Button/Card/ListTile/TextField/NavigationBar/TabBar/PageScaffold）、断点与主题。
- 实现（master/45dee66）：
  - 登录改为原型的短信登录：手机号 + 4 位验证码 + 协议勾选，60s 重发倒计时；`AuthRepository` 改为 `sendLoginCode` / `login(phone, code)`，Api 实现暂定 `auth/sms-code`、`auth/login`，待接口文档确认。新增 `AppSession`（手机号、当前企业）。
  - 资产 Tab（`/assets`）：资产编号搜索、卡片（类型标签/状态/价值/形成时间/核心企业/已解押数量）、部分解押可「发起提货」。详情 `/assets/:no?tab=`：资产明细、库存信息（商品名搜索、导出占位、横向滚动台账）、提货信息（含发起提货入口）。`/assets/:no/pledge` 质押/解押两 Tab。`/assets/:no/pickup` 发起提货：日期选择、底部弹层勾选商品、数量校验 1..min(解押可用, 入库可用)，提交后回到详情提货信息 Tab。
  - 我的：企业名 + 切换企业弹层、手机号脱敏、企业信息行按认证状态（实名认证/已认证/认证失败）跳 e签宝占位页或企业信息页；未认证时「新增h5登录用户」置灰提示；操作员卡片式增删、名称≤10、手机号 11 位、重复校验；退出确认后回登录。
  - 数据：`AssetRepository`、`ProfileRepository` 接口 + 共享演示实现（会话内保留提货、认证、操作员变更）；`H5Format` 统一金额/数量/日期/脱敏。新增 `H5InfoRow`、`H5MiniTable`、`h5_toast`。
  - 路由：二级页全部注册为顶层 GoRoute（不嵌套），避免 push 子路由时把父页一起压栈；Tab 改为 `H5AppShell.tabs` 列表，与 branch 顺序一一对应。
  - 测试：改写 login_page_test，新增 asset_pages_test、profile_pages_test。
- 取舍：主题沿用仓库现有青绿色（未改成原型湖蓝 #2AA8E0，避免影响合作方页面）；未加 `flutter_localizations`（需改 pubspec 并 pub get），日期选择器月份/星期为英文；未加登录守卫（静态数据阶段，避免合作方开发被重定向）；未建「融资」Tab（合作方负责，加 branch 时同步 `H5AppShell.tabs`）；支付密码、申请解押属于首页/融资链路，未做。
- 验证：本机无 flutter/dart，analyze 与 `flutter test` 未运行；括号配平与 `git diff --check` 通过，信息隔离 grep 无命中。需在本地 `bash ./tool/flutterw.sh analyze` 和 `test` 复核。

## 2026-11-11｜work｜更正为 Flutter Web 仓库

- 用户确认目标为 `qianrong/h5`，核实 `master/2fcdb27` 和干净的工作区。
- 按原项目规则保留 Git 跟踪的 `AGENTS.md`、`docs/`，私人规则和文档改用 `AGENTS.local.md`、`.local-docs/`。五项挂载经验证已被本机 Git 忽略。
- 经用户授权，GitHub 默认分支 `master` 已更新至 `2fcdb27`，核对仅有 `master` 分支，无标签。

## 2026-11-11｜work｜首次接入与 GitHub 备份

- 首次接入时核实了独立仓库根目录和当时的工作分支。
- 建立 `AGENTS.md`、`AI_CONTEXT.md`、`docs/`、`logs/`、`.codegraph/` 的私人挂载，验证业务 Git 不跟踪这些路径。首次接入仅预留 CodeGraph 挂载。
- 首次推送到 GitHub 后核对了提交。仓库身份及交付以更正记录为准。
