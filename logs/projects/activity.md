# 跨项目执行与变更总日志

本文件作为 Project Hub 统筹全局项目的变更看板，记录每次通过 Hub 对各子项目执行的修改流水，以及涉及的分支、环境与交付状态。

## 2026-12-22｜album-miniapp｜ssh｜main-ui｜首页图标与设备图高清化、卡片收窄、添加按钮放回

- `b6a627e` 已推送。宫格四图标与 EF6 设备图换高清透明 PNG，五张卡左右边距同「我的」页，添加按钮放回、去掉 Present Beauty 与短线；EB-169 待确认线稿未改。测试 106/111，失败与基线相同；未真机。

## 2026-12-22｜taiqian-front｜ssh｜dev｜菜单 Web 端 / H5 端页签、资产币种与合计金额

- `9aebe8b` 已推送。菜单管理与权限配置树加两端页签；新增资产明细合计按币种填入资产价值，人民币汇率默认 1 并提交，新增 / 详情「外币-币种」改「币种」。测试 431/457，失败与基线相同；未构建、未在浏览器看。
- `1847779` 已推送：资产列表、融资详情也改「币种」。

## 2026-12-21｜taiqian-h5｜ssh｜master｜注册 / 企业信息补充对接、多企业登录自动选择、我的页文案

- `9f8e445` 已推送。注册走 app/register（projectCode 取入口链接参数）与 send-code scene=REGISTER；补充改 system/org/supplement；多企业登录按本机记住的手动选择或最早创建的企业自动进入；我的页隐藏角色用户组行、切换弹层去说明。无 Flutter，analyze / test / build-web 未运行，build/web 未重建。

## 2026-12-21｜taiqian-front｜ssh｜dev｜库存管理权限标识改为后端定稿

- `7cbdc25` 已推送。核对「看不到菜单 / 详情」：dev 都在、详情是隐藏页且列表无数据、test 没有；页面与脚本权限标识改为 dev 上的 stock:inPlan / in / outPlan / out / pickup / inoutLedger，dry-run 0 改动。测试 49/49，全量失败与基线相同。

## 2026-12-21｜taiqian-front｜ssh｜dev｜库存管理对接接口

- `2338c60` 已推送。库存管理 7 个列表、4 个新增页、3 个详情页改调 dev「业务管理」分组接口，删静态数据，出入库台账加批次库位明细。13 项专项测试全过，全量失败与改动前相同；未构建、未调接口、未看浏览器。7 个列表占位待配列字段。
- `07c0911` 已推送。用 dev 凭据只读联调（库存列表暂无数据，解质押台账 keyword 不生效），列字段脚本加 7 个库存列表并 dry-run 通过；用户决定暂不写入 dev。

## 2026-12-21｜gongjin｜ssh｜dev｜库存管理四个列表货柜号固定在左、排第一列

- `d23b4e4` 已推送。计划入库、实际入库、计划出库、实际出库列表的货柜号挪到序号后第一列并固定在左，计划单号仍固定排第二。未跑 type-check / build，未在浏览器核对。

## 2026-12-21｜album-miniapp｜ssh｜main-ui｜首页设备卡到宫格整段下移、我的上传与轮播选图底色

- `65a20b6` 已推送。首页设备卡、指示条、宫格整段下移约 12pt，宫格离底栏改为约 14pt，一屏仍放下。「我的上传」和 WiFi 轮播选图的照片格底色改为官方图库详情同款 `#f8f5ef`。WiFi 结果页图标文字大小一项用户说忽略，未改。全量 106/111，5 个既有失败，未真机。

## 2026-12-19｜album-miniapp｜ssh｜main-ui｜全站背景与返回键统一、操作指南序号、我的设备先排序再渲染

- `cb5a12e` 已推送。全站统一新版浅色底和新版返回圆钮。操作指南改为橙色圈号并调高行高。我的设备先查完 WiFi 状态再排序、一次渲染，列表不再闪。全量 106/111，5 个既有失败，未真机。APP 端待安排。

## 2026-12-18｜album-miniapp｜ssh｜main-ui｜首页标志下移

- `31ee88f` 已推送。首页 BoltStar 标志从导航栏挪到标语区最上方，不再和胶囊同一行，整体下移。收紧了标语区和底部间距，保证一屏放下。全量 106/111，5 个既有失败，未真机。

## 2026-12-18｜album-miniapp｜ssh｜main-ui｜设备图换新版风格

- `5048fe5` 已推送。EF6-370、EF6-589 和默认机型用 icon-device.jpg。EC-370、EB-169、WiFi 三档按新版风格重画，生成脚本入库。设备图加 multiply 去掉 JPG 白底。全量 106/111，5 个既有失败，未真机。

## 2026-12-18｜album-miniapp｜ssh｜main-ui｜首页间距调整、重构页面背景统一

- `4f3bde8` 已推送。重构的六页统一使用首页背景。首页标语下移，设备卡和宫格之间改为可伸缩留白，指示条居中，宫格离底栏约 30pt。全量 106/111，5 个既有失败，未真机。

## 2026-12-18｜album-miniapp｜ssh｜main-ui｜新版 UI 五个主页面改版

- `72eb1ad` 已推送。按 Figma 设计稿完成首页、我的、我的设备、蓝牙和 WiFi 设备详情、AI 创作的换皮，共用样式放在 `styles/new-ui.wxss`。底栏仍为首页、我的两项。首页宫格改为 2×2，「上传照片」弹出拍照 / 相册 / 官方图库。全量 106/111，5 个既有失败与基线一致，未在开发者工具或真机查看。

## 2026-12-18｜album-miniapp｜ssh｜main-ui｜新建 main-ui，新版 UI 素材与 WiFi 版设备图

- 从 main/dc60f81 新建 main-ui 并推送新建远端分支。`79bff2b` 已推送：14 个新版图标改名移入 assets/images；按 13 寸线稿画 WiFi 版设备图大、中、小三张，设备图按 sizeModel 取档。全量 105/111，5 个既有失败，`unused-assets` 等页面引用图标后恢复，未真机。五个页面改版等 Figma MCP 授权后再做。

## 2026-12-18｜flowerpot-app｜ssh｜main｜安卓设备列表在线状态来源核对

只读核对未改代码：安卓列表在线 / 离线只取涂鸦 SDK（清单 getIsOnline、onStatusChanged、前台 3 秒读 SDK bean），App 不自判、不落盘；仅保留最近一次 SDK 值、新事件优先，割草机在线时按 DP113 叠「已关机」。未运行测试、未真机。

## 2026-12-17｜album-app｜work｜main｜同步我的上传删除反馈

- 相册APP `497c301` 已推送。同步清空提醒、按记录区分超时及连接失败、图片异常占位与只读刷新。专项 30 项通过，全量 499 项通过、原有 17 项失败，改动文件静态检查通过，未真机。

## 2026-12-17｜album-miniapp｜work｜main｜我的上传清空提醒与删除超时排查

- `e79663b` 已推送。更新清空提示，删除超时与图片加载失败分开显示，支持只刷新列表。相册 8 项通过，全量 102/111，待真机及后端核查。

## 2026-12-17｜gongjin｜ssh｜dev｜货柜列表结清判断改为 financeStatus = 15

用户明确 financeStatus 为 15 即已结清，结清日期列改按它判断（原按货柜状态标签）。业务 `3d5c3ec` 已推送；无 node，未跑类型检查与构建。

## 2026-12-17｜gongjin｜ssh｜dev｜货柜列表结清日期取 actualRepayDate

货柜状态标签含「结清」时结清日期列取 `actualRepayDate`（空则退回 `settleDate`），其他状态不变。业务 `ed8b496` 已推送；无 node，未跑类型检查与构建。

## 2026-12-17｜gongjin｜ssh｜dev｜监管仓库准入列表地区取 provincialAreas

PC、移动端监管仓库准入列表「地区」改取 `provincialAreas`，贸易商、增信方列表不变。业务 `d23e76b` 已推送；无 node，未跑类型检查与构建。

## 2026-12-17｜taiqian-front｜ssh｜dev｜产业配置、项目制金融方案、银行与政策按接口对接

产业配置字段改为接口名（financeSceneList、groupsList、h5Url、is 前缀开关），场景块「是否泰乾做数字监管」按用户决定改为监管方下拉；方案核心企业恒只读随产业项目带出；银行与政策金融场景取批复的场景列表。业务 `7b88298` 已推送；全量测试 332/355（23 项为既有失败），未构建、未看浏览器、未调接口。

## 2026-12-17｜gongjin｜ssh｜dev｜撤回上海银行金额万元展示，恢复按元

用户取消元改万元：经销商准入表单、提交换算与 PC / 移动端详情恢复改动前内容。业务 `3850d2f` 已推送；同批导出、价税合计、结清日期、预警项目名保留。

## 2026-12-17｜gongjin｜ssh｜dev｜经销商准入详情上海银行金额改万元展示

PC、移动端详情的资产总额 / 营业收入 / 净资产与上年度营业收入、近12个月平台冻品采购额按万元（2 位小数）展示；移动端风控 Arg3 旧标签同步为上年度营业收入。业务 `e2cb7fe` 已推送；无 node，未跑类型检查与构建。

## 2026-12-17｜gongjin｜ssh｜dev｜监管仓导出常显、上海银行金额万元、发票价税合计补漏、融资明细结清日期、预警项目名查询

监管仓准入导出去掉未配置的权限码限制（未选列传空 = 全部）；经销商准入上海银行 5 个金额字段按万元录入、接口仍传元，500 万提示按万元比较；工作台资产审批发票表改「发票价税合计金额(元)」；融资明细已结清时结清日期取 txDate 年月日；预警规则项目名称搜索把「建行平台云贷普惠贷」转回「建行平台云贷」查询。业务 `969aa64` 已推送；无 node，未跑类型检查与构建。

## 2026-12-16｜taiqian-front｜ssh｜dev｜按 O03 原型新增库存管理静态页面，dev 新建菜单

新顶级目录库存管理：7 个页面 + 7 个隐藏页，全部静态数据；dev 新建菜单 2595–2616（--only 库存管理，避免按脚本旧声明「监管仓」重复新建，dev 实际名为「监管仓管理」）。业务 `1032abd` 已推送；全量测试 368/391（23 项为既有失败），未构建、未看浏览器。

## 2026-12-16｜taiqian-front｜ssh｜dev｜按 V0.91 原型升级后台四模块，dev 新增 H5 菜单

企业用户法人手机号；产业配置核心企业 / 多金融场景 + 数字监管 / H5域名 / 关联用户组 / 三个开关（字段待后端）；方案核心企业随产业项目带出（未返回时过渡手选）；产品部分还款是否恢复额度、金融场景下拉。dev 后端新建 H5 菜单 2590–2594（test 未改）。业务 `7919aeb` 已推送；全量测试 361/384（23 项为既有失败），未构建、未看浏览器。

## 2026-12-16｜taiqian-h5｜ssh｜master｜注册、准入 / 授信管理、企业信息补充、提货逐行勾选

登录页短信注册（静态数据）；我的新增准入管理、授信管理（对接 PC 同一组接口）与企业信息补充；库存 / 提货接口模式改静态数据，发起提货逐行勾选。业务 `81e753b` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-14｜album-miniapp｜ssh｜main｜选择投屏方式统一加官方图库

结果页官方图库那一行的箭头改用拍照那张（home-icon15 回 parked）；我的设备、蓝牙 / WiFi 设备详情的弹层也加官方图库（navigateTo 图库列表），弹层加高一行。业务 `9fbdb66` 已推送；全量测试 106/111（5 个为既有失败），未真机。

## 2026-12-14｜album-app｜ssh｜main｜选择投屏方式统一加官方图库

同口径：CastPhotoPicker 固定三项、官方图库箭头改拍照那张，我的设备 / 蓝牙详情 / WiFi 入口选图库 push 官方图库。业务 `27f0d76` 已推送；无 Flutter，未 analyze / test，未真机。

## 2026-12-14｜album-miniapp｜ssh｜main｜我的设备排序按产品确认口径

已连接蓝牙 → 在线 WiFi → 未连接蓝牙 → 离线 WiFi（休眠 / 关机 / 状态未知都算离线），每组按添加时间先后（接口无添加时间，按 userProductId 从小到大）；去掉刚绑定优先，断开蓝牙后立即重排。业务 `4913eb3` 已推送；全量测试 106/111（5 个为既有失败），未真机。

## 2026-12-14｜album-app｜ssh｜main｜我的设备排序同小程序

同口径，抽成 `sortMyDevices` 并加行为用例，删除 `RecentlyBoundDevice`。业务 `ccb4cd6` 已推送；无 Flutter，未 analyze / test，未真机。

## 2026-12-14｜flowerpot-app｜work｜main｜减少升级重复操作和等待

- 花盆 APP `a2a76a5` 已推送。减少升级重复刷新、额外连接和成功后重复查新，提前核对安装结果，涂鸦 SDK 不变。相关 228 项通过，扩展测试保留 2 项水位校准失败，待 iPhone 真机计时。

## 2026-12-14｜flowerpot-app｜work｜main｜设备升级与在线状态简明报告

业务 `d0e4558` 已推送。报告和目录链接已核对，仅文档变更。

## 2026-12-14｜flowerpot-app｜work｜main｜iOS 在线状态与割草机关机显示

业务 `2c2bb65` 已推送。iOS 按 ID 读取 SDK 当前网络状态，割草机实时关机上报优先。Flutter 91 项通过，待 iPhone 核验花盆联网、割草机关机与重连。

## 2026-12-14｜flowerpot-app｜work｜main｜修复产品名异步回调和 OTA 核验弹窗测试

业务 `d27eb29` 已推送，涂鸦 SDK 不变。原 OTA 回归 102/102，关闭调试日志后针对性回归 6/6。扩展检查仍有原先 5 项失败，未真机。

## 2026-12-14｜flowerpot-app｜work｜main｜iOS OTA 统一回调并过滤重复进度

业务 `eb981a2` 已推送。移除旧 OTA 回调，保留每 3 秒查询，按会话去重。SDK 版本未动。Flutter OTA 回归 98/102 通过，与改前相同。新增 3 个 XCTest，待 Xcode 和真机验证。

## 2026-12-12｜album-app｜ssh｜main｜搜索设备前分层检查与提示（同小程序，APP 只有前两层）

补安卓 6~11 定位总开关判断与直达设置，蓝牙 / 附近设备、定位权限分开提示，未授权时不再说蓝牙没开；APP 不取坐标，没有第 3、4 层。业务 `9ac35ba` 已推送；无 Flutter，未 analyze / test，未真机。

## 2026-12-12｜album-miniapp｜ssh｜main｜第 4 层网络不通提示文案

改为「当前手机网络不通，请检查网络连接或关闭 VPN」。业务 `dc02dc5` 已推送；全量测试 106/111（5 个为既有失败）。

## 2026-12-12｜album-miniapp｜ssh｜main｜搜索设备前分四层检查与提示（取代隐私方案）

系统总开关 / 系统给微信的权限 / 微信给小程序的授权分别拦下提示；网络不通、已授权但查不到坐标不再拦（安卓没网 getLocation 报错是现场主因）；撤掉隐私处理，保留原始报错进实时日志。业务 `a4b4ff8` 已推送；全量测试 106/111（5 个为既有失败），未真机。

## 2026-12-12｜album-miniapp｜ssh｜main｜权限提示紧急修复

识别微信隐私保护拦截并拉起同意弹窗；蓝牙报错先判隐私；定位按真实原因提示、不再叠「请先授权定位」；原始报错写实时日志。业务 `142a8be` 已推送；全量测试 106/111（5 个为既有失败），未真机。

## 2026-12-12｜album-miniapp｜ssh｜main｜「没有位置 / 蓝牙权限、授权后仍提示」紧急排查

只读分析未改代码：代码没有隐私授权处理；蓝牙报错按子串 authorize 归类，把隐私未同意（errno 104）当成蓝牙授权被拒；定位任何失败都说成「请先授权定位」；原始错误不留日志。最可能是微信隐私保护拦截（未同意或后台指引缺声明），待查公众平台配置并经用户确认后改代码。

## 2026-12-11｜album-miniapp｜ssh｜main｜设备详情改版等一批界面调整

我的设备一个列表在线在上；首页设备卡进详情；蓝牙详情改版；去详情右侧说明；版本升级改名；星宝与默认头像换图（缩小，原图移出主包）；继续投屏加官方图库；协议日期分行；WiFi 投屏页同蓝牙版。业务 `c2b274b` 已推送；全量测试 105/110（5 个为既有失败），未真机。

## 2026-12-11｜album-app｜ssh｜main｜同小程序一批界面调整，另含密码 6-20 位与登录页调整

同小程序各项，另：密码 6-20 位（注册 / 忘记 / 修改），登录页协议勾选挪到密码框下，英文 Sign in 改 Log in。业务 `c9d57fb` 已推送；无 Flutter，未 analyze / test，未真机。

## 2026-12-11｜album-app｜ssh｜main｜apk 在鸿蒙上搜不到 WiFi 设备分析

只读分析未改代码：WiFi 设备只按完整广播名 `IJ_`+12 位识别，没有兜底；蓝牙相框另有厂商数据兜底。鸿蒙上广播名拿不全时只有 WiFi 被过滤。名字为何拿不到待用户真机确认（扫描响应包 / 短名 / 卓易通）。

## 2026-12-11｜flowerpot-app｜ssh｜main｜水位校准保存回执没等到时改为确认设备结果

保存回执推送没到时读 SDK 模型 DP160、请设备重报并多等 10 秒；仍无则页面「重新确认」只查不重发 step4、退出不发 step5；iOS 花盆下发持有设备实例。业务 `8a62292` 已推送；未编译、未运行测试、未真机。

## 2026-12-11｜flowerpot-app｜ssh｜main｜iPhone 水位校准误判与设备列表空白分析

只读分析未改代码：校准 App 只认 10 秒内 DP160 `calib:step4:ok`，最可能是首次回执超时后重发 step4 得到 fail；设备列表每次现读涂鸦家庭，非本地缓存，本地只存家庭 id 与改名。

## 2026-12-11｜album-admin｜ssh｜main｜常见问题（操作指南）新增时所属产品可多选

新增页多选产品，逐个串行调原新增接口各新增一条，部分失败只留失败的可重提；编辑仍单条。业务 `0b8949d` 已推送；Node 跑 product-faq-multi 7/7 通过，未 build、未看浏览器。

## 2026-12-11｜album-miniapp｜ssh｜main｜选择WiFi页只显示 2.4G

只在 5G 的不显示、去掉「查看更多」，顶部恢复 2.4G 提示条（选择2.4GHz Wi-Fi网络为设备配网），去掉灰字建议，空列表提示写 2.4G。业务 `0b0a60f` 已推送；全量测试 104/110（6 个为既有失败），未真机。

## 2026-12-11｜album-app｜ssh｜main｜选择WiFi页只显示 2.4G（同小程序）

同小程序改法，三语文案。业务 `d6209f4` 已推送；无 Flutter，未 analyze / test，未真机。

## 2026-12-11｜album-miniapp / album-app｜ssh｜—｜两端功能版本文档

按用户给的版本档位写正式版与开发 / 体验 / 内测版功能说明各两份，统一放 Hub `docs/相册功能版本/`，不进业务仓。

## 2026-12-11｜taiqian-h5｜ssh｜master｜资产详情 SKU明细数量列不带单位

资产详情「SKU明细」数量列去掉接口返回的单位（KG），只显示数字，与 UI 模板一致。业务 `fafd532` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-11｜taiqian-front｜ssh｜dev｜额度账本冻结释放金额标签改「解冻金额」

企业维度使用明细：额度动作类型为「冻结释放」时，按融资状态得出的「放款金额」改为「解冻金额」，其余标签不变。业务 `4c4d7d1` 已推送；借用只读 Node 跑 credit-ledger-model 11/11 通过，未构建、未看浏览器。

## 2026-12-11｜taiqian-front｜ssh｜dev｜登录页过滤「H5系统」

qianrong 登录页系统下拉按名称过滤「H5系统」（test / dev 接口都返回，test 原来默认选中它），默认选过滤后的首项；切换系统身份树未动。业务 `2d56283` 已推送；Node 借用 + 临时桩跑登录测试 10/10 通过，未构建、未看浏览器。

## 2026-12-11｜taiqian-front｜ssh｜dev｜额度账本企业卡片展开 / 收起各自独立

企业维度卡片 key 原为「企业@银行」，同企业同银行多张卡片 key 重复、共用展开状态而联动；key 加授信起始日与序号。业务 `b5917b8` 已推送；无 Node，测试 / 构建未运行；翻页参数区分同企业同银行卡片待后端确认。

## 2026-12-10｜taiqian-h5｜ssh｜master｜资产列表搜索框提示改「搜索资产编号」

资产列表搜索框提示由「资产标识（资产编号）」改为「搜索资产编号」，与融资列表一致。业务 `5a748d7` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-10｜album-app｜ssh｜main｜官方图库详情白卡随整页上滑盖图，简单交互对齐小程序

图片框垫底不滚、白卡随整页上滑盖图；预览纯黑 + 长按保存图片、匀速转圈、准备中按钮半透明、详情失败 1.2 秒退回、无设备提示原话。微信长按菜单的分享 / 收藏 / 识别二维码未做（待定）。业务 `d42f302` 已推送；无 Flutter，未 analyze / test / 编译。

## 2026-12-10｜album-app｜ssh｜main｜官方图库详情矮屏也按 70%

白卡上沿所有屏都是 70% 屏高，去掉矮屏白卡至少 210 的托底；iPhone SE 1 上按钮压住简介第二行约 13（用户取舍）。业务 `d2c14ab` 已推送；无 Flutter，未 analyze / test / 编译。

## 2026-12-10｜album-app｜ssh｜main｜官方图库详情白卡加圆角

白卡顶部两角圆角 16（= 小程序 32rpx）并裁切，取代 09-02「不切圆角」。业务 `dc5e99b` 已推送；无 Flutter，未 analyze / test / 编译。

## 2026-12-10｜album-app｜ssh｜main｜官方图库详情同步小程序 12-09 最终版

白卡上沿 70% 屏高（矮屏白卡托底 210），图片框顶栏下沿 ~ 白卡上沿、contain 不裁不压，顶栏不沉浸带标题，加载中改居中转圈、失败「原图加载失败」，点图全屏 InteractiveViewer 看大图；撤掉按比例定版与 fallbackRatio。业务 `f2483f3` 已推送；无 Flutter，未 analyze / test / 编译。

## 2026-12-10｜album-app｜ssh｜main｜登录 / 注册输入框兼容小屏，密码提示改「请设置」

图标—文字间距登录 / 注册统一 10；约 372dp 以下的屏收紧内边距，提示仍放不下再缩占位提示字号（最小 10）；「请输入6-12位数字加英文密码」改「请设置…」。另核对小程序 12-09 改动：官方图库详情后 7 个功能提交未同步到 APP（只查不改）。业务 `5925f4e` 已推送；无 Flutter，未 analyze / test / 编译。

## 2026-12-09｜taiqian-h5｜ssh｜master｜资产详情展开 / 收起与内嵌质押 / 解押分段

资产信息卡默认收起可展开（SKU明细、融资信息进展开区），卡片下方内嵌质押信息 / 解押信息分段；查明 build/web 未含 12-09 后源码改动。业务 `c8adcd1` 已推送；无 Flutter，未 analyze / test / 构建。

## 2026-12-09｜album-miniapp｜ssh｜main｜官方图库详情点图片看大图

点图片 wx.previewImage 全屏预览原图（失败退缩略图），点击挂在盖住图片框的留白块上，tap-guard 防连点；顺修 tap-guard 用例两条 11-06 起过期的断言。业务 `deb92dc` 已推送；无 node，测试未跑。

## 2026-12-09｜album-miniapp｜ssh｜main｜官方图库详情图片不压缩不截取

图片框改为导航下沿 ~ 白卡上沿，aspectFit 等比居中：长竖图左右留白、横图上下留白，横竖统一、导航不沉浸。业务 `ecbbf1c` 已推送；无 node，测试未跑。

## 2026-12-09｜taiqian-front｜ssh｜dev｜额度账本维度 Tab 不再贴左

el-tabs 去外框，表头单独白条、左右 20px 内边距，视图卡片直接排在下面。业务 `666a833` 已推送；无 Node，测试未跑。

## 2026-12-09｜taiqian-h5｜ssh｜master｜资产详情显示三个 Tab，库存 / 提货暂无数据

接口模式也显示资产明细 / 库存信息 / 提货信息三个 Tab，库存、提货无接口先显示「暂无数据」、不请求。业务 `befc6d6` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-09｜album-miniapp｜ssh｜main｜官方图库详情横图上下居中

横图宽满屏，在导航下沿与白卡之间上下居中（原贴白卡）。业务 `384589b` 已推送；无 node，测试未跑。

## 2026-12-09｜album-miniapp｜ssh｜main｜官方图库详情加载中改转圈图标

「加载中」文字去掉，缩略图上居中转圈；失败时下沿文字提示。业务 `0b4252b` 已推送；无 node，测试未跑。

## 2026-12-09｜album-miniapp｜ssh｜main｜官方图库详情横图不裁不拉伸、贴白卡上方留白

横图（宽 > 高）宽满屏按自身比例、aspectFit、下沿贴白卡、上方留白，横图时导航不沉浸；竖图不变。业务 `6676048`（+ `6c2d0f5` 记录空行修正）已推送；无 node，测试未跑。

## 2026-12-09｜album-miniapp｜ssh｜main｜官方图库详情大图 70vh、开始投屏下移

大图 75vh → 70vh，本页按钮离底 60 → 40rpx，标题 + 两行简介与按钮留出间距；测试新增间距判据。业务 `69bef75`（+ `2ea3573` 记录空行修正）已推送；无 node，测试未跑。

## 2026-12-09｜album-miniapp｜ssh｜main｜官方图库详情大图固定占首屏 3/4

`--hero-h: 75vh`、大图与缩略图 aspectFill 居中裁切、留白同源减导航高度，去掉按比例定版与等待态；三个版式测试有意改口径。先未提交，用户确认后业务 `ada00f1` 已推送供看效果；无 node，测试未跑；APP 未同步。

## 2026-12-09｜taiqian-h5｜ssh｜master｜退出登录确认框按 UI 模板调整

遮罩（新增调色板 scrim）、留白、标题字号、52 高描边取消 + 主色确定；只退出登录用新版式。业务 `0bd83f1` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-09｜taiqian-h5｜ssh｜master｜切换身份弹层按 UI 模板调整

拖动条、标题栏、两行说明、选项行样式按模板，高度随内容；登录页选择身份不变。业务 `1da1d84` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-09｜taiqian-h5｜ssh｜master｜企业信息页按 UI 模板调整

卡片内边距、企业名字号、信用代码与人员信息行字号行高、分组间距按模板。业务 `73e1fb6` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-09｜taiqian-h5｜ssh｜master｜质押 / 解押信息页按 UI 模板调整

页内 Tab 栏（短指示条）、间距、行高与解押表格按模板；资产详情 Tab 同步。业务 `b0ba8e5` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-09｜taiqian-h5｜ssh｜master｜按 UI 模板调整资产列表、资产详情、我的

参考 `docs/乾融H5.html` 调整三页间距 / 行高 / 结构；切换身份移到我的页顶栏，服务行加提示，退出确认改取消 / 确定。业务 `0aa3f20` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-09｜taiqian-h5｜ssh｜master｜资产融资状态按后台字典样式着色；可申请金融产品

字典仓库带出回显样式 listClass，资产列表 / 详情融资状态按它映射 H5 状态色（没配按原口径）；详情标签改「可申请金融产品」。业务 `2286938` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-09｜taiqian-front｜ssh｜dev｜资产详情「可申请金融产品」

资产详情「申请金融产品」改为「可申请金融产品」（只改详情）。业务 `056adf5` 已推送；无 Node，测试未运行。

## 2026-12-09｜album-app｜ssh｜main｜选择投屏设备已连接在前；官方图库详情首屏定版

`showDevicePickerSheet` 已连接 / 在线在前；图库详情接列表比例与缩略图，首屏按真实比例、缩略图垫底 +「加载中」，比例未知转圈最多 3 秒。业务 `37b2f6d` 已推送；无 Flutter，未 analyze / test。

## 2026-12-09｜album-miniapp｜ssh｜main｜选择投屏设备已连接在前；官方图库详情首屏定版

`picker-devices.connectedFirst`；图库详情接列表比例与缩略图，首屏按真实比例、缩略图层 +「加载中」，比例未知隐去转圈最多 3 秒，原图失败保留缩略图。业务 `182aa48` 已推送；无 node，测试未跑。

## 2026-12-09｜taiqian-h5｜ssh｜master｜详情页关键字段复制图标

资产详情、质押 / 解押信息、融资详情、已放款详情的编号 / 流水号旁加复制图标（H5InfoRow / InfoRowData 新增 copyable）。业务 `feaae95` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-09｜taiqian-h5｜ssh｜master｜列表资产编号复制图标；放款日期只到日；部分解质押

资产 / 融资列表卡片资产编号旁加复制图标（H5CopyButton）；资产详情放款日期只到日；融资状态 partially_released 显示「部分解质押」。业务 `85a72e3` 已推送；无 Flutter，未 analyze / test，build/web 未重建。

## 2026-12-09｜taiqian-front｜ssh｜dev｜部分解质押；「XX日期」只显示年月日

资产融资状态 partially_released 显示「部分解质押」（资产列表 / 详情、融资详情）；动态列按列名统一处理「XX日期」，资产放款日期、融资还款 / 交易日期、预警日期、创建日期改只到日，操作日志兜底列名改操作时间。业务 `84e5d9c` 已推送；无 Node，未测试 / 构建。

## 2026-12-09｜flowerpot-app｜ssh｜main｜iOS 查新固件改用 checkFirmwareUpgrade

iOS `checkFirmware` 与发起前重查由废弃的 `getFirmwareUpgradeInfo` 换成文档推荐的 `checkFirmwareUpgrade`，OTA 日志加 `upgradeMode`，其余 OTA 逻辑不变。业务 `fd53848` 已推送；未编译、未真机，不代表已提速。

## 2026-12-08｜album-admin｜ssh｜main｜公共图库列表新增权重列与快捷修改

列表新增「权重」列与修改图标（权限同编辑），弹框保存先取详情、按整条调 `editProductImg` 只改 grade，缺必填项不提交。业务 `c70cb0d` 已推送；无 node，未构建 / 测试，未在浏览器操作。

## 2026-12-07｜flowerpot-app｜ssh｜main｜割草机时间同步按固件回复 V2 改走 DP121

去掉 DP106/107/108/114；DP121 读 tz/dst、下发对时（dst=255）并看 DP115；时间同步页改为时间对比 + 立即同步；首页打开 / 回前台先 0x08 查询后比较（无计划直接校时，时区不同或有计划提醒，取消当天不再提醒）；新增 Android / iOS queryDps 桥接；计划卡与启动 18:00 按机器时间。业务 `d97647a` 已推送；无工具链，未编译 / 测试 / 联调，平台 DP121 须改可下发。

## 2026-12-07｜flowerpot-app｜ssh｜main｜固件回复 V2 后梳理 App 需改动项

固件 V2 已回应 DST 检查点与 dst 拒绝码，0x08 不变也上报、0x35 条件仍未明确。核对 App：时间同步页仍发 DP106/107/108/114，新固件不再处理，当前对不了时；需改 DP121 解析与下发、DP115 回执、时间同步页、进页自动比较提醒、0x08 桥接、计划按机器时间显示。未改代码，待用户确认实施范围。

## 2026-12-07｜flowerpot-app｜ssh｜main｜割草机时间同步 V2.1 App 回复（回复固件 12-07 回复）

固件回复第十一节五项全部接受（UTC 秒、DST 只读、整点时区、重叠跳过、先升级再删旧 DP）；App 只用实时收到的 DP121 比较、只在下发能改正时才提醒（DST-only 不一致与半点时区不弹）、无 tz 按老固件提示升级；请固件确认 DST 至少每小时检查、0x08 时 DP121 不变也上报、dst 拒绝码统一、0x35 何时回。业务 `3ae2525` 已推送，未改代码。

## 2026-12-07｜album-app｜ssh｜main｜蓝牙版轮播间隔按分钟换算并以后端配置为准

后端 carouselInterval 单位是分钟，APP 一直按小时且后端值到不了设备（下发用真机读回值或默认 2h）；按小程序口径改：分钟换算、单独存后端值、下发后端优先、轮播页进页刷新详情。业务 `e49bdf8` 已推送；小程序 08-03 变更记录补注 `7e57f62`。无 Flutter，未 analyze / test，未真机。

## 2026-12-07｜album-app｜ssh｜main｜WiFi 轮播间隔 1 小时起与接口配置轮播时间（同步小程序）；核对漏同步

同小程序 72c9770：间隔档位 1 小时起；轮播设置页进页另查 getUserProductDetail，carouselInterval 不为 0 时简单模式与高级卡片隐藏起止与间隔选择、保存用它（00:00~24:00）。核对小程序 11-09 之后全部提交，除这条外没有漏同步。另发现 APP 蓝牙版仍把 carouselInterval 当小时（小程序 08-03 起按分钟），未改、待用户定。业务 `a38b5cf` 已推送；无 Flutter，未 analyze / test，未真机。

## 2026-12-07｜album-miniapp｜ssh｜main｜WiFi 轮播间隔 1 小时起；接口配置了轮播时间就隐藏起止与间隔选择

只涉及 WiFi 版：间隔档位改为 1 小时 ~ 24 小时（存量不足 1 小时回显落到 1 小时）；设备详情 getUserProductDetail 的 carouselInterval（分钟，后台产品配置）不为 0 时，简单模式与高级卡片都隐藏开始 / 结束时间与间隔选择，保存用它、起止 00:00~24:00；为 0 照旧可选。业务 `72c9770` 已推送；无 node，测试未跑，未真机、未联调。

## 2026-12-05｜flowerpot-app｜ssh｜main｜割草机时间同步 V2.1 回复（给固件）

评估固件 V2.1（单 DP121 双向、删 DP106/107/108/114、校时平移计划）并回复：同意单 DP121、平移计划、按 t 判断、5 分钟阈值；请固件 st/et 保持 UTC 秒不改 HHMM（否则老 App 倒计时消失）、保留 DP121 兜底上报、明确夏令时切换日是否自动切、删老 DP 前处理老固件对时、补半点时区 / 拒绝码 / 计划重叠结果。业务 `03d7761` 已推送，未改代码。

## 2026-12-04｜taiqian-h5｜ssh｜master｜资产列表传 financingOrgId；修复刷新 /assets 变 /assets/

资产列表 query 带 financingOrgId（当前登录企业）；/assets 与 Flutter 构建的 assets/ 目录同名导致刷新 301 → 404，nginx 单独回退并在路由里去掉末尾 /。业务 `be2c09e` 已推送；无 Flutter / nginx，未 analyze / test / nginx -t，服务器 nginx 配置需更新。

## 2026-12-04｜taiqian-h5｜ssh｜master｜权限改按 getInfo 的 :H5 权限字符，不再调 getRouters

普通角色 getRouters 不带路由名称，H5 全进暂无权限页；改为取 getInfo 的 permissions 中以 `:H5` 结尾的权限字符判断（`*:*:*` 全部有权限），Tab 按其下任一菜单。业务 `5ad563e` 已推送；无 Flutter，未 analyze / test / build-web。

## 2026-12-04｜taiqian-h5｜ssh｜master｜我的页企业信息与认证状态改调 system/org/detail

认证状态与企业信息改调 qianrong 企业详情 system/org/detail/{id}（esignAuthStatus 0/1），切换企业后重新查询（原来不重查、显示上一家企业状态），已认证点企业信息进企业信息页。业务 `129d92e` 已推送；无 Flutter，未 analyze / test / build-web。

## 2026-12-04｜taiqian-front｜ssh｜dev｜qianrong 认证管理权限字符改为 system:orgAuth:*

详情按钮、菜单声明脚本与测试的认证权限字符改为 system:orgAuth:list / system:orgAuth:detail（服务端已改）。业务 `c88b61e` 已推送；无 Node，测试未运行。

## 2026-12-04｜taiqian-front｜ssh｜dev｜qianrong 认证管理对接接口；资产期限与编号显示

认证管理列表 / 详情对接 /system/orgAuth（列表走动态列 + menuPerm，删静态数据）；资产申请金融产品期限只显示年月日，资产编号不再重复显示。业务 `cfbb9b7` 已推送；无 Node，未构建 / 未跑测试，认证列表列字段待联调。

## 2026-12-04｜album-admin｜ssh｜main｜官方图库批量上传实现

按方案实现批量上传：统一设置分类 / 产品 / 权重，逐张填四语种文案（文件名带入、复制上一张、应用到未填写），全部填完才上传，逐张串行调原接口并显示「N/总数」进度、可停止、重试失败的。业务 `8dc10da` 已推送；无 Node，未 build / 未运行测试。

## 2026-12-04｜album-app｜ssh｜main｜我的设备两类都有才显示 Tab

同步小程序：同时有 WiFi 版和蓝牙版才显示 Tab，只有一类直接列出，选过的 Tab 又有两类时恢复；空态标题「暂无设备」。业务 `39f7ee1` 已推送；无 Flutter，未运行。

## 2026-12-04｜album-app｜ssh｜main｜同步小程序 WiFi 版离线 / 已关机弹框与重新联网

WiFi 版设备明确离线 / 已关机时各处操作改弹框（离线「我知道了 / 重新联网」进新的连接准备页、已关机只有「我知道了」），复用全站统一弹框；接入我的相册、预览页、TF 卡、升级页、轮播 / 休眠保存、投屏结果页；文案三语、繁中字表补两字。业务 `f841718` 已推送；无 Flutter，未 analyze / test / 真机。

## 2026-12-04｜album-admin｜ssh｜main｜官方图库批量上传交互方案（文档）

批量上传交互方案：统一设置分类 / 适用产品 / 权重，逐张填四语种文案（文件名带入、复制上一张、应用到未填写），串行上传与「N/总数」进度、重试失败；Excel 导入列为二期。业务 `387c67c` 已推送（`docs/product-image-batch-upload.md`，Draft），未改代码。

## 2026-12-04｜album-miniapp｜ssh｜main｜我的设备两类都有才显示 Tab

同时有 WiFi 版和蓝牙版才显示 Tab，只有一类直接列出那一类，选过的 Tab 又有两类时恢复；空态标题改「暂无设备」。业务 `24208fe` 已推送；无 node，测试未运行、未真机。

## 2026-12-04｜album-miniapp｜ssh｜main｜WiFi 版已关机改弹框，离线 / 关机弹框统一

已关机原 toast 改为同样式弹框，只有「我知道了」（「设备已关机，请长按button3秒，开机后可继续操作。」）；弹框统一为 `wifi-state-dialog`（配置在 `utils/wifi-state-dialog.js`），只动 WiFi 版；核对共享接收者 B 离线也能重新联网、沿用成员记录。业务 `c6104fc` 已推送；无 node，测试未运行、未真机。

## 2026-12-04｜album-miniapp｜ssh｜main｜WiFi 版所有离线场景接入重新联网，流程抽成公共模块

流程抽到 `utils/wifi-reconnect.js`，`wifi-status` 只判断状态；「我的上传」、预览页开始投屏、TF 卡开启、轮播 / 休眠保存、升级页、投屏中途 4041 明确离线时都弹「设备已离线」框，其余提示与在线主流程不变；13 个页面放了组件，新页面接入两步。业务 `e00035f` 已推送；无 node，测试未运行、未真机。

## 2026-12-04｜album-miniapp｜ssh｜main｜WiFi 版离线弹框「重新联网」与连接准备页

WiFi 版点击入口明确离线时改弹「设备已离线」框（我知道了 / 重新联网，版式同详情页确认框）；新增连接准备页，设备示意图只标 LED / BUTTON / RESET，教用户连按按钮两次进入联网模式，「下一步」进搜索设备走原配网。业务 `f1eb1d7` 已推送；无 node，测试未运行、未真机。

## 2026-12-03｜flowerpot-app｜ssh｜main｜割草机时间同步方案确认（给固件）

评估固件的时间同步方案并整理成报告：开关不给用户、App 判断夏令时、计划按机器时间显示照做；请固件确认 DP106 拒收对时、DP121 加当前偏移字段、夏令时规则与 DP108 含义、「在工作」口径、在桩等待 / 回充中 / 故障时取消不了计划（建议校时平移计划）、半点时区。业务 `360fe95` 已推送，未改代码。

## 2026-12-03｜taiqian-h5｜ssh｜master｜去掉 defaultAuthorize，只按 getRouters 判断

登录恢复身份树选择，changeLogin 后用新 Token 调 getRouters，有标题「企业端H5」的路由才进入，再按路由名称匹配 Tab 和页面；删除 defaultAuthorize 与 systemId=1 规则。业务 `102db34` 已推送；无 Flutter，未编译。

## 2026-12-03｜taiqian-h5｜ssh｜master｜合并后打包失败修复

同事删除签署回调 / e签宝占位页并改用 `context.h5` 配色后，合并保留了我对旧页面和 `H5Colors` 的引用导致打包失败；已去掉引用、暂无权限页改用新配色，并补回合并丢失的首页主题切换按钮与 TabBar 高亮测试。合并提交里 `build/web` 不完整（无 main.dart.js），需重新构建后提交。业务 `26244b3` 已推送；无 Flutter，未编译。

## 2026-12-03｜taiqian-front｜ssh｜dev｜test 环境企业端H5菜单补权限标识与列表占位

菜单脚本 add-qianrong-h5-menus.mjs 支持 perms 与列表占位；对 test 后端新建 4 个列表占位（2586–2589）、26 个菜单补 XX:XX:XX:H5 权限标识，失败 0，校验通过。资产原 finance:asset:list / query 改为 :H5 版本，后端鉴权需同步。业务 `52e49ac` 已推送。

## 2026-12-03｜taiqian-h5｜ssh｜master｜登录后默认身份与企业端H5菜单权限

登录改为 app/login → defaultAuthorize（systemId 须为 1）→ getRouters（须有「企业端H5」），不再在登录页选身份；Tab 与页面按菜单权限显示 / 拦截，新增暂无权限页，切换身份重取权限，启动时刷新权限。业务 `4270204` 已推送；无 Flutter，未运行 analyze / test，build/web 未重建。

## 2026-12-02｜flowerpot-app｜ssh｜main｜今日改动说明

新增 `docs/reports/2026-12-02-花盆APP改动说明.md`（信号丢失不消失、苹果手机升级只显示安装中、苹果手机在线离线来回跳，按问题 / 原因 / 改了什么 / 影响写，不含验收），文档导航登记。业务 `a30b81a` 已推送。

## 2026-12-02｜flowerpot-app｜ssh｜main｜iOS 设备在线口径对齐 Android

iOS 在线改按 `isCloudOnline || isLocalOnline`（与 Android `getIsOnline` 同为局域网或云端，不含蓝牙），三处来源（3 秒轮询、在线推送、设备清单 / 快照）共用；蓝牙连接不再让割草机首页在线离线来回跳，只连蓝牙时两端都显示离线。业务 `667115f` 已推送；无 Xcode，未编译、未真机。

## 2026-12-02｜flowerpot-app｜ssh｜main｜iOS 割草机首页频繁在线 / 离线排查

只排查，未改代码。App 两端都只显示 SDK 在线值；iOS `isOnline` 含蓝牙，离线时 iOS SDK 认为云端 / 局域网 / 蓝牙都断，而安卓同时在线。首页在线→离线时立即强连蓝牙，iOS 上蓝牙连上 / 断开会让在线值跟着跳，形成反复；第一次离线原因待 iOS 联调日志与关蓝牙对照验证。

## 2026-12-02｜flowerpot-app｜ssh｜main｜割草机首页离线前 DP18 不显示；iOS 固件升级对齐 Android

首页黄条与「设备告警」：设备离线时、及重新上线后设备重报 DP18 之前，不认离线前的 DP18（关机接好边界线再开机仍显示「信号丢失」）。iOS 升级改走 `startFirmwareUpgrade:` + `otaUpdateStatusChanged:` + 每 3 秒查询（阶段码、0–100 进度同 Android），旧进度回调按 0–100 取（原按 0–1 换算，首个进度即判为安装中）。业务 `6163e37` 已推送；无 Flutter / Xcode，未编译、未运行测试、未真机。

## 2026-12-01｜flowerpot-app｜ssh｜main｜割草机首页离线不显示充电状态

离线时电量环下那行不显示「充电中」「已充满」，闪电与充电配色也不显示，按电量分档；电量百分比保留，重新上线恢复。业务 `780e118` 已推送；无 Flutter，未编译、未运行测试。

## 2026-12-01｜gongjin｜ssh｜master｜四、八按接口对齐

货柜列表操作类型改为接口数字 1–8（新增提货），放款 / 结清参数名与接口一致未改；融资明细结清日期入参改为 `settleStartTime` / `settleEndTime`。业务 `5dbb04c` 已推送；无 node，未跑类型检查与构建。

## 2026-12-01｜flowerpot-app｜ssh｜main｜割草机首页漏推送兜底、下拉刷新、防叠页

割草机首页每 3 秒现读 SDK 本地设备模型，补上没推到页面的电量、充电、状态等（实时上报优先、下发等回显不盖回，补上时记「兜底 ←」）；首页加下拉刷新（重拉设备清单 + 现读）；设备列表防连点，叠开的割草机页面回到最上层时重绑。业务 `20c3876` 已推送；无 Flutter，未编译、未运行测试。

## 2026-12-01｜flowerpot-app｜ssh｜main｜设备列表接 DP113 关机、割草机首页离线优先

设备列表胶囊与割草机首页状态胶囊同一优先级：涂鸦离线写「离线」，在线且 DP113 报过关机写「已关机」，否则列表「在线」、首页 DP5 工作状态；首页离线时不再显示离线前的工作状态。业务 `835a1b4` 已推送；无 Flutter，未编译、未运行测试。

## 2026-12-01｜gongjin｜ssh｜master｜三-2 / 三-3 编辑时企业信息变更提示

经销商准入详情接口新增 `orgInfoChanged`；编辑提交时为 true 按银行弹框提示（上海银行「企业信息变更，请联系银行」、建设银行「预授信合同内容变更，请联系技术更改预授信状态后重新准入」），仅提示不拦截。业务 `00d221c` 已推送；无 node，未跑类型检查与构建。

## 2026-12-01｜gongjin｜ssh｜master｜第一批需求一～八

监管仓准入管理方列与导出、经销商准入注册资本(万)、上海银行提交前营业收入 / 合作柜数提示、货柜列表放款时间 / 结清日期 / 操作类型、发票价税合计金额改名、融资详情商品重量 / 数量合计、预警规则建行平台云贷普惠贷展示、融资明细结清日期。业务 `f4d339f` 已推送；导出、结清日期、操作类型等待后端接口；三-2 / 三-3 编辑变更提示待接口后再做。无 node，未跑类型检查与构建。

## 2026-11-30｜album-miniapp ＋ album-app｜ssh｜main｜选择WiFi页调整并同步APP

小程序：手动输入入口下加「建议优先连接 2.4GHz Wi-Fi」、展开的 5G 去标识、不再预填手机当前 WiFi（只在列表置顶标「当前连接」），产品改动说明改为两端合并版（`123d2ed`、`a1a61ff`、`713a900` 已推送，Node 测试通过）。APP 同步全部四项（`dce3215` 已推送）：频段分组 / 查看更多 / 双频与当前连接标签 / 建议文案 / 记住密码；读当前 WiFi 新增定位授权（安卓各版本声明精确 + 粗略定位，iOS 加 wifi-info 能力由用户配置）。APP 未编译未测试；隐私政策定位用途待产品更新。

## 2026-11-30｜album-miniapp｜ssh｜main｜选择WiFi页频段、双频标注、带出手机WiFi、记住密码

用户四项（先只改小程序）。结论：双频合一能分辨（设备扫描每条带信道，同名 2.4G / 5G 都有即是）；手机当前 WiFi 能取（`wx.startWifi` + `getConnectedWifi`，非隐私接口）；系统不开放读取已存 WiFi 密码，改为小程序配网成功后本机记住。落地：列表默认只列 2.4G，末尾「查看更多」展开 5G（标「5G」），双频标「双频」，手机当前 WiFi 置顶标「当前连接」，手动输入预填；账号密码页按名称带出记住的密码。业务 `a706195` 已推送；Node 跑过相关测试（新增 8 组、wifi-search 21 组），全量另有 6 个改动前就失败；未真机。
追加：产品改动说明 `docs/reports/2026-11-30-相册小程序改动说明.md`（`febab2b` 已推送）；APP 端本轮未改。

## 2026-11-30｜path-of-solitude｜ssh｜main｜法师 V2 与法杖接入

用户已上传压缩后的法师 V2（20.6 万三角形、Mixamo 骨架 28 根无手指、自带 Running / Walking / Hit_Reaction）与法杖。新增 `tools/glb_simplify/`（Go 减面，人物 → 2 万、法杖 → 3000）、`tools/weapon_origin.py`（法杖原点挪到握点）、`tools/retarget_mixamo.py`（原法师 17 段动作按骨架差异转到 V2、保留 V2 受击并改原地、右手 `Grip_Main` 逐帧写法杖朝向与杖底防穿地、双面材质）；`mage.glb` 换成 V2（3.25 → 2.12MB）、新增 `mage_staff.glb`（0.24MB），删除 upload 交接文件。`hero-models.ts`：法杖、身高 1.7、杖头 tip、步速重测（跑 3.46 / 走 1.01 格/秒）、靴底重测、新增 `hitHeavyOnly`（普通受击仍轻微后仰）。业务 `3152f8f` 已推送；离线渲染与动画组件模拟核对，无 Cocos，未预览、.meta 未生成。

## 2026-11-30｜path-of-solitude｜ssh｜main｜法师 V2 与法杖压缩上传

用户新建的法师 V2 与法杖在本机、体积太大不便上传；体积主要在贴图。新增 `tools/shrink_glb.py` 只压贴图（网格 / 骨骼 / 蒙皮 / 动画逐字节保留，读回核对），`raw_models/upload/` 下 GLB 进 Git 作为交接目录，美术素材清单写交接步骤与接入做法（法杖挂右手 `Grip_Main`，现有 17 段动作转到 V2 骨架）。业务 `2ef9db7` 已推送；GLB 处理逻辑用现有模型测过，Blender / Pillow 缩图未实际运行；绑定待文件上传后做。

## 2026-11-30｜flowerpot-app｜ssh｜main｜iOS 新增纪念日上传图片「图片处理失败」

上传前压缩原只走 `dart:ui` 解码读回；iOS 默认开广色域，iPhone P3 照片被解成 10 位扩展 sRGB，读回 / 缩放不可靠且失败不留日志（Android 不开广色域，正常）。`UploadImage.prepare` 改为两条解码路：广色域、读不回、长度不符或出错时改用 `package:image` 纯 Dart 解码，出图规则不变；每次处理写联调日志「图片处理 ✓ / ↻ / ✗」。未加选图器缩图（锁定 image_picker_ios 早于 10 位缩放修复）。业务 `275b5dd` 已推送；无 Flutter，未编译、未测试、未真机。

## 2026-11-27｜flowerpot-app｜ssh｜main｜重新配网后自定义纪念日不同步、设备改名核对

App 原把 DP154 当只写、丢弃设备上报，列表只认后端按涂鸦设备 id 查的结果；现按设备 154 上报补齐（后端条目挂旧 id 就改挂，后端没有就按设备内容重建并替换设备旧 id），重新配网前后比对设备 ID（id 变、uuid 同则纪念日跟着搬），配网成功与设备快照记录设备 ID / uuid / 激活时间。改名两端均调用涂鸦 SDK，未改。业务 `62637f5` 已推送；无 Flutter，未编译、未测试。

## 2026-11-27｜path-of-solitude｜ssh｜main｜序章剧情接入游戏

按用户定稿的序章叙事接入：营地三条线索、艾琳·莫格与迦南分阶段对话、三位上代守护者各一张占位地图与占位首领（荒滩通关后同时开放、顺序自选）、契约信物羊皮纸与图鉴、薇拉潜伏 / 摊牌两条终局线、死寂营地与结尾字幕、调试台序章联调。符文学徒改名苔丝避免与艾琳重名。业务 `d196379` 已推送；core 剧情用 Node 去类型跑通全部分支，服务端 selftest 在临时副本中通过；无 Cocos，未预览。

## 2026-11-26｜path-of-solitude｜ssh｜main｜法师施法走路与受击、白天光照、篝火加载

法师 12 段施法分变体随机、移动中施法改走路（施法移动倍率 0.45）、特殊攻击打断播受击、阵亡动作播完；全局白天光照、去掉人物亮光、篝火预制体加载改为按路径 + 名字兼容。mage.glb 无 hit / roll，待用户提供。业务 `ac3b8e6` 已推送；无 Cocos，未预览。

## 2026-11-26｜path-of-solitude｜ssh｜main｜法师手臂静止姿势、营地地板 V3、包体控制

查明手臂错位根因是合并时不带皮动作（T 字）套到带皮本体（A 字），新增 fix_mixamo_rest 修正法师并接入合并脚本；主城换 V3 Wang 地板（每块 1 格、各向异性过滤）；按微信包体口径核对（合计约 16MB + 引擎，未触及），精简地板与引擎模块。业务 `5250783` 已推送；无 Cocos / Blender，未构建、未看画面。

## 2026-11-26｜flowerpot-app｜ssh｜main｜iOS 设置页设备名多出数字

花盆设置页顶部原来直接用涂鸦原始设备名（重复激活带序号如「花盆test4」，随 iOS 整台推送变化、可能为空），改为与列表 / 首页同一显示规则 `deviceDisplayName`，「其他设置」对话框同改，原始名变化写联调日志。业务 `e1a4a71` 已推送；未编译、未运行测试。

## 2026-11-26｜path-of-solitude｜ssh｜main｜地板 V2 Wang 无缝随机拼接

两张斜俯视 V2 地板做成 Wang 瓦片图集（16 边组合 × 4 变体，最小误差切割，典型边条），游戏按格哈希随机拼接，无缝且无周期重复；主城 V2-2、荒滩 V2-1，生成器入 tools/wang_tiles。推送前分叉用户选合并，业务 `208e16c` 已推送；无 Cocos，未看实际画面。

## 2026-11-26｜path-of-solitude｜ssh｜main｜新地板与法师手臂外展

用户四张地板缩 1024 并做无缝后进分包 ground_tiles，主城地板1、荒滩地板2，调试台可切换；法师走跑摆臂插进胸甲披风，动画采样后上臂外展 22°（可调）。推送前两次分叉（用户分别选变基、合并），业务 `c2e79e1` 已推送；V2 斜视角地板评估为不宜直接用作平铺地面，待用户决定。无 Cocos，未看实际画面。

## 2026-11-26｜path-of-solitude｜ssh｜main｜主城篝火与歇到天亮

篝火 GLB 移进新分包 town_props 并压到 0.60MB（无颜色贴图，暂用 tint）；CampfireVFX 组件做三层 3D 粒子与闪烁火光（新增 mat_particle 保证粒子着色器打包，失败退回简易火焰）；篝火「歇到天亮」回满生命魔力与药剂、天数加一、补给商换货，联网新增 `/api/rest`、天数以服务端为准。业务 `32846f3` 已推送；无 Cocos / esbuild，未预览、未跑 selftest。

## 2026-11-26｜path-of-solitude｜ssh｜main｜法师贴地影子与落地扬尘

实测靴底高度偏差 ≤0.013 格；查出站立滑步来自骨盆抵消，法师改为不抵消、靴底按动作修正，影子改为骨盆跟随 + 双脚接触影子，跑步按左右脚落地相位扬尘，可选主角平面阴影（默认关）。推送前与用户 `5497c05`（两个 .meta）分叉，用户选变基。业务 `047e4e3` 已推送；无 Cocos，未看实际画面。

## 2026-11-26｜path-of-solitude｜ssh｜main｜法师跑动步频实测

用户反馈跑动偏快、不真实。实测法师 Mixamo 跑步原速对应 3.45 格/秒（旧估 2.2，导致加速 1.37 倍），改为按实测速度换算倍率、按目标速度挑走 / 跑，满速 0.88 倍原速播放；调试台新增「主角跑动」。战士、游侠保持原样。业务 `2051766` 已推送；无 Cocos，未看实际画面。

## 2026-11-26｜path-of-solitude｜work｜main｜暗红战士骨骼资产

独立交付暗红战士与灰岩巨锤 GLB，角色含 35 个骨骼节点、六段动作，另在目标项目本地保留 Blender 源、FBX 和预览。Blender 重导入及逐帧握点检查、Cocos 3.8.8 隔离导入通过。业务 `e5c9eda` 已推送。

## 2026-11-25｜path-of-solitude｜work｜main｜怪物源模型交接

先配置源模型 Git LFS（`8d80e0f`），按用户最新要求恢复 `raw_models/` 忽略并移除 LFS 属性。使用 Blender 5.3 生成腐化灰犬和新版灰鬃的报告，汇总 61 个动作和贴图检查结果。业务提交 `7dd2f47` 已推送，两份源模型均未跟踪。用户将 Markdown 转交 SSH 端安排接入。

## 2026-11-24｜path-of-solitude｜work｜main｜本地源模型和序列帧目录

建立本地 `raw_models/` 与序列帧输出目录，README 记录后续渲染脚本路径。Git 忽略规则、PNG 可追踪性和源模型零跟踪已校验。业务提交 `33f5749` 已推送，渲染脚本由后续 SSH 任务完成。

## 2026-11-24｜flowerpot-app｜ssh｜main｜iOS 涂鸦 SDK 7.8 → 7.11

`ios/Podfile` 的 `ThingSmartHomeKit` 改为 `~> 7.11.0`，与新包名 com.common.yikaltdtext 导出的安全组件配套（7.8 是 08-20 旧包名时期组件的版本，11-13 改包名后未跟改）；对比 tuya-pod-specs 两版 podspec 与所用模块头文件，用到的接口无删改；补项目 history 与 AI_CONTEXT。cb46854 已 push；未 pod install、未编译。

## 2026-11-24｜flowerpot-app｜ssh｜main｜iOS 设备移除即时消失、温标切换读数换算

iOS `deviceRemoved:` 改按实例反查登记的 id（移除时 deviceModel 已为 nil，事件被丢）并补 home 移除回调；温度读数记录上报时温标，146 先到时换算到当前温标，本机下发温标同步换算；补测试与项目文档。dfb896b 已 push；未编译、未运行测试。

## 2026-11-23｜path-of-solitude｜ssh｜main｜地面掉落与界面锻铁化

地面掉落小模型、弹出动画、光柱、紧贴短名铭牌与防重叠、点击拾取；Kenney CC0 边框染古铜做九宫格面板 / 按钮 / 格子 / 详情卡，新色板，详情卡词缀阶级区间，双球液体与刻度环；查询去 slice、暴击顿帧。737bc53、80e1f47 已 push；未运行。

## 2026-11-23｜path-of-solitude｜ssh｜main｜孤行者模型与关键帧动画

原创主角模型（三路线装扮、披风提灯）与手调关键帧动画（跑步、各武器攻击、翻滚、受击、倒下，分层混合、次级动作、刀光拖尾）；另真机音效不受静音开关影响（fcc73eb）。bad72cd 已 push；未运行。

## 2026-11-23｜path-of-solitude｜ssh｜main｜骨骼动作、标题页、音效与文字显示

分件骨骼（主角按武器攻击、四足兽 / 甲壳兽步态）、标题页重做、24 个音效（CC0 RPG Sound Pack + 原创合成）与音效系统、面板类文字改 bitmap 防缺字。60b4497 已 push；未运行。

## 2026-11-23｜path-of-solitude｜ssh｜main｜程序化动作与微信性能优化

通用程序化动作（玩家 / 怪物，2D / 2.5D）、怪物节点池、Painter 指令比对免重建、每帧分配清理、60 / 30 帧自适应、构建后开高性能模式脚本；文字缺失（字号归档防字符图集写满、天赋卡换行、技能说明）。1510015 已 push；未运行。

## 2026-11-23｜path-of-solitude｜ssh｜main｜修复微信包进图渲染报错

内置着色器未进包导致 descriptorIndices 报错：新增两个材质资源引用 builtin-standard / builtin-unlit 并预加载，渲染出错自动退回 2D。d1329cf，按用户指示合并远端 2e871ff 为 b26b8e7 后已 push。

## 2026-11-23｜path-of-solitude｜ssh｜main｜运行错误上报与进图日志

微信构建选完起始武器卡住、无游戏报错；读代码未找到确定原因，加错误框上报（主循环 / 输入 / wx.onError）与进图步骤日志，3D 初始化失败时清理残留。60953f2 已 push；未运行，待用户回传日志。

## 2026-11-23｜path-of-solitude｜ssh｜main｜战士与游侠武器路线

新增战锤 / 巨锤（战士）与长弓（游侠）两条武器路线：板甲 / 皮甲、攻击词缀、12 个技能与 8 种表现、5 个攻击辅助、破甲、星盘 8 扇区、新档选起始武器、掉落偏向当前路线、服务端三套起始配置。7289722 已 push；未运行，仅静态检查。

## 2026-11-23｜path-of-solitude｜ssh｜main｜修复启动灰屏与贴图加载

微信小游戏构建后灰屏：场景自带 Main Camera 与界面摄像机同优先级且后绘制，清成灰色；改为启动时停用场景其他摄像机、界面摄像机优先级固定 100。PNG 导入为 texture 类型时改取贴图自建 SpriteFrame。ad888ae 已 push；未运行。

## 2026-11-23｜path-of-solitude｜ssh｜main｜删除误提交的 dist/

按用户同意删除旧原生版构建产物 dist/（47 个文件）并在 .gitignore 加回 dist/。6c41aa4 已 push。

## 2026-11-23｜path-of-solitude｜ssh｜main｜打击反馈与法师联动

伤害数字合并跳动与分色、血条残影与状态标签、首领阶段刻度、顿帧与后坐；新增元素反应（碎冰 / 熔蚀 / 雷爆 / 超导）、元素残响与七个改规则中点，设计文档写明各玩法短板与平衡标准。76b3d02 已 push；未运行，仅静态检查。远端 d3acd48 含疑似误提交的 dist/，待用户决定。

## 2026-11-23｜path-of-solitude｜ssh｜main｜横屏与 2.5D 画面

默认横屏；新增 Cocos 3D 表现层（斜俯视镜头旋转 90°、灰雾与提灯光照、立体地形、低多边形模型、两个动态特效批、投影文字），与 2D 表现层可互换、模拟层不改。8631aa2 已 push；未在 Cocos 中运行，仅静态检查。

## 2026-11-23｜path-of-solitude｜ssh｜main｜迁移 Cocos Creator、收窄到主城与迷雾荒滩

按用户要求改用 Cocos Creator 3.8（TS）重写并删除原生版本：纯逻辑模拟层 + 表现层 + 事件总线配置驱动剧情 + 注册表扩展点；只保留主城与第一张图并重调难度与掉率（蓝装稀有）；新增补给商与开发调试台；合并美术侧素材（merge，冲突为旧代码按删除处理）并自绘通货与辅助宝石图标；服务端改为打包复用客户端 core。f6aa318 / c4888b4 / 0770fd1 已 push；游戏、构建、服务端均未运行，仅静态检查。

## 2026-11-23｜path-of-solitude｜work｜main｜星盘、行囊、药剂与地图美术

新增 36 张贴图，接入天赋纹章、八个穿戴槽、生命与魔力双球、各三档药剂外观、五个关卡与营地地表。43 张资源集中登记。构建、交互模拟和 `dist/` 忽略检查通过。业务提交 `f242e08` 已推送。

## 2026-11-23｜path-of-solitude｜work｜main｜法师与六个主动技能图标

同步第一章可玩版本后接入法师、战斗栏与技能石面板的六个主动图标。发布包包含七张透明 PNG，构建成功，微信开发者工具竖屏模拟器进入迷雾荒滩后确认显示。业务提交 `c875a45` 已推送。

## 2026-11-23｜path-of-solitude｜ssh｜main｜第一章可玩版本、联网鉴权与构建混淆

在上一轮未提交的核心逻辑上补齐入口、场景、界面与战斗：5 张地图 + 3 首领、12 辅助宝石、127 节点天赋星盘、星砂通货做装、灰市赌装备、异界星图与升华；新增零依赖服务端（签名鉴权、经济逻辑下沉）与 rollup 混淆构建；命名合规规范与美术资源设计规范入库。caa6531 已 push；游戏、构建、服务端均未运行，仅静态检查与签名算法对照。

## 2026-11-23｜album-admin｜ssh｜main｜左侧菜单可纵向滚动

全局 `.sidebar-container` 的 overflow:hidden 盖掉了侧栏自身的滚动，改为纵向可滚、高度由 top/bottom 决定。4587457 已 push；未 build、未浏览器核对。

## 2026-11-23｜flowerpot-app｜ssh｜main｜iOS 配网页自动带出当前 Wi-Fi 名称

iOS 读当前 SSID 缺 Access WiFi Information 能力和定位权限，补 entitlements、读取前申请定位（含临时精确位置）；涂鸦 SDK 同受限制。需开发者账号给 App ID 勾选该能力。4508e27 已 push；同日补 Hotspot Configuration（bcdb7ad 已 push）；记录偶现 Wi-Fi 搜不到与能力配置无关的分析（7102743）。未编译、未真机；待用户在开发者账号手动配置后验证。

## 2026-11-23｜taiqian-h5｜ssh｜master｜资产质押 / 解押信息、企业实名认证对接接口

资产详情质押 / 解押页接 pledge、release 两个接口；我的页认证状态接 orgAuth/list，认证页调 eqb/launchOrgAuth 跳 e签宝。4904ab0 已 push；未跑 analyze / test、未联调。

## 2026-11-23｜taiqian-front｜ssh｜dev｜资产新增校验提示写明具体字段

新增资产校验没过时提示具体未完善的字段（商品明细带行号）；另答人民币被后端要求外币价值的原因（推断后端只认 CNY、dev 编码为 c001），未改。816dccb 已 push；未跑测试 / 构建 / 浏览器。

## 2026-11-23｜flowerpot-app｜ssh｜main｜DP106 土壤湿度改枚举、去掉土壤湿度曲线

需水状态页土壤湿度只显示干燥 / 适中，去掉土壤湿度历史曲线与指标切换，报表页去土壤湿度；相对湿度页未改。c0d26f3 已 push；未编译、未跑测试、未真机。

## 2026-11-20｜flowerpot-app｜ssh｜main｜定位总开关提示的按钮直达定位开关页

权限已给、系统定位总开关关着时（小米需单独开），「去系统设置」改为打开系统定位开关页，提示文案去掉原样显示的星号。fe646d3 已 push；未编译、未跑测试、未真机。

## 2026-11-20｜taiqian-front｜ssh｜dev｜test 合并到 dev，额度账本对接接口

test 合并进 dev（a98015a，页签与 listGrid 冲突已处理）；额度账本对接额度总览统计、资金维度、企业维度及明细分页接口（6de9a29）。均已 push；未调接口、未跑测试 / 构建 / 浏览器。

## 2026-11-20｜taiqian-front｜ssh｜test｜页签标题固定为乾融系统

qianrong 刷新时页签先显示静态旧名「泰乾德邦数字金融管理系统」再跳成「链数融亁 - 页面名」；统一为「乾融系统」，切换和刷新都不变。60c062f 已 push；未同步 dev；未跑测试 / 构建 / 浏览器。

## 2026-11-19｜taiqian-front｜ssh｜test｜修复部分列表高度很小

首屏自适应的外框计算在左右分栏页会把表格缩到最小，改为只算与表格高度无关的部分；菜单管理去掉写死的窗口高度。25fc12b 已 push；未同步 dev；未跑测试 / 构建 / 浏览器。

## 2026-11-19｜taiqian-front｜ssh｜test｜主内容区高度按实际顶栏计算

qianrong 主内容区高度沿用若依 84px，实际顶栏加标签栏是 108px，底部 24px 被裁掉，页面底部留白看不到；改为 60 / 108。79954e4 已 push；未同步 dev；未跑测试 / 构建 / 浏览器。

## 2026-11-19｜taiqian-front｜ssh｜test｜日志页标签卡片底部留间距

首屏固定表头改为同时扣除表格外层容器在表格下方的空间，日志页 log-workspace 卡片底部恢复 20px 留白。c3cde54 已 push；未同步 dev；未跑测试 / 构建 / 浏览器。

## 2026-11-19｜flowerpot-app｜ssh｜main｜登录页隐藏微信快捷登录

iOS / Android 都隐藏微信快捷登录（开关关闭、代码保留），快捷登录全关时「其他登录方式」分隔线一并不显示。9f4399c 已 push；未编译、未跑测试。

## 2026-11-19｜taiqian-front｜ssh｜test｜列表超出首屏固定表头

qianrong 25 个 vxe-grid 列表统一按首屏剩余高度设置 maxHeight（最小 360，自带高度的页面不接管），超出时表格内滚动、表头固定。ec7119f 已 push；未同步 dev；未跑测试 / 构建 / 浏览器。

## 2026-11-19｜taiqian-front｜ssh｜test｜字典数据页已选条件清空即返回字典管理

qianrong 字典数据页（/config-audit/dict-data/index/:id）字典名称条件被清空时，关闭当前页并返回 /config-audit/dict。fc6570b 已 push；未同步 dev；未跑测试 / 构建 / 浏览器。

## 2026-11-19｜flowerpot-app｜ssh｜main｜设备名称按系统语言动态显示

页面设备名改走 deviceDisplayName：本机改过名显示自定义名，否则按产品 ID 现查的涂鸦产品名（随系统语言，中文「花盆test」/英文「Flower Pot Test」），查不到才用激活时存下的设备名。b24d638 已 push；未编译、未跑测试、未真机。

## 2026-11-19｜flowerpot-app｜ssh｜main｜iOS 默认简体中文

iOS 本地化只声明 zh-Hans（开发区域同改），任何系统语言下涂鸦都按中文返回名称，对齐以前安卓的表现。b8fe84d 已 push；未编译、未真机。

## 2026-11-19｜flowerpot-app｜ssh｜main｜iOS 声明简体中文本地化

iOS 只声明英文，中文 iPhone 上涂鸦按英文返回产品名（Flower Pot Test），Android 跟随系统语言正常；加 CFBundleLocalizations zh-Hans / en。后端无设备名称客户端接口，「后端改名优先」未做。fc77750 已 push；未编译、未真机。

## 2026-11-19｜flowerpot-app｜ssh｜main｜设备列表名排查 + 联调日志排版与设备快照

「Flower Pot Test」是涂鸦 SDK 返回的设备名（列表只在设备名为空时才用按产品 ID 查到的产品名），非代码问题，显示规则未改。联调日志加设备列表快照（显示名与来源、涂鸦设备名、按产品 ID 查到的产品名、手机系统语言等），日志框一条一块、可逐条 / 全部复制。3cf96eb 已 push；未编译、未跑测试、未真机。

## 2026-11-19｜album-admin｜ssh｜main｜IoT管理新增消息通知查询

按原型新增按设备查消息通知页（/admin/notification/list：设备号必填、四种文案语言、20/50/100 分页、payload 抽屉），设备详情页可直达；后台菜单 IoT管理 下新增 192。41b1166 已 push；未跑 test:iot / build、未联调。

## 2026-11-19｜flowerpot-app｜ssh｜main｜OTA「正在确认升级结果」最多 3 分钟出结论

确认段由 2 分钟「暂未确认」改为 3 分钟到点最后现读给结论：升级完成 / 升级失败（在线版本未变，可重新升级）/ 升级超时（新终态，可重新检查）；其他设置行与设备页轻提示同步，收尾后晚到版本仍转成功。d94c57c 已 push；未编译、未跑测试、未真机。

## 2026-11-18｜taiqian-front｜ssh｜dev｜资产管理单据类型改读 assetBillType

后端已把单据类型改名为 assetBillType / 字典 asset_bill_type（新增必填），PC 资产列表、详情、新增同步改名。03b724a 已 push；未跑测试 / 构建；新字典编码是否沿用旧值待核对。

## 2026-11-18｜taiqian-h5｜ssh｜master｜资产列表、详情对接 qianrong 资产接口

资产列表（finance/asset/list，分页 + 资产编号搜索 + 下拉刷新）和详情（finance/asset/detail/{id}）改为调用 qianrong 资产接口，带登录 Token；库存、提货、质押 / 解押无接口，接口模式下隐藏入口，演示模式保留。路由参数改为资产 ID。f99cd9d 已 push；未跑 analyze / test、未联调；字典中文名内置待核对。另发现后端单据类型字段已改名 assetBillType，PC 端仍读 assetType，未改。

## 2026-11-18｜taiqian-h5｜ssh｜master｜对接短信登录、身份树与切换身份

四个接口串成登录流程（发码 → 短信登录 → 身份树 → 切换身份），一个身份直接进、多个身份登录页选择、我的页底部弹层切换；ApiClient 改为按体内 code/msg 判错并带 Bearer Token；会话存 localStorage。f71ffa1 已 push；未跑 analyze / test，Token 字段与真实返回待联调核对。

## 2026-11-17｜flowerpot-app｜ssh｜main｜iOS 配网列表与设备列表按产品 ID 取涂鸦名称和图片

iOS 设备列表补涂鸦产品图 iconUrl（此前 iOS deviceMap 缺该字段）；iOS 广播 pid 依次读 productId / productKey / pid，产品信息解析加固（NSNull、外包一层）并写 pairingLog；搜索页图标先按广播 pid、再按云端回的产品 ID 认，都认不出画涂鸦产品图；设备列表名为空时用涂鸦产品名。「连接 Wi-Fi」页顶部动图两端同一份代码，未改。c1a8655 已 push；未编译、未跑测试、未真机。

## 2026-11-16｜flowerpot-app｜ssh｜main｜iOS 涂鸦桥接对齐 Android、设备页文案改用涂鸦产品名

iOS 补设备自报 Wi-Fi 列表（connectAndQueryWifiListWithUUID + pairDeviceWithUUID 复用连接）、产品名、割草机按通道下发、消息通知取消息、设备告警，修正双模配网 failure 回调参数；花盆设备页「东方金穗」改为涂鸦产品名（问不到说「设备」），外部通用页面不变。1bec5c4 已 push；未编译、未跑测试、未真机。

## 2026-11-16｜flowerpot-app｜ssh｜main｜核对语种切换：花盆已隐藏、割草机保留

只核对，未改代码。花盆的 App 语种设置与设备语言（DP153）已隐藏、界面固定中文；割草机「语言切换」（DP109）保留。给出无日志 Android 用户包打包命令。

## 2026-11-13｜album-miniapp ＋ album-app｜ssh｜main｜固件升级判断按升级类型、强提醒一次、缓存

1 强制、2 强提醒弹框，3 弱提示 / 4 不提示只亮红点。强提醒只在进入详情页时每次启动弹一次；详情页按钮只判强制；列表页、首页首次点击时 loading 现查并写本地缓存，升级完成后更新缓存。小程序 65492b0、APP e82059c 已 push；未跑测试。

## 2026-11-13｜taiqian-front｜ssh｜test｜角色菜单树回填 menuType

角色新增 / 编辑 / 详情与权限配置面板按 listMenu 回填 menuType，页面不再被当成按钮横排。13d3023 已 push；未跑测试。停用父菜单的子项挂顶层的问题仍待后端处理。

## 2026-11-13｜taiqian-front｜ssh｜test｜角色菜单树错乱排查

只排查，未改代码。原因是后端 menuTreeList 缺 menuType，导致页面被显示成按钮；停用父菜单的启用子项被挂到了顶层。

## 2026-11-13｜album-miniapp ＋ album-app｜ssh｜main｜投屏步骤卡只在单张显示

批量投屏不显示步骤卡，仍按原来的内容展示（进度卡 + 逐张列表）。小程序 4654c54、APP 07610af 均已 push；未跑测试。

## 2026-11-13｜album-miniapp｜ssh｜main｜修复测试重复声明 page5（上传报错）

wifi-projection 测试 ⑫ 的 page5 与原有用例重名，导致开发者工具上传编译失败。已改名为 pageKeys，dd3880b 已 push；未跑测试。

## 2026-11-13｜album-app｜ssh｜main｜系统分享预览卡显示 APP 图标

iOS 用 LPLinkMetadata 显示标题与图标；Android 10+ 用 EXTRA_TITLE 与 ClipData 缩略图，图标由只读 ShareIconProvider 提供。cfcc943 已 push；未编译、未上真机。

## 2026-11-13｜album-admin｜ssh｜main｜优雅刷新编辑页去版本ID、提示间距

编辑页不显示版本ID（详情保留）；非 fpga16 产品提示与产品下拉留 18px。已 push，未构建。

## 2026-11-13｜album-miniapp ＋ album-app｜ssh｜main｜WiFi 投屏幂等键

play 带 Idempotency-Key：批量每张图一个新键，「重试未成功的」复用（刷屏方式变了换新），新进入结果页全部新键；4090 提示处理中。小程序 e7c172d、APP 1248a69 已 push。测试未跑，未联调。

## 2026-11-13｜taiqian-front｜ssh｜dev｜新增资产申请金融产品改取 productOptions

选融资企业后按 orgId 调授信通过的金融产品下拉。dev/7d98187 已 push，测试未跑。

## 2026-11-13｜taiqian-front｜ssh｜dev｜菜单调整核对 + 资产管理对接

切 dev；菜单重组后文件不用挪，认证管理旧路径跳转改按路由名称；资产管理对接列表 / 详情 / 新增接口。dev/bec80d6 已 push。构建 / 测试未跑，未调新增接口。

## 2026-11-13｜album-admin ＋ album-miniapp ＋ album-app｜ssh｜main｜优雅刷新读最新版本 + 红点、OTA管理菜单

后台加版本说明 upgradeTips（989ddf1），菜单新建一级「OTA管理」（191）并移入固件版本 120 与优雅刷新管理 163（e523630、6288bc0，线上已写入复核）。小程序（ef1f586）/ APP（a5c73fc）去掉版本列表，读设备详情最新版本与版本说明，本地缓存版本号红点。测试未跑，未联调。

## 2026-11-13｜album-admin ＋ album-miniapp ＋ album-app｜ssh｜main｜优雅刷新改名与 4047

后台改名优雅刷新管理（2100750，菜单节点改名仍待执行）；小程序（bc10a10）/ APP（0a05271）改名优雅刷新升级、4047 多语种提示「今日升级次数已达上限」、不显示设备 FPGA 版本。「推送用户」按用户要求暂停。测试未跑，未联调。

## 2026-11-13｜album-admin ＋ album-miniapp ＋ album-app｜ssh｜main｜FPGA版本调整与渲染固件管理

后台 FPGA固件版本改名 FPGA版本、去升级类型（固定传 4）、只选 fpga16 产品（admin 24aa40f）；菜单节点 163 改名未执行（权限拦下）。小程序（c28c804、97ebb00）/ APP（0908c81）新增渲染固件管理与安装页（复用 OTA，type=fpga），版本列表接口与简介字段待后端。无 Node / Flutter，测试未跑，未联调。

## 2026-11-13｜album-admin｜ssh｜main｜内置图管理

新增内置图管理六页与 13 项 /admin/intimg 接口，FACTORY 连续前缀下发；后台菜单 179–190 已写入。main/a3bce9b 已 push。无 Node，build / 测试未跑，写接口未联调。

## 2026-11-13｜album-miniapp ＋ album-app｜ssh｜main｜固件强制升级 / 强提醒升级判断

WiFi 在线、蓝牙已连接时判断：详情页进入后与功能按钮判断强制 + 强提醒，我的设备投屏 / WiFi 轮播设置、首页拍照 / 相册投屏只判强制；小程序撤掉启动强制升级弹窗；升级方式先读 compulsory。小程序 main/dd618ce、APP main/fa7d672 已 push。无 node / Flutter，测试未跑，未联调。

## 2026-11-13｜album-miniapp ＋ album-app｜ssh｜main｜OTA 进度条 19/39/59/79 必须等下一档数值

progressCap 去掉按状态放开到 98 的两条分支（FLASHING、DOWNLOADING 无数值），没数值就进入 FLASHING 才按不上报走到 98。小程序 main/0685e88、APP main/fdc925b 已 push。无 node / Flutter，测试未跑，未联调。

## 2026-11-12｜album-app｜ssh｜main｜修复 release 编译错误（parseOtaProgress 变量同名）

parseOtaProgress 局部变量与参数同名导致编译失败，改名 rounded。已 push。无 Flutter，编译未跑。

## 2026-11-12｜album-app｜ssh｜main｜开关关闭样式同小程序、加载转圈统一橙色

新增 AppSwitch（关闭浅灰底白圆钮、无描边），消息中心、轮播设置、TF 卡、投屏预览开关换用；主题转圈默认橙色，WiFi 各页首屏加载用 PageLoading。main/e7ab1da 已 push。无 Flutter，analyze / test / 编译 / 真机未跑。

## 2026-11-12｜album-miniapp + album-app｜ssh｜main｜WiFi 投屏进度页加步骤、去日志面板；OTA 页加进度条

两端同口径：WiFi 投屏结果页进度条下方加四步（准备投屏 / 图片上传中 / 图片处理中 / 已发送，屏幕即将刷新，同配网步骤样式），去掉黑底投屏日志面板；WiFi 固件升级页步骤上方加进度条，按 progress 分档匀速前进（停 19/39/59/79、不上报 98、VERIFYING 100）。photo-album main/959325b、flutter main/e16fd03 已 push。无 node / Flutter，测试 / 编译 / 真机未跑，OTA 进度未联调。

## 2026-11-12｜album-app｜ssh｜main｜修复 release 打包三处类型编译错误

相册删除 recordResult 的类型补 failedIds；WifiCastResultPage.state 改为可空，为空时回退到「产品未配置」；WiFi 分享页 owner 判空后存成非空 final 再进 setState。main/287ac4f 已 push。无 Flutter / Android SDK，analyze / test / 编译未跑，待本地重新打包。

## 2026-11-12｜taiqian-front｜ssh｜test → dev｜组织与权限空值统一显示「-」

qianrong：企业用户、账户、部门、角色的列表与详情空值统一显示「-」（列表 emptyCell 选项 + 插槽列，详情头卡与只读字段）。test/d1a49dc、dev/d5960b3 已 push。无 Node，测试 / 构建 / 浏览器未跑。

## 2026-11-12｜album-app｜ssh｜main｜分享改为直接调系统分享

点「分享设备」直接弹系统分享面板，去掉自定义弹层与微信网页卡片（wifi_wechat_share.dart 删除）。main/050f028 已 push。无 Flutter / Xcode / Android SDK，analyze / test / 编译 / 真机未跑。

## 2026-11-12｜album-app｜ssh｜main｜WiFi 分享弹层改图标宫格、加系统分享

分享弹层改图标宫格：微信好友（装了才显示）/ 更多应用（原生系统分享，兼容 WhatsApp、LINE 等海外社交）/ 复制链接；无新增依赖。main/770d64f 已 push。无 Flutter / Xcode / Android SDK，analyze / test / 编译 / 真机未跑。

## 2026-11-12｜album-app｜ssh｜main｜WiFi 分享产品 ID 改取设备详情

列表接口不下发 productId，分享页取缓存恒为 0 一直置灰；改取 getUserProductDetail 的 productId / deviceId，缓存兜底。main/7aa0118 已 push。无 Flutter，analyze / test / 真机未跑。

## 2026-11-12｜taiqian-front｜ssh｜test → dev｜操作日志详细改调详情接口

qianrong：操作日志「详细」改调 GET /monitor/logOper/{operId} 取完整数据（含请求方式、操作方法），不再用受列字段控制的列表行。test/2987018、dev/af9f98f 已 push。无 Node，测试 / 构建 / 浏览器未跑。

## 2026-11-12｜taiqian-front｜ssh｜test → dev｜菜单列表加菜单类型、是否显示

qianrong：菜单列表新增菜单类型、是否显示两列。test/4847276、dev/8268c1d 已 push。无 Node，测试 / 构建 / 浏览器未跑。

## 2026-11-12｜album-app｜ssh｜main｜联调日志默认开启、分享置灰原因写进提示

APP_DEBUG_TOOLS 默认开（TestFlight / release 包也显示浮窗，正式上架传 false）；测试包分享置灰时提示带原因。main/40b49c0 已 push。无 Flutter，analyze / test / 真机未跑。

## 2026-11-12｜taiqian-front｜ssh｜test → dev｜账户管理去部门树、所属部门取 deptName

qianrong：账户管理列表去掉左侧部门树，所属部门列改取 deptName。test/b0e9531、dev/8973d51 已 push。无 Node，测试 / 构建 / 浏览器未跑。

## 2026-11-12｜album-admin｜ssh｜main｜IoT 菜单改名与设备管理并入

后台菜单已写入：IoT监控→IoT管理，原设备管理→设备监控，产品设备→设备管理并移入 IoT 分组（按原 id 移动，权限不变）。代码 main/99c366a 已 push（同步脚本支持移动、标题同步、测试更新）。无 node，测试 / 构建未跑。

## 2026-11-12｜taiqian-front｜ssh｜dev｜账户列表翻页参数、角色越界提醒

qianrong：账户管理翻页请求补上分页器页码（其余列表核对无同类问题）；角色列表新增越界标记列与查看越界弹窗（notice/list 加载后 notice/read）。dev/95a30a5 已 push；同日 cherry-pick 到 test/cd2fec5 已 push。无 Node，测试 / 构建 / 浏览器未跑。

## 2026-11-12｜album-app｜ssh｜main｜共享邀请 H5 立即下载跳官网

没装 App 点「立即下载」统一跳 https://www.boltstar-ai.com/en/download，去掉需登录的版本接口调用。main/905b81a 已 push，待重新上传线上页面。页面未实际打开验证。

## 2026-11-12｜album-app｜ssh｜main｜分享改发 H5 链接、App 拉起与接受页

WiFi 版分享改发 https://iot.boltfox.cn/h5/share.html 链接（微信网页卡片 / 复制链接）；Android / iOS 收 boltstar://share/accept，App 接受页校验有效期后按非所有者绑定。main/bbe207a 已 push。无 Flutter，analyze / test / 真机未跑；落地页下载地址接口需后端放开登录。

## 2026-11-12｜taiqian-front｜ssh｜test → dev｜账户 / 企业表单按原型收字段、去分配类功能

qianrong：账户列表去分配角色；账号（S06）、企业（S04）新增 / 编辑 / 详情按原型去多余字段；角色列表去列字段配置、数据权限、分配用户及其页面 / 接口。test/7d409c2 push，合并 dev/1bb7c16 push。无 Node，测试 / 构建 / 浏览器未跑。

## 2026-11-12｜album-app｜ssh｜main｜WiFi 版设备共享邀请 H5 落地页

新增 deploy/share/share.html：微信内引导在浏览器打开；浏览器里先拉起 App（boltstar://share/accept），没装引导下载、装好后再打开接受。main/4866002 已 push。页面未实际打开；待用户部署给网址、补下载地址后做 App 侧（分享链接、scheme 登记、接受页）。

## 2026-11-12｜album-miniapp ＋ album-app｜ssh｜main｜设备卡默认 Tab、分享置灰排查、APP 联调日志

两端首页点 WiFi 版 / 蓝牙版设备卡进列表默认停在对应 Tab；APP「分享设备」置灰确认为打包缺 WECHAT_MINI_PROGRAM_USERNAME（前端配置，非后端），置灰原因写进日志；APP 新增左下角联调日志浮窗（debugPrint 汇总 + IoT / WS 摘要，release 默认关）。小程序 main/a511838、APP main/c76c09b 已 push。无 node / Flutter，测试 / analyze / 真机未跑；待用户提供小程序原始 ID。

## 2026-11-11｜album-app｜ssh｜main｜WiFi 配网页图标、输入框描边、配网状态页键盘

WiFi 配网页头图、切换、小眼睛与 WiFi 列表图标按小程序 svg 坐标绘制；输入框内层不再画主题橙框，聚焦整框描橙边；离开配网页先收键盘、配网状态页兜底收起；状态列表样式对齐小程序、跑完即恢复息屏。main/42ae540 已 push。无 Flutter，analyze / test / 真机未跑。

## 2026-11-11｜taiqian-front｜ssh｜test｜操作日志详细改版

qianrong：操作日志详细改为摘要头卡 + 信息格 + 请求 / 返回参数并排，参数默认按字段展开、可切 JSON、可复制，长整型 ID 不丢精度。test/174b694 已 push。无 Node，测试 / 构建 / 浏览器未跑。

## 2026-11-11｜taiqian-front｜ssh｜test｜分配用户页分页被遮挡

qianrong：列表面板（ListTablePanel）分页被全局分页样式限高 + 绝对定位挤成一列并裁掉，弹窗里与底部按钮重叠；改回文档流，7 个调用页一并修复。test/9bfa240 已 push。无 Node，测试 / 构建 / 浏览器未跑。

## 2026-11-11｜taiqian-front｜ssh｜test｜产业配置非必填、显示当前系统、合同模板 docx 预览

qianrong：产业配置融资H5 / PC登录配置改非必填；右上角显示当前系统；合同模板详情内嵌 docx 预览（新页面打开、下载，新依赖 docx-preview）。test/244f3bc 已 push。无 Node，测试 / 构建未跑。

## 2026-11-11｜taiqian-h5｜ssh｜master｜登录、资产、我的（演示数据）

ssh 接入 tq-plus-h5（私有挂载同泰乾超级）。按原型实现短信登录、资产模块、我的页面，静态演示数据。master/45dee66 已 push。无 flutter，analyze/test 未跑。

## 2026-11-11｜taiqian-h5｜work｜master｜更正为 Flutter Web 仓库

Codeup `master/2fcdb27` 已同步，正确仓库已建立私人挂载和 `mygithub` 远端。按用户授权更新 GitHub `master` 并核对为 `2fcdb27`，远端仅有 `master`。业务工作区干净。

## 2026-11-11｜taiqian-h5｜work｜master｜接入及首次备份到 GitHub

接入 qianrong H5 独立仓库，建立五项私人挂载并核对未被业务 Git 跟踪。Codeup `origin/master` 已同步，`master/a6ef127` 已推送 `mygithub/master` 并核对提交。业务仓库没有新增提交。相册小程序本轮快进到 `eb3a660` 并刷新索引，正矿因 `origin` 缺少同名分支跳过。

## 2026-11-11｜taiqian-front｜ssh｜test｜字典数据页启用动态列

字典数据页是固定路由，按路由匹配不到列表菜单 2506（system:dict:query，菜单与列配置本就有），页面直接指定 menuPerm。test/7f55b3b 已 push。无 Node，测试未跑。

## 2026-11-11｜taiqian-front｜ssh｜dev｜qianrong 新增三模块静态页面与菜单

额度账本、认证管理、资产管理按 V0.9 原型做静态页面；dev 后端接口新增菜单 2507–2517（新顶级目录数字监管）。dev/c0beb06 已 push；test 分支 = 改动前 ba4b6dc，已 push。无 Node，未构建 / 测试 / 浏览器。

## 2026-11-11｜flowerpot-app｜ssh｜main｜光照页周 / 月柱状图只有最后一天有日期

柱状图日期原按周每 7 根、月每 30 根标一个，点数少时只剩最后一根；改为间隔随点数走（≤ 7 根每根都标，更多时最多 7 个、最后一根必标）。需水、温度、湿度页检查无此问题。main/a4bab94 已 push。无 Flutter，测试未跑，未真机。

## 2026-11-11｜album-miniapp + album-app｜ssh｜main-wifi｜选择WiFi页搜一个显示一个

列表出来后头部不再转圈、可直接重新搜索与手动输入（原先最后一批后还要静默 5 秒）；每批按信号逐条亮出、新行淡入，旧一轮结果作废；加扫描各批耗时日志（慢主要在设备双频扫描，待真机日志确认）。miniapp main-wifi/eb3a660、app main-wifi/aa5d247 已 push。无 node / Flutter，测试未跑，未真机。

## 2026-11-10｜album-app｜ssh｜main-wifi｜绑定设备页雷达各状态尺寸不变

同步小程序同日修复：发现页搜索结束后雷达不再缩小让位给列表（一律 280，与搜索中页一致）；已搜到 / 未发现改用与小程序同图（原为代码画的雷达），三态同框只换图片。main-wifi/1b84812 已 push。无 Flutter，未 analyze / test / 真机。

## 2026-11-10｜album-miniapp｜ssh｜main-wifi｜搜索页雷达各状态尺寸不变

绑定设备页勾选设备停扫后，GIF 换成「已搜到」图时外框 500→340rpx 且静态图占 100%（GIF 占 80%），看着缩小。改为外框各状态固定 500rpx、不参与收缩，三张图统一占 80%；设备列表让位（iPhone 13 约 3 张）。main-wifi/f436a7b 已 push。无 node，测试未运行，未真机。

## 2026-11-10｜album-miniapp + album-app｜ssh｜main-wifi｜restore-builtin 新增 scene

核对 WiFi 版删除设备顺序（两端均为 clearUserProductImg → photo/delete all=true → restore-builtin → delUserProduct，符合）；restore-builtin 支持选填 scene，一键清空传 DELETE_ALL_PHOTOS（删除设备不传），我的上传 / 我的相册 WiFi 版全删后新调 restore-builtin（scene=DELETE_ALL_PHOTOS）。album-miniapp main-wifi/19a507f、album-app main-wifi/2693ba6 已 push。无 node / Flutter，测试未运行，未真机 / 联调。

## 2026-11-10｜album-app｜ssh｜main-wifi｜同步小程序 main-wifi 11-04 ~ 11-09

相册APP main-wifi 先合入 origin/main（cad2bc4 构建号）再同步小程序 11-04 ~ 11-09：轮播服务端化（时区、简单模式、高级卡片、选图弹层）、删除设备 restore-builtin 与一键清空、隐藏休眠入口、消息 lang 与接口文案、共享设备 isCanDel /「我」/ 卡片封面、WiFi / 蓝牙结果页按钮与逐张状态、投屏选择框带状态、防重复点击、我的设备 Tab、我的相册分页与共享照片归属、搜索名称优先、配网去 2.4G、首页标签去图标；顺带修正 wifi_l10n 重名。main-wifi/c55af45 已 push；main 无需改动。无 Flutter，未 analyze / test / 真机 / 联调。

---

## 2026-11-09｜album-miniapp｜ssh｜main-wifi｜首页标签去图标、WiFi 详情一键清空、消息接口文案

首页「WiFi版 / 蓝牙版·尺寸」标签去前置图标（与 WiFi 状态行图标重复）；WiFi 详情隐藏休眠设置入口；新增一键清空（仅所有者，同蓝牙版布局与两级确认，= 删除设备前三步不删设备）；消息列表带 lang=zh-CN、直接显示接口 title / content。main-wifi/6ad937f 已 push；无 node，测试未跑、未真机、未联调。

## 2026-11-06｜album-miniapp｜ssh｜main-wifi｜restore-builtin 按简化返回处理

删除设备第 ③ 步：SENT / SKIPPED 都继续删；出错只有 401（重登）/ 403（提示，设备已删顺序有问题）停下，4000 / 5000 / 网络错误照删。main-wifi/8bd7354 已 push；无 node，测试未跑、未真机、未联调。

---

## 2026-11-06｜album-miniapp｜ssh｜main-wifi｜WiFi 版删除设备调 restore-builtin

WiFi 详情「删除设备」在删云端照片后调 POST /api/device/restore-builtin（deviceNo + 产品 renderMode，取不到不传），成功才删设备，失败提示并中止；解除绑定、蓝牙版不调。main-wifi/e34fdd4 已 push；无 node，测试未跑、未真机、未联调。

---

## 2026-11-06｜album-miniapp｜ssh｜main-wifi｜我的上传删除写请求日志

删除时逐条记接口请求：删除相册记录（delUserProductImgRecord，参数 id）、WiFi 版删除云端照片（photo/delete，实际 body），各记「接口【名称】POST 路径 参数」与「→ 返回 / → 失败」，前缀 [相册删除] / [相册删除][WiFi] 打进 console（浮窗同样可见）；流程与提示不变。main-wifi/f650fd9 已 push；无 node，测试未跑、未真机。

---

## 2026-11-05｜album-miniapp｜ssh｜main-wifi｜轮播按对接文档修订版 ＋ 搜索页 GIF 尺寸不变

轮播设置：简单模式卡片可关闭（不提交基础字段）、任一启用才能存否则置灰；选图统一底部上滑弹层（每行 3 张、每页 21）；时区按语种「中国 / 北京」；设置时间 / 下次刷新带卡片类型；每 N 天 1~30；纪念日只选月日（2 月 28）；轮播中去文字、在线时图标变绿。搜索页搜索中雷达 GIF 不再缩小。main-wifi/666276b 已 push；无 node，测试未跑、未真机、未联调；相册APP 未同步。

---

## 2026-11-05｜album-miniapp｜ssh｜main-wifi｜共享设备「移除」改由 isCanDel 控制

成员接口每条 isCanDel == 1 才显示「移除」、才能移除（不再看所有者身份）；接收者自己那条可移除时显示移除、移除后回首页。main-wifi/c3fd3f1 已 push；无 node，测试未跑、未真机、isCanDel 未联调；相册APP main-wifi 未同步。

---

## 2026-11-05｜flowerpot-app｜ssh｜main｜网络异常与服务器异常分开

没网（后端域名与 3 个公共域名全部解析失败）才弹「网络异常」；有网而后端连不上 / 超时、或后端域名解析不了 → 自动消失的「服务器异常，请稍后重试」toast（5 秒一次）；涂鸦报错有网不提示。main/4c76d04 已 push；无 Flutter，未 analyze / test / 真机。

---

## 2026-11-05｜taiqian-front｜ssh｜dev｜qianrong 多字段拼成的列任一字段可见就显示

页面列 responseKey 为多字段数组即拼接列：任一字段配置可见就显示、只出一列、沿用页面标题，函数 formatter 拿不到 HIDDEN 字段；全部隐藏不显示。dev/8efe678 已 push；无 Node，测试未跑、未浏览器。

---

## 2026-11-05｜album-miniapp｜ssh｜main-wifi｜共享设备接收者自己那行显示「我」

接收者看共享设备，自己那行（成员 userProductId = 本人记录）在原「移除」位置显示灰色文字「我」；所有者不变。main-wifi/804a4cc 已 push；无 node，测试未跑、未真机。

---

## 2026-11-05｜album-app｜ssh｜main-wifi｜合入 main iOS 权限文案、共享设备接收者可见（对齐小程序）

merge origin/main（d570d33）带入 iOS 权限文案本地化；详情「共享设备」接收者可见、共享页接收者无移除 / 分享设备按钮。main-wifi/bc6200a 已 push；无 Flutter，未 analyze / test / 真机。

---

## 2026-11-05｜album-app｜ssh｜main｜iOS 权限弹框文案四语种本地化（审核 Guideline 4）

新增 en / zh-Hans / zh-Hant / ja 的 InfoPlist.strings 并注册进工程，Info.plist 改英文兜底加 CFBundleLocalizations。main/d345c5d 已 push；无 Xcode，未构建 / 真机；build number 未递增。

---

## 2026-11-05｜album-miniapp｜ssh｜main-wifi｜WiFi 详情「共享设备」接收者可见

入口改名「共享设备」，接收者也能进；共享页内容同所有者，接收者无移除 / 分享设备按钮。main-wifi/c338b5e 已 push；无 node，测试未运行；接收者调成员接口未联调。

---

## 2026-11-04｜taiqian-front｜ssh｜dev｜qianrong 发新版后自动刷新、列表小屏最小列宽

部署后旧页面文件 404 时路由自动刷新一次到目标页；列表数据列给最小宽度（多列出横向滚动），操作列默认固定右侧。dev/c8e5279 已 push；无 Node，测试未运行。

---

## 2026-11-04｜flowerpot-app｜ssh｜main｜首页隐藏自定义图片入口、放上选择植物

首页快捷列表第一项换成「选择植物」（门禁同设置页），新图标沿用首页三张底板与青色；改写编译不过的首页用例。main/5dad8c6 已 push；未运行测试，未编译。

---

## 2026-11-04｜taiqian-front｜ssh｜dev｜qianrong 列表省市区编码合成一列「地区」

动态列里的 provinceCode / cityCode / areaCode 合成一列显示地区名称，有哪级显示哪级，全没有为空。dev/1fd9b8a 已 push；无 Node，测试未运行。

---

## 2026-11-04｜album-miniapp｜ssh｜main-wifi｜搜索设备列表优先显示用户设备名称

搜索页按完整设备ID 匹配用户名下设备，命中显示用户的设备名称，否则广播名；只加展示字段，绑定逻辑未动。main-wifi/8c60c8e 已 push；无 node，测试未运行，未真机。

---

## 2026-11-04｜album-miniapp｜ssh｜main-wifi｜投屏按钮防重复点击

新增 tap-guard（执行中忽略 + 冷却 500ms），11 个页面的投屏相关按钮接入并补齐调用链 return；其它按钮未接。main-wifi/df969ee 已 push；无 node，测试未运行，未真机。

---

## 2026-11-04｜taiqian-front｜ssh｜dev｜qianrong 准入列表动态列按当前类型的列表权限查询

四个准入类型共用一个路由，原按路由匹配都取同一列表菜单；改为按选中类型传 access:<类型>:list。dev/a1959a1 已 push；无 Node，测试未运行。

---

## 2026-11-04｜album-miniapp｜ssh｜main-wifi｜WiFi 版分享卡片封面改用 Canvas

分享设备卡片不再用页面截图，离屏 Canvas 画 5:4 封面（设备图 + 设备名 / 规格 + 橙色接受按钮），失败用设备图。main-wifi/1960456 已 push；无 node，测试未运行，未真机。

---

## 2026-11-04｜taiqian-front｜ssh｜dev｜qianrong 右上角公告信息改用独立权限

Navbar 公告信息改按 system:notice:headertopright 显示。dev/3662e27 已 push；无 Node，测试未运行。

---

## 2026-11-04｜taiqian-front｜ssh｜dev｜qianrong 账户管理走动态列、系统启停改调更新状态接口

账户管理恢复动态列字段（列表数据非树形）；系统启停改调 /system/changeStatus（POST {id,status}，Swagger 未收录待确认）。dev/02e32d8 已 push；无 Node，测试未运行。

---

## 2026-11-04｜taiqian-front｜ssh｜dev｜qianrong 按钮权限按第二版菜单数据再核对

角色配置权限 / 数据权限 / 分配用户改用新权限字符（含路由与页内按钮），企业用户启停 org:status，币种修改 currency:edit。dev/4aa6f70 已 push；无 Node，测试未运行。

---

## 2026-11-04｜album-app｜ssh｜main-wifi｜分享卡片带服务器时间戳（对齐小程序）

分享时取 getCurrentTime 写进卡片 t，取不到不分享；main 无需改动。main-wifi/a0c8c5a 已 push；无 Flutter，未 analyze / test。

---

## 2026-11-04｜album-miniapp｜ssh｜main-wifi｜WiFi版分享链接有效期校验

分享卡片带 getCurrentTime 服务器时间戳 t，接受页 chkTimeValid 校验（进页面 + 点接受前），过期 / 校验不了不绑定，缺 t 旧卡片按无效。main-wifi/6a22233、68c8306（只看 retData 布尔值）已 push；无 node，测试未运行，未真机。

---

## 2026-11-04｜taiqian-front｜ssh｜dev｜qianrong 401 页去掉返回上一页

401 页删除「返回上一页」按钮及逻辑，只留返回首页与切换系统。dev/b5fe1ce 已 push；无 Node，测试未运行。

---

## 2026-11-04｜taiqian-front｜ssh｜dev｜qianrong 角色列表按钮权限按新菜单数据

角色列表详情、配置权限改 system:role:query（路由同步），列字段配置及列字段编辑改 system:roleColumn:edit；其余列表按钮已与新菜单数据一致。dev/b498bf3 已 push；无 Node，测试未运行。

---

## 2026-11-03｜album-miniapp｜ssh｜main-wifi｜我的上传投屏记录每页 21 条

「我的上传」投屏记录 pageSize 100 → 21，触底加载下一页；轮播设置选图、投屏记录页仍一次 100 条。main-wifi/6f9d87b 已 push；无 node，测试未运行，未联调。另答复：切回页面重载是页面 onShow 清空重拉所致，非微信机制；用户追加按建议改缓存，main-wifi/63d4fb9 已 push（切后台 10 分钟内回来不请求，从子页面返回静默刷新）；无 node，测试未运行，未真机。

---

## 2026-11-03｜album-miniapp｜ssh｜main-wifi｜WiFi 轮播设置选图带 deviceId

轮播设置「轮播照片」选图列表的投屏记录请求按「我的上传」同规则带 deviceId（设备有完整 ID 才带）。main-wifi/9cb2f46 已 push；追加控制台重点日志（是否传 deviceId 及原因、返回条数），main-wifi/f098443 已 push；「我的上传」页同类日志 main-wifi/63b429c 已 push；无 node，测试未运行，未联调。

---

## 2026-11-03｜album-app / album-miniapp｜ssh｜main + main-wifi｜小程序功能同步到 APP、main 合入 main-wifi

main：小程序 10-28 之后的 main 改动（出帧基地址、连接后回顶）APP 已同步，无新增。main-wifi：APP 同步小程序 10-29 之后改动——WiFi 固件升级（入口 + 四步升级页 + 本地进行中记录）、轮播开启中标记、详情页设备ID / 屏幕尺寸行、我的上传按设备 ID 查、分享成员 joinTime、消息中心升级通知（a9529e8，已 push）。合并：APP origin/main（68dc1b4 构建号）合入 main-wifi（663a2af）；小程序 main 早已全部在 main-wifi。无 Flutter，未 analyze / test / 编译 / 真机。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜树形列表去掉按返回字段隐藏列

树形表格默认不按接口返回字段隐藏列，账户管理显式关闭。dev/e0f8b99 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜树形结构列表不走动态列配置

树形表格（菜单、部门）默认不走生效列字段配置，账户管理（左侧部门树）显式关闭，三页直接加载并显示原有列。dev/9361aa7 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜顶部角色标签显示不完整

角色标签由 el-tag（200px 被截断）改为自定义标签，最宽 420px / 32vw，过长省略并悬停显示完整身份。dev/698140c 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜401 无权限页重写

401 页改为「暂无访问权限」卡片，说明无权限原因，显示访问地址与当前身份，提供返回首页 / 上一页与切换系统；守卫跳 401 带原地址。dev/9b7592a 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜列表按钮权限字符核对

按菜单接口 perms 核对列表操作按钮：系统删除、币种增改删、菜单详情与列字段设置、企业用户新增与启停、角色详情、账号状态开关修正 / 补齐；菜单里缺 perms 的几处待后端确认。dev/3644e86 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜列配置与数据并行、等列配置 loading

列表首屏列配置请求与数据请求改为并行，列配置未回来时表格保持 loading。dev/48b77ac 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜页面切换去掉 out-in 过渡

按分析建议 1 去掉 AppMain 路由切换的 fade-transform out-in 过渡，keep-alive 不变。dev/bfb7dda 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜列表只按接口渲染、页面切换留白分析

列表动态列改为只按接口渲染（屏蔽写死兜底列，序号与操作不变，测试阶段开关 strict）；页面切换留白对比正矿只做分析（AppMain out-in 过渡为主因），未改。dev/866b4f5 已 push；正矿仅同步只读。无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜菜单管理改 vxe 树形、系统启停权限字符

菜单管理由 el-table + Sortable 改为 vxe-grid 树形（扁平转树、虚拟滚动、展开不重建、只同级拖拽且先保存后换位）；系统启用 / 停用开关权限改为 system:system:status。dev/004d44f 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜系统管理列表启用 / 停用开关

状态列改为开关，交互同账户管理账号状态（二次确认、取消 / 失败切回），确认后 system/update 只传 id 与状态。dev/2f37850 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜公告内容露 HTML 标签

通知公告「公告内容」是动态列新增的纯文本列，原样显示了富文本 HTML；改为去标签、还原实体后的文字（所有动态纯文本列通用）。dev/e1d81b2 已 push；无 Node，未验证。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜角色列字段列表内改策略、起止日期拆列

角色列字段弹框去掉导入 / 编辑 / 删除 / 详情，策略与脱敏方式在列表里直接改；融资方案、授信、银行政策快照的起止日期拆成开始、结束两列。dev/e61d620 已 push；无 Node，未验证。

---

## 2026-11-03｜flowerpot-app｜ssh｜main｜割草计划页跟随设备 DP101

计划页本就不存副本、随 DP101 上报重画（编辑 / 删除已按设备当前值合并）；补进页从 SDK 现读 DP101（防过期序号）。main/38253f3 已 push；无 Flutter，未运行测试、未真机。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜切换系统显示默认角色

登录不选角色时 defaultAuthorize 返回的默认角色（context.roleName 有值）也在切换系统旁显示，不再要求 roleId。dev/6cbf64b 已 push；无 Node，未验证。

---

## 2026-11-03｜album-miniapp｜ssh｜main-wifi｜「我的上传」投屏记录按设备 ID 查询

getUserProductImgRecordList 新增可选 deviceId（传了后端按设备查，不传按用户查）；按用户口径只有「我的上传」页（album/list）选了具体设备时带 productDeviceId，其它页面不变。main-wifi/e47e3bf 已 push；无 node，测试未跑、未联调。

---

## 2026-11-03｜flowerpot-app｜ssh｜main｜割草机区域设置页跟随设备上报

反馈机器上设区域 2、App 没反应。区域页只在进页拷贝一次 MowerDevice.zones，不监听上报、不现读；改为进页现读 SDK DP103 并监听设备，无未保存修改时随上报 / 回弹刷新。main/9b1ef34 已 push；无 Flutter，未运行测试、未真机。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜切换系统处显示当前系统与角色

顶部 / 个人中心「切换系统」按钮旁显示当前系统名，选了角色时显示「角色：XX」，悬停显示完整身份；身份存 sessionStorage，缺名称按身份树补。dev/3b01b30 已 push；无 Node，未验证。后续 dev/2e66dd1：按用户口径无角色保持原样，有角色才显示「角色：XX」，不显示系统名，已 push。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜列表动态列：放宽列表菜单匹配

用户没看到 policyColumns 调用（匹配不到列表菜单时静默跳过）；补 B 类按钮、占位菜单、路径前缀、标题兜底，失败不缓存，开发环境控制台提示原因。dev/25efecc 已 push；无 Node，未验证。后续 dev/d5b543b：按用户口径 isList 菜单一律视为占位、作用在上一级页面，权限标识为空才取上一级，已 push。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜列表动态列字段、无权限页 401、公告信息权限

列表列按 policyColumns 动态渲染（菜单 isList 匹配路由取 menuPerm，接口定列复用页面渲染，先列后数据）；未匹配路由的已知页面进 401；右上角公告信息按 system:notice:list 显示。dev/5439e32 已 push；无 Node，测试 / 构建 / 联调未跑。

---

## 2026-11-03｜taiqian-front｜ssh｜dev｜列表列设置：显隐、拖拽排序与本地持久化

24 个标准列表统一走 vxe 原生列设置（面板显隐 / 拖排序 + 表头整格拖拽），按 vxe customConfig.storage 存 localStorage，存储 id 带登录用户编号。dev/1b09a7c 已 push；无 Node，测试 / 构建 / 浏览器未跑。

---

## 2026-11-02｜taiqian-front｜ssh｜dev｜配置权限功能权限接真实数据

功能权限标签原为前端示例模型，改为按角色所属用户组取菜单范围、roleSystems 回显、updateRole 保存。dev/2f1f402 已 push；无 Node，测试 / 构建未跑。

---

## 2026-11-02｜album-miniapp｜ssh｜main + main-wifi｜撤回出帧地址调试显示

联调通过后撤回进度页调试框，保留 data.endpoint 取址。main/7f28502、main-wifi/caf8e43 已 push；测试未跑。

---

## 2026-11-02｜album-miniapp + album-app｜ssh｜main + main-wifi｜出帧基地址改取 data.endpoint

download-endpoint 实际 data={region, endpoint}，两端改取 endpoint（字符串兼容）。小程序 main/610e71b、main-wifi/cddf5ab；APP main/ca8a96c、main-wifi/4a8ac89，均已 push；测试未跑。

---

## 2026-11-02｜album-miniapp｜ssh｜main + main-wifi｜投屏进度页显示出帧地址（调试）；WiFi 详情去掉顶部设备ID

main-wifi/e7a9d36 去掉顶部设备ID；main/46c3c86 进度页显示出帧地址来源 / 基地址 / 请求地址 / 返回（仅开发版、体验版），merge 到 main-wifi f0b4997。均已 push；无 node，测试未跑、未目检。

---

## 2026-11-02｜album-miniapp｜ssh｜main-wifi｜WiFi 详情设备ID、屏幕尺寸行

功能栏设备信息下加设备ID、屏幕尺寸两行（同蓝牙），顶部卡片去掉屏幕尺寸。main-wifi/fc63897 已 push；无 node，测试未跑、未目检。

---

## 2026-11-02｜album-miniapp｜ssh｜main-wifi｜轮播设置轮播开启中标记

我的设备 WiFi 卡与 WiFi 详情「轮播设置」在 strategy.running 时显示绿点 +「轮播中」（样式绘制，正式图标待替换）。main-wifi/c8d8bb9 已 push；无 node，测试未跑、未目检。

---

## 2026-11-02｜album-app｜ssh｜main-wifi｜合入 main 的出帧基地址下发与列表回顶

merge origin/main（77d4df9、31b20c3），README 与 my_devices_page 冲突手工解决（分组 ListView 挂 controller）。main-wifi/c79f9b4 已 push；无 Flutter，analyze/test 未跑。

---

## 2026-11-02｜album-miniapp｜ssh｜main-wifi｜WiFi 版 OTA 升级对接

核对 main-wifi 已含 main 全部提交。按 20261031 对接文档新增 wifi-ota 步骤页（四步到 VERIFYING、失败当前步打叉、msgid 带类型本地保存恢复、4000/4045 按进行中）、详情「固件升级」入口、OTA 消息类型、强制升级弹窗区分 WiFi。main-wifi/c1cac77 已 push；无 node，测试未跑、未真机/联调。

---

## 2026-11-02｜flowerpot-app｜ssh｜main｜联调日志框拉高并常显滚动条

日志区封顶由 180 拉到屏高 45%（不低于 180），滚动条常显。main/5f56e83 已 push；无 Flutter，analyze/test 未跑、未真机。

---

## 2026-11-02｜album-app｜ssh｜main｜同步小程序：出帧基地址下发 + 我的设备连接后回顶

抖动出帧先取 https://iot.boltfox.cn/api/device/download-endpoint 的 data 作基地址，再请求 基地址 + /Client/Basic/imageDitheringBinDownload，取不到回落 ApiConfig.baseUrl；我的设备原有上移动效但无回顶，新加连接设备切换后平滑滚回顶部。main 77d4df9 / 31b20c3 已 push，未合 main-wifi。无 Flutter，analyze/test 未跑、未真机。

---

## 2026-11-02｜album-miniapp｜ssh｜main + main-wifi｜出帧基地址改由 download-endpoint 下发

先 GET https://iot.boltfox.cn/api/device/download-endpoint 取 data 基地址（如 https://api.boltfox.cn/），再请求 基地址 + /Client/Basic/imageDitheringBinDownload，参数不变；取不到回落 api.boltfox.cn。撤回上条的「返回地址下载帧」（a0c76a4），设备列表回顶保留。main 6a2e6b5、main-wifi b00e6c6 已 push。无 node 测试未跑、未真机。

---

## 2026-11-02｜album-miniapp｜ssh｜main + main-wifi｜纠正出帧地址 + 返回地址下载 + 设备列表连接后回顶（出帧部分已撤回，见上条；回顶保留）

撤回上一条（出帧接口改回 api.yikaltd.com）；接口成功返回帧地址时拼 https://iot.boltfox.cn/api/device/download-endpoint 下载帧；「我的设备」蓝牙连接成功后页面平滑滚回顶部（原无此实现，新加）。main 2873ee3 / f8f52ac / 4df342f 已 push，main-wifi 合入 f59cb74 已 push。无 node 测试未跑、未真机；返回地址字段待联调。

---

## 2026-11-02｜album-miniapp｜ssh｜main + main-wifi｜抖动出帧接口改调 iot.boltfox.cn（已于同日撤回，见上条）

投屏抖动出帧地址由 api.yikaltd.com/api/Client/Basic/imageDitheringBinDownload 改为 https://iot.boltfox.cn/api/device/download-endpoint，参数不变（clientRequestParts 新增 clientQuery 让非 /Client/ 路径照带公共参数）。main/7236f4a 已 push；main-wifi 合入 origin/main 为 0fe239b 已 push。无 node 测试未跑、未真机；需确认小程序后台合法域名含 iot.boltfox.cn。

---

## 2026-10-29｜taiqian-front｜ssh｜dev｜打包失败修复 + 账户类型平台大于企业

同事合并 ea81b0f 解坏账户表单模板致打包失败（DEP0169 仅为依赖警告），重算三方合并修复；企业账户新增/编辑账户类型只能选企业管理员/企业用户。dev/9613bb3 已 push；无 node 未构建、未跑测试。

---

## 2026-10-29｜全部项目｜work｜当前分支拉取与GitHub来源统一

七业务仓均显式同名pull --ff-only成功、索引同步成功：泰乾dev/ea81b0f、花盆APP main/e6ea357、花盆后台main/7f53d3a、相册后台main/8e9ddfc、小程序main-wifi/6468f04、相册APP main/399e8c7、正矿feature-v1.8.5/cace46ae。用户确认泰乾与正矿origin改为既有GitHub地址；正矿本地领先GitHub 12项，保留不推送。小程序出现本地配置修改，经确认远端未改该文件后保留拉取，SHA256不变，仍未提交。其余业务工作区干净，未改业务代码、未切分支、未构建测试或业务推送；统筹记录并推送。

---

## 2026-10-29｜album-miniapp｜ssh｜main-wifi｜分享列表开发版「复制测试参数」

main-wifi/6468f04 已同名 pull 后 push。卡片「页面不存在」系开发版卡片被以正式版打开（接受页未上线），代码无误；新增开发版专用按钮复制卡片参数，供自定义编译预览测接受页。无 node，未跑测试、未真机。

## 2026-10-29｜taiqian-front｜ssh｜dev｜企业 ID=0 视为有效

dev/d2a01cf 已同名 pull 后 push。新增 validOrgId，角色 / 部门 / 用户所属企业下拉与相关判断、登录企业存储、准入页回显放行 0；其它主键不变。无 node，未构建/联调。

## 2026-10-29｜album-miniapp｜ssh｜main + main-wifi｜抖动出帧接口改调 api.yikaltd.com

main/cfd3d19 push；main-wifi 合入 origin/main（550e8e3，docs/README 列表冲突已解）push，main 未含 wifi 代码。地址换 https://api.yikaltd.com/api，参数不变；需加 request 合法域名。无 node，未跑测试。

## 2026-10-29｜album-app｜ssh｜main-wifi｜补齐与小程序 main-wifi 的全部差异

main-wifi/52219bb 已同名 pull 后 push。2.4G 提示、type 取产品 screenType（蓝牙 / WiFi / 轮播）、renderMode、进度条含处理阶段、配网常亮（原生通道）、后台退订。仅剩两个开发调试工具未移植。无 Flutter，未 analyze / test / 编译。

## 2026-10-29｜album-app｜ssh｜main-wifi｜同步小程序 TF卡本地模式、详情改版、分享、进度页图标

main-wifi/526c217 已同名 pull 后 push。本地模式与入口拦截、AI 对话接 WiFi、详情改版（设备信息 / TF卡 / 分享 / 解绑 / 删除，弹窗同蓝牙版）、TF 页、分享页（fluwx 小程序卡片，需配 gh_ 原始 ID）、绑定带所有者标记。无 Flutter，未 analyze / test / 编译。

## 2026-10-29｜album-miniapp｜ssh｜main-wifi｜设备分享对齐服务端答复

main-wifi/a8ce496 已同名 pull 后 push。实现已符合（删设备仅 owner、成员只解绑、解绑不删图）；删除确认文案补充成员同时失去设备，文档记录答复。无 node，未跑测试。

## 2026-10-29｜taiqian-front｜ssh｜dev｜用户组关联系统与菜单授权不一致放行

dev/3e150bd 已同名 pull 后 push。reconcileGrants 以关联系统为准：缺授权系统置空待勾选，多出的授权不保留，页顶提示。无 node，未构建/联调。

## 2026-10-29｜album-miniapp｜ssh｜main-wifi｜WiFi版设备分享简化版（微信卡片）

main-wifi/564e4b3 已同名 pull 后 push。绑定带 isToHave=1；分享列表发微信卡片，新接受页以 isToHave=0 + shareUserId 绑定，未登录登录后回接受页；移除成员走 delUserProduct。无邀请码，待服务端校验。无 node，测试未跑、未真机。

## 2026-10-29｜album-miniapp｜ssh｜main-wifi｜WiFi版TF卡本地模式与设备详情改版

main-wifi/e4e1372、39fefd0 已同名 pull 后 push。按 docs/wifi/前端对接20261029.md + 产品口径：投屏进度页中间图片改状态图标、LOCAL_TF「本地模式」及操作限制、投屏入口过滤 / 拦截、详情页改版（设备信息 / TF卡 / 分享 / 解绑 / 删除先删云端图片）、TF 卡设置页（play-tf + command.result）、分享列表页（邀请 / 移除接口待服务端）。无 node，测试未跑、未真机、未联调。

## 2026-10-29｜album-miniapp｜ssh｜main-wifi｜WiFi配网「重新配网」按钮高度

main-wifi/0d1bc5f 已同名 pull 后 push。失败态上下排主按钮去掉伸缩（flex:none），恢复 112rpx 高。无 node，测试未跑、未真机。

## 2026-10-29｜album-miniapp｜ssh｜main-wifi｜WiFi投屏进度条涵盖上传与图片处理

main-wifi/76487ba 已同名 pull 后 push。上传占 0~50%，图片处理中按时间爬向 99%，只有 SENT / UPLOADED 到 100%，失败停在原处；写相册记录不再改文案。无 node，测试未跑、未真机。

## 2026-10-29｜taiqian-front｜ssh｜dev｜账户管理列表用户类型列

dev/c228adb 已同名 pull 后 push。列表加用户类型列，userType 按后端枚举（复用 userTypeLabel）映射。无 node，未构建/联调。

## 2026-10-29｜taiqian-front｜ssh｜dev｜配置权限列级输入框无限变宽

dev/67927a3 已同名 pull 后 push。RoleColumnPanel 的 grid 加 minmax(0,1fr)，阻止表格 / 搜索栏按宽度调整的内容撑宽列。公共组件未改。无 node，未构建/浏览器。

## 2026-10-29｜album-miniapp｜ssh｜main-wifi｜设备分享方案补落地页说明

main-wifi/8d62c88 已同名 pull 后 push。落地页部分补「在小程序中接受」的含义、跳转方式与账号前提。纯文档。

## 2026-10-29｜album-miniapp｜ssh｜main-wifi｜设备分享方案修订（APP 通用链接 + 一次性链接）

main-wifi/e8ca6ed 已同名 pull 后 push。APP 改走通用链接（原生拦截 /share/，不加插件），一次性链接接受才消耗、24h、可撤回，补服务端邀请表、落地页与两端实现方案。纯文档，flutter 未改。

## 2026-10-29｜album-miniapp｜ssh｜main-wifi｜WiFi 版设备分享方案报告

main-wifi/4dace25 已同名 pull 后 push。新增 docs/wifi/设备分享方案.md：推荐服务端邀请码模式，含两端改动、权限表、分期与待确认项；覆盖相册APP端，flutter 未改。纯文档。

## 2026-10-29｜taiqian-front｜ssh｜dev｜角色新增/编辑用户组下拉

dev/3923932 已同名 pull 后 push。角色表单加用户组下拉（按企业 getUserGroupsListByOrgId，先选企业），菜单树改为 menuTreeList 传 userGroupsId。无 node，未构建/联调。

## 2026-10-29｜taiqian-front｜ssh｜dev｜角色管理关联系统全部可选

dev/2c9ea2e 已同名 pull 后 push。角色「管理关联系统」不再按上级菜单树或停用状态置灰，所有系统可选。无 node，未构建/联调。

## 2026-10-29｜taiqian-front｜ssh｜dev｜角色新增/编辑同类阻断放行

dev/9c3b66a 已同名 pull 后 push。角色提交不再被「上级用户组菜单暂不可读取」阻断，读不到上级菜单的已关联系统原授权原样提交。无 node，未构建/联调。

## 2026-10-29｜taiqian-front｜ssh｜dev｜用户组两处阻断放行

dev/478a525 已同名 pull 后 push。用户组新增/编辑不再被「详情未返回菜单授权」「系统授权菜单暂不可读取」卡住：缺授权按系统授权默认勾选并提示，菜单列表读不到的原授权编号保存时原样保留。无 node，测试/构建未运行，未联调。

## 2026-10-28｜album-miniapp｜ssh｜main-wifi｜投屏 type 改取产品屏幕方向

main-wifi/5d35774 已同名 pull 后 push。抖动出帧 / WiFi play / 轮播投第一张的 type 改取产品 screenType（产品列表 → getProductByDevice），没配回退旧分辨率口径；不用设备对象上同名的固件型号字节。无 node，测试未跑，未真机；真实设备 type 值因接口需登录未查到。

## 2026-10-28｜album-admin + album-miniapp｜ssh｜main / main-wifi｜产品渲染模式 renderMode

相册后台 main/8e9ddfc：产品新增/编辑/详情在版本类型下加必选下拉「渲染模式」esp32 / fpga16，仅 wifi 版显示，蓝牙版隐藏且不提交。相册小程序 main-wifi/d168bef：WiFi 投屏取产品 renderMode 原样带给 POST /api/device/play（设备记录 → 产品列表 → getProductByDevice，取不到不传）。两仓均同名 pull 后 push；无 node，未构建、未跑测试、未联调。

## 2026-10-28｜flowerpot-app｜ssh｜main｜编辑纪念日文字回填超长截断

main/e6ea357 已同名 pull 后 push。文字框回填超过 15 字/45 字节直接截断，长内容回填后可直接保存（含停用）；contentType 未更新问题另与接口确认。无 Flutter，未跑测试、未真机。

## 2026-10-28｜flowerpot-app｜ssh｜main｜编辑纪念日图片保存后变成地址排查

只排查未改代码。App 的 contentType（0=文字/1=图片）读写与 swagger 一致；保存传 1 + 图片地址，再进详情回的不是 1，于是 URL 落进文字框并触发 15 字校验。疑为后端编辑未更新 contentType，待后端核对。

## 2026-10-28｜taiqian-front/qianrong｜ssh｜dev｜账户用户密码 Base64

dev/5ad9753 已同名 pull 后 push。账户新增/编辑加用户密码 password，提交 Base64、回填解码供眼睛切换明文，编辑留空不传。无 node，未构建、未联调。

## 2026-10-28｜taiqian-front/qianrong｜ssh｜dev｜企业用户银行信息

dev/56e5aa6 已同名 pull 后 push。新增/编辑/详情加银行信息（仿正矿，银行取 sys_bank，开户行与账号手输），bankList 传 bankCode / bankName / bankBranchName / bankAccount；bankCode 待接口补。无 node，未构建、未联调。

## 2026-10-28｜taiqian-front/qianrong｜ssh｜dev｜企业成立日期、注册资本、所属用户组列

dev/4de0886 已同名 pull 后 push。成立日期不晚于当天（禁选 + 校验）、注册资本两位小数；列表恢复所属用户组列（userGroupNames、分隔）。无 node，未构建、未联调。

## 2026-10-28｜album-miniapp｜ssh｜main-wifi｜按后端答复更新 WiFi 画质分析

后端确认 WiFi 转 bin 与蓝牙版同接口同参数。报告补蓝牙版对出帧流的处理（内存不落文件、不改字节、0x20 帧头带宽高/格式/CRC，bin 无头、方向前端已转好、type 非方向）与 WiFi 固件 bin 头信息等待确认项。纯文档。

## 2026-10-28｜album-miniapp｜ssh｜main-wifi｜WiFi 版投屏画质问题分析报告

新增 docs/wifi/WiFi版投屏画质问题分析.md：服务端转 bin 缺颜色 / 抖动参数、type 一律 0、缺宽高回退 480×720 且无铁闸、横竖向、色序五类可疑点及定位步骤。静态分析，未真机。

## 2026-10-28｜album-miniapp｜ssh｜main-wifi｜蓝牙版与 WiFi 版投屏流程对比文档

main-wifi/ddd3116 已同名 pull 后 push。新增 docs/wifi/蓝牙版与WiFi版投屏流程对比.md：进入照片预览后两条主线的 mermaid 流程图与区别速查表；流水线文档 WiFi 段按 V1.4 更正。纯文档。

## 2026-10-28｜taiqian-front/qianrong｜ssh｜dev｜企业银行类型、日志分页、角色所属企业、账户类型

dev/787dbff 已同名 pull 后 push。监管仓库不显示/不提交银行类型；操作/登录日志改 vxe-grid 分页常驻、样式与其它列表一致；角色所属企业进页调 /system/org/list 下拉（修列表主键 id 被按 orgId 滤掉）；账号加账户类型 userType。无 node，未构建、未联调。

## 2026-10-28｜album-miniapp｜ssh｜main-wifi｜配网去掉 2.4G 提示，WiFi 列表取消频段过滤

main-wifi/25699db 已同名 pull 后 push。WiFi 账号密码页删「设备仅支持 2.4G WiFi 配网」提示条（表单上方间距改由表单自留），选择 WiFi 页搜不到时的提示去掉 2.4G；列表不再按信道只留 2.4G，5G、2.4G 都列出。入网流程文档仍写仅支持 2.4G，选 5G 能否配网需真机确认。无 node，测试未运行，未真机。

## 2026-10-28｜taiqian-front/qianrong｜ssh｜dev｜负责模块日期统一传时间戳

dev/ffeb87b 已同名 pull 后 push。菜单结构调整后（system/monitor → config-audit/organization）按 13 模块新路径核对：企业成立日期、菜单与用户回传的 Time/Date 字段、操作/登录/接口日志查询范围改传毫秒时间戳，新增 utils/timestamp.js，公共 addDateRange 未动。无 node，未构建、未联调。

## 2026-10-28｜taiqian-front｜ssh｜dev｜默认开发分支改为 dev 并同步

用户明确今后默认在 dev 开发。tq-plus 已在 dev 且干净，显式同名 pull 由 987df92 快进至 1b930cd（7 个提交，含 master 合入 dev），无业务改动、无需提交。

## 2026-10-28｜flowerpot-app｜ssh｜main｜需水状态页周 / 月补日期

main/8ede53c 已同名 pull 后 push。需水状态页（水位 / 土壤湿度同页）周 / 月日期条写起止日期，折线横轴等距刻度由「N天前」改为 M/d（新增 HistoryPeriod.dateTicks），口径同光照页；报表页未改。无 Flutter，测试未运行。

## 2026-10-28｜flowerpot-app｜ssh｜main｜亮度滑条节流防抖与光照页周 / 月日期

main/cb18726 已同名 pull 后 push。亮度条来回晃的原因是下发成功后状态层先写乐观值，页面只看「快照 == 最终值」500ms 就交还，迟到的中间值上报再把滑块拉回；改为 300ms 节流、同值不重发、按本次下发次数等到同样多次 DP168 真实上报且等于最终值再交还（新增 FlowerpotState.dpReportRevision）。光照页周 / 月日期条写日期区间、柱状图标 M/d（最后一点按昨天回推）。改动说明改名为 2026-10-27至10-28 并追加两节。无 Flutter，测试未运行，未真机。

## 2026-10-28｜album-app｜ssh｜main-wifi｜对齐小程序 V1.4 对接与服务端反馈

main-wifi/57b5f07 已同名 pull 后 push。把小程序 f336637 之后的 WiFi 改动整体移植：投屏不等 ack、多张只刷最后一张、写我的相册、同时加入轮播；轮播设置（上限 100）、休眠设置、消息中心三页；休眠中 / 已关机；首页与我的设备订阅状态推送；我的相册 WiFi 删除与再次投屏；首页类型·尺寸标签、我的设备尺寸·设备ID；绑定默认昵称用完整广播名；选择 WiFi 页去 2.4G 提示。全页面日志浮窗未移植。按用户要求不测试，本机也无 Flutter，未编译未真机。

## 2026-10-28｜album-miniapp｜ssh｜main-wifi｜服务端反馈追加内容

main-wifi/2ea6572 已同名 pull 后 push。轮播选图上限改 100（已选 X/100、选满置灰、全选只选前 100、4000 明确提示）；投屏预览在轮播中显示「同时加入轮播」，带 addToCarousel，未加入时结果页提示；我的上传 WiFi 删除加「可能需手动切换」提示。无 node，测试未运行，未真机。

## 2026-10-27｜flowerpot-app｜ssh｜main｜OTA 核查与割草机 OTA 备份

未改代码。核实花盆和割草机的 App 侧 OTA（Dart 与 Android 原生）本就共用一份，割草机独有的只有充电门禁、DP116 失败码和版本 DP 号，与速度无关，所以没有可同步的逻辑。按用户要求在 e014f7e 新建并推送备份分支 backup/mower-ota-2026-10-27。

## 2026-10-27｜flowerpot-app｜ssh｜main｜纪念日详情回填与二选一校验

main/e014f7e 已再次同名 pull 后 push。编辑已有条目进页先拉 getProductAnniversaryDetail 回填，加载中或失败时没有保存按钮；新增与编辑共用切换规则；所选类型必须有内容，停用也校验（页面和状态层两处）。核对 swagger，没有拆分字段。无 Flutter，测试未运行，未真机。

## 2026-10-27｜album-admin｜work｜main｜IoT只读监控

业务2d3451c、9f03b48已提交、各自再次pull GitHub同名main成功并push。完成需求四页、四个只读接口及演示场景，菜单174–178经本轮单独授权创建。IoT10项+既有11项回归、26.70秒构建、真实只读接口/浏览器验收与CodeGraph通过；原需求未跟踪文件保留原字节。未部署、未写设备数据、未绑定角色；具体维护资料在业务仓库自身文档。

## 2026-10-27｜album-miniapp｜ssh｜main→main-wifi｜main 合入 main-wifi

main-wifi/80d88df 已再次显式同名 pull 后 push origin。合入 main 的 96cb17b（搜索列表尺寸 --寸），4 处冲突均为同一改动重复：代码取 main-wifi 写法，文档两边合并。无 Node 测试未跑。

## 2026-10-27｜album-miniapp｜ssh｜main｜搜索列表尺寸同步到main

按用户指定从 main-wifi 切到 main，只同步尺寸（不含 WiFi）：搜索列表尺寸 sizeModel || --寸、[搜索尺寸] 日志、搜索页测试桩补 scanSizeModel。96cb17b 已 pull 后 push。无 Node 测试未跑，未真机。

## 2026-10-27｜album-app｜ssh｜main｜搜索列表尺寸没配显示--寸

同步小程序口径：绑定搜索列表副标题尺寸为空显示 --寸（l10n 三语）。399e8c7 已 pull 后 push。无 Flutter 未 analyze/test，未真机。

## 2026-10-26｜album-admin｜work｜main｜产品设备模块

业务348bcc3已提交、再次pull GitHub同名main成功并push，工作区干净。完成五项接口页面、WiFi产品限定及版本筛选，按用户授权创建五个菜单节点；4项专项+3项FPGA回归、23.95秒构建、合成数据浏览器交互、线上只读检查与CodeGraph通过。未部署前端，真实设备写入未执行；具体实施记录在业务仓库自身文档中。

## 2026-10-26｜taiqian-front｜work｜master｜角色权限静态工作区

先完成work七项目当前分支显式同名pull，未切分支；泰乾master/8b163cd同步成功。按用户最终要求交付四Tab静态交互，行级不含规则状态表，保留旧真实入口；55项回归、构建、隔离浏览器与多尺寸验证通过，静态流程零业务请求，无真实授权写入或部署。默认业务master与统筹main分别提交、push前再次同名pull；具体实施只在项目私人文档维护。

## 2026-10-26｜album-miniapp｜ssh｜main→main-wifi｜分支整理与WiFi版对接文档评审建议

- 删除main-test、main-backup-20261022、test-ai（远端与本地，前两支已含于main，test-ai仅删图提交）；自main 5c7736b新建main-wifi并推送。
- main-wifi/fd61171：新增docs/前端对接文档_评审建议.md，docs/README登记草稿与评审建议；已推送，纯文档。

## 2026-10-24｜flowerpot-app｜ssh｜main｜割草机改动范围收窄为DP5、DP18与倒计时隐藏

- e08d3e6：产品确认工作模式DP3不动；核实lib/test中DP3与13f856a一致，去掉592111d加的MowerMode注释；改动说明删DP3一节及DP3/DP116待确认、DP3验收项；AI_CONTEXT顺带修正DP18第10位标识符旧说法；已推送，未运行测试未真机。

## 2026-10-24｜flowerpot-app｜ssh｜main｜割草机DP改以功能点属性为准

- 592111d：产品更正以xlsx功能点属性为准，DP3代码还原为smart=1等8值（撤销89bb9b6），DP18第10位标识符按平台；改动说明同步；DP116用途不一致待确认；已推送，未运行测试未真机。

## 2026-10-24｜flowerpot-app｜ssh｜main｜割草机DP以功能点清单备注为准

- cca4893：纯文档，产品确认DP3等以清单备注为准（代码已按备注），改动说明去掉该待确认项；已推送。

## 2026-10-24｜flowerpot-app｜ssh｜main｜核对平台功能点清单备注并精简改动说明

- fe84cdd：纯文档，改动说明按需求口径重写，登记功能点清单xlsx；发现DP3备注（random弃用、smart=2）与平台枚举（旧8项、smart=1）不一致，待设备确认；已推送。

## 2026-10-24｜flowerpot-app｜ssh｜main｜割草机DP3改为5值枚举

- 89bb9b6：DP3改0 standby/1 random弃用/2 smart/3 spot/4 goto_charge，DP115回执val按新序号匹配，在桩等待只看DP5；拒绝条件对照拒绝码均已有文案；DP5改动说明加第5节；已推送，未运行测试未真机。

## 2026-10-24｜flowerpot-app｜ssh｜main｜割草机DP5状态名与DP18黄条文案改平台名称

- b4f1d51：DP5十五个状态显示名、DP18十三位黄条/告警弹窗文案按平台名称，第10位标识符改spot_out_boundary；DP5改动说明加新旧对照；已推送，未运行测试未真机。

## 2026-10-24｜flowerpot-app｜ssh｜main｜DP5改动说明补倒计时隐藏与开始计时口径

- f626e65：纯文档，DP5改动说明汇总倒计时待机/休眠/关机（离线）隐藏（445a11e）与开始计时不变（faf57fd已撤回、设备上报DP119不触发）；已推送，代码未改未测试。

## 2026-10-24｜flowerpot-app｜ssh｜main｜割草机倒计时待机/休眠/关机/离线隐藏

花盆APP main/445a11e，已再次显式同名pull后push origin。首页状态胶囊在DP5=0待机、DP5=2休眠、DP113已关机或设备离线时不显示倒计时，只隐藏不清终点，回到其它状态按原终点接着显示；定稿报告与上下文同步。无Flutter，测试未跑，未真机。

## 2026-10-24｜flowerpot-app｜ssh｜main｜撤回割草机倒计时弹窗确认即开始

花盆APP main/40fd2e8，已再次显式同名pull后push origin。用户说明faf57fd只是分析、方案未定，代码、测试与上下文说明整体还原到12191c3（倒计时仍在DP119下发成功后重设）；原因报告保留并改为待定方案口径。无Flutter，测试未跑，未真机。

## 2026-10-24｜flowerpot-app｜ssh｜main｜割草机倒计时改为时间设置弹窗确认即开始

花盆APP main/faf57fd，已再次显式同名pull后push origin。用户反馈启动后没有倒计时：原倒计时要等DP119下发成功才重设，盖子没合、跨整点/过18点、弹窗期间暂停或关机（静默返回）、离线、SDK下发失败都会弹了时间设置却没倒计时或不重计。改为时间设置弹窗确认即按选的时长重计，后续结果不撤销，取消不动；附项目内原因与改动报告（含真机验收）。无Flutter，测试未跑，未真机。

## 2026-10-24｜flowerpot-app｜ssh｜main｜割草机DP5新增12/13/14状态

花盆APP main/fc3e0dd，已再次显式同名pull后push origin。按用户更新的协议V3.0文档：DP5补12陷坑脱困中、13低电回充中、14雨滴回充中（此前这三值解析为null、胶囊停在旧状态），状态胶囊与本机日志对接；DP18文档未变、代码13位已一致未改；DP120 51~53只补注释。同日第二轮main/12191c3：首页黄条「正在脱困」改为只跟DP5=12（去掉41/141与2分钟超时），附项目内简明改动报告，已同名pull后push。无Flutter，测试未跑，未真机。

## 2026-10-23｜album-miniapp、album-app｜ssh｜main｜搜索列表按广播名显示sizeModel；抖动type按原定义

小程序main/b468393、APP main/c415d92均已再次显式同名pull后push origin。绑定页搜索列表按广播名匹配产品broadcastId显示sizeModel（匹配不到或没配不显示），不再用广播屏型；抖动type数值不变（0=5.8寸大设备、1=3.7寸小设备），由后端对齐，注释与文档改口径。seekink合法域名需用户在小程序后台删除。无node/Flutter，测试未跑，未真机。

## 2026-10-23｜album-admin、album-miniapp、album-app｜ssh｜main｜产品尺寸型号sizeModel；相册两端抖动出帧迁后端

ssh环境新接入相册后台（/home/cc/dh/web-ui-v2）。后台main/17da9a3：产品新增/编辑/详情加选填尺寸型号sizeModel（清空提交空串）。小程序main/85711f3、APP main/5889f5f：设备详情「屏幕尺寸」直接展示sizeModel，没配不展示；投屏抖动出帧由第三方seekink改调后端/Client/Basic/imageDitheringBinDownload（参数不变，带用户自己的userToken），删getXTYUserToken及调试台Token卡片，各加用例。三仓均再次显式同名pull后push origin。无node/Flutter，构建/测试未运行，未真机；type语义、搜索列表屏幕文案待确认。

## 2026-10-23｜album-miniapp、album-app｜ssh｜main｜EC-370图标与APP最多照片数：列表记录按详情接口补机型

小程序main/0b2006e、APP main/e162214均已再次显式同名pull后push origin。列表记录认不出机型（无可用productId/broadcastId）时按userProductId静默调详情接口补broadcastId，会话内复用；APP机型补上后按机型重算容量（EC-370→11）。修复小程序EC-370首页/我的设备图标、APP首页/列表/详情图标与最多照片数。无node/Flutter，测试未跑，未真机；列表接口原始返回待用户提供确认。

## 2026-10-23｜album-miniapp、album-app｜ssh｜main｜设备容量按规格书v1.6机型区分

小程序main/40ce6da、APP main/72c365a均已再次显式同名pull后push origin。容量先按broadcastId机型（EF6-370 95、EF6-589 51、EB-169 25、EC-370 11）再按屏型（新增0x04→25），修复EB-169小程序--、APP常量32冒充，EC-370两端读不出；投屏选槽同口径。无node/Flutter，测试未跑，未真机。

## 2026-10-23｜album-miniapp、album-app｜ssh｜main｜新设备图按productId回查兜底，APP连接只读排查

小程序main/7ad56b3、APP main/6eb28a9均已再次显式同名pull后push origin。记录的broadcastId缺失或不是产品广播名时按productId回查产品列表（APP此前缺这一步，导致挂件EC-370首页/列表/详情错图）。小程序两款都没有新图无法由代码解释，待核对运行版本与设备所属产品。APP连接不稳只读排查：连上后多一道屏型否决（小程序无），用户说明暂不修复（可能测试固件）。无node/Flutter，测试未运行，未真机。

## 2026-10-23｜minerals-admin｜work｜feature-v1.8.5｜入库单移除批次号列

用户补充后，新增、编辑、详情货物表统一移除“批次号”列，保留仓库批次号和原数据逻辑。业务c2870d54、1ff0bd45均再次同名pull后push；模板编译、diff检查通过，类型检查与修改前同24项既有错误、无新增，未浏览器验收。私人文档与流水已同步。

## 2026-10-23｜flowerpot-app｜ssh｜main｜应用名改为东方金穗改动说明报告

业务main/736a782已再次显式同名pull后push origin。新增简明报告（已改/没改及原因/待决定），docs导航同步；只改文档。

## 2026-10-23｜flowerpot-app｜ssh｜main｜App升级红点与强制升级补全

业务main/77503a0已再次显式同名pull后push origin。修复「关于东方金穗」有新版本显示复制图标而非红点、关于页检查更新加红点；版本号改由package_info_plus读取（原写死1.0.0会使强制升级永远关不掉）；立即更新用url_launcher外部打开；无下载地址不按强制弹。对照相册APP实现（只读，未改）。同日追加main/e48ee54：后台配置不提示升级（compulsory=4）时不点红点。本机无Flutter，pubspec.lock待更新，测试/构建未运行，未真机。

## 2026-10-23｜minerals-admin｜work｜feature-v1.8.5｜仓储列表关键词与入库计划统计

业务feature-v1.8.5/4e21895f已再次显式同名pull成功后push origin，真实远端SHA一致、工作区干净。

七个仓储列表按当日接口统一后端keyword，移除重复文本与本页过滤；入库计划去掉待入库统计。156项隔离断言、112项隔离浏览器检查/9张两尺寸截图及快速构建通过，类型检查前后同24项既有错误；未真实业务写入、企业数据联调或部署。详细契约与实施记录维护在项目私人日志；按当前分支提交，再次显式同名pull成功后push，统筹main另提交维护记录。

## 2026-10-23｜flowerpot-app｜ssh｜main｜应用名改为东方金穗

dc7159f已提交，再次显式同名pull后推送origin。桌面名与应用标题“智能花盆”→“东方金穗”，页面文案与读屏标签中的YSplanter→东方金穗；字标图片、设备品类“智能花盆”、包名与配置未动。本机无Flutter，测试未运行，未真机。

## 2026-10-23｜album-app｜ssh｜main｜iOS付款框关闭提示支付失败

adc4dcb已提交，再次显式同名pull后推送origin。苹果付款框被取消、面容/密码验证失败等关闭时，本进程拉起的订单弹一次“支付失败，请重新支付”（中繁英日），留在确认购买页可直接再买；重启后清理的旧失败不弹。本机无Flutter/Mac，测试与iOS编译未运行，未真机。

## 2026-10-23｜flowerpot-app｜ssh｜main｜实施总结并入历史曲线修正并改名

b95cb6a：OTA实施总结新增第六节历史曲线修正（2c66572零下温度、未采集灰显、日视图时刻刻度等：改前改后、风险、验收、回滚），报告改名为“OTA中断后接回与历史曲线修正实施总结”，导航同步；只改文档，同名pull后push。

## 2026-10-23｜flowerpot-app｜ssh｜main｜OTA实施总结补参数调整

8ae4e46：实施总结报告新增参数调整一节（120分钟窗口、10秒询问间隔，前后对照与影响），验收与回滚同步；只改文档，同名pull后push。

## 2026-10-23｜flowerpot-app｜ssh｜main｜OTA接回参数调整

按产品口径：OTA中断接回窗口30分钟→120分钟，前台每台问SDK间隔30秒→10秒；用例与文档同步，同名pull后push。本机无Flutter，测试未运行。

## 2026-10-23｜album-app｜ssh｜main｜iOS确认购买页梳理与购买成功只提示一次

032ac5d已提交，再次显式同名pull后推送origin。确认购买页三态：处理中按钮置灰“处理中…”、处理结束15秒无结果才放开“重新确认支付”，说明一句贯穿不随内部步骤变化，去掉iOS下单蒙层；“购买成功，到账N星币”改为本进程确认到账的订单只提示一次（修复重开APP/再进页面重复弹）。本机无Flutter/Mac，测试与iOS编译未运行，未真机。

## 2026-10-23｜flowerpot-app｜ssh｜main｜OTA中断后接回实施总结报告

d3c059e：新增OTA中断后接回实施总结（改前改后、风险分级、真机验收步骤），导航同步；只改文档，同名pull后push。

## 2026-10-23｜flowerpot-app｜ssh｜main｜OTA中断后接回

2de8dc6已提交，再次显式同名pull后推送origin。花盆与割草机：关App重开（设备页/其他设置/入口查到SDK升级中即接回）、息屏回前台、断网恢复（前台轮询节流重问）后接回SDK仍在进行的升级，只挂监听不重新下发；iOS识别升级中任务；SDK已无任务转版本核验。本机无Flutter/Mac，测试与iOS编译未运行，未真机。

## 2026-10-23｜taiqian-front｜work｜master｜菜单表单跨页面请求修复

业务master/8b163cd已再次显式同名pull成功后push origin，真实远端SHA一致、工作区干净，CodeGraph最新。

从d08dab3干净同名pull后修复缓存菜单表单监听全局路由造成的system/menu/undefined和其它实体ID误用；限定活动所属路径、有效ID和响应归属，停用/卸载/参数改变使旧加载失效，成功缓存草稿保留，失败可重试，保存后不跨页跳转且解除忙碌状态。新增10组行为回归，全量50项及隔离浏览器/1280和768截图/生产构建通过，无真实业务写入或部署。当前规范与history由项目自身文档维护；按默认规则master提交、再次同名pull后push。

## 2026-10-23｜album-app｜ssh｜main｜去掉重新下单入口、密码提示补充不支持符号

8e07732已提交，再次显式同名pull后推送origin。确认购买页删除“重新确认只处理原交易……”说明与“重新下单支付”按钮（控制器newOrder逻辑保留无入口）；核实密码规则只允许字母数字，规则报错中英日补充“不支持符号”。本机无Flutter，测试未运行，未编译、未真机。

## 2026-10-23｜flowerpot-app｜ssh｜main｜历史曲线按DP修正说明§4补齐

2c66572已提交，再次显式同名pull后推送origin。核查§4后补齐展示层：温度曲线支持零下（纵轴下延、0线加实、零下蓝色）；同槽全部指标为0判未采集并断线灰显；日视图横轴按点真实时刻标整点；早于昨天不满96点的日帧丢弃；月曲线不再截成96点；重写失效的历史解码测试。本机无Flutter，测试未运行，未编译、未真机。

## 2026-10-23｜flowerpot-app｜ssh｜main｜3035ac5实施总结报告

2d3c294：新增割草机倒计时与抬起/陷坑提醒实施总结（已实现、未实现、风险分级、下一步），导航同步；只改文档，同名pull后push。

## 2026-10-23｜全部项目｜work｜当前同名分支｜代码同步

七仓均显式同名 `pull --ff-only` 成功，最终工作区干净且本地 HEAD 与真实 origin 同名分支一致：泰乾 master/d08dab3、花盆APP main/3035ac5、花盆后台 main/7f53d3a、相册后台 main/7ea5e56、相册小程序 main/809ad72、相册APP main/d845231、正矿 feature-v1.8.5/f24127be。全部已有 CodeGraph 索引 sync 成功，泰乾和正矿各五项现有挂载核验通过。业务仓只同步，不新增提交或推送，不改分支及 upstream；未运行构建、测试或部署。

## 2026-10-22｜全部项目、taiqian-front｜home｜当前同名分支｜同步与权限表更正

七仓已pull并核验远端一致、工作区干净：泰乾master/d08dab3、正矿feature-v1.8.5/f24127b、花盆APPmain/3035ac5、花盆后台main/7f53d3a、相册APPmain/d845231、相册后台main/7ea5e56、相册小程序main/809ad72。除泰乾外仅同步，六个已有索引同步，无索引跳过。

泰乾11文件已提交、再次显式同名pull后push：按用户截图和正矿独立页面代码，三模块采用两列权限表，纠正旧弹窗组件选取；保留继承上限/原DTO，补类型传递、停用反选、筛选交集与窄屏适配。40项回归、27组隔离浏览器/13张四尺寸截图和生产构建通过，未真实授权写入或部署；当前细节见目标项目文档及history/2026-10-22-home-permission-table-alignment.md。

## 2026-10-22｜flowerpot-app｜ssh｜main｜割草机倒计时与抬起/陷坑提醒

业务main/3035ac5已提交，再次显式同名pull后推送origin，远端一致且干净。

按检查报告定稿实施：状态胶囊本机工作时间倒计时（DP119下发成功起算、不暂停不隐藏、重设重跑）；黄条无故障时显示设备已抬起/已落地（DP111抬起位+DP120 44/144）与正在脱困（41/141，超时与陷坑故障收起）。回桩途中雨滴/正常区分待SDK与固件确认未做。本机无Flutter，新增用例未运行，未编译、未真机。

## 2026-10-22｜taiqian-front｜work｜master｜三个菜单授权模块统一目录树

业务master/9975d7f已提交，再次显式同名pull成功后推送origin，远端SHA一致且干净；未操作其它远端。

业务从1e2a446同步后统一系统、用户组、角色菜单授权为纵向复选目录树，参照正矿旧角色授权弹窗的树、展开/折叠及全选交互，增加共用半选、搜索和仅看已选；角色不再横向表格。保留原接口、授权上限、原始回填、只读、系统隔离和撤权保护，初始化不扩大授权。32项持久化测试、25组隔离真实组件浏览器及三尺寸/生产构建通过，未真实授权写入或部署。参考正矿feature-v1.8.5/2c6055f8仅同步读取；业务按master提交、再次同名pull后push，统筹main另提交记录。

## 2026-10-22｜taiqian-front｜work｜master｜登录显示具体系统与登录中

从5672f35同步后默认显示首个真实可用系统，去掉自动选择项，切换/刷新保留有效选择；认证和默认授权处理中按钮统一“登录中”。保留ID0、大ID、空系统可选契约、失败重试及1→2→3/登录后4/5流程。24项测试、18组隔离浏览器及构建通过，未真实登录、写入授权或部署。业务master/1e2a446已再次同名pull后push，干净且远端一致。统筹分叉已按本轮授权合并并保留双方记录，main另提交、再同名pull后push。

## 2026-10-22｜taiqian-front｜work｜master｜qianrong恢复用户组菜单

从38992a9同步后恢复用户组菜单模块，以系统已授权菜单为上限，按systemId/menuList保存、逐系统保留勾选、撤权确认和失败阻断；角色只取用户组菜单树，修复元信息回退和树外父ID，旧越界权限确认移除/空树阻断保存。20项契约、17组隔离浏览器/三尺寸及构建通过，未真实授权写入或部署；不改qianlian/packages，后端有效权限和缓存刷新待联调。业务master/9117e7f已再次同名pull后push且干净、远端一致；统筹另提交留痕，不操作mygithub。

## 2026-10-22｜minerals-admin｜work｜feature-v1.8.5｜提单冲突及移除超期统计卡

用户要求在1.8.5解决本地master合并冲突，并明确允许合并同名远端最新三提交。保留新版AI侧栏/按ID详情洞察/订单关联，同时保留保存→详情→子表更新→移交付款流程；删除库存存放预警“已超期批数”整卡，其余三卡不变。合并beae2f4e、2204a984及卡片提交5d50fdf2已再次显式同名pull后push，远端一致，未合并master。11组提单隔离回归、统计SSR与快速构建通过，类型检查与远端基线同24项既有错误；未真实写入或部署。

## 2026-10-22｜flowerpot-app｜ssh｜main｜割草机报告按产品定稿补充

ce70c41：倒计时定稿（状态胶囊图标+分钟、一直显示、不暂停不隐藏、重设重跑）、回桩按DP区分雨滴/正常且文案取平台（待核实SDK与固件状态值）、等待状态按V3.0新DP；只改文档，同名pull后push。

---

## 2026-10-22｜album-app｜ssh｜main｜正式包隐藏支付诊断面板

d845231：确认购买页诊断面板仅debug/profile显示，release不显示且不保留诊断行；文档同步，同名pull后push。未运行测试，未编译iOS。

---

## 2026-10-22｜album-app｜ssh｜main｜补齐圆屏预览

17bd6fd：圆形设备预览与取景框裁圆、竖向/横向置灰不可切换，导出不变；文档同步，同名pull后push。无Flutter未运行测试，未编译、未真机。

---

## 2026-10-22｜album-app｜ssh｜main｜同步小程序新设备、未连接、设备图与设备ID

515fc3e：广播6字节解析与搜索ID显示、新尺寸不参与型号否决、投屏/预览用设备列表宽高并不再误报未连接、设备图按机型、绑定匹配broadcastId加权；用例与文档同步，同名pull后push。圆屏预览裁圆未同步。无Flutter测试未运行，未编译、未真机。

---

## 2026-10-22｜flowerpot-app｜ssh｜main｜检查报告补充暂停与雨滴文字来源

ebf5ef2：倒计时报告补充暂停场景（停止、故障、作业中低电/雨滴回充），确认涂鸦不提供“雨滴回充”文字并列A/B/C方案；只改文档，同名pull后push。

---

## 2026-10-22｜album-app｜ssh｜main｜苹果支付诊断台最新置顶与复制限量

db07c36：诊断详情倒序展示，复制只取最新若干条（≤8000字符，最新一条完整），提示已复制条数；用例与文档同步，同名pull后push。无Flutter测试未运行，未编译iOS、未真机。

---

## 2026-10-22｜album-app｜ssh｜main｜iOS查单诊断记录原始返回

3c945fd：沙盒订单验单成功、余额到账但查单一直未支付，查单诊断改为记录getPayQuery原始payState/payNo/exceptionMsg或错误类型/码/信息，判定口径不变；用例与文档同步，同名pull后push。无Flutter测试未运行，未编译iOS、未真机。

---

## 2026-10-22｜flowerpot-app｜ssh｜main｜雨停等待置灰、docs导航与倒计时/提醒检查

a638d89：在桩等待雨停一并置灰停止/继续；重建docs/README.md；补存V3.0更新报告；新增倒计时与雨滴/陷坑/抬起检查报告（只检查，三项提醒均未落实，原因与建议见报告）。无Flutter测试未运行，未真机。

---

## 2026-10-22｜flowerpot-app｜ssh｜main｜割草机协议V3.0与拒绝码V1.0

374c329：新增DP120，状态胶囊只按DP5显示、本机日志不推断回桩，拒绝文案照V1.0（35/49/54独立），充电等待置灰停止/继续；用例与文档同步，同名pull后push。无Flutter测试未运行，未真机。

---

## 2026-10-22｜album-miniapp｜ssh｜main｜绑定匹配产品按broadcastId加权

809ad72：bindDevice打分新增广播名命中产品列表broadcastId加10分，解决EC-370与EF6-370平分靠顺序、广播名带后缀落到首个产品的问题；新增真实产品列表用例，文档同步，同名pull后push。无node测试未运行，未真机；广播无设备名时仍待实机核对。

---

## 2026-10-22｜album-miniapp｜ssh｜main｜设备图改用列表下发broadcastId

用户确认设备列表返回productId与broadcastId；a7b081a去掉按productImg猜产品，记录自带broadcastId优先、缺失按productId回查产品列表，用例与项目文档同步，同名pull后push。无node测试未运行，未真机；绑定匹配产品未用broadcastId仍待实测核对。

---

## 2026-10-22｜album-miniapp｜ssh｜main｜main备份、合并main-test与设备图按机型区分

用户要求先备份main再合并main-test：原main/e04198d推为新分支main-backup-20261022，main快进到main-test/3f91803后push，main-test保留。随后在main实现设备图按机型区分（EB-169圆屏图、EC-370矩形图、其余原图，六处统一走utils/device-thumb.js，已绑定记录按产品列表broadcastId判断），用例与项目文档同步，cce9ccb同名pull后push，远端一致干净。服务器无node测试未运行，未真机；列表接口是否带productId与绑定匹配产品是否正确待核对。

---

## 2026-10-22｜album-app｜ssh｜main｜新服务器接入

`/home/cc/dh/flutter` 核实为相册APP后登记ssh映射，业务仓main/78b8537已最新，未改动。

---

## 2026-10-22｜album-app｜work｜main｜支付诊断收据显示开关

业务从b311383实现默认隐藏receiptData的开关及显示/复制联动，补复制失败反馈、验单HTTP与原生错误诊断及排队手动重验保留；项目文档同步。六组定向测试115项通过，静态检查无error/warning或新增info，保留1条既有PayPal提示；索引与差异检查通过。未Swift/iOS编译、真机或真实支付调用，需重新打包验收，后端产品不符与Apple21104尚未证明解决。99ebf37已提交，同名pull后push，远端一致干净。统筹经授权合并保留双方历史并记录交付。

---

## 2026-10-22｜minerals-admin｜work｜bill-lading-customs-upload-visible｜解除清报关附件隐藏

按用户要求从最新 master/2f044f50 新建需求分支，名称去掉 codex/。仅 CustomsInfo 五个上传禁用绑定改为详情只读，不再随行级编辑标记隐藏；保留必填、其它字段与 AI 填充权限。72 组模板/桩组件回归通过，类型检查与 master 基线相同 28 项错误、完整输出相同；索引、差异及忽略检查通过。未真实上传或完整构建。业务 8ffbd201 已首次推送同名独立分支，远端一致干净、不合并 master；统筹同步规则及实施记录。

---

## 2026-10-22｜album-miniapp｜ssh｜main-test｜搜索列表设备ID只取本次广播

用户指定从main/e04198d切出main-test，业务997afef已推送为远端新分支（首推无同名远端可拉，未设upstream，未合并main）。广播只认6字节原序（EB-169：37:0B:00:D0:44:5A），屏型/电量不认识不丢ID，去掉4字节与安卓系统地址兜底，取不到显示--，搜索不取共享扫描存量；调试台显示原始广播；用例与项目文档同步。服务器无node，测试未运行，未真机。

## 2026-10-22｜album-miniapp｜ssh｜main｜撤回搜索设备ID仅展示本次核实值

用户要求将10-21搜索设备ID那次改动全部撤回、还原到上一次。两仓先显式同名pull均已最新（Hub 8ceecd0、业务70d4660）；该主题只有70d4660一次代码提交（此前为只读核查），以git revert生成e04198d，再次显式同名pull后push，远端一致干净。8文件全部还原：搜索列表恢复广播ID/安卓MAC展示、取消freshOnly与连接后回填、删除定向回归与变更记录、AI_CONTEXT/设备身份文档/docs索引还原；树与86a6611逐字节一致。本机无node，测试未运行；未真机。

## 2026-10-22｜全部项目｜work｜七项目拉取与统筹分叉恢复

七业务仓当前分支均显式pull --ff-only成功并完成索引同步、保持干净：泰乾master/af5e215、花盆APP main/6c5e898、花盆后台main/7f53d3a、相册后台main/7ea5e56、小程序main/70d4660、相册APP main/b311383、正矿feature-v1.8.5/b243be14；不切分支、不设upstream、不推业务仓、不改业务代码或跑构建。Hub快进因分叉失败后，经用户授权将原文档改名独立保存为5a02948，再合并远端main；三份追加记录冲突完整保留双方新增，远端较新内容在前，验证后再次显式同名pull/push，不强推。

## 2026-10-21｜flowerpot-app｜ssh｜main｜OTA成功说明补齐场景示例

业务main/6c5e898仅文档，再次显式同名pull后push，远端一致干净。简明说明第8节改为成功9、失败5、继续等8共22种场景示例，并更正防巧合口径（基线出现过的目标版本号对②③都不算，只认SDK成功回调）。未改代码、未运行测试或真机。

## 2026-10-21｜flowerpot-app｜ssh｜main｜OTA成功说明补充SDK回调主路径

业务main/8e0fab7仅文档，再次显式同名pull后push，远端一致干净。简明说明第8节补充「监听涂鸦SDK升级状态回调→成功即在进度弹层提示」为主路径：Android状态3成功、iOS成功回调，单设备、无批量OTA，②③为兜底；iOS按状态值回调待核对SDK头文件。未改代码、未运行测试或真机。

## 2026-10-21｜flowerpot-app｜ssh｜main｜OTA成功判定说明

业务main/cdc91b4仅文档，已再次显式同名pull后push，远端一致干净。简明说明新增第8节：SDK成功回调、本次DP推送版本=目标、现读SDK当前设备模型（版本DP/verSw）=目标三条任一即成功，②③有阶段与发起前基线约束，明确拒绝仍优先失败；PRODUCT_RULES §4.14「两条」表述更正。未改代码、未运行测试或真机。

## 2026-10-21｜flowerpot-app｜ssh｜main｜读取数据去缓存去延时第二轮

业务main/0ad1ce2已提交、再次显式同名pull后push，远端一致干净。冲突项先问后定：写入回显保护保留；消息推送立即重拉+2秒补拉，OTA弹层去掉98%停0.9秒；植物资料、纪念日、基础数据去缓存（纪念日失败显示重试不再用本机旧列表，换报未知116不显示上一株）。产品规则§4.26、技术文档、历史及简明说明同步。本机无工具链，测试/分析/格式未运行，未真机；未上报DP默认值显示口径待用户确认。

## 2026-10-21｜flowerpot-app｜ssh｜main｜OTA误报失败核验扩展与SDK值去缓存

业务main/88ecd95已提交、再次显式同名pull后push，远端一致干净。有进度后SDK失败/超时先核验并现读SDK设备版本（版本DP/verSw，基线防巧合），明确拒绝码仍失败；升级入口、提醒、产品名、设备清单去缓存，在线及Android OTA兜底轮询3秒；产品/技术文档、历史与简明说明同步。本机无工具链，测试、分析、编译均未运行，未真机；下载段真实失败改为先确认再提示的取舍待用户确认。

## 2026-10-21｜album-admin｜work｜main｜产品版本类型字段

业务main/7ea5e56已再次同名pull后push、远端一致干净。产品四接口接入版本类型，新增编辑必选、列表详情展示及保存刷新交付，具体契约留项目文档。15项模拟浏览器、7项自动回归、构建和索引/差异/链接/隔离通过；未真实业务写入或部署。统筹记录保留此前暂不推送约定，仅本地提交。


## 2026-10-21｜flowerpot-app｜work｜main｜Android 构建缓存清理

两仓先显式同名 pull，花盆APP仅清本机生成中间目录，释放约1.18 GiB，全部25个输出文件哈希不变；未动源码、签名材料或 SDK 安全组件，后续按原命令重建缓存。维护说明与历史记录由业务项目保存，main/2cbf14a已再次pull后push、远端一致干净，未完整打包。统筹追加记录仅本地提交，保留此前暂不推送约定。


## 2026-10-21｜album-admin｜work｜main｜FPGA 固件管理

业务 main/8b40a8e 已提交并再次同名 pull 后 push，远端一致且干净。六接口独立页面、上传和权限完成；按授权自动新增 163–168 六个菜单节点，实际左侧路由回读通过，原节点未改、未绑定角色。3 项自动回归、模拟六接口浏览器、多尺寸、构建与索引/差异/链接/隔离通过；线上只读验证成功、既有固件数据未变，未真实固件写入或部署。具体契约和验证边界由业务文档维护，统筹记录沿用此前暂不推送约束仅本地提交。

## 2026-10-21｜flowerpot-app｜work｜main｜纪念日类型回填与实时DP

业务main/81ca3d5提交18文件，已再次显式同名pull后push，远端一致、工作区干净。两仓先pull；纪念日按接口类型回填、切换清除另一类型内容，割草机读SDK当前模型、实时上报不等旧查询、逐DP防迟到覆盖及原页清单更新。166项专项、Android原生编译、索引/差异/隔离通过；扩展历史日志断言及旧在线替身问题如实记入项目记录，未真实业务写入/设备OTA或iOS编译。OTA已核对官方建议，现有Service/过滤/监听/查询/防重入具备，后续取证与安全优化边界留在项目文档；不宣称物理提速已验证。

## 2026-10-21｜全部项目｜work｜代码同步

泰乾master/5594de7、花盆APP main/db84e71、花盆后台main/7f53d3a、相册后台main/27c1238、小程序main/86a6611、相册APP main/b311383、正矿feature-v1.8.5/326d0898均显式pull成功、干净且远端一致。已有七索引sync/status通过；不切分支、不改upstream、不推业务仓、不运行构建/测试。统筹按用户授权本地合并双方文档，暂不push，保留其它任务；详细记录在logs/hub/2026-10-21-work-project-sync.md。


## 2026-10-20｜相册APP｜work｜main｜沙盒支付清理按钮

业务main/b311383已提交、再次同名pull后push，远端一致干净。支付页底部沙盒清理入口、当前商品范围和账号保护、恢复归档与队列来源诊断已交付；72项支付测试通过，修改文件无新增分析诊断，未iOS编译/打包/真机。使用与验收边界见业务实施记录。统筹仅本地提交，保留其他任务暂不push约定。


## 变更总流水（最新在最前）

## 2026-10-22 | minerals-admin | work | feature-v1.8.5 | 仓储详情卡片与既有接口对接

业务dd99028c已再次同名pull后push、干净且远端一致。复用留存Figma及既有组件完成四类详情卡片、刷新/重试、出库计划附件和日期回显，保留原提交；库存三模块仍只有列表。65项隔离、四页浏览器及768/1280/1920核验、快速构建通过；类型检查相同24项既有错误，索引/隔离/忽略通过。缺真实登录会话和入库脱敏响应，库存超期批数后端字段仍缺；无真实业务写入或部署。实现记录及字段在项目私人文档，不复制至统筹看板。


## 2026-10-21 | album-miniapp | home | main | 搜索ID仅展示本次核实值

用户确认未核实显示--、连接后真实读取；两仓干净main先同名pull成功，小程序main/70d4660提交8文件并再次同名pull后push。搜索列表去掉ID兜底和旧扫描存量，更新项目规则、回归与实施记录。新增9组通过，全量66文件通过/1项图传cap失败，原始86a6611隔离副本复现；语法、索引、差异及信息隔离通过。未真实设备绑定、开发者工具预览或发布；详细边界由目标项目维护。

## 2026-10-21 | home全部映射项目 | home | 各当前分支 | 全部拉取完成

七个业务仓当前分支显式pull --ff-only成功：泰乾超级master/af5e215、正矿feature-v1.8.5/b243be1、花盆APPmain/88ecd95、花盆后台main/7f53d3a、相册APPmain/b311383、相册后台main/7ea5e56、相册小程序main/86a6611。四仓快进、三仓已最新，最终工作区干净且远端一致。花盆APP未跟踪文档由用户删除，复核后才继续。六个已有索引同步，花盆后台无索引跳过；不切分支、不设upstream、不改业务或执行测试/构建，不推送业务仓。

## 2026-10-21 | flowerpot-app | home | main | 显示亮度回跳与开关闪动

用户确认保留已有PDF删除，单独89b3c1d提交后同步；修复db84e71已再次显式同名pull后push，远端一致且干净。显示页回显草稿保护、开关稳定与模式切换排队完成，产品/技术说明及验证留在项目内。显示18项全过，扩展60过2失败且原版同样复现；修改文件分析、索引、差异、格式、链接与隔离通过，未真机、构建发布。统筹并发任务完成后才在干净工作区同步并追加，保留其他任务记录。


## 2026-10-21 | taiqian-front/qianrong | home | master | 角色及三类日志对接

业务master/f21cff3已提交21文件，再次显式同名pull后push成功。恢复角色基础和六个角色字段接口，三个日志模块接正式接口、动态留存及分类清理；用户授权后查重补缺失菜单并回读路由。12项契约、15项角色/17项日志隔离浏览器、多尺寸及构建通过，现有索引同步。真实第三方服务错误、空可选菜单树与未真实业务写入边界由项目文档维护。用户本轮明确直接推送，临时令牌已删除；未部署，不影响其他应用或项目。

## 2026-10-20 | flowerpot-app | home | main | 满电OTA与纪念日单选保存及全日简报

业务main/ced33a7已提交、再次显式同名pull后push，工作区干净且远端一致。充电中/已充满共用OTA提醒和发起判据，纪念日圆形单选、成功保存清除未选中草稿；核对原单组内容契约并补双尺寸退出重进回归。用户追加的花盆APP全日改动说明已写成面向设备方及领导的简短.md。核心54项通过；扩展180通过/5失败，原始ad2b124隔离副本同5项全部复现。既有分析/自检问题、实际差分与未真机边界如实记录，细节留在项目文档。未构建安装包、真实业务写入或部署。

## 2026-10-20 | home全部映射项目 | home | 各当前分支 | 拉取代码完成

七个业务仓均核实干净与远端同名分支，显式pull --ff-only成功：泰乾master/122cae1、花盆APP main/ad2b124、相册APP main/b311383、小程序main/86a6611快进；正矿feature-v1.8.5/d4163fe、花盆后台main/7f53d3a、相册后台main/27c1238已最新。六个已有CodeGraph索引同步，花盆后台无索引跳过；未切分支、配置upstream或修改其余业务仓。追加的花盆APP实施另行登记，不恢复历史暂停任务。

## 2026-10-20 | flowerpot-app | work | main | OTA分段诊断与对外一页文档

业务main/ad2b124已显式同名pull后push并干净。调试构建新增分段取证，不修改SDK升级节奏；设备方及领导可转发的一页PDF已完成排版检查，说明已完成项、配合信息和验收，未代为发送。115项相关回归、用户包关闭调试专项1项通过，静态分析无新增、索引/格式/差异/隔离通过；未真机、实际提速及差分包仍待取证。统筹保留qianrong明确不push的提交，本轮亦仅本地提交。


## 2026-10-20 | flowerpot-app | work | main | OTA安装阶段误报失败修复

业务main/70f2039已再次显式同名pull后push、远端一致干净。安装SDK错误保留目标核验、真实DP可完成、超时只提示未确认，保留明确设备拒绝失败；关闭/离线重开、手动重查和提醒抑制已验证。173项通过；2项水位校准失败由原提交隔离副本确认既有，未修改；分析无新增、CodeGraph最新，未真机或打包/发布。实现记录由业务文档维护；统筹仍有qianrong要求仅本地的提交，本轮记录亦仅本地提交。

## 2026-10-20 | flowerpot-app | work | main | 连续调光与DP实时刷新、OTA兜底复核

业务main/a539381再次显式同名pull后push成功、远端一致干净。完成拖动连续亮度下发、最新DP报告优先和监听恢复；OTA沿用SDK并核对两类设备目标版本兜底，具体契约与边界留业务文档。180项相关回归、Android Kotlin编译及索引/差异/隔离通过，静态分析无新增；未真机或实际OTA，差分包类型未证实。统筹存在另一qianrong任务明确不push的本地提交ab09b2e，本轮记录仅本地提交，避免夹带推送。

## 2026-10-20 | taiqian-front/qianrong | work | master | 本地后端与新认证响应（仅本地）

两仓先同名pull成功，业务master/c3bba2d已本地提交5文件并干净，共领先远端三提交，不push。用户最终要求先连本地后端恢复登录、暂停新角色规则；登录直达及双切换入口保持。76项隔离、17浏览器、构建与索引/差异/隔离通过，真实开发代理只读Swagger及匿名系统列表成功，未真实认证授权或部署；文档维护当前契约及用户重启服务后验收边界，统筹仅本地留痕。


## 2026-10-20 | album-app | work | main | iOS支付诊断日志明文输出验单参数

业务 main/e1f347e 已再次显式同名 pull 后 push 成功，远端一致且干净。按用户要求在 APP 内购页面底部诊断日志中，对 `verify.request` 显式放行 `receiptData` 完整 Base64 收据明文，对 `verify.response` 显式放行 `responseData` 与 `exceptionMsg` 原始数据明文；解除该特定调试阶段的截断与掩码，便于用户完整复制提交后端进行自测；其他预检和系统异常继续保留脱敏。Flutter 3.44.6 全量 57 项支付与重验测试通过，analyze 0 告警，CodeGraph 同步完成。
## 2026-10-20 | taiqian-front/qianrong | work | master | 登录直达与双切换入口（仅本地）

按用户追加口径删除登录身份过渡页，登录仅1–3，默认授权失败原页提示/重试；4/5由登录后的顶部及个人中心双入口发起。两仓先pull保留本地提交，业务master/16013c9本地提交7文件、干净，未push。59项隔离、12项本轮浏览器、生产构建、索引/差异/隔离通过，未真实授权/部署；项目当前契约已修正，初版历史标注替代，维护资料仅本地提交。

## 2026-10-20 | taiqian-front/qianrong | work | master | Web认证与身份授权重构（仅本地）

业务master/1de3f62已本地提交18文件并保持干净，用户本轮明确不push。两仓先同名pull，接入新编号1–5登录契约、待授权选择与刷新、共享身份树/顶部切换、无角色管理员和普通角色边界、权限菜单重建；删除旧类型/企业角色预查与已删除项目缓存调用，不改另一应用或共享包。59项隔离、15真实浏览器场景、最终构建及索引/差异/隔离通过，未真实认证授权/部署；项目维护资料记录契约和用户联调清单，统筹仅本地记录，原任务历史保留。

## 2026-10-20 | flowerpot-app | work | main | 差分OTA职责复核

两仓干净main先pull，业务56ed25d基线核对昨天9770867原生OTA无后续变化；App监听与8秒查询已接，设备进度上报和实际差分包状态仍需固件/平台证据。只提交Active/历史/索引并纠正过时DP168事实，main/05c8323已再次同名pull后push、远端一致干净。无功能修改、真实升级、平台配置或本轮构建测试；具体依据与后续核验清单由项目自身文档维护。


## 2026-10-20 | album-app | work | main | iOS验单明细阻塞诊断

两仓先pull成功；购买后日志显示原生purchased和验单响应已到达，客户端缺少可匹配明细，在交付查询前保留待确认。线上契约及63项隔离/回归核验完成，只更新诊断与当前契约文档，main/8f609f7已提交、再次pull后push；无业务逻辑/依赖/平台变更，无真实验单、发币或iOS编译。实际字段结构及交付状态待后端确认，不以status=0放行、不清交易或重复购买，详见项目维护资料。

## 2026-10-20 | work全部映射项目 | work | 各当前分支 | 仅拉取最新代码

七仓均核实干净工作区及远端同名分支，显式pull --ff-only成功：泰乾master/4439466、小程序main/803e75c、正矿feature-v1.8.5/d4163fea有更新；花盆APP main/56ed25d、花盆后台main/7f53d3a、相册后台main/27c1238、相册APP main/94a9b0d已最新。七仓均与origin同名分支一致、干净，已有CodeGraph索引sync全部成功；不切分支、不改业务代码、不推送业务仓，不运行测试/构建或部署。原待验收业务状态保留。

## 2026-10-19 | album-miniapp | home | main | 动态尺寸与圆屏投屏

业务803e75c已提交、再次显式同名pull后push，远端一致且干净。使用已核验设备的接口尺寸，完善圆屏投屏与错误提示，保留身份和协议边界；具体实现及验证由业务项目文档维护。全量66文件65通过，1个自适应图传旧断言失败；专项、索引、差异和隔离检查通过，未实体设备、第三方转换或真实图传验证。


## 2026-10-19 | flowerpot-app | work | main | OTA准备阶段与DP本地审计

业务OTA 9770867、审计文档 965f86f 均提交并再次显式pull/push，远端一致；用户授权暂存/pull/恢复原改动，最终21处与原暂存删除保留。OTA精确候选127项/47原生断言/Android编译通过，分析仅既有2诊断；未真机，不能声称实际升级提速。追加DP第1–6点只核查：1/2/6主要具备，3/4/5有边界缺口；14审计探针（含复现）、既有38过6失败如实记录。第7点排除，未改或提交原DP代码，项目内部细节留在自身历史/Active文档。


## 2026-10-19 | taiqian-front/qianrong | work | master | 企业用户组契约修复

用户明确修改后两仓重新先pull，业务4c5f6f2三文件提交并再次同名pull后push，真实远端一致且干净。用户组多选及新请求、兼容回填、编辑未改/清空保护与证件类型已补；原银行/附件/地区等保留，不改其它应用或认证权限。49项隔离、7项浏览器/双尺寸及构建通过，未真实企业新增编辑、上传或部署；详细契约、提交和未验收边界留在项目维护文档，统筹main同步记录。

## 2026-10-19 | taiqian-front/qianrong | work | master | 企业新增/编辑契约核对

业务干净并pull至当前b3c1c73，源码未改。最新Swagger新增/编辑路径方法一致，旧用户组对象与新数组契约不符，新增及编辑共用提交逻辑均受影响；另补银行/证件类型边界，详情泛型不猜回填层。不发真实业务请求、不构建或部署，维护资料更新为“已核对、尚未修复”，统筹记录提交后再pull/push。

## 2026-10-19 | album-app | work | main | 依赖基线与构建报告忽略

按用户新授权保留两文件先pull，再核对最近提交及实际Flutter基线，有意修复五项锁版本漂移并停止跟踪/忽略Android生成报告；不删除锁、扩大版本范围或改业务/测试/签名平台。main/94a9b0d提交后再次同名pull并push，真实远端一致且干净。127包约束、三ABI release和支付95项通过；全量308过5失败、分析1error/10warning/57info与未iOS/真机边界由项目自身文档记录，未部署或上传产物。原文件处置待办完成，不等于真实支付联调完成。

## 2026-10-19 | flowerpot-admin、album-admin | work | main | 忽略打包产物

相册后台27c1238新增/dist.zip精确忽略并保留本地文件哈希不变；花盆后台首次pull因ZIP冲突停下，经用户明确许可删除产物后仅恢复ZIP再快进到9de6aa9，删除打包文件跟踪并新增忽略，提交7f53d3a。两仓维护各自文档、再次显式同名pull后push，真实远端一致且干净；忽略/跟踪/差异/隔离通过，不重建、测试或部署。相册APP原lock和报告未动、未提交/同步；用户正询问用途和影响，处置仍待确认。

## 2026-10-19 | work全部映射项目 | work | 各当前分支 | 同步与文档审查

泰乾master/b3c1c73发布原两项本地提交；花盆APP main/b13ee84、小程序main/75b10ab、正矿feature-v1.8.5/5946aab8均显式同名pull、push并核验远端一致。花盆后台dist.zip、相册后台未跟踪dist.zip及相册APP锁文件/报告仍原样保留，等待本轮处理决定，不宣称已同步这3项。全部项目只读文档扫描完成，正常支付/金融/权限词不改写，已知安全材料外发风险另记；不改业务源码、不重做原业务验收。正矿旧文档按本轮明确许可纳入统筹提交，原待用户验收状态不改。

## 2026-10-16 | taiqian-front | work | master | 列字段列表样式续改

业务b3c1c73本地提交，列字段页公共搜索、页头新增、工具栏/列显隐、行操作和分页统一；修正公共窄屏搜索对齐。构建、2Vue编译、真实菜单对照及隔离交互通过；真实关键词未过滤现象和桌面多尺寸验收边界由项目文档维护。用户同轮要求不push，原正矿改动保留不纳入。

## 2026-10-16 | taiqian-front | work | master | qianrong列字段独立页（本地交付）

C页面菜单行统一“列字段设置”，独立页面复用七接口，保留原isList数据；按用户授权查重创建dev隐藏路由，真实列表/详情与刷新直达通过。生产构建、4Vue编译、7契约、15隔离交互及索引/差异通过；真实字段写入和大屏验收待用户自测。用户本轮要求不push，业务和统筹仅本地提交；原正矿改动保留不纳入。

## 2026-10-16 | album-app | work | main | 独立重验、重新下单与购买后诊断

业务`2e3a72b`已提交、再次显式pull main后push并核验真实远端。原交易重验与受保护的新下单分离，历史记录保留，补齐当前用户交易/收据/验单/交付诊断；完整契约与限制由业务文档维护。六文件98项通过，六Dart无error/warning和新增info，保留1既有info；未Swift/iOS编译、IPA或真机/真实发币验收。原锁文件/报告字节不变，不纳入提交；统筹仅记录本轮，保留正矿待验收改动不提交。

## 2026-10-16 | minerals-admin | work | feature-v1.8.5 | 仓储统计对接（本地待验收）

用户指定切分支并pull成功，原本地领先提交09e4d1d2保留，不合并其它分支。七列表新增统计按文档接入，详情核对保留原流程，缺字段不编造；9源码本地未提交。59项隔离验证、SFC编译和快速构建52.8秒通过，类型24项旧错误逐条不变；未真实企业会话/业务写入或部署。项目文档记录完整字段及待后端项。按用户明确要求，本轮业务与Hub均不提交、不push，等待本地测试。

## 2026-10-16 | flowerpot-app | work | main | 割草机离线弹窗与充电文案

业务`b13ee84`已提交、再次显式pull main后push，真实远端一致且干净。割草机离线页面可交互、提交弹设备已离线并留原页；DP117未充电不显示状态词、charging为充电中。最终285项通过、14Dart无error/warning及1旧info；扩展78失败在起始4984a05全部复现，持续等待和未真机边界由业务文档记录。未设备真实操作、打包或部署。

## 2026-10-16 | album-miniapp | work | main | 独立预览Demo与圆屏方向禁用

业务 `75b10ab` 已提交、再次显式pull origin main成功并push，真实远端一致且干净。新增可直接编译截图的独立开发版圆/方形Demo，共享正式预览模板、样式和编辑内核，隔离业务数据与真实投屏；两页圆屏横竖向置灰并禁止切换。全量65测试文件64通过，唯一旧失败与基线一致；微信模板/样式编译、专项回归、52方法保留、差异/信息隔离和索引检查通过。使用及实现文档由业务项目维护；未模拟器视觉验收、真机或真实设备/云端操作。

## 2026-10-16 | flowerpot-app | work | main | 修边独立与纪念日内容二选一

业务`4984a05`已提交、再次显式pull origin main后push，真实远端一致且干净。整周复制保留各天修边，自定义纪念日切换保留草稿、保存仅当前类型；完整契约由业务文档维护。相关184项182通过，2旧滚动断言基线可复现；5Dart无诊断。全量尝试819通过、78失败、2持续等待后停止，78失败在起始版本逐项复现；未真机、实际上传/设备验收、打包或部署。

## 2026-10-16 | minerals-admin | work | master-bill-lading-transfer-refresh | 提单移交前详情回读

业务 `2698487f` 已首次推送新需求分支，随后同名pull/push并核验；从开始前已确认同步的master/e45f644e派生，不合并master、不设置upstream。仅改提单共享表单，移交前补详情回读、更新页面及使用最新值，原付款计划和普通保存保留；细节由项目挂载文档与私人日志维护。10组隔离验证、SFC编译及最终快速构建13.1秒通过，类型检查28项与基线逐条一致无新增；未真实业务写入、浏览器完整验收或部署。

## 2026-10-16 | album-miniapp | work | main | 恢复圆形设备预览

业务 `ba27ed0` 已提交、再次显式 pull origin main 成功并 push，真实远端一致且干净。恢复原圆屏预览条件及隔离样式，补齐首页设备形状透传；方形基础样式、预览JS、编辑/旋转/导出/图传不改。修改前全量63文件1项旧失败，修改后64文件63通过、仍仅自适应图传旧失败；新回归、语法、差异/信息隔离及CodeGraph通过。仅小程序，完整口径、配置前提和验收清单由业务文档维护；未开发者工具/真机验证、打包或部署。

## 2026-10-16 | flowerpot-app | home | main | 安卓用户包

业务 `673526c` 已提交、再次显式 pull origin main 成功并 push，真实远端一致且干净。生成关闭调试功能的正式签名 ARM64/ARMv7 用户APK，保留原联调与业务消息/控制，核验包名、签名、版本与覆盖条件；仅安卓。默认248项/用户模式9项通过，扩展6项旧失败在起始版本复现，完整实现、打包命令及验收边界由业务项目维护；未真机覆盖安装、真实云端验收或部署。

## 2026-10-15 | flowerpot-app | home | main | DP117文案及返回兼容

业务 `1c0f44c` 已提交、再次显式 pull origin main 成功并 push，真实远端一致且干净。按协议显示未在充电/在充电/已充满，兼容名称、整数及数字字符串；有效返回不被100%覆盖，未上报不编造，异常值保留最后有效状态。233项相关回归通过、6Dart静态分析无诊断，格式/差异/隔离及CodeGraph通过；未真机、实际设备操作、打包或部署。完整实现与当前规则由业务项目维护。

## 2026-10-15 | flowerpot-app | home | main | 割草机消息按标题分类

业务 `4039cd0` 已提交、再次显式 pull origin main 成功并 push，远端一致且干净。按用户确认将设备通知/设备异常/其它标题分到日志/告警/提醒，等级字段不覆盖；继续查询涂鸦历史并保留日期/推送刷新。相关97项通过，3Dart无error/warning、1旧info，差异/隔离和CodeGraph通过；未真实账号云端查询、真机、打包或部署。完整实现与当前规则由业务项目维护。

## 2026-10-15 | flowerpot-app | home | main | 恢复涂鸦历史消息

业务 `409b0e8` 已提交、再次显式 pull origin main 成功并 push，真实远端一致且干净。按用户重新明确的历史来源恢复同账号/当前设备的涂鸦三类消息查询与日期/推送刷新，保留调试区域、当前等级及底部导航隐藏和中文日历。追溯确认此前主列表曾切成本机日志，完整依据与当前口径由业务项目维护。相关100项通过/1项既有离线入口测试失败，4Dart无error/warning、1旧info；模拟历史告警/中文弹窗截图、CodeGraph及差异检查通过。未真实账号云端查询、真机、打包或部署。

## 2026-10-15 | flowerpot-app | home | main | 首页居中与消息独立页面

业务 `2a7096f` 已提交、再次显式 pull origin main 成功并 push，工作区干净且真实远端一致。首页设备组在可用空间上下居中；消息移除底部导航、按当前设备进入并返回原设置栏；花盆/割草机日期弹窗接入标准中文本地化，核对两种消息数据源及筛选。用户确认整周未生效是网络问题并取消排查，本轮不改计划协议。189 项核心回归、四尺寸和中文日历渲染通过，14 Dart 无 error/warning、1 旧 info；另两项旧测试失败在起始版本可复现。未真机、真实云端、打包或部署；完整实现和边界由业务自身文档维护。

## 2026-10-15 | 七业务项目 | home | 当前各分支 | 代码同步

泰乾master/a61445b快进4提交，花盆APP main/a14ccaf快进7提交；正矿feature-v1.8.5/c9d0157、花盆后台main/9de6aa9、相册APP main/e96eb30、相册后台main/322e960及相册小程序main/118ff7e已为最新。七仓真实远端同名分支与HEAD一致且工作区干净；六个既有索引最新，十项私人挂载dry-run通过。未手工修改业务源码或提交业务变更，未执行构建/业务测试/真机/部署。完整同步记录见logs/hub/2026-10-15-home-project-sync.md。



## 2026-10-15 | flowerpot-app | work | main | 割草机计划、消息与首页修复

业务a14ccaf已提交、再次pull同名main并push，工作区干净。按确认的DP101备注更正全部/逐日组号及文档；独立编辑保留其它日/时段/最新回读，复制整周包含修边。修边对齐、满电隐藏充电态、首页空白及消息分类/日期/详情/UI与去调试完成。六核心143项及两尺寸渲染通过，13Dart无error/warning、1旧info；可比全库765通过/73失败与原始HEAD失败集合一致，未新增失败，完整集已有长挂/失败如实留存。未真机、打包或部署；完整细节由业务自身历史文档维护。

## 2026-10-15 | taiqian-front / qianrong | work | master | 原型接口调查后暂停

用户已暂停本轮对接。业务先pull至a61445b、原角色/用户组6文件原样恢复且暂不提交；无本轮业务源码修改。已初核12现行原型、后端就绪截图及268路径新Swagger，确认菜单列字段接口和权限迁移支持；完整任务清单在private/taiqian-front/docs/qianrong-v08-integration-tasks.md。统筹只提交文档和暂停记录，原3个XML不提交；未构建、真实业务联调或部署，用户恢复前不继续。

## 2026-10-14 | taiqian-front / qianrong | work | master | 解决现有合并

按用户职责原则完成当前合并：dh 13模块及公共支撑190文件保留，同事其它业务调整保留，唯一未合并文件为两种结构的根锁文件，依赖图相同。业务合并提交9473440，随后显式pull/push origin master成功，工作区干净；生产构建、37静态页面及日志详情/脱敏通过，运行错误和真实业务请求为0，未联调或部署。完整记录在private/taiqian-front/docs/history/2026-10-14-work-qianrong-merge.md；其它项目及原待确认事项保留。

| 日期 | 涉及项目 | 环境 / 工作分支 | 变更摘要与技术方案 | 交付状态 / 关键 Commit |
| :--- | :--- | :--- | :--- | :--- |
| **2026-10-14** | **taiqian-front（泰乾超级-qianrong）** | home / master | 恢复dh负责13模块任务，新增独立静态入口、接口日志和登录预览，复用现有列表/表单/权限树与资料；新服务代理、systemList方法及8处直接地址修正。 | 已推送3904c7a；再次pull同名master成功且干净。构建4.19秒、37场景/关键交互/9请求契约/4Vue及索引通过，未真实联调/部署；原型本轮要求飞书登录，权限迁移/DTO/日志后端待确认。 |
| **2026-10-13** | **taiqian-front（泰乾超级）** | home / master | 按用户要求将原有根工具锁文件纳入提交，README说明根包覆盖范围；不恢复暂停的新接口调查。 | 已推送79878c2；提交后再pull同名master成功，工作区干净且与真实远端一致；原输入字节保持，CodeGraph最新，未应用构建或真实接口。 |
| **2026-10-13** | **flowerpot-app（花盆APP）** | home / main | 拉取b37814f后纳入原有V2.6更新、旧协议删除、机器日志资料与功能点XLSX，补入口和历史。 | 已推送aaf3f2b；提交后再pull同名main成功，工作区干净；7项原始状态/哈希保留，文件包/diff/索引通过，分级方案引用缺失已记；未移动端测试或真机/固件联调。 |
| **2026-10-13** | **flowerpot-admin（花盆后台）** | home / main | 补齐已有ECharts pnpm锁文件并提交原dist.zip；修正依赖文档和操作记录。 | 已推送9de6aa9；提交后再pull同名main成功，工作区干净；原两个文件哈希保持，构建24.92秒和ZIP/diff检查通过，未部署。 |
| **2026-10-13** | **七业务项目代码同步** | home / 各仓当前分支 | 全部显式pull origin同名分支；正矿与相册APP快进，其余同步后提交本地授权内容或已为最新；六现有索引刷新。 | 七仓HEAD与实际origin同名分支一致且工作区干净；三个专有stash清理。详情见logs/hub/2026-10-13-home-project-sync.md，未创建新索引、切分支或设置upstream。 |
| **2026-10-13** | **album-app（相册APP）** | work / main | 确认页底部展示/复制本次苹果商品查询与完整脱敏错误，普通Release/TestFlight可见；错误置顶、重试清旧内容、失败价格文案与短屏适配，业务文档同步。 | 已推送e96eb30；76项回归通过，无新增静态诊断、1条既有PayPal context info；原有两文件哈希不变未提交。文档/差异/隔离/CodeGraph通过，未iOS打包、真机或真实支付；实际原因待新包详情。 |
| **2026-10-13** | **flowerpot-app（花盆APP）** | work / main | 按用户确认仅业务retCode406清后端登录态；401及其它错误保留Token、原错误与可重试状态；公共响应/异常分类、定制动画回归及文档同步。 | 已推送b37814f；61项回归与核心analyze通过，三项全库Dart自检通过，第四项既有扫描提示在HEAD复现、本轮五文件扫描通过；CodeGraph最新。两份用户文档原字节恢复未提交；未真机/安装包或真实接口验证。 |
| **2026-10-13** | **album-app（相册APP）** | work / main | 苹果商品预检 debug 日志：选中SKU、Bundle ID/支付权限、有效/无效ID、失败阶段与系统错误详情，日志脱敏；保持付款和交付逻辑，业务联调文档同步。 | 已推送35ffb1e；70项相关回归通过、修改Dart analyze无问题，文档/差异/隔离/CodeGraph通过。原有两文件哈希不变未提交；Windows未Swift/iOS编译、真机/沙盒或真实购买，实际失败原因待日志。 |
| **2026-10-13** | **taiqian-front（泰乾超级-qianrong）** | work / master | dh负责13模块的新Swagger只读对照，记录代理及导入/导出地址、旧辅助包装与权限DTO缺口；用户中途要求暂停，未修改业务代码。 | 调查暂停，业务保持7d3dd63；仅提交统筹维护文档，未构建/真实业务请求/部署，授权锁文件已原字节恢复且未提交。 |
| **2026-10-13** | **flowerpot-app（花盆APP）** | work / main | 割草机 OTA 提醒/新发起限 DP117=charging；手动确认后非充电中提示回桩，code26 附加现场处理/重试间隔/保留位建议；业务文档同步。 | 已推送 b7dfb72；245 项相关回归通过，无新增静态诊断、1 项既有 unused_element 警告；输入两文档原样恢复、哈希一致未提交。文档/差异/隔离/CodeGraph 通过，未安装包构建、真机或真实 OTA。 |
| **2026-10-13** | **flowerpot-app（花盆APP）** | work / main | 固件提醒/版本确认等待完整退场后显示进度，防止叠层和重复点击；覆盖普通、强制及割草机共用入口，同步业务规则、OTA 说明和历史。 | 已推送 b716cde；95 项相关回归通过，五个修改 Dart 文件 analyze 无问题，差异/文档/隔离/CodeGraph 检查通过；未安装包构建、真机或真实 OTA。 |
| **2026-10-13** | **七业务项目代码同步** | work / 各仓当前分支 | 显式 pull origin 同名分支；花盆APP、相册APP快进，其余已为最新；四仓五个原有文件按授权暂存后恢复，七个已有索引刷新。 | 全部同步成功且 HEAD 与 origin 一致；花盆APP f36be8c、相册APP 2a9752f，其余提交未变。四文件前后 SHA256 一致，泰乾锁文件恢复 stash 原始 LF 内容，原 Git 状态与旧 stash 保留。未构建、业务测试或部署。 |
| **2026-10-12** | **flowerpot-app（花盆APP）** | home / main | DP18真实帧与黄条、DP115定义码及255文案、26新鲜DP111定位、正整小时截止校验；按六条DP与可选115接入机器日志初版，三栏/日期/恢复/账号设备本机存储。 | 已推送 f36be8c；253项相关回归通过，无新增analyze诊断；网络探测既有失败在起始版复现。原三份输入文档原样未提交，未真机/双端构建/后台推送联调。 |
| **2026-10-12** | **album-app（相册APP）** | home / main | 对照后端两份 iOS 支付资料及最新 Swagger，修正维护文档中的过期状态，形成六项后端确认稿；本轮仅审查及文档更新。 | 已推送 81e8750；61 项回归通过，原始两材料哈希不变且未提交；异步交付/幂等仍待确认，未 iOS 编译、真机或真实支付。 |
| **2026-10-12** | **album-app（相册APP）** | work / main | 核对发布文档仍为旧 DTO，按用户确认保留 receiptData/orderNo/transactionId；新增 debug 参数与返回摘要，收据/凭证脱敏，同步项目联调文档。 | 已推送 2f3a67c；61 项回归通过，修改文件 analyze 无问题；原有两文件哈希一致未提交，未 iOS 编译/真机或真实发币。原定时复核已删除，后续由用户通知。 |
| **2026-10-12** | **album-app（相册APP）** | work / main | iOS StoreKit 星币内购、传统 Base64 收据、交易/账号恢复、四语种提示；按新契约传 receiptData/orderNo/transactionId，核对 Bundle ID 并同步项目文档。 | 已推送 6a8e2b0、bfce1a1；61 项回归通过，新增参数 analyze 无问题，全改动无 error/warning、5 条既有 info。原有两文件哈希一致未提交；未 iOS 编译/真机或真实发币，后端发布后返回/交付契约待只读复核。 |
| **2026-10-12** | **flowerpot-app（花盆APP）** | work / main | Wi-Fi 撤销灰色滤镜、恢复原图淡显，核对 Android 分通道状态，保留并说明 iOS 既有桥接缺口；业务规则/历史索引同步。 | 已推送 2f863f3；88 项相关回归、核心 analyze、diff 和 CodeGraph 检查通过；未真机或打包。 |
| **2026-10-12** | **flowerpot-admin（花盆后台）** | work / main | 首页移除三项统计、改欢迎文案；文件模块统一为表情列表及新增/编辑/删除，侧栏兼容旧菜单名称，接口/权限不变。 | 已推送 db02ba1；生产构建 30.04 秒、语法、隔离 SSR 和声明核对通过；用户 dist.zip 原样保留且未提交，未真实业务写入、菜单同步或部署。 |
| **2026-10-11** | **taiqian-front（泰乾超级-qianrong）** | home / master | 负责模块的特殊列表、树表、授权列表、页面标题、个人中心和固定底栏按正矿 feature-v1.8.5 补齐；记录 13 模块 PRD 结论、菜单权限迁移待后端及接口日志待接入，公开示例说明同步更新。 | 已推送 97f1e31；最终构建 4.41 秒、16 个隔离页面/组件及原 demo 八种尺寸回归通过，原函数/按钮绑定、diff 与信息隔离通过，CodeGraph 最新。无 POST/真实业务请求或部署，锁文件保留未提交；正矿只读且分支/工作区核对通过。 |
| **2026-10-11** | **taiqian-front（泰乾超级-qianrong）** | home / master | 本地代理指向德邦测试接口并替换请求前缀，保留查询参数；应用 README 补使用方法。 | 已推送 dbe5853；配置加载及路径改写、生产构建 4.33 秒通过，CodeGraph 最新；用户锁文件保留且未提交，未启动代理或开发服务、未真实接口联调或部署。 |
| **2026-10-11** | **taiqian-front（泰乾超级 / 泰乾超级-qianrong）** | home / master | 按正矿改造 qianrong 列表、搜索、操作对齐、大屏适配和固定底栏；保留原生 vxe-grid，轻量抽取共用视觉能力。可运行示例及说明直接供同事查看；维护配置与资料独立挂载。 | 已推送 7e1a00a；最终构建 5.64 秒、八种尺寸与隔离交互验收通过，业务绑定比较、diff 与信息隔离检查通过，CodeGraph 最新；未真实账号联调或部署。 |
| **2026-10-11** | **taiqian-front（泰乾德邦数字金融管理系统）** | home / master | 核实独立仓库身份与文档名称，新增注册表、Context 及 home 映射；接入只读，不修改业务源码。 | 已接入；业务保留 8d2a8f0，工作区干净，未构建。 |
| **2026-10-11** | **minerals-admin（正矿）** | home / feature-v1.8.5 | 用户补充本机路径后绑定已有 ID；从主题分支切至远端已有 feature-v1.8.5 并 pull，保留旧分支；恢复五项忽略挂载及本机索引。 | 同步至 f152a42，与 origin 同名分支一致、工作区干净，未设置 upstream；CodeGraph 最新，未修改业务代码或运行构建。 |
| **2026-10-10** | **flowerpot-admin（花盆后台）** | home / main | 文件管理补上传入口并传 isSaveOldFileName=1，name/url 回填，原始名称只读；上传期间保护，失败保留原值，其他上传调用兼容。更新业务文档与历史记录。 | 已推送 e653396；最终构建 13.91 秒、语法及隔离浏览器验收通过，diff 与信息隔离通过；未真实上传/写业务数据、未部署。 |
| **2026-10-10** | **flowerpot-app（花盆APP）** | home / main | 接入V2.6 DP115四颗控制按钮拒绝回执，code≥16在安全/时间交互后弹设备异常，状态类按协议建议；关闭不重发，隔离旧/重复/错配回执并支持迟到与seq回绕。修复320宽按钮溢出，纳入协议并同步业务文档。 | 已推送 d15eef0；111项割草机回归、核心analyze、diff与信息隔离检查通过，CodeGraph最新；未真机/打包。 |
| **2026-10-10** | **flowerpot-admin（花盆后台）** | work / main | 运营管理新增文件管理列表、增删改、筛选分页和权限；声明式脚本实际新增四个后端节点，复查菜单成功。 | 已推送 5f0684a；构建与隔离示例交互通过，真实列表只读成功；未部署、未写真实文件，原 dist.zip 保留。 |
| **2026-10-09** | **flowerpot-app（花盆APP）** | work / main | 割草机首页四颗控制按钮固定图标槽位和 loading 尺寸，离线 Wi-Fi 从压淡青色改为灰色；同步业务文档。 | 已推送 8ce4749；首页 10 条回归、核心 analyze 通过；额外设备层 3 条用例失败，未真机或构建。 |
| **2026-10-09** | **minerals-admin（正矿）** | work / feature-v1.8.5 | 按用户授权切换远端已有分支并显式 pull，保留原 feature-v1.8.4；核对挂载并重建缺失的本机 CodeGraph 数据库。 | 当前 b0f8e3c0，工作区干净、索引最新；未设置 upstream、未改业务代码；相册APP分叉仍待用户决定。 |
| **2026-10-09** | **flowerpot-app（花盆APP）及 work 仓库同步** | work / 花盆 main | **计划时间长按先确认再删除**：取消 / 返回 / 遮罩不下发，确认仅删目标；修复测试 Mock 重名和计划页夹具。花盆后台、相册后台原有 dist.zip 经授权暂存后恢复；正矿远端 feature-v1.8.4 不存在，相册APP分叉，均保留现场。 | 花盆已推送 `18dbe2a`；9 条专项通过，扩大回归 46 通过 / 2 告警失败；核心 analyze 通过，未真机。Hub 与四个业务仓库同步成功，两项待用户决定。 |
| **2026-10-08** | **flowerpot-app（花盆APP）** | home / `main` | **设备注册 / 家庭 ID 静态检查与文档校正**：花盆、割草机共用 BLE 激活与家庭选择；部分设备缺失不触发空列表自愈、令牌未绑定家庭、成功路径未独立确认云端激活，均需现场核对。修正文档双端排序和缓存键，未改业务代码。 | 文档已推送 `e099ba8`；格式检查通过；现有配网 / 后端测试因 Mock `bleScanStops` 重名编译失败，0 条通过；偶现未真机复现。 |
| **2026-10-08** | **flowerpot-app (花盆APP)** | ssh / `main` | **割草计划星期下那排勾改为修边**（翻 DP101 沿边位，左边标「修边」），**去掉修边颜色**；**停用的时段不上图、启用后原样回来**——DP101 停用时段改为照写起止、有效位 0，解码认作停用（原来整段写 0，回显后时间丢失）。§4.18。 | 已推送 `5728a26`（本机无工具链，未跑 analyze / test / 编译；固件是否原样回显待真机） |
| **2026-10-08** | **flowerpot-app (花盆APP)** | ssh / `main` | **割草机区域占比滑条 5% 一档**；**花盆中午小憩 / 夜间睡眠时段弹框改成割草计划「编辑周X」同一个底部滚轮弹层**（外壳、开始结束「小时:分钟」滚轮、时长条抽成共用 `time_edit_sheet.dart`，计划页行为不变）；补 3 条用例，`PRODUCT_RULES` §4.17。 | 已推送 `31139f9`（本机无工具链，未跑 analyze / test / 编译） |
| **2026-09-30** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **币种 + 金额组合框按稿统一**：新增 `CurrencyAmount`，采购应收 / 应付、仓储应收 / 应付、销售收款共 13 处；规范 4.2。 | 已推送 `5aa44b5`（渲染实测，未构建） |
| **2026-09-30** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **代理订单合同规格表格间距按稿收紧**：行高 60、框 36 高、框距格边 10，校验提示放回文档流。 | 已推送 `001cb8c`（渲染实测，未构建） |
| **2026-09-30** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **列表表头与内容对齐**：`ListTableCard` 默认文字格跟随列的 align（原来表头居中、内容靠左），币种汇率列插槽改行内排；规范 5.4。 | 已推送 `89d805b`（渲染实测，未构建） |
| **2026-09-30** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **其余 28 个详情页顶部卡补关键字段**（编号 / 关键字段 / 状态 / 创建时间，系统信息并入、编辑页只读框），工具新增金额与树形取名。 | 已推送 `711518e` `0ed1070`（编译 + 渲染实测 3 页，未构建） |
| **2026-09-30** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **金融产品 / 小程序用户详情按详情页标准改**（去掉大内边距、系统信息并入顶部卡、只读框、底栏返回）；**资产详情去掉嵌入的质押 / 解质押标题卡**。 | 已推送 `3ed280f` `1a5c80b` `15d5da3`（编译通过，未构建） |
| **2026-09-30** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **列表数值 + 单位列对齐**：新增 `NumberUnit`，11 个列表页 19 处重量列数值右对齐、单位同一竖线；规范 5.4。 | 已推送 `df5f43f`（渲染实测，未构建） |
| **2026-09-30** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **消息设置页改版**（白卡、紧凑小卡）、**规则区后缀块 1px 叠边修正**、**更多筛选下拉箭头与主行一致**。 | 已推送 `99f1789` `800d8c6` `1909630`（渲染实测，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **定价依据行高收紧到 60**、代理订单顶部字段取值兜底；规则区「缩到一起」本地两版 EP 均未复现，待用户截图。 | 已推送（渲染实测，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **页面级表单改回标签在上**：77 个表单 `label-position="top"`（按设计稿，推翻 09-24 左右结构）；皮肤非栅格项限宽分两套；规范同步。弹框 / 抽屉表单待定。 | 已推送 `d68637f`（编译 + 渲染实测，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **定价依据表格按稿**：是否计价改行内开关（参与 / 不参与计价），三列 276/512/620 铺满、成分要求带 %；共用组件，进口采购与代理订单一起生效。 | 已推送（渲染台实测，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **代理订单合同规格表格按稿**：列宽 276/512/620、两列输入框铺满单元格、% 放进框内。 | 已推送（渲染实测，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **顶栏切换权限框一直显示**：原来可切换组合 ≤ 1 就隐藏，改为登录即显示；单一组合显示当前系统、面板提示并置灰「切换」。 | 已推送（渲染台三种账号实测，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **详情页顶部关键字段条统一**：按 Figma 1:9527 把「系统信息」并入顶部卡，稿里 7 类详情页按稿、另 12 页照同结构，编辑页改只读框，正文 el-descriptions 改只读项；`src/views` 的 el-descriptions 清零；新增 `DetailHeaderCard/utils.ts`，规范 6.1 同步。共用组件里的 el-descriptions 待定。 | 已推送 `82fb621`…`592e7de`（6 个提交，编译通过 + 出库单实跑，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **币种汇率列图标换矢量图**：24×24 PNG → 稿子导出的 16×16 SVG。 | 已推送 `f382686`（编译通过） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **列表页块间距 14 → 12**：全局 `.list-page` 改 12，删除 65 个页面里逐字重复的 `.list-page`（原来压过全局），规范 5.1 补口径。 | 已推送 `8f6f00e`（编译通过，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **入库计划详情按 Figma 1:7219 改版**：顶部卡 6 字段、四块区块卡、右侧时间节点 + 关联信息、底栏返回；新增 / 编辑不动。融资状态稿里没有，待确认。 | 已推送 `ec0faef`（渲染台实测，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **提单结算信息布局**：成分单价与一程 / 二程提单号合进同一 `el-row`，一行 3 个自动换行（新增 / 编辑 / 详情共用组件）。 | 已推送 `1eb5d82`（渲染页实测，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **提单详情 AI 船运实时跟踪卡背景改白**：`AiTracking` 根节点浅蓝渐变 → `var(--zk-surface)`。 | 已推送 `f001232`（编译通过，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **提单详情预计到港 slice 报错补修**：09-22 只修在深空分支，1.8.4 仍是旧写法；套用与深空逐字相同的 `toDateText` 修复。1.8.5 同样未修（同事分支，未动）。 | 已推送 `0247669`（编译 + 函数实测，未构建） |
| **2026-09-29** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **代理订购单「溢短装(%)」组合框整组同宽**：去掉外层包裹、数值框改 `zk-combo-main`（原写死 200），整组 288 → 429 × 40，与其它框一致。 | 已推送 `2a4f159`（渲染页实测，未构建） |
| **2026-09-29** | **flowerpot-app (花盆)** | ssh / `main` | **割草机功能点落地差距与模块流程文档**：照花盆 DP_GAP_REPORT 口径，协议 V2.5 的 23 个 DP 逐条归档（已接 20 / 有条件 1 / 没接 2），缺口 13 项与待答复问题，附模块流程；登记 docs/README。 | 已推送 `4a784f6`（纯文档） |
| **2026-09-24** | **flowerpot-app (花盆)** | ssh / `main` | **割草机充电中闪电动效**：按 Figma 746:2657 挪进电量环、1.4s 呼吸循环（稿子仅图层名给参数，无 GIF / 原型数据）。 | 已推送 `d11baed`（未编译） |
| **2026-09-24** | **album-app (相册APP)** | ssh / `main` | **iOS 包隐藏微信快捷登录**（审核口径，安卓不变）：一处开关 `weChatLoginHiddenOnThisApp`，登录页微信按钮 iOS 不画，补用例。 | 已推送 `0c4220c`（未编译） |
| **2026-09-24** | **flowerpot-app (花盆)** | ssh / `main` | **按 Figma 76 节点逐页核对布局**：标题栏 56→46、返回键格宽 82，约 35 页顶部按「稿子 y−90」；按钮落点、插图尺寸、割草机设置子页/弹窗、搜索与配网页、状态页控件等按稿子；字号未改（待产品定）。 | 已推送 `1cd407a`（未编译） |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **更多设备信息改版**：花盆去 APP版本/MAC/两个 UUID，新增设备型号（涂鸦产品名）；割草机「设备参数」共用该页（固件版本、设备型号、devId、mac、硬件版本），删 SN 与旧页。割草机硬件版本无 DP 空着。 | 已推送 `52472a5`（未编译） |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **花盆首页背景与坐标对齐 Figma 156:4304**：背景按状态栏与屏宽反推位置，让光圈对准植物（375/44 时与稿子一致）；前景顶部 20→16、养护条间距 18→22。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **全局缩放撤回**（相册 App 无全局缩放且正常，改逐页按 Figma 核对）；「我的」页横线调整。 | 已推送 `24703f3` `c7b5b8a` |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机电量环放大**：FittedBox 由 scaleDown 改 contain，按剩余宽高等比撑满（宽屏上原比稿子小一圈）。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **核对离线切蓝牙整条链**：解包确认涂鸦 Auto 下发会按 isBleCommunicationNodeFirst 把蓝牙排前（依赖固件 abv bit0）；日志加 bleNodeFirst。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **被动离线主动探测**：涂鸦 requestWifiSignal 每 20 秒探一次、连续 2 次没回应按离线（约 30~50 秒，原来约 5 分钟）；割草机按钮前蓝牙检查暂停（开关保留）。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机按钮转圈对齐**（只换图标位）；核对离线监听（SDK 无 onDeviceOffline，等价 onStatusChanged）；蓝牙日志结论：设备固件未上报蓝牙能力（connectAbility=0），待固件。 | 已推送 `1624357`；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机下发通道 + 固件提醒跳转 + 首页 Figma 重排**：在线指令强制走 Wi-Fi（Internet 模式）、离线主动降级蓝牙（Auto）；立刻更新先跳设置页再弹升级框（花盆同理）；蓝牙改先扫描再连；首页按 784:3844 余量只给电量环。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机五项**：计划图夜间色块不被挡、首页撑满首屏去光晕、设备名统一字重、信号 -90、蓝牙连不上根因（SDK 静默跳过：手机蓝牙关 / 产品无蓝牙能力位）提前判并记日志，只连蓝牙也能控制。 | 已推送 `d451bad`；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机电量环下文字对齐**：状态词与百分比原为 Row 里两个 Text 各自居中（中文 / 数字字体基线不同而错开），改为同一 Text.rich 共用基线。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机蓝牙连接补参数与诊断**、检查中按钮换转圈、去掉设置页问号。蓝牙连不上疑为固件未开本地控制，待真机日志。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机固件升级提醒同花盆**：设备升级行红点，进割草机页面按升级方式弹提醒 / 强制升级框，立刻更新直接发起。 | 已推送 `e241c05`；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **固件升级准备中文案**：去掉「开始升级后会显示进度」，花盆与割草机共用同一弹框。 | 已推送 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机蓝牙图标与控制前蓝牙检查**：图标按涂鸦分通道状态亮、进页面自动连蓝牙；四颗按钮先连蓝牙再查信号（弱于 -80 拦），不满足不下发。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **修打包编译错误**（mower_firmware 缺 TuyaException 导入、可空泛型）；割草机蓝牙门禁需求用户暂缓，只记了 SDK 接口核对。 | 已推送 `14fe25a` |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机 DP18 改回协议 V2.3 位图**：0 = 正常黄条隐藏，有故障位才显示文案；撤回按编号那版。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机 DP18 按编号显示**：上报值即文案编号（0=左轮异常），没报过不显示故障；与协议位图口径冲突，待固件确认。 | 已推送；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **设备列表中文设备名不加粗**：系统中文字体无中等字重，w500 落到粗体；中文名改 w400，英文名不变。 | 已推送 `beed0cf`；未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机设置页补齐**：帮助中心一定用割草机产品 ID（原来不在 deviceIdList 时退回花盆的）；设备升级、删除设备同花盆；重新配网隐藏；计划页高度随屏幕自适应。 | 已推送 `e145aaa`；静态自检，未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机联调追改**：左三只在 DP5=paused 时禁用（待机能点自动）；DP101 逐字节解析临时窗口 + 日志；恢复默认接 V2.3 DP110；改名走涂鸦 + 后端 editUserProduct；计划无数据时首页缺省「暂无割草计划」、编辑框不再预填稿子时段。 | 已推送 `502865f` `5f0d7cf` `888c3b6`；静态自检，未编译 / 未真机 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **搜索页设备图标按产品区分**：割草机用割草机图标、花盆用花盆图标，认不出的退回蓝牙/热点图标；另核对割草机 6 条 DP 口径（全部已实现）与协议 20 个 DP（未接 111/116/119）。 | 已推送 `8eb5489`；静态自检，未编译 / 未真机 |
| **2026-09-23** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **国内销售列表新增按钮改名「新增国内销售」**，与国内采购对齐。 | 已推送 `9fbed47`；SFC 编译检查 |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **割草机联调：打开联调日志、去掉全部假数据**：日志闸默认开；删静态入口、演示模式、模拟面板、稿子上的名称/型号/SN/计划/消息；名称读设备名、型号/SN 空着；消息通知改读设备 DP 历史 + 消息中心；「恢复默认」改只提示（协议无默认计划）。 | 已推送 `376fbd6`；静态自检，未编译 / 未真机 |
| **2026-09-23** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **星轨登录页选中节点尖角改气泡尾巴**：描边从圆圈接出、同底色、不单独发光，和圆圈连成一体。 | 已推送 `b804c79`；渲染台放大 + 像素核对 + build |
| **2026-09-23** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **快捷搜索弹框深色化**：深色规则原来挂在匹配不到的容器下（弹框在 body 上），结果区浅底浅字；改到最外层并按深空玻璃卡重做，加搜索图标 / Esc 提示，去掉输入框里的直角聚焦框。 | 已推送 `5deed6d`；渲染台四态截图 + build |
| **2026-09-23** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **深空打磨 1–6 落地**：动效按「展示位炫技、业务页安静」收敛；按钮一类一效（用上 uiverse 填充给 info / plain）；删除类确认统一红色；5 个若依老页迁标准列表；标签在上表单去空白；发光降一档（单独提交可撤）。 | 已推送 `f4471e9`…`f54ab4c`（8 个提交）；渲染台实测 + build |
| **2026-09-23** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **深空打磨评估**：角光雾斑收掉（已改）；常驻动效收敛、行内 AI 钮、删除确认红按钮、5 个老页面迁移、详情页标签间距、发光量降档列为待确认。 | 已推送 `89b1e06`；渲染台截图对比；大项待确认 |
| **2026-09-23** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **国内采购列表新增按钮改名「新增国内采购」**：原「新建采购订单」与进口采购列表重名。 | 已推送 `f587611`；SFC 编译检查 |
| **2026-09-23** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **操作日志详细弹框参数不再撑出盒子**：请求 / 返回参数、异常信息改为框内换行的等宽块，JSON 缩进排版，超过 280 高框内滚动；请求地址、操作方法断长词。 | 已推送 `609c4e8`；渲染台 1920/1366 溢出测量 + 截图，未 build |\n| **2026-09-23** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **国内销售列表「卖家名称」列只对超管显示**：接上一直没用到的 `showSellerName`，列配置加 `hidden`。 | 已推送 `7ba76a7`；SFC 编译检查，未 build |
| **2026-09-23** | **flowerpot-app (花盆)** | ssh / `main` | **消息调试板接实时推送监听**：`getPushInstance()` 的 `registerPushAlarmListener`（MQTT 802，`{type, msg}`）/ `registerMQPushListener`（MQTT 52）挂代理，收到即经事件 `pushMessage` 原样打印、按 `来源/type` 计数（`probe-v10`），供产品验「电量>0」推送的类型区分。 | 已推送 `55c0dae`；静态自检，未编译 / 未真机 |
| **2026-09-23** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **国内销售 / 国内采购列表统一样式**：补 `ListPageHeader` 标题区并把新建按钮移到标题右侧（主按钮样式），显示序号列，去掉斑马纹、旧式 plain 新增按钮与订单号左固定；采购列表搜索卡补 loading、loading 复位改 finally。 | 已推送 `cd9858f`；SFC 编译检查，未 build |
| **2026-09-23** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **四项修复**：提单列表隐藏「预计到港」「更新时间」；国内销售 / 采购**保存**时校验交货日期（原来只有提交校验），顺带修采购 rules key 写错导致「所属站点」必填失效、详情页日期可编辑；搜索卡日期区间让出日历图标位置、输入平分宽度、≤1360 降 4 格（13 处页面受益）；开票详情「开票重量」单位移到输入框外。 | 已推送 `e6e98a9`；5 种宽度 + 交互实测 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **星轨登录页滚轮整页可切系统**：原来只挂在节点层（只有鼠标在圆圈上才生效），节点挪到右侧后看起来「滚不动」；改挂整页，登录框内与 Ctrl+滚轮除外。 | 已推送 `0dd398d`；8 种位置滚轮实测 + 交互脚本 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **星轨登录页去掉分隔线正中的装饰蓝条**（稿里的 48×4 蓝条，无含义）；细线与换系统扫光保留。 | 已推送 `2d2a6ad`；build + 截图 |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **星轨登录页按新稿 figma 40:50 改版**：背景按稿左移 50px；轨道改三圈同心圆（外圈有轨线 + 系统亮点 + 流星、中圈无轨挂节点、内圈细弧 + 流光），圆心藏在登录框后、系统排左半圈；登录框换 505×638 玻璃面板、输入框 / 按钮 426×60、新输入图标；交互不变。 | 已推送 `54913a1`；四种分辨率 + 长名 / 9 系统截图 + 交互脚本 + build + check-theme |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **修 dev 提单详情白屏**：详情头「预计到港」对非字符串值 `.slice` 抛错，改为统一转日期文本（字符串 / 时间戳 / 数组）。按用户口径只改 deep-space、不合到任何分支。 | 已推送 `90bd9f7`；vite 编译 + 多输入实测 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **星轨登录页换 bg002 背景**（转 WebP 277KB）；轨道改围着登录框的正圆、系统节点排在插画右侧；登录框缩到 0.74 并左移；带鱼屏边缘渐隐。 | 已推送 `c596438`；四种分辨率截图 + 交互脚本 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **星轨登录页迭代**：去掉经典开关（深色恒星轨）；背景换高清夜景地球（Unsplash License）；两条轨道改为绕地球的正圆、系统按接口全部上轨（≤7 同屏）；面板缩到 0.84；分隔线改渐隐光线；带鱼屏两侧星空 + LOGO 固定左上。读取系统逻辑不变。 | 已推送 `5b12014`；四种分辨率截图 + 交互脚本 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **深色星轨登录页**（figma 13:2）：入口页 + 开关（深色默认星轨、可切经典，浅色恒为原页）；系统沿轨道排列、按实际数量均匀分布，点选 / 滚轮 / 方向键转动切换；表单与按钮动效；原 `login.vue` 零改动。 | 已推送 `d9a61d7`；多分辨率 / 多系统数截图 + 交互脚本 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **区块边角闭合**（内容区透明随圆角）、**角光一主一淡按顺序轮换并收进卡内**（去方形光斑、不再连成带）、**必填标记改发光小红点**（对比 4 种后选定）。 | 已推送 `2b85439`；放大截图 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **左侧菜单去掉打开模块右缘的青色光点**。 | 已推送 `dee0147`；build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **左侧菜单浮层动效**（仅深色）：展开入场 + 模糊变清晰、分组错开浮现、边缘流光、菜单项推进式高亮（uiverse expanding fill 改编）、图标栏发光与光点；新分片 `_layout.scss`。 | 已推送 `c367197`；逐帧截图 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **数据看板带鱼屏适配**：实测 2560/3440/5120；看板最宽 3360 居中、异常预警每行 3~6 张随宽度、宽屏换 3840 高清背景；列表 / 编辑页无需改。 | 已推送 `dc03181`；多分辨率实测 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **深色看板蒙层减轻、面板调透**（背景可见，小格反向加深保可读）；**导语卡光效**（顶边光线、渐隐光、扫光、悬停亮边）；标题栏去英文副标题。 | 已推送 `09f12a2`；对比截图 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **合入 feature-v1.8.4**；**深色数据看板按参考图重做**：NASA 地球夜景背景（Unsplash License）、炭灰毛玻璃面板、等宽数字格、控制台标题栏 + 刷新、克制语义色、深色图表与提示框；**配色收回蓝系**（主按钮天青→靛蓝、危险正红，粉紫只留 AI 按钮 / 聚焦尾端少量）。 | 已推送 `9732a27` `acf3db3`；截图核对 + build + check-theme |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **操作列表头「操作」居中**（组件统一 headerAlign center，按钮仍左对齐）。 | 已推送 `f7e01fb`；实测 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **搜索卡按钮对齐列设置**（右内边距 36→14，同规范 5.3）、**操作列左对齐**（组件统一 align left，AI 钮贴右缘，57 页的 center 失效）、**页签选中纯色 #EDF5FF**（公共 chip + 列表卡页签）。 | 已推送 `0f29fd1`；坐标实测 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **禁用输入统一灰底**（令牌 + 全局兜底；修详情页禁用下拉选择器层级错误导致的白底，删 9 处重复底色）；**提货详情补详情头**（码头直提 / 堆场提货）；**审批任务去掉重复的「共 N 条」**。 | 已推送 `00cb27e` `7372ddd` `dc8460d`；禁用巡检前后对比 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **深空开关 / 聚焦彩边 / 卡片四角荧光 / 品牌字动效**：按参考图重做开关（灰态胶囊、亮蓝辉光、回弹）；输入框聚焦 1.5px 彩色渐变圈；卡片共享变量加四角光弧 + 模糊光斑；新组件 NavbarBrand 逐字入场 + 乱码解码（未引 GSAP，用户确认）。 | 已推送 `2a47641`；演示页 + 实页截图 + build |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **深空输入框聚焦 / 品牌字 / Sass 警告**：去掉 deep-space 全局 `:focus-visible` 轮廓在 Element 输入框里多出的矩形；顶栏品牌字加霓虹竖条、扫光渐变字、渐隐光线（仅深色）；`red/green/blue()` 换 `color.channel()` 消 color-functions 弃用警告（产物一致）。 | 已推送 `f0d9033`；聚焦逐个实测 + build + check-theme |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **深空主题继续改**：数据看板卡片改荧光深空卡、预警标签 / 提示条 / 阶段条 / 图表辉光；提单编辑页状态按钮渐变、移交仓储转圈光线、开关按参考图；全站深色巡检 183 页 + 源码扫描，修全局表格白底 / 滚动条 / 链接色及 20+ 公共组件，船舶追踪与业务弹框由两个子代理并行（新增 `deep-space-pages/` 分片）。 | 已推送 `25e72c9`；复跑巡检清零 + build + check-theme |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **代理订单「质量与结算要求」按稿调整**：区块头 / 小号新增按钮、规则卡圆角与展开态、摘要标签灰值深、操作竖线、30 高紧凑控件与固定三列、行间距 12；详情页收起文案与只读可读性。 | 已推送 `a5c8d8f`；build + 三种状态截图对比 |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **搜索卡一行 5 格等分、宽度随屏幕缩放**（更多筛选同样 5 格，≤1024 降 3 格），主行标签与输入框统一；提单搜索顺序按稿；稿里的更多筛选字段待后端确认未加。 | 已推送 `743cae7`；多宽度实测 + build 通过 |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **深色主题荧光层**：表单控件荧光白边与文字提亮（解决深色下看不清）、卡片蓝紫渐变发光边、霓虹主按钮、uiverse 次按钮填充、标题区主按钮转圈光线；只作用于深色、不含登录页。 | 已推送 `f0f6849`；check-theme + build 通过，渲染台前后截图对比 |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `1.8.4-deep-space-theme` | **切到深空主题分支并单向合并 `feature-v1.8.4`**：2 处冲突保留主题改动；顺带修掉 deep-space 远程分支遗留的冲突标记（ListTableCard AI 钮）。feature-v1.8.4 未受影响（仍 `98873de`）。 | 已推送 `4a53a4c`；build + check-theme 通过；当前检出 deep-space |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **列表搜索去掉跨字段关键词框**（后端不支持）：提单列表改回提单编号/合同号/提单号/状态/船运公司，菜单管理改回普通输入框；规范与组件说明写明不用 keyword 类型。 | 已推送 `98873de`；vite build 通过 |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **提单列表按稿 1:415 逐列还原**：列与宽度、提单号复制、提单预警、预计到港改取 `expecteArrivalDate` 并算剩余/延期天数、融资/阶段标签、创建时间；去掉勾选列与运输进度；`ListTableCard` 加 `indexWidth`。 | 已推送 `611b3ec`（变基在 kimi `60420bd` 之上）；build + 渲染台实测 |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **AI 弹框头部换顶栏机器人（静态）；列表页面级按钮挪到标题区并按稿统一样式（50 页），13 张有稿的列表页标题文案按稿；AI 抽屉改浮层（不挤压内容）+ 点外面收起。** | 已推送 `a1db57b`、`c6b35af`、`218d071`；vite build + 渲染台实测 |
| **2026-09-22** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **六项 UI 调整**：搜索卡按钮固定右侧；页签条按新稿（选中字色被压、底色透出工作区）；新组件 `ListPageHeader` 接入 66 个列表页；`ListTableCard` 操作列「更多」修复（空 popconfirm 不计数、收进更多改确认框）；菜单管理按新稿重做（前端筛树搜索、树形列、拖拽保留）；详情页底栏包裹层按钮间距。 | 已推送 `a81a0f4`…`2967864`（变基在同事 `70847c1` 之上）；每项 vite build + 浏览器渲染台复测 |
| **2026-09-21** | **flowerpot (花盆APP)** | ssh / `main` | **「我的」页三项**：去掉设备设置（连带删无用的 `selectedPlanter`）；意见反馈改读 `getBasicData` 的 `platformEmail`（原先键名猜错一直为空），「我的」页每次进来重拉基础数据；关于页标语「智能花盆」→「智能设备」，Logo 保留。 | 已推送 `76b2a7f`；本机无工具链，analyze/test/真机未跑 |
| **2026-09-21** | **album-app (相册APP)** | ssh / `main` | **依赖回退到 Flutter 3.44 基线**：删 objective_c 9.6.0 覆盖、lock 恢复为 9-18 前版本（SDK 钉版本 14 包与 3.44.6 核对一致）；基线定为 3.44.6，文档写明「本机环境带出来的改动一律不提交」，iOS 部分（最低版本 13、SwiftPM 开关、pod install、真机）待 ltt。 | 已推送 `a84ea3f`、`77a7593`；待用户安卓打包验证、ltt 做 iOS 部分 |
| **2026-09-21** | **album-app (相册APP)** | ssh / `main` | **定 Flutter 3.44.x 基线：不是必须不动依赖和环境**（纯文档）：核实 9-18 `219ad59` 的升级非必须（lock 自身只要 3.44、objective_c 强制版本是升级后果、Pod 最低 iOS ≤13、3.44 默认即开 SwiftPM、7 月 3.44 已出过 iOS 正式包），打包指南新增基线规则与回退步骤（待 ltt 执行），AGENTS/AI_CONTEXT 同步。 | 已推送 `23bf305`；待 ltt 回退、安卓机随后降回 3.44 |
| **2026-09-21** | **album-app (相册APP)** | ssh / `main` | **ltt iOS 构建配置提交为何逼升 Flutter**（纯文档）：objective_c 9.6.0 覆盖是为绕开 9.6.1 坏版本（构建钩子引用不存在的 arm64e，iOS 全部构建失败，dart-lang/native#3640，现已撤回），不是功能需求；钉 9.6.0 恰好把 meta 拉到 1.19 才要求 Flutter 3.47。iOS 最低 15 随 3.47 模板；SwiftPM 关闭为自选。写入项目 AI_CONTEXT。 | 已推送 `565edb4` |
| **2026-09-21** | **album-app (相册APP)** | ssh / `main` | **安卓打包：Flutter 3.44→3.47 后的输出核对**（纯文档）：pub 解析失败根因为 3.44.x 的 flutter_test 钉死 meta 1.18.0（逐个 tag 核实），升级后打包成功；日志里 Windows 删不掉 flutter_tools 编译缓存的堆栈是非致命（Kotlin 回退为非守护进程编译），Gradle/AGP/KGP 三条为即将停止支持的预告。写入项目 AI_CONTEXT。 | 已推送 `2b4c1b3`；未在本机构建（无 Flutter） |
| **2026-09-21** | **flowerpot-app (花盆APP)** | ssh / `main` | **割草机真机：配网能走通 + DP 按真实对接**。核查原来不支持（搜索页只认花盆 ID、列表点进花盆详情、`MowerDevice` 只写日志不下发、快照按花盆解、「我的」页设备设置会带上割草机）。改：搜索页认 `MowerDp.productId` + 后台 `deviceIdList`；`isMowerDevice` 分流（列表进 `mowerHome` 带设备 ID、上报走 `mowerReports` 跳过花盆处理、`selectedPlanter`）；仓库加 `rawDps`；`MowerDevice.bind/release` 接真机——下发经 `publishMowerDps`（离线门禁、串行、raw 发 hex），上报按原始值解，5 秒没回显回弹，失败由外壳弹提示；静态演示不变。新增 15 条用例。⚠️ 无工具链未跑、未真机；真机先看割草机 pid 是否 `mz7g3yzaufvoh4ls`、模组是否双模。 | 已推送 `45d9a23` |
| **2026-09-21** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **小乾去掉跟随鼠标，改 8 秒循环待机动画**（轻晃、跳一下、左右看、眨眼）：身体/眼睛两层只动 transform，走合成线程，静置实测主线程零重算零布局；悬停/点击台词保留。 | 已推送 `225f838`；定格截图 + 行为测试通过 |
| **2026-09-21** | **album-app (相册APP)** | ssh / `main` | **`flutter pub get` 报 version solving failed 定位**：同事 09-18 `219ad59` 在新版 Flutter 上重生成 lock（meta 1.19.0）并加 `dependency_overrides: objective_c: 9.6.0`；该版本依赖链要求 meta ^1.19.0，而 Flutter 3.44.x 的 flutter_test 钉死 meta 1.18.0（3.47.x 放宽为 ^1.18.3）。处理：本机 `flutter upgrade` 到 3.47.x 再 pub get，不放宽覆盖。要求写进 album-app `AI_CONTEXT.md` Environment status。仅文档。 | 已推送 `aeb9fc2` |
| **2026-09-21** | **album-miniapp + album-app（相册双端）** | ssh / `main` | **三项问题双端核对**：① 官方图库「连接并投屏」后预览仍未连接——**仅小程序**：后端记录不带本机 BLE 句柄、原样进预览靠后台预热，改为先 `ensureConnectedForAction` 再进预览，预览页无句柄时先等预热再当场连；② 下载超时英文提示——**仅小程序**：新增 `utils/download-error.js`，官方图库 / 结果页取原图 / 固件包 / AI 对话统一中文，结果页兜住 `xxx:fail` 原文；③ 一键清空设备已刷默认图还在转圈——**双端都有**：0x12 应答预算按张数给、期间只等这一条，改为 5 秒起 3 秒一拍回读 0x01，掩码清空即收尾并 `cancelPending` 收回应答（小程序 `utils/clear-watch.js`、App `clear_watch.dart`）。小程序全量 63 个用例绿（新增 3 个）；App 无 SDK 未编译，新增 4 条用例未跑；两端未真机。 | 已推送：小程序 `118ff7e`、App `917efa8` |
| **2026-09-21** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **顶栏上下文切换框宽度跟随选中文案**：固定 326 → 自适应（最窄 120、最宽 480，超长省略、窄屏可收窄）；规范第 8 节同步并更正 AI 入口图的旧描述。 | 已推送 `782189b`；静态顶栏实测 1920/1366 两种宽度 |
| **2026-09-21** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **小乾跟随幅度加大**：平面图光转头只会变窄，改为转头 30°/22° + 歪头 10° + 位移 5px + 眼睛 6×4，幅度收进 CSS 变量。 | 已推送 `64129cd`；11 项行为测试通过 |
| **2026-09-21** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **顶栏 AI 入口「小乾」眼睛跟随鼠标 + 悬停/点击台词**：原图眼睛抹掉改 SVG 叠加，视线随鼠标平移、头轻转、定时眨眼；rAF 合并 pointermove、只改 transform，「减少动态效果」下关闭；台词用 el-tooltip。新组件 `AiAssistantBot.vue`，可整提交回退。 | 已推送 `aa1e974`；渲染台 11 项行为测试通过，效果待用户确认 |
| **2026-09-21** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **角色新增/编辑/详情按稿重做**（node 353:387 / 353:1690 / 353:1004）：基本信息上下结构 + 左侧关联系统 + 右侧权限树表（分组行/页面行 + 操作权限、展开全部/三态全选/仅看已选/搜索）、「管理关联系统」弹窗、未关联空状态、本地草稿自动保存；详情只读。提交格式不变，menuIds 改为勾满+半选（旧算法 3 层以上部分勾选会漏顶层 id）。用真组件在 headless Chromium 渲染、与 Figma 逐像素比对，50 项交互自测通过。另按用户要求 DESIGN_SPEC 去掉「变更记录」一节，搬到 Hub 私有日志。 | 已推送 `7f54f00`、`51e1b1d`；未跑 vue-tsc/eslint、未连真实后端 |
| **2026-09-21** | **flowerpot-app (花盆APP)** | ssh / `main` | **恢复出厂先下发 DP 141，下发成功才解绑**（用户：「先下发恢复出厂 dp 再执行解除设备逻辑」）。原实现 141 发不出去时静默吞掉、照样解绑还报「已清除数据」。与用户确认：解绑用 SDK `resetFactory`（解绑并清除云端数据，非 `removeDevice`）；141 发不出去就停下不解绑，重新配网保持现状。新增 `FlowerpotState.factoryResetDevice`（strict 下发 141 → `_unbindDevice(resetFactory: true)`），其他设置页弹确认框前先过在线门禁；解绑抽成 `_unbindDevice` 共用；`PRODUCT_RULES` §4.7 等文档同步；新增 7 条用例。⚠️ 无工具链：analyze/test/编译/真机未跑，静态自检 + 配平通过；真机待验设备来得及处理完 141 再被解绑。 | 已推送 `3024265` |
| **2026-09-21** | **flowerpot-app (花盆APP)** | ssh / `main` | **搜索页与搜索结果去掉全部设备缓存**（用户：「是否存在缓存设备机制，都去掉，根据实际搜索的情况展示」）。核出五处：① `uuid → 云端产品名` 表跨轮保留 → 每轮清、上一轮晚到的查询丢掉；② 一轮里扫到过就列到结束 → 上报 ≥ 2 次、连续 10 秒没再报就移出（数拍子不读墙上时钟，扫描结束后停在那一刻）；③ Android `bleScanned` 从不清 → 每轮开扫清空；④ `deviceWifiNetworks` 跨轮 → 每轮清；⑤ Wi-Fi 热点吃系统扫描缓存旧条目 → 原生按条报 `ageMs`、只列本轮之后看见的（AP 仍屏蔽）。割草机静态入口不是缓存、没动（关 `MowerDemo.enabled` 可去掉，待用户定）。**顺带**：`state_pairing_test.dart` 自 09-11 起 13 条用例写在类体里、整份编译不过，已挪回 `main()` 并改两条过时断言。⚠️ 无工具链：analyze/test/编译/真机未跑，静态自检 + 配平通过；真机待验断电后约 10–11 秒消失、开着的不闪。 | 已推送 `4fd75a5` |
| **2026-09-19** | **album-app + album-miniapp（相册双端）** | ssh / `main` | **Wi-Fi 版分析追加 §5：上传页面能不能合并 / 单张删除**（纯文档，插回同一篇报告）。**①「我的上传」列表页 ✅ 可合并**，逐元素核对后只有「再次投屏」「删除」两处要分流；⭐ **设备图不用后端加字段**——设备列表接口 `ClientUserProductApiOut` **本来就下发 `productImg`**，但两端从没读过，6 处一律显示同一张本地 `home-device-thumb.png`（本身就是现有缺陷：不同型号长得一样），建议先抽 `DeviceThumb` 公共件再改读。**② 投屏链路前半段可合、后半段必须分叉**：⭐ 预览页 1788 行可原样合并（依赖的 screenWidth/Height、verticalRotation、rotationDegree 四个字段全部来自后端设备记录，不是 BLE 读的）；出帧/传输必须另写（Wi-Fi 版 App 不碰图像字节）；三段式进度页语义没了（`play_ack` 是发给后端的）。**③ ⚠️ 单张删除：协议里没有**——核过 V1.3.1 全部 18 条 action，与删图相关的只有 `clean_tf(ALL/LOCAL/OTHER)`，心跳里也没有设备图片列表/当前图 id。按「从播放列表移除」重定义后可由后端改 `imgList` + 重下策略实现，但不即时、TF 缓存仍在、删到正显示那张还要补 `play`。给产品三选一，**建议保留按钮改文案并先置灰**；另记 `imgIndex`（槽位号）在 Wi-Fi 版没有意义，后端别塞假值。 | `a0c5a7f`（已推送）：`docs/integration/WIFI_FRAME_FEATURE_GAP_AND_DETAIL_PAGE.md` 新增 §5（原 §5~§7 顺延为 §6~§8），待确认清单追加 23~27 条（含 `image_refresh` 说明文字与小节标题矛盾一条），落地顺序补两件不依赖 Wi-Fi 接口、现在就能做的小事。⚠️ 纯分析、无代码改动、无真机 |
| **2026-09-19** | **album-app + album-miniapp（相册双端）** | ssh / `main` | **Wi-Fi 版接入分析（二）：功能差异矩阵 + 详情页 + 搜索动线**（纯文档）。⚠️ **架构先变**：Wi-Fi 版里 **App 不跟设备说话**（协议：设备↔服务器 MQTT，手机↔设备只有配网阶段），所以 App 不需要 MQTT 客户端，但**每个动作都要后端给 REST 接口，而这套接口一个都没有**——关键路径在后端。**差异**：相同的只有电量/删全部/升级/设备ID；**换掉 5 项**（投屏：端上编码+BLE 分片 → 服务端给 URL；轮播：两字段 → 固定时间点/间隔/按天/轮播后休眠；删图：**槽位掩码 → 整类清空**，「删某一张」映射不了；**校时：协议里没有指令**；**连接/断开：不存在这个概念**）；**新增 5 项**（工作模式/定时休眠/TF 卡/内置图/国家码）；另记 FPGA 升级是第二条升级链路、心跳 `orientation` 协议自标「当前取不到预留」。**详情页建议新做一份**（不是加 if）：数据源、动作通道、现有那页 1000 行里十几条围着连接态转的坑。⚠️ **搜索合并比昨天多一层结论**：已绑定的 Wi-Fi 设备**根本不经过搜索**——设备列表本来就来自后端，而 Wi-Fi 版配好网后 BLE 不再广播，所以「同时搜到两类设备」只在**添加设备那一屏**成立，**设备列表页不用改**，改的是点进去分流到哪份详情页；给了 A/B 两案，**建议先 B 后 A**。小程序独有：**BluFi 没有小程序 SDK**（只能自己实现帧层）、单包默认 20 字节。 | `e07b92c`（已推送）：`docs/integration/WIFI_FRAME_FEATURE_GAP_AND_DETAIL_PAGE.md`，承接 09-18 那份 BluFi 可行性分析，已进 docs/README 两处索引；附 10 条新增待确认（后端 3/硬件 4/产品 3）与落地顺序。⚠️ 纯分析、无代码改动、无真机 |
| **2026-09-19** | **flowerpot-app (花盆APP)** | ssh / `main` | **屏蔽联调日志（代码不删）+ 割草机影响面核对**。门禁 `DebugLogGate.interactionLog`（生产值 false）⚠️ **两头都断**：`_logInteraction` 直接 return、浮层不挂——只藏浮层的话日志还在后台攒满 60 条、每条白发一次通知。⚠️ **连带**：割草机的 DP 下发/上报走同一个日志框，屏蔽后点按钮没有可见输出，联调割草机要翻回 true（已告知）。用例里由 `flutter_test_config` 统一开着，否则几个**断言日志内容**的用例验的东西根本不产生。**影响面逐文件核过**：路由 / 设备列表（itemCount 加一、不经过 `state.devices`，`shell_page` 空设备判断不受影响 ⇒ 无设备账号看不到那张卡）/ 搜索页（`_found` 没动、进度视图期间不渲染）/ 安卓桥接（函数不重名）/ 资源图，均无影响。⚠️ **唯一真的变了的是帮助中心产品 ID**：后台把割草机加进同一个 `deviceIdList` 后「取第一个」会让花盆 FAQ 被顶掉；**09-18 我只改了 `faqBroadcastId` getter、`loadFaqs` 还在取第一个——两处口径不一致是上一轮留下的**，本轮对齐并补 2 条用例。 | `a9e937b`（已推送）；新增 `debug_log_gate_test.dart`（生产默认关 / 关着时一条都不记）+ `help_faq_product_id_test.dart` 补 2 条；⚠️ **本机无 Flutter 工具链**，analyze/test/编译/真机全未跑；四个 Dart 静态自检 328 文件全绿 + 括号配平 + 逐调用点 grep。另建议：对外发包前把 `MowerDemo.enabled` 翻 false，两个静态入口一起消失 |
| **2026-09-18** | **flowerpot-app (花盆APP)** | ssh / `main` | **割草机页面接 DP**（大前提：没有真机，只要「点一下就把该发/该收的 DPID 写进联调日志」）。新增 `mower_dp.dart`（DP 表 + 五套枚举 + DP18 十三条故障文案 + **DP101 割草计划 88 字节**、**DP103 区域 25 字节**编解码）与 `mower_device.dart`（当前 DP 值 + **唯一下发出口**）。⚠️ **下发不经涂鸦 SDK**（devId 不存在，发了只会报错），集中一处写日志 + 本地回显；只读 DP 由**长按电量环**的模拟面板改，日志带「［模拟］」——不标出来日后会有人对着日志判错固件行为。逐条落实口径：DP2 停止/继续、停止态左三不可点、DP3 自动(=smart)/定点/回归且当前模式置灰、点前过 DP118 盖子（不合盖弹窗且不下发）、首页黄条读 DP18、停止再启动走记忆模式、计划不存库只认 DP101、编辑弹窗时长端上算 + 时段总开关 + 重叠拦截、DP109 空则按手机语言、时区用端上 25 条本地表、没 DPID 的功能统一提示。⚠️ **两份 DP 文档在 DP3 上打架**（xlsx 说明列 1=random 弃用 vs 枚举列表/V2.2 smart=1），按枚举列表取，**真机第一个验**。⚠️ 顺带修：帮助中心改为**按产品 ID 匹配 `deviceIdList`**——后台把割草机加进同一个列表后，原来「取第一个」会让花盆的 FAQ 被割草机顶掉。**当轮追加**：为回答「涂鸦消息有没有类型字段」，安卓桥接加 `deviceMessages`（反射探消息中心 + **把每条消息的所有 getter 原样 dump**，探不到就回诊断），消息页底部挂调试板（字段全打印、带 `type` 的高亮、按 `msgSrcId` 标目标产品、长按复制）；iOS 未接。 | `ae8c9ee`（已推送）；新增 `mower_dp_codec_test.dart`（DP101 组号映射/小端/<10 分钟丢弃/往返/「全部设置」摊 7 天/重叠判定 + DP103 删区与钳位 + 四套枚举）与 4 条首页门禁用例；⚠️ **本机无 Flutter 工具链**：analyze/test/编译/真机全未跑，新增用例也没运行过；跑了四个 Dart 静态自检（326 文件全绿）、括号配平、脚本比对导入与符号 |
| **2026-09-18** | **album-admin (相册后台)** | ssh / `main` | **左侧重复菜单（产品管理→商品管理 vs 商品管理→商品列表）定位**：⚠️ **前端删不掉**——菜单由后端 `getSysMenus`/`getLeftMenus` 下发、`TopNav.vue` 原样渲染无过滤，`src/` 里搜不到这些菜单名；前端只有一个商品页（`goodsList`），是**两条菜单记录指向同一页**。**根因**：顶层分组「商品管理 → 产品管理」改名那次只跑了 `--apply` 没跑 `--update`（脚本默认不改已有节点，`aliases: ['商品管理']` 就是为改名留的），于是新建了「产品管理」、旧分组留着。⚠️ **我提了相反建议并被采纳**：用户原话要删「产品管理→商品管理」，但那 4 个按钮权限（详情/新增/编辑/启禁用）是它的**子节点**，删了非管理员会丢按钮，且下次 `--apply` 还会建回来；删旧的那条则与仓库声明一致、仓库一行不用改。⚠️ 顺带挖出：`findMatchingChild` 对分组是按 `[appName,...aliases]` 在**后端返回顺序**里取第一个命中，两个分组并存时 `--update` 可能把旧的那个改名——**清理干净前别再跑 `--apply`**。 | `322e960`（已推送）：`docs/dynamic-menu-sync.md` 补「左侧出现两条指向同一页面的菜单」一节（根因 + 5 步清理 + 顺序坑）。⚠️ **删除动作没做**——后台菜单是生产数据，我没有管理员 token；由用户在「系统管理 → 菜单列表 → 设置权限」权限树上删（走 `setDelAdminAppli`），删完角色重绑权限并重新登录 |
| **2026-09-18** | **album-app (相册APP)** | ssh / `main` | **读 `docs/相框v2.0.0` 四份 PDF，出 Wi-Fi 版接入与 BluFi 配网可行性分析**（纯文档，无代码改动）。先解决读不了 PDF：本机没 poppler/pdfminer、Read 工具也读不了，**借 `/pgdata/pg/work` 下现成的 `pdfjs-dist`** 抽文字（只读借用，⚠️ 必须按 y 归行再按 x 排序，否则表格乱序），方法已沉淀到 `logs/solutions/`。**核心问题（用户追问收窄）：协议第五点那条蓝牙能不能并进现有「搜索」**——结论 **扫描/列表可以、连接之后不能**：`DeviceBle.scan()` 本来就不按 service UUID 过滤、白名单来自后端 `broadcastId`，后端把 Wi-Fi 版配成 `IJ_` 端上零改动就能列出来；但端上仍要认得出它是 Wi-Fi 版，且 `contains` 匹配 `IJ` 太短要改前缀。❌ 连上没得合（我们 FF00+自研帧 vs BluFi 服务+BluFi 帧+JSON），⚠️ **分叉点必须在连接之前**，否则现有代码会报「请确认是相框设备」这句错话。⚠️ **最大风险不在配网**：Wi-Fi 版把「图片→`.bin`」整个搬到服务端（我们现在是端上 `image_codec` 做的），四份 PDF 一字未提；其次是设备认领链路缺后端接口。另记两条：这份协议是 XT 基站/标签家族共用的（`statype`/`uptag`），相框只用一部分；文档自身 6 处字段/示例对不上，照抄会踩。 | `9ad4598`（已推送）：`docs/integration/WIFI_FRAME_BLUFI_ANALYSIS.md` 310 行 + `docs/README.md` 索引；含实现路线对比（纯 Dart 手搓 BluFi vs 桥接乐鑫原生 SDK，取决于固件要不要安全协商）、9 条风险、**12 条待硬件/服务端确认**、落地顺序建议。⚠️ 纯分析无真机；BluFi 的 UUID 与安全协商细节来自乐鑫公开文档而非这批 PDF，报告里已标为待核实 |
| **2026-09-18** | **album-miniapp + album-app（相册双端）** | ssh / `main` | **星币不足弹窗：显示当前余额 + 「去充值」**。两端起点不同——小程序那颗按钮**本来就有**（08-12 的「去购买」，直达星币管理页），本轮只改文案对齐；APP 确实只有一颗「知道了」，注释写的「APP 侧还没有购买页」是 08-12 的事实，**08-27 安卓已接 PayPal**，星币管理页就是充值页。余额带：小程序 `.confirm-balance` 跨两列通栏、APP 走 `AppDialog` 的 `content` 位，同款左标签右数字。⚠️ **iOS 不画那颗按钮**——同日早些时候刚按用户口径屏蔽了整块星币模块（`moduleHiddenOnThisApp`，路由只给兜底空页），给了按钮点过去一片空白；余额带照常显示（与那轮「胶囊余额照常显示、只是点不动」同口径）。⚠️ **怎么保证数字是新的**：小程序绑 `tokenBalanceText`，`setData` 落地弹窗自己更新；APP 的 `showDialog` builder 只构建一次，改成**先 await 余额再弹**。⚠️ **顺带修一条因为这次显示才够得上「错」的老实现**：两端余额刷新在接口失败时都会把数字抹成 `--`/null，而注释写的都是「读不到就保持当前值」——改成真的保持，仍不伪造 0（0 与「没读到」对用户是两件事）。 | 小程序 `51cb6c0` + APP `3cb3dad`（均已推送）；**小程序 `node tests/*.test.js` 59 个文件全过（真跑）**，`ai-dialogue-guard` 新增 2 条；⚠️ **APP 本机无 Flutter 工具链**，analyze/test/编译/真机全未跑（新增的 l10n 用例也没跑），借 flowerpot 的四个 Dart 静态自检跑了 166 文件全绿；⚠️ 两端版式未在真机/开发者工具看过，iOS 上「按钮确实不出现」未验。**同日追加**（小程序 `e9d238c` / APP `a4fb8da`）：产品定「**跳到套餐确认**」——两端都改成**两跳**（聊天页 → 星币管理页带标记 → 拉完套餐由它推确认页）。⚠️ 不直接跳确认页：那页要一个**具体套餐**（小程序拿不到 `id` 就「套餐已失效」退回、APP 要 `StarPackage`），列表在管理页拉；两跳还让返回栈里留着管理页可换档；拉不到套餐就停在管理页。⚠️ 标记**只兑现一次**（小程序 onShow 重拉、APP `_load` 买完回来再跑，不消费掉会把用户反复推进确认页退不出来）。⚠️ **顺带对齐默认档位**：小程序默认第二档（设计稿高亮的主推档）、APP 是第一档而注释写着「与小程序一致」——直达确认页后会变成「两端确认不同的套餐」，故 APP 改成第二档（可退回）。小程序用例增至 **60 个文件全过（真跑）**，新增 `token-auto-confirm.test.js` 4 条。⚠️ APP push 前 `pull --ff-only` 撞上分叉（远端多了 duu233 的两笔，只加 4 个 PDF，零重叠），按约定停下问，用户答「合并」后 `pull --no-rebase` 无冲突并推送 |
| **2026-09-18** | **flowerpot-app (花盆APP)** | ssh / `main` | **新设备类型「割草机」的静态页面**：按 `docs/UI/v2/割草机` 的 19 个 Figma 节点（18 张页面图 + 1 个组件）做 9 个页面——首页 / 割草计划 / 设置三个一级页由 `MowerHomePage` 外壳带底部导航，设备参数、区域设置、雨淋设置、时间同步、语言切换、消息通知六个二级页压在上面。数据全部写死在 `mower_demo.dart`，不连 SDK、不发 DP、不读后端。**入口按用户当面澄清的口径**：在**搜索设备页**的已发现设备列表**下面**单独列一行固定数据（不是新建一个页面）；⚠️ **刻意不混进 `_found`**——那份列表的语义是「这一刻真的扫到了什么」，塞假数据进去会让标题常年「发现 1 台设备」、「重新扫描」永不出现，把真配网动线的判断带偏；行上写明「静态演示数据」。**静态页不等于死页**：勾选、拖滑块、点电量环轮看四种电量态、编辑时段、长按删除、恢复默认都只改页面自己的 State，产品一次能把四张控制图 + 四张计划图走完。两条口径差已记档：编辑弹窗分钟按 **1 分一格**（稿子画 10 分，但稿子自己的图表里有 16:23，10 分选不出来）；割草机取色单独放 `MowerColors`，**不并进 `AppColors`**（两个产品的色板，连正文色都差一档 #2A2B2B vs #252525）。图标因本项目无 `flutter_svg` 一律导 PNG@3x；整机图 1.3MB 用 ffmpeg 压到 192KB。 | `ddced32`（已推送）；新增 `test/features/mower/mower_pages_test.dart` 7 条用例；⚠️ **本机无 Flutter 工具链**：pub get / analyze / flutter test / 编译 / 真机**全没跑**，用例也没运行过。跑过的：仓库自带四个 Dart 静态自检全绿（323 文件）、括号配平、`Mower*` 常量引用对表、与既有 `device_search_page_test` 断言的冲突核对。**同日追加 `75fa970`**：用户明确要求设备列表也加一条写死的静态割草机数据作为入口——只在 `ListView` 的 `itemCount` 上加一、最后一格画 `_MowerDemoListCard`，**不经过 `state.devices`**，花盆那条线（items 取值、离线门禁、下拉重拉、三种缺省页）一行没动；⚠️ 没复用 `_DeviceListCard`（它吃 `SmartPlanterDevice`，为一条静态数据造假花盆设备＝把假数据塞进真模型）；⚠️ 列表为空时不追加（那时是「暂无设备」缺省页）；⚠️ 图标那张稿子里是把横图**逆时针转 90°**摆的，已转好入库。既有用例「在线」计数 2→3，另补 2 条。 |
| **2026-09-18** | **minerals-admin (正矿)** | ssh / `1.8.4-list` | **列表操作列按稿 3:3888 改造（组件层，全站生效）**：① 插槽里的按钮最多平铺 3 个，多的收进「更多」下拉；⚠️ 个数按**用户真正看得见的**算——`v-if` 为假是注释 vnode、`v-hasPermi` 在 mounted 里摘 DOM 而 vnode 仍在，照 vnode 数会让没权限的人看到**空的「更多」**，所以摊平 Fragment、丢注释/空白后还要按 `vnode.dirs` 的**指令对象同一性**认出 hasPermi 再过一遍权限。② 最右加 24×24 圆角 7 的 AI 钮（常态 opacity .2、hover 行变 `#EDF5FF` 实心），点它走 `aiChatState.openAiChat`，与顶栏「小乾」同一个全局抽屉（不碰导航/框架模块）。③ 操作列宽兜底到规范的 202。渲染 vnode 的函数式组件 `LcNodes` ⚠️ 必须显式声明 props，否则 `nodes` 会落到按钮 DOM 上。**代理订购单**（用户报被固定列切掉）根因就是①：4 个按钮却写死 140，本轮显式给 220（有「查看概览」4 字），并把 `el-popconfirm` 的状态 `v-if` 从内层按钮挪到气泡本身（留在内层时气泡仍占一个操作位）。**另修**：Element 的横向滚动条 `absolute; bottom:2` 浮在表体上、压住最后一行下半截 —— JS 量出确有横向滚动才给滚动容器补 10px 底部留白（无脑加会让不滚动的表凭空多一条空白），`ResizeObserver` + 数据/列数变化重算。 | `3d019c3`（已推送）；用借来的 `@vue/compiler-sfc` 编过两个改动文件（script + template 均通过）；⚠️ **仓里没有 node_modules、磁盘只剩 1.3G**，vue-tsc / dev / sass 全跑不了；⚠️ **影响面大**：57 个页面写了操作列宽，80~190 的都会被抬到 202，可能让原本刚好放得下的表出现横向滚动，**需起 dev 抽查列多的页面** |
| **2026-09-18** | **album-app (相册APP)** | ssh / `main` | **投屏横向导出角改取后端 `rotationDegree`（真因）**：用户给出后台配置——**横向 90°、竖向 180°**，且**小程序没问题、只有 APP 有问题**。对比小程序 `utils/device-rotation.js`：横向角小程序取后端 `rotationDegree`（缺失才回退 270）⇒ 90，而 **APP 写死 270** ⇒ **整整差 180°**，投到设备上正好反过来；竖向两端一致（都取 `verticalRotation`=180）本来就没问题。⚠️ 这条差异 2026-08-04 起就写在 `cast_preview_page.dart` 的注释里（「App 仍写死 270°，两端尚未对齐」），后台配成 90 之前两端都是 270、看不出来。**教训**：文档里已标「两端尚未对齐」的点，出现「两端表现不一致」的反馈时应第一个去看——我前两轮一直盯竖向那条，还绕去查 EXIF 与详情接口丢字段。改法：新增 `device_rotation.dart`（1:1 对应小程序那个模块：横向缺省 270、竖向缺省 0，⚠️ 两个缺省不一样且 0 是合法角度，不能用对缺失返回 0 的 `_asInt`），`DeviceItem` 加 `rotationDegree`（可变，详情带该键才覆盖），预览页横向分支改走它；烘焙/反向预览/缓存指纹仍共用一个出口。后台没配该字段的产品回退 270、逐度不变。 | `34fae79`（已推送）；新增 `test/device_rotation_test.dart` 6 组断言；⚠️ **本机无 Flutter 工具链，用例未运行**，做了人工核对 + 括号配平 + `git diff` 逐行复核；**待真机：横向投一张应与小程序一致** |
| **2026-09-18** | **album-miniapp + album-app（相册双端）** | ssh / `main` | **圆形逻辑整体回滚**：用户「圆屏现在还用不上，把两端圆形的代码都去掉、回到没加之前，后面用上了再加再调试」。小程序反向应用 `a6cd435` 的 `preview.wxml`/`preview.wxss` 补丁（`git apply -R`，与 09-17 前**逐字节一致**）+ 删 `tests/projection-round-screen.test.js`；APP 反向应用 `be1268f` 的预览页补丁（删 `_ScreenClip`/`_kPickupShadow`，取景框回到原 `ClipRRect`，`DecoratedBox` 回单份写法）+ 手工删 `DeviceItem.shapeType`/`roundScreen`/`_deviceFromJson` 解析 + 删 `test/device_round_screen_test.dart`。核对用 `git diff be1268f^`：只剩当天的旋转排查改动，圆形一行不剩；两端 `is-round`/`roundScreen`/`shapeType` 残留 0 处（APP 只剩一句列 swagger 出参的注释，09-17 前就在）。**保留**当天与圆形无关的两件事：排查日志、`refreshDeviceDetail` 不再丢弃详情的 `verticalRotation`。⚠️ **撤它 ≠ 它是元凶**——已逐 hunk 证过它碰不到出图链路；撤的理由是用不上的代码不留在主路径上，旋转问题的落点仍是竖向导出角（后端 `verticalRotation`，缺省 0=不转），没因回滚而解决。 | 小程序 `bcaed45` + APP `7cd1f98`（均已推送）；小程序 `node tests/*.test.js` **59 个全过**（真跑）；⚠️ APP 本机无 Flutter 工具链，未编译未真机，做了反向应用补丁 + `git diff` 逐行核对 + 引用点清点 + 括号配平；两仓 09-17 文档留档并标注已回滚，`git show a6cd435`/`be1268f` 可直接取回补丁 |
| **2026-09-18** | **album-app (相册APP)** | ssh / `main` | **投屏「预览正、设备反」排查 + 修掉丢角度的那条路径**：用户报 iOS 端 370 旋转没正确应用、投到设备上反过来，怀疑 09-17 的圆形改动。**排除圆形**，三条硬证据：① `roundScreen` 全仓只有 3 个读取点、全在预览控件树里，出图链路（`_bake`/`coverCropToSize`/抖动接口/BLE）零引用；② 那次提交在预览页只有 3 个 hunk，`shapeType != 1` 时与改动前**逐字节一致**（圆角半径、三个阴影值、`_dragging` 判据全没变）；③ `ClipOval`/`ClipRRect`/`DecoratedBox` **不参与布局**，`_bake` 的放大系数输入 `g.frame` 不受影响。另查投屏链路自 2026-09-03 之后再无其它提交。**落点是竖向导出角**：预览本就不显示导出角（它是给设备屏朝向做的补偿），所以只有设备上看得出来；唯一来源是后端 `verticalRotation`，缺省 0=不转（08-04 口径），而 App 侧竖向历来不转 ⇒ 倒装屏必须靠后台给角度。本轮 ① 加排查日志（进页面打设备字段 + 两个导出角，每张出图补 `导出角=`），② **修掉一条确实丢角度的路径**：`refreshDeviceDetail` 原来只把 5 个固件字段搬回列表设备，`verticalRotation`/`shapeType` 是 `final`、详情带回来也只能丢；改成可变并**只在详情真带了该键时**才覆盖（新增 `_hasAnyKey`——0 是合法角度，与「没给」必须分清）。⚠️ 该条只在进过设备详情页后生效。 | `9eb9455`（已推送）；⚠️ **本机无 Flutter 工具链**，未编译未真机；待确认：后台 370 的竖向旋转度数、列表接口到底下不下发该字段；⚠️ 另记既有差异：编辑过的图走 `dart:ui`（应用 EXIF 方向）、未编辑的图走 `package:image`（EXIF 不一定烤进像素），判别办法是「先拖一下再投」 |
| **2026-09-18** | **flowerpot-app (花盆APP)** | ssh / `main` | **水位校准改成「卡片出现就下发」**：产品口径「0–3 下发、取消下发 5、4 不管，**第一步就要下发 0**」。**枚举值一个没变，改的是时机**——旧的是「用户确认完这一步再报告」（设备在用户倒水的整个过程里都还没进这一阶段），新的是「设备先就位再让用户动手」，卡片上那句话本来就是「设备处在 stepN 时用户该做的事」。于是整条链往前挪一格：**打开弹窗即 step0**，卡片①②③ 的「下一步」发 step1/2/3，卡片④「校准完成」出现时 step3 已发完、它的「完成」只关闭不下发；半途「取消」仍发 step5，step4 任何路径不发。⚠️ **连带改掉一条（用户没单独交代）**：卡片④的「关闭」不再发 step5——旧代码发它有道理（那时 step3 只有点「完成」才发，从「关闭」走等于没走完），新口径下卡片④能出现就说明 0–3 全发完，再补 step5 等于**让固件作废刚校准好的结果**；产品若要「没点完成就算没完成」，去掉 `if (!_onSummaryStep)` 即可。失败路径：开场 step0 被拒则停在卡片①并用 `_stepDelivered` 记住，用户点「下一步」时先补发 0 再发 1（一次点击补齐两条）；中途被拒只重发失败那条。 | `91b9638`（已推送）；弹窗用例重写 6 条（打开即发 0、四卡 0/1/2/3、半途取消 5、卡片④关闭不发 5、`[0,0,1]` 补发、`[0,1,1]` 重试），另两个既有测试不受影响；文档四处同步（SDK_SETUP 的 DP 表与产品口径、PRD_IMPLEMENTATION、UI 实现说明）；⚠️ **本机无 Flutter 工具链**，analyze/test 未跑；⚠️ **DP 140 每个 step 采样哪一阶段平台导出件从没写过**（只有「步骤 / step5 是取消」），时机需真机确认 |
| **2026-09-18** | **flowerpot-app (花盆APP)** | ssh / `main` | **对齐设备端 1.0.13**：逐条核 9 条，6 条本来就满足、2 条改、1 条待产品。① **上传图宽高必须取偶**——设备出 RGB565，宽为奇数时解码直接失败、屏上显示失败页而手机端无任何提示（更新说明给的 179×240、135×240 两个反例都「除奇数宽外全合格」，⇒ 凡非 4:3 的图都可能踩）。改在 `UploadImage.targetSize` 一处向下取偶、下限 2（往上会顶破 320×240 硬框）。⚠️ 顺带挖出原本就在的浮点坑：原算法「算一个 scale 再两边各乘」，**1920×1080** 走 `320/1920=0.1666…` ⇒ `319.99999999999994` floor 成 **319×179 两边都奇数**——最常见的手机横拍反而必踩；改成整数乘除（`1080×320÷1920=180.0`）。② **月历史帧 4→5 字节头且分段**：新格式 `[年 月 日 段号 总段数]+点`，**无点数字节**、点数由帧长推，一期 ≤180 天分两段各 90 点。旧口径把**段号当点数** ⇒ 段 0 解出 **0 个点、月视图整条空白**，段 1 只剩 1 点，**错得不报错**。已按新格式解并经 `monthSegment` 暴露段号/总段数；⚠️ **两段还没拼**（同一个 DP，涂鸦只留最后一个值，要跨推送留帧＝状态层改动），现状从「空白」变成「最近那段完整可看」。③ ⚠️ **待产品**：周帧＝最近 4 周日均、月帧＝最近半年日均，而 UI 仍标「周一…周日」7 刻度 / 「1日…26日」+「YYYY年M月」——**数据 28/180 点、标签 7 个/一个月，画得出但意思错**；连带上一轮「周月不给翻页」结论仍成立但文案要改。 | `e8b21e4`（已推送）；月帧用例按新格式重写（原周帧断言一条没删，另补满环 28 天）+ 新增 `upload_image_even_size_test`（复现两个失败案例 + 16:9 防浮点回归）；⚠️ **本机无 Flutter 工具链**，analyze/test 未跑，只做人工核对 + 括号配平 + Python 逐个核期望值；**待真机确认月视图有数据、非 4:3 图能显示** |
| **2026-09-16** | **album-app (相册APP)** | ssh / `main` | **启动页 slogan 改「呈现美好」并接入多语言**：原为硬编码中文，现走 `AppL10n.splashSlogan` —— 简中「呈现美好」/ 英文 `Present Beauty` / 日文「美しさを映す」；繁中不写死，`_pick` 缺省走 `toTraditionalChinese`（字表 `0x73B0: 0x73FE` 现→現，余三字繁简同形）⇒「呈現美好」。闪屏在 `MaterialApp.builder` 的 `AppLocalizationsScope` 内，切语种会重译。已确认原生冷启动图只有背景+LOGO、不含文案，无需同步。 | `14d50e4`（代码）+ `73e169b`（变更记录），均已推送；⚠️ 本机无 Flutter SDK，未编译未真机；⚠️ 注册页副标题仍含旧 slogan，按需求未动 |
| **2026-09-16** | **minerals-admin (正矿)** | ssh / **`1.8.4-list`**（新建，基于 feature-v1.8.4） | **列表页全量迁移**：65 个用 TableSearch 的业务列表页中 **62 个**改用 ListSearchCard + ListTableCard，自定义渲染原样搬进 `#col-<prop>` 插槽保功能。写了 `scripts/migrate-list-page.mjs` 做结构搬运（手工改 62 遍无法保证一致性）。踩坑已修：非贪婪正则框块会改坏页面（改 matchTag 精确配对 + 先摘壳后插卡）、`v-show="total > 0"` 的 `>` 截断分页正则、el-table 其余属性（树形 row-key/tree-props 等）必须透传、页面已有 `columns` 变量要改名、无分页页面不能传 total、原页面 `align="chargeType"` 的既有 bug 加白名单丢弃。组件为兼容存量 `ref([...])` 推断放宽了 options/type/opts/data 的类型。 | `097fda6`（已 push -u 到 origin/1.8.4-list）；分 5 批 vue-tsc：组件与 62 页 **0 错误**，余下报错均在未改动的基线文件；63 个文件 scoped 样式 sass 全过；⚠️ 未起 dev 逐页看；⚠️ 3 个未迁（2 个页内多表 + 1 个无表）；⚠️ 卡片 title 统一留空待逐页补 |
| **2026-09-16** | **album-app (相册APP)** | ssh / `main` | **日文六宫格标题二修**（一修 `5d8f472` 没修好，产品反馈「还是没展示完整」）：**根因是量的样式不对**——`Text` 渲染用 `DefaultTextStyle.of(context).style.merge(style)`，而 `TextPainter` 只喂了自己那份，漏掉主题的 **`letterSpacing: 0.25`**（⚠️ 日文走 `dense` 几何但其 `letterSpacing` 为 null，`merge` 只覆盖非空字段所以 0.25 保留）与 `fontFamily: Roboto`；8 个全角字 **+2.0 像素**没量进去，390dp 上初版量 88/实际 90、一修退档后量 86/**实际 88 正好顶死**。⚠️ **更根本：`letterSpacing` 是加法项、不随字号缩放**，「宽度与字号成正比」从根上不成立——凡按字号反推宽度的算式都要先问样式里有没有加法项。**改动**：① 新增 `_entryTitleStyle`（解析后样式）供估算与复测统一使用；② 复测改成**在候选字号上实测**，新增 `_entryTitleSafetyMargin = 1` 不允许「正好等于」；③ 产品原则「就是不要出现 …」落成**结构保证**：内边距 10 → 6（两件横向居中后内边距只剩给标题封顶宽度一个作用，🔶 与小程序 20rpx 有意偏离）+ 标题改**`FittedBox(scaleDown)` 且不设 `overflow`**，没配省略号就画不出 `…`，算准时不起作用、算多了只缩几个百分点。 | `06e1149`（已推送）；日文字号 390dp **11.430**（实宽 94/可用 96）、480dp 吃满基准 15，**比现在装的那版还大且有余量**；中文/英文字号不变。⚠️ **本机与内网 nas 均无 Flutter SDK**，编译/真机未跑；五项静态自检已过；**待切日文确认**，⚠️ 即使字号仍算不准也只会表现为标题略小、不会再有 `…` |
| **2026-09-16** | **album-app (相册APP)** | ssh / `main` | **日文六宫格第三张卡被截成省略号**：六张卡共用一个字号、由「六条里最长的那条」反推，日文 `マイアップロード` 是 **8 个全角字**（其余五条 ≈3.1~6），于是字号 = `可用宽 ÷ 8`、文字宽**等于**可用宽——360/375/390/412/480dp 上**余量一律为 0**，其余五条都有 ≥2 个字富余，所以偏偏只有它被截。**根因是余量为 0，不是宽度算错**：「按比例缩」不保证严丝合缝，估算用 `TextPainter..layout()` 量固有宽，渲染走「`maxLines` + 省略号 + 约束宽」，边界上差半个逻辑像素就截断；系统字体缩放非线性时（Android 14+）比例关系直接不成立（`textScaler` 估算时乘在基准字号、渲染时乘在结果字号）。**改法**：比例估算保留，后接**按 widget 真实条件复测**——新增 `_entryTitleOverflows`，`TextPainter` 摆成和卡里 `Text` 逐项相同（`maxLines: 1` + 同一个省略号 + `layout(maxWidth:)`），问 `didExceedMaxLines`，截就退 0.25 号（8 个全角字 = 让开 2 逻辑像素）。日文退一步即通过：390dp 上 11.0 → **10.75**、余量 2.00。⚠️ 退档下限取**相对值**（估算 × 0.9）而非写死字号，否则窄屏（320dp 日文约 8）一步都退不了。中文/英文本来就有富余，复测一次通过、字号不变；日文文案未改短。🔶 小程序无此问题（`HOME_ENTRIES` 的 `name` 写死中文）。 | `5d8f472`（已推送）；⚠️ **本机与内网 nas 均无 Flutter SDK**，analyze/test/编译/真机**全部未执行**；四项静态自检（反向引用、删除清单——本轮纯新增、新符号两头对齐、括号配对）；**待切日文真机/模拟器确认** |
| **2026-09-16** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **团队仓清掉私人侧信息**：两个组件 README 的「视觉来源」曾写「对照 Hub 私人目录 docs/…8.21版.html」，连同组件/令牌/页面注释里的 `moduleBase64`、`iframe`、`.bol52*`、稿文件名等分析痕迹一并清除，改为「产品提供的提单管理静态设计稿」+ 稿内类名。已推送的提交信息经扫描无私人字样，未改历史。规则 + 自查命令写进项目 AGENTS.md。 | `29fef24`（已推送）；分工：分析过程只进 Hub iterations，团队仓只留「做了什么 + 怎么用」 |
| **2026-09-16** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **提单列表列字段按稿重排**：提单编号(可复制)/业务关联单号(代理+采购+合同号三行)/提单号/当前阶段(徽标+海运状态小字)/运输进度(status→五步映射)/融资状态/异常提示/预计到港/更新时间/操作。组件补 `multiProps`(多字段合并成多行)与 `stepIndex`(自定义进度下标)。⚠️ `anomaly` 后端暂无显示 `—`；`arrivalDate`/`updateTime` 按详情页同名字段推断，列表接口是否返回待真机核对。每列 prop 必须唯一（进度列独立 prop，否则撞 key 与列设置）。 | `d2ab98a`（已推送）；vue-tsc 0 错；⚠️ 未起 dev；搜索区未动（稿里的融资/运输阶段筛选需后端确认参数支持） |
| **2026-09-16** | **album-app (相册APP)** | ssh / `main` | **六宫格图标缩小 + 图标与文字横向居中**：同日宫格改版的第二轮，产品复看后要「把图标缩小、图标和文字居中」。`_HomeEntryCard` 三处——`_iconSize` **48 → 45**（对齐小程序 `.entry-icon` 96 → **90rpx**，折算沿用卡里其余尺寸的 **rpx 折半** 口径：同卡 `border-radius: 28rpx` → 14、`margin-bottom: 20rpx` → 10）、`CrossAxisAlignment.start` → **center**、标题补 `textAlign: TextAlign.center`。390dp 屏纵向只是上下留白 19.7 → 21.2（缩掉的 3 由整组垂直居中自动摊回，**卡高与 206/220 比例没动**），横向才是观感大头：图标左边距 0 → 21.5、标题 0 → 14，图标与标题**各自按自身宽度居中**。⚠️ **居中不牵动标题字号**——`CrossAxisAlignment` 非 stretch 的两个值给孩子的都是松约束 `0 ~ 内容宽`，`_entryTitleFontSize` 的输入 `available = 卡宽 − titleHorizontalReserve` 一个数不变，省略号阈值没移；`textAlign` 平时不产生位移（标题框按内容宽收缩），只在标题被截断顶满卡宽那一刻保证仍居中。🔶 **小程序侧产品自己改**，⚠️ 本轮开工时那次改动**还没推到远端**（`photo-album` 的 `home.wxss` 仍停在 `804b82e` 的 96rpx、无 `align-items`），90 这个数来自用户口述的「好像是 96 改到 90」，**待推上来核对**。 | `7fbf5b0`（已推送）；⚠️ **本机与内网 nas 均无 Flutter SDK**，analyze/test/编译/真机**全部未执行**；做了四项静态自检（反向引用、`git diff` 删除清单、构造函数参数与 6 个调用点比对、括号配对）；**待用户在夜神模拟器上跑一次 debug 确认**，以及小程序推上来后核对实际 rpx 值 |
| **2026-09-16** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **右固定列透明二修**：上一轮只给 tr 上色不够——Element 对**左**固定列有一条无条件的 `background-color:var(--el-table-header-bg-color)`（掩盖了问题），而**右**固定列 body td 只剩 `background:inherit`，`fixed:'right'` 的列横向滚动时必然透明。改为对固定列 th/td 逐态钉死实色（表头/常态/hover/选中）并压淡分界阴影；README 里上一版的错误结论一并改正。 | `5be7b59`（已推送）；vue-tsc 0 错、sass 编译并核对产物；⚠️ 未起 dev，请横向拖到底复看右固定列 |
| **2026-09-16** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **列表三项修复**：① 固定列透明——Element 固定列是 `sticky`+`background:inherit`，上一版把偶数行设 transparent 导致透底，改为 tr 三态实色；② 列头不可拖宽——EP 需 `border=true` 才挂手柄，新增 `resizable` 开 border 再用 CSS 去竖线（`&.el-table--border` 不能写成 `:deep(&…)`，`&` 在 :deep 里不解析）；③ 主题色仍是若依 `#409EFF`——tokens 新增 `@mixin el-theme` 把 `--el-color-primary` 等顶成稿的 `#0c6fe4`，teleport 出去的下拉/弹窗另挂 `lc-popper` 与非 scoped 的 `.lc-column-dialog`（后者的 scoped 样式此前一直没生效）。 | `0dd0940`（已推送）；vue-tsc 本轮 0 错、5 个样式块 sass 通过并核对编译产物；⚠️ 完整 type-check 未跑、未起 dev 看效果 |
| **2026-09-16** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **列表卡二次重做 + 列设置**：上一版对照错了版本——静态页最后把提单模块换成 iframe，内容是末尾 `moduleBase64` 解码出的独立 HTML，前半段 `.bol52*` 全被绕过。按解码后的 `.panel.filters` / `.panel.table-panel` 重做：关键词搜索改为宽输入框 + 放大镜，面板/控件/徽标尺寸全部回正；补齐「已选条件」标签、「更多筛选」、**列设置弹窗（localStorage 持久化）**、批量操作条、复制按钮、步骤条等交互。未引 vxe-table（理由记在 development.md §7）。横向滚动收进表格内部（面板 + 页面双 `min-width:0`，页面去掉 `.app-container`）。 | `5468732`（已推送）；范围限定 vue-tsc 本轮 11 文件 0 错、SCSS 编译通过；⚠️ 完整 type-check 未跑、**未起 dev 看效果** |
| **2026-09-16** | **minerals-admin (正矿)** | ssh / `feature-v1.8.4` | **列表页新版搜索卡 + 列表卡组件**：按 8.21 版静态稿的搜索卡与提单业务列表卡（多版补丁叠加，取最后生效的 `bol52*` 版本）封装 `ListSearchCard`（options 沿用 `TableSearch`，opts 收 ref、重置回初始值、区间 searchProps 月末修正）与 `ListTableCard`（配置列 + `col-<prop>` 插槽 + 原生列混用 + 内置 status/dict/date/link/actions + 内置分页 + `$attrs` 透传），共用令牌 `list-card-tokens.scss`，各带 README 与 example；提单列表页先行接入，其余 65 个列表页未动。分支准备：1.8.3 ff 7 提交 → 新建 1.8.4（与远端同提交）。 | `a361f37`（显式 push 到 `origin feature-v1.8.4`）；范围限定 vue-tsc 本轮文件 0 错（基线另有 3 处既有错误未动）、SCSS 单独编译通过；⚠️ 完整 type-check 未跑（内存预算）、**未起 dev 看效果** |
| **2026-09-16** | **album-miniapp (相册小程序)** | ssh / `main` | **搜索设备列表 4.5 张 + 首页宫格去副标题与箭头**：① `.bind-content` 改竖向 flex，底部 `padding-bottom` 替绝对定位的「立即绑定」占位（按钮不动），`.device-list` 改 `max-height: 844rpx`（4 张整 + 半张）+ `flex-shrink:1` + `min-height:0`，雷达 `flex-shrink:40` 且新增 `.radar-wrap--found`（已搜到时 500 → 340rpx，下限 180）——「先压雷达、压到底才轮到列表」。实得 iPhone 13/大屏安卓 4.3~4.8 张，SE 3.7 张。作废了 2026-08-27 那条 960rpx 经验值。② 六宫格删副标题与箭头，`.entry-icon` 66 → 96rpx、卡内边距左右对称回 20rpx、标题 28rpx 不动、卡高 220rpx 不变；`HOME_ENTRIES` 删 `desc`/`arrow`，六张箭头素材留仓进 parked 白名单。 | `804b82e`（已推送）；Node 用例全过（`bind-device-list-layout` 整篇重写、`home-entries` 增补），⚠️ `token-page-layout` 为**既有破损**（stash 复跑确认，与本轮无关）；⚠️ **真机未验** |
| **2026-09-16** | **album-app (相册APP)** | ssh / `main` | **同一轮需求的 App 侧**：① `bind_device_found.dart` 把雷达与列表放进同一个 `LayoutBuilder`——列表先拿够 `417 = 82×4 + 12×4 + 41`，雷达拿剩下的并夹在 150~280，矮屏才反过来压列表；统计行固定 44（修掉「搜索一停整页往上跳」）。实得 iPhone 13 ≈4.45 张、大屏安卓 4.5 张、SE 降级 2.4 张。② `_HomeEntryCard` 删 `subtitle`/`subtitleFontSize`/`arrowAsset`，图标 33 → 48、间距 6 → 10、内边距左右各 10，**标题字号基准一个数没动**，卡片比例与卡高不变；连带删掉只服务副标题的自适应字号逻辑 **≈190 行**（09-01~09-02 四五轮需求叠出来的）与 `_HomeTextStyles.entrySubtitle`；六张箭头素材进 parked 白名单。 | `1a78117` + **`3d39f91`（修 release 编译失败）** + `644e884`（订正提交号），均已推送；⚠️ **打包当场失败过一次**：改 `home_text_styles.dart` 时整段替换，把与 `entrySubtitle` 挨在一起、共用同一段注释的 **`entryTitle` 一起删了**，三处 `Member not found`；补回后字号未动。根因是自检只做了「要删的符号还有没有人引用」一个方向，漏了「还有人引用的符号是不是都还在」——此后补了反向引用检查、删除清单查活引用、构造函数参数与调用点比对三条。⚠️ **本机与内网 nas 均无 Flutter SDK**，analyze/test/编译/真机仍未执行，请在打包机复跑 release |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **toast 去掉来源前缀**：`接口-` / `涂鸦-` / `APP-` 不再进用户可见文案，`_tagged` 改名 `_diagnostic` 只服务诊断行（`sessionDiagnostics`、后端会话失效原因）；来源信息仍在 `ActionResult.code` 里，页面要展示自己拼。 | `c7f765d`（已推送；本机无 Flutter SDK，analyze/test 未执行，真机未验） |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **配网切到涂鸦「热点配网新流程」**：官方文档明确「SDK 会自动去连接 AP 热点」，故 App 不再用 `WifiNetworkSpecifier`，系统入网授权框消失。桥接新增 `apQueryDeviceWifi`/`apStartPairing`/`apStopPairing`，「切换 Wi-Fi」改列**设备自己扫到的**网络；手动连热点引导整套删除。相关接口经解 AAR 核实 7.5.1 已具备，无需升级 SDK。 | `f105bd0`（查证）+ `223bdae`（实现），均已推送；⚠️ 本机无 Flutter/Android SDK，analyze/test/编译均未执行，**真机未验**；⚠️ 硬前提：设备固件 TuyaOS ≥ 3.6.1，且反射签名无编译期保护 |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **「配网为什么要授权」续查（仅文档+工具）**：测试证据逐条排除了「必然弹框」与「官方 App 送用户去系统设置」两个推断；定位到唯一能解释的机制——**Android 的 Wi-Fi 限制按应用 `targetSdkVersion` 生效**，`targetSdk ≤ 28` 仍可用 `addNetwork/enableNetwork` 静默连网，我们跟 Flutter 走的现代 targetSdk 只能用 `WifiNetworkSpecifier` 故必然弹框。新增 `tool/apk_target_sdk.py` 离线读任意 APK 的 targetSdk 与 Wi-Fi 权限。 | `c3b0b29`/`935d595`/`df9c561`（已推送，**无业务代码改动**）；⚠️ targetSdk 这条仍是推断，待一条 adb 命令确认 |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **配网模式查证（仅文档）**：设备开发确认设备只支持涂鸦标准 AP 热点配网、不支持 EZ/SmartConfig，桥接里的 EZ 分支确认为死代码；由此推出「AP 必须连热点 ⇒ Android 10 起只能走 `WifiNetworkSpecifier` ⇒ App 发起连接时必然弹一次系统授权框」，唯一无框情形是手机已连在该热点上。热点名白名单对 `smartlife_xxx`/`tuya_mdev_xxx` 均命中。附给测试的五条排查清单。 | `136176a`（已推送，**无代码改动**）；⚠️ 「系统记住授权」那条未经真机验证 |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **配网只剩「输密码」一步**：搜索页扫到设备后照常画出列表、停 600ms 让用户看清，随后自动带着它跳「连接 Wi-Fi」（只自动一次，返回可手动改点；多台取信号最强）；连接 Wi-Fi 页顶部写明「✓ 已选择设备 xxx」，并在进页面时后台跑 `prepareForPairing`（确认家庭 + 取令牌），用户输密码那几秒正好跑完云端往返，点按钮直接复用令牌。 | `2ff0dd9` + `e2a479e`（均已推送；本机无 Flutter/Android SDK，analyze、test 与编译均未执行，真机未验） |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **键盘避让改回框架默认 + 系统入网框说明**：上一版「关掉 resize + 底部加 viewInsets padding」在 Scaffold body 里错两次（视口不缩所以 `ensureVisible` 不滚；开着 resize 时 body 里 `viewInsets.bottom` 恒为 0），四页全部改回默认行为；配网三步里 App 已无任何自有弹框，Android 的「要连接至设备吗?」是系统入网授权框、`WifiNetworkSpecifier` 必弹且无 API 可抑制，本次补上「已连在目标热点上就跳过 `requestNetwork`」少弹一次。 | `60dd74b`（已推送；本机无 Flutter/Android SDK，analyze、test 与编译均未执行，**真机未验，键盘那条需逐页走一遍**） |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **连接Wi-Fi 页精简 + 扫描配额 front-load**：删掉底部「系统会弹框询问是否连接…」那张解释卡（手动路径那张保留，它是必须照做的一步），间距整体收紧让内容进首屏；主动扫描时间表由均匀 `0/30/60/90s` 改成 **`0/6/46/86s`**——Android「前台 2 分钟 4 次 `startScan`」是滑动窗口约束而非均匀间隔，front-load 后第二次真扫从 30 秒提前到 6 秒且仍合规。 | `9a00ac0`（已推送；本机无 Flutter/Android SDK，analyze、test 与编译均未执行，真机未验）；💡 后续可上 Android 13 的 `registerScanResultsCallback` 把 2 秒轮询降到接近 0 |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **搜索提速 + Wi-Fi 名带出规则**：受 Android 配额限制的只有 `startScan`，读 `scanResults` 不受限——`scanWifi` 加 `refresh` 参数，搜索页改成「30 秒一次真扫 + 2 秒一次读缓存」两条线并行（改前两次真扫之间那 30 秒完全瞎着，就是「搜了一分钟」的成因）；「连接 Wi-Fi」页填 SSID 改走只读缓存（名字来自 `connectionInfo`，根本不用扫描），并收敛为「连着就带出来、没连就留空」；「发现 N 台设备」字号 28/24→20/18。 | `ae1de0a`（已推送；本机无 Flutter/Android SDK，analyze、test 与 Kotlin 编译均未执行，真机未验） |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **搜索页「重新扫描」只在搜索为空时显示**：Android 改为「搜完一轮且一台都没有」才画（搜索中点它只是白烧系统配额，已搜到时用户要点的是那台设备）；iOS 的「下一步」全程都在（唯一入口）。`_SearchActions` 收敛成一颗按钮。 | `504e205`（已推送；本机无 Flutter SDK，analyze/test 未执行） |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **登录页只留 toast + toast 宽度修折行**：登录页去掉输入框下面那行常驻校验提示（校验本身没松，发送前照常挡下不合法号码）；toast `maxWidth` 由写死 300 改成 `(屏宽-32).clamp(260,380)`、内边距 18→16、图标间距 9→8——原来留给文字只有 236 而「请先阅读并同意用户协议与隐私政策」要 224，只差 12px 必折。 | `d875cff`（已推送；本机无 Flutter SDK，analyze/test 未执行，真机未验）；⚠️ 注册页与找回密码页仍保留行内提示，是否一起去掉待产品 |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **iOS 配网入口补回**：iOS 无公开 API 可枚举附近 Wi-Fi（平台限制），但 `NEHotspotConfiguration(ssidPrefix:)` 按前缀就能连热点，故 iOS 搜索页给无条件「下一步」（不带热点名）。同时修回上一版的回归——Dart 侧曾拒绝「没有确切 SSID」，而 iOS target 永远为 null，等于砍掉 iOS 唯一通路；改为把「拒绝通配」下放 Android 原生（`hotspot_ssid_required`，删 `setSsidPattern`），Android 因此永不触发系统「查找设备」框。 | `c437953`（已推送）；⚠️ **iOS 这条路一次没验过**（无 Mac/Xcode/设备），HotspotConfiguration entitlement 待在 Xcode 侧确认 |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **设备开机即可配网，端上文案整体改口**：产品明确「设备只要开机就一定处于可配网状态，不需要多余操作去确认」，搜索页「未发现配网中的设备」→「未发现设备」、不再让用户「长按进入配网状态」；失败页与帮助中心同源文案一并改写；代码注释里的同一前提也改掉。 | `e65a76a`（已推送；本机无 Flutter SDK，analyze/test 未执行）；⚠️ iOS 入口缺口仍在——iOS 列不出设备且已无「继续」按钮，待产品定是否补一个无条件的「下一步」 |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **配网动线七项**：四页键盘避让（`resizeToAvoidBottomInset:false` + 底部让出 viewInsets）；配网期弹框收敛（`PairingStage.hint` 只跟当前步、删遮罩与 toast、**连热点只用确切 SSID** 以避开系统「查找设备／没有找到任何设备」框）；第三步「连接云端」无实际业务、给 1–2 秒随机停留后按成功处理；失败页绝对定位改纵向流（修小提示重叠 + 多余滚动条）；搜索页改内联列表不再跳页并删除 `device_selection_page` 与路由；去掉「设备已在配网状态，继续」；启动页先只留背景图。另把 09-09 的 `home_unresolved` 门禁降级为诊断（疑似「配网又不行了」成因）。 | `b951d61`（已推送；本机无 Flutter/Android SDK，analyze、test 与 Kotlin 编译均未执行，真机未验）；⚠️ **iOS 不枚举附近网络，删掉「继续」后 iOS 走不到配网**，待产品补入口 |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **搜索不到设备：每 2 秒重扫烧光了系统 Wi-Fi 扫描配额**。Android 9 起前台每 2 分钟只许 4 次 `startScan`，超了返回旧缓存；09-08 改的「45 秒窗口每 2 秒重扫」在头 20 秒烧光配额，之后整窗口读的都是**用户上电之前**的快照——「先进搜索页再上电」必然搜不到。改为「2 次快扫(3s) + 30s 节奏 / 窗口 45s→3min / 两条出路全程可见」，桥接补 `throttled` 与 `ageMs`，被限流时明说、一次没真扫成时给「无法确认附近设备」而非谎报「未发现设备」。 | `bef2ca0`（已推送；本机无 Flutter/Android SDK，analyze、test 与 Kotlin 编译均未执行，真机未验）；⚠️ 相邻风险：09-08 同时删了「手动选择设备」，热点白名单外的量产件将不可见 |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **手机号格式校验补上反馈**：09-09 那轮只把「获取验证码」置灰，按钮点不动也不说话。新增共用 `AuthFieldError`（输入框下方提示行），三页账号框接 `FocusNode`，失焦一次或点过按钮后才报错；按钮改回可点、在发送前挡下并同时给 toast 与常驻提示（短信仍不会发出）；登录/注册/重置提交也补账号格式校验。 | `1bacd9e`（已推送；本机无 Flutter SDK，analyze/test 未执行，真机未验） |
| **2026-09-10** | **album-miniapp（相册小程序）+ album-app（相册APP）** | ssh / `main` | **用户协议第九章违规阶梯按 AI 服务协议对齐**：法务原文那张表仍是「第 1/2/3 次各封 24 小时」且自称与 AI 协议一致，AI 协议本轮已改口，产品裁定用户协议跟 AI 协议。前三行合成「第 1-3 次｜AI 功能提示违禁」，后两行与原文逐字相同、表头不动。替换写在转换脚本里并先断言换掉的确实是原来那五行；两端用例把用户协议阶梯表与 AI 协议页钉在一起，单独改一边会红。 | `5b43680`（小程序，已推送，57/58 用例通过）/ `e537c44`（App，已推送，本机无 Flutter SDK、analyze/test 未跑）；⚠️ 端上第九章与法务 docx 从此有一处有意差异，建议把新阶梯回给法务 |
| **2026-09-10** | **album-miniapp（相册小程序）+ album-app（相册APP）** | ssh / `main` | **协议排版按产品答复统一**：生效日期由占位符填为 2026-09-10；隐私政策版本号 `VI.0` → `V1.0`；英文 16 处断词收齐（句号后补空格 6、标点前删空格 10），简中 9 处同类问题一并规范（半角标点→全角、`AppleAppStore` 补空格、句末重复句号）；英文隐私政策第 13 节公司名统一为 `BoltStar (Shenzhen)…`；AI 服务协议开场白的公司名去掉模板方括号（两端三语）。每条修正写进转换脚本并断言命中次数，措辞一字未改。 | `6c488ad`（小程序，已推送，57/58 用例通过）/ `c3907ae`（App，已推送，本机无 Flutter SDK、analyze/test 未跑）；⚠️ 用户协议第九章阶梯与新 AI 协议的矛盾仍待法务出新版 |
| **2026-09-10** | **album-miniapp（相册小程序）+ album-app（相册APP）** | ssh / `main` | **两端换法务 20260909 协议全文 + AI 协议违规阶梯改口径**：小程序取简中、App 取英文。用户协议由 2026-5-13 的三节旧短文换成 15 章全文（小程序改为数据驱动渲染，App 由 `l10n.pick` 三语改成编译期常量并固定英文），隐私政策换同批新版；AI 服务协议违规表改为「第 1-3 次只提示违禁、第 4 次起封 24 小时」（App 中英日三份都改）。四份 docx 用一次性脚本逐块转换并校验拼回原文一致，TOC 未转换（两端无锚点）。 | `d3eb1e8`（小程序，已推送，57/58 用例通过，唯一失败与本轮无关）/ `6bcaecf`（App，已推送，本机无 Flutter SDK、analyze/test 未跑）；⚠️ 生效日期在原文里是占位符、版本号 `VI.0` 疑笔误、英文版 16 处断词、第 13 节公司名不一致、**用户协议第九章旧阶梯与新 AI 协议矛盾**，五件事待法务/产品 |
| **2026-09-10** | **flowerpot-admin (花盆后台)** | ssh / `main` | **用户列表下线星币三列与行级账户日志按钮**：删「总计星币」「可用星币」「消耗星币」三列与行操作里的「账户日志」按钮，操作列宽 250 → 170；只服务于可用星币列的 `UserAccountEditor.vue` 与 `setUserAccount` 封装一并删除。工具栏「账户操作日志」全量入口、`userAccountLogs` 路由、后端接口与两个权限节点均保留不动。 | `dbc46ff`（已推送，vite build 1024MB 堆 45.6s 通过；未实机验证。后台「编辑用户账户」权限节点已无前端调用方，是否摘掉待定） |
| **2026-09-10** | **flowerpot-app (花盆APP)** | ssh / `main` | **定制动画操作按钮改底部悬浮**：核对后确认 v2 图库卡 09-04 已落地、顶部权限提示条与「文件同步」09-08 已下线，唯一对不上的是虚线上传位常驻。新增 `_GalleryActionBar`（body 改 `Stack` + 底部 `Positioned`）：上传按钮常驻，「删除选中」「取消选择」有图才画；`_UploadedFilesCard` 去掉卡内按钮行只剩网格，虚线上传位改为只在空态出现；滚动内容底部内边距按条子高度算（104），圆按钮加 `elevation`。 | `ef11017`（已推送；本机无 Flutter SDK，analyze/test 未执行。提示卡「长按可删除」与实现的长按置顶互相打架，待产品确认） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **植物 DP 契约补充：id=0 通用植物单独一支**：固件报 0（认出有植物但认不出品种）且 162=1 时，引导窗正文改「已检测到通用植物，请选择并确认植物。」，**按钮只留「选择植物」**，点它进选择流程且不下发任何 DP；1..N 仍是「确认 + 选择植物」。新增 `PlantVariety.generic` 与 `reportedPlantId`。后台不再新建 ID=0 通用植物，文档同步。 | `4eabac5`（已推送；本机无 Flutter SDK，analyze/test 未执行） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **植物 DP 契约改版**：116 从字符串标识符改为植物 id（`-1` 无植物 / `0..N` = 后台「涂鸦标识 ID」），162 收敛为两态且只上报（0 不弹 / 1 弹引导窗，App 不再写）。数据层加 `PlantVariety`、`plantMissing`、`plantGuidePending`、`reportedPlantName`、`_plantKey`（数字优先、兼容老 `tuYaRemark`），删 `answerPlantConfirm` 换成 `confirmDetectedPlant`（原样回写上报 id）；列表页删掉「没植物先去选植物」门禁，详情页按 162 弹「发现新植物」引导窗，116=-1 时画无植物设备图 + 今日养护换惊叹号提示 + 植物入口不可进。 | `275942c`（已推送；本机无 Flutter SDK，analyze/test 未执行。**依赖后台把涂鸦标识 ID 改成与固件一致的数字并新建 ID=0 通用植物**） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **续接 `docs/CODE_REVIEW_HANDOFF.md`**：work 端 `27bbbd9` 已删除调试台 / 体验模式、关闭 S1 明文回落、写请求不重试、加 `ApiSession.revision` 防迟到、搜索页销毁保护；ssh 端做静态自检（测试声明位置、38 个测试的 mock import、产品代码残留引用、我方功能是否幸存）全部通过，并按当前源码改写 `AI_CONTEXT.md` 的调试台 / 临时地址 / 评审结论条目，补历史记录并更新 handoff。 | `fa54740`（已推送；本机无 Flutter SDK / Android SDK / Xcode，analyze、test 与编译未执行——这是 handoff 唯一剩余待办） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **「一小时掉登录」**：后端 token 无客户端 TTL、也无定时器，掉登录只能来自 401/406；而 `_run` 里 `isAuthError → _clearLocalSession()` 把涂鸦会话与设备列表一起清了。改为只清后端会话并记失效原因（进设备列表诊断行），`ApiClient` 加 `[session] 后端会话失效：<METHOD> <path> → HTTP/retCode` 日志（不记 token）。根因仍需后端核对。 | `38c71f0`（已推送；本机无 Flutter SDK，analyze/test 未执行） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **家庭归属改用后端 `userId` 作账号键**：后端同意登录响应多返回 `userId`（不加 `tuYaHomeId`）。`userId` 不是家庭 id、也当不了；用作家庭名标记 `YS-<userId>` 与本地缓存键，缺省退回涂鸦 uid（`userNo`）；登录时记下并按 uid 存一份，会话恢复时读回保证键稳定。 | `c612166`（已推送；同上未验证） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **发验证码前校验手机号格式**：`state.sendCode` 本来就会拦，缺的是界面这层——手机号框只有 `keyboardType` 没有输入过滤，按钮也只在 busy/倒计时禁用。`AuthValidator` 新增 `isValidAccount`；登录页与注册页加 `digitsOnly` + 11 位限制、按格式禁用「获取验证码」并补发送前兜底；找回密码页（可能是邮箱）不加数字过滤，按区域校验后决定按钮可用。 | `669b89b`（已推送；本机无 Flutter SDK，analyze/test 未执行） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **家庭 id 改由后端登录接口下发**：`BackendAuthAccount` 新增 `tuyaHomeId`（解析 `tuYaHomeId`，兼容两种拼法），登录/注册后立刻钉给涂鸦并写本地；优先级 后端 > 本地缓存 > 涂鸦列表现挑。钉住的家庭读出 0 台设备时作废缓存并重读一次（iOS `setHomeId` 收空值改为清 `currentHome`）。**待后端补两件事**：登录响应 `UserInfoDetailApiOut` 增加 `tuYaHomeId`；提供保存接口让 App 回写第一次解析到的家庭。 | `1763f74`（已推送；本机无 Flutter SDK / Xcode，analyze、test 与 iOS 编译未执行） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **家庭按账号固定 + 配网前置检查**：新增桥接 `setHomeId` / `useHome`，`FlowerpotState` 按涂鸦 uid 把家庭存进 `SharedPreferences`，`_startSession` 统一「换代→钉家庭→拉列表」，四个会话入口共用；新增 `prepareForPairing()`（确认家庭 + 取令牌，全程还在路由器上）并在配网页盖 `AppLoading` 遮罩，失败不碰热点；空家庭列表在绑着设备热点时报 `home_offline` 不建家，正常网络下先重查一次；iOS 补上缺失的 `currentHomeId`。 | `d0ab4d0`（已推送；本机无 Flutter/Android SDK 与 Xcode，analyze、test 与桥接编译均未执行） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **OTA 两个版本号都不对**：不是进度弹层改坏的（`992b8f8` 只把升级后的 toast 换成弹层）。根因两条：Android `deviceMap` 的 `firmwareVersion` 取的是协议版本 `getPv()`（2026-08-12 起），改取 `verSw`、iOS 补上同名键；「当前版本」与「新版本」来源不同（设备字段 vs OTA 记录），两端 `checkFirmware` 改为成对返回同一条记录的 `{version, currentVersion}`，Dart 侧新增 `FirmwareUpdate`，弹窗与「已是最新」判断改用它。 | `b9f7dba`（已推送；本机无 Flutter/Android SDK 与 Xcode，analyze、test 与桥接编译均未执行，iOS `currentVersion` 字段名待确认） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **现场信息搬到真实页面**：不再依赖联调页——`FlowerpotState` 记 `lastHomeId` 并给出 `sessionDiagnostics`（uid · 家庭 · 设备 N 台 · 失败原因），设备列表错误态与空态底部各画一行可复制小字，每次读列表打一行 `[devices]` 日志；iOS 补 `home picked` 日志与 Android 对齐。并写清家庭 id 的来源：属涂鸦账号、云端按 uid 返回，连哪个 Wi-Fi 不选家庭；但 AP 配网时手机在设备热点上没有外网，查家庭失败或拿到空列表会自动建家，这才是多出空家庭的来路。 | `b7b6ad6`（已推送；本机无 Flutter SDK / Xcode，analyze、test 与 iOS 编译未执行） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **重新登录读不到已绑定设备**：定位到两处确定缺陷——① 登录/恢复会话的 `_refreshDevicesForSession(ignoreErrors: true)` 把失败吞成空列表，页面画「暂无设备」，与空账号无法区分，下拉刷新还把异常抛回 `RefreshIndicator` 只进日志；② 两端桥接都取家庭列表的第一个，顺序不保证稳定，账号有多个家庭（列表瞬时为空时本代码会自动建一个）就会不同登录读到不同家庭。新增 `deviceLoadError` + 错误态重试、`probeDevices` 改名 `reloadDevices` 统一入口；Android 先挑带设备的家庭再按 `homeId` 最小，iOS 按 `homeId` 升序。根因待现场用联调页的家庭 id 确认。 | `c08fbb8`（已推送；本机无 Flutter SDK / Android SDK / Xcode，analyze、test 与桥接编译均未执行） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **已绑定设备首页改用后台配置的植物图片**：`HomeDashboardModel` 增加 `plantImageUrl`（取 `device.plant.imageUrl`，即 `getProductPlantList` 的 `plantImg`），首页正中 132×170 的图改由 `_PlantHeroImage` 渲染，有配置走网络图、为空或加载失败才回落本地 `smart_planter_with_plant`；植物详情页 `_PlantDetailArtwork` 核对后本就是同一口径，未改；设备列表行缩略图不在范围内。 | `b162068`（已推送；本机无 Flutter SDK，analyze/test 未执行） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **定制动画提示卡背景图被裁**：图用 `Positioned(right: -14, bottom: -18)` 顶到 `SizedBox` 外，而 `Stack` 默认 `Clip.hardEdge` 不画顶出去的部分，盒子高度压到 126 后切掉的正好是文件夹下沿与右侧叶子。改为卡片零内边距 + 文案自带 padding、`SizedBox` 高度补 28 保持外形，图按设计稿右边贴边、底部与文案齐平；素材 670×304 经 cover+centerRight 裁到 118 见方本身完整，未动缩放。 | `559ba84`（已推送；本机无 Flutter SDK，analyze/test 未执行） |
| **2026-09-09** | **flowerpot-admin (花盆后台)** | ssh / `main` | **商品「原价」核查（仅文档）**：实测 yikaltd 后端已无 `Goods`/`Order`/`ProductImg`/`AiConfig`/`ProductVersion` 五组接口，`Goods` 路径返回与乱编路径一致的裸 500；`marketAmount` 四字段只在相册后端 boltfox 契约里。判定不是漏做，不加空转输入框，改 `docs/interface-list.md` 的自相矛盾记录。 | `e7b051e`（已推送，无代码改动） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **植物数据链路确认（仅文档）**：列表图片确为接口字段 `plantImg`；详情内容不是从涂鸦读——DP 116 只上报「哪一株」的标识符，内容由 `getProductPlantList` 目录按标识符匹配，实时数值才来自 DP。口径写进 `AI_CONTEXT.md`。 | `e355274`（已推送，无代码改动） |
| **2026-09-09** | **flowerpot-app (花盆APP)** | ssh / `main` | **配网页 Wi-Fi 名称刷新 + 休眠模式改页内展开**：连接Wi-Fi 页原来只在首帧填一次、还复用搜索页留下的扫描缓存，用户换网络后显示的名称与实际连接不符；改为进页面强制重扫 + 回到前台再刷新，并用 `_autoFilledSsid` 保证不覆盖用户输入（2026-09-08 的样式改动不是原因）。休眠模式（DP 151/152）由入口 + 二级页面改为「行为」页第三张卡，版式交互照午休 / 夜间，删除 `standby_settings_page.dart` 与路由。 | `b493dbd`（已推送；本机无 Flutter SDK，analyze/test 未执行，需在有 SDK 的机器复跑） |
| **2026-09-09** | **minerals-admin (正矿)** | ssh / `feature-v1.8.3` | **码头直提按采购类型控制客户项**：采购单接口新增 `purchaseType`/`customerId`/`customerName`/`agentOrderNo`；表单采购单号调到客户前面，自营采购禁用并清空客户、必填随之关闭（`rules` 改 computed），代理采购按采购单回显客户且可手改；保存回传上述四个字段；集装箱取数条件改为自营只按采购单号查，切换采购单清空已选。 | `a909a1a`（已推送，生产构建 1024MB 堆 29.7s 通过；未实机验证，`customerId` 取最终选中客户的口径待确认） |
| **2026-09-09** | **minerals-admin (正矿)** | ssh / `feature-v1.8.3` | **出库附件必填标识 + 码头直提弹框打开即查询**：出库单「出库附件」的 `prop` 是残留的 `purchaseOrderFileList`，与 `v-model` 的 `stockOutFileList` 对不上，星号和必填校验都是空转，改为正确 `prop` + `required`（与入库单 `b56b251` 一致）；码头直提新增页「请选择集装箱」弹框由「点查询才请求」改为打开即请求，客户/采购单为空时不发请求。 | `ad31f92`（已推送，生产构建 1024MB 堆 30.7s 通过；未实机验证，required 会同时拦提交） |
| **2026-09-09** | **minerals-admin (正矿)** | ssh / `feature-v1.8.3` | **堆场提货补充信息批次号取值修复**：货物信息表「批次号」列由 `batchNo` 改取 `goodsList` 元素的 `stockBatchNo`，`objectSpanMethod` 合并列同步替换。提货单详情返回的 `goodsList` 只带 `stockBatchNo`，走该来源时原来整列为空且合并错位；库存接口原始行的 `batchNo` 排序逻辑保持不动。 | `6b7d0ae`（已推送，生产构建 1024MB 堆 30.8s 通过；未实机验证） |
| **2026-09-09** | **flowerpot-admin (花盆后台)** | ssh / `main` | **植物资料删养护建议**：删表单项与必填校验（此前不填无法保存），`defaultForm` 与 `buildPayload` 保留 `careInstructions` 原样回传——该字段后端契约真实存在且可能有存量数据，编辑不清空、新增空值被过滤。APP 已改本地文案不再读它。 | `6051546`（已推送，vite build 通过；未实机验证） |
| **2026-09-09** | **flowerpot-admin (花盆后台)** | ssh / `main` | **植物资料删四条建议字段**：新增/编辑/详情共用弹窗里删除光照、需水、空气温度、湿度建议的初始值、校验、提交字段与表单项，植物分类保留并改 `span 12`。核对 Swagger 确认整份契约从未有过这四个字段，属空转输入，故不保留回传。 | `4b8bd13`（已推送，vite build 通过；未实机验证） |
| **2026-09-09** | **flowerpot-admin (花盆后台)** | ssh / `main` | **首页注册趋势改柱状图**：手写条形列表换成 ECharts 柱状图，新增 `echarts@^6.1.0` 并按需引入（core + BarChart + Grid/Tooltip/DataZoom），`manualChunks` 单独拆包；抽出 `RegistrationTrendChart.vue`，颜色取 CSS 变量、日期标签兼容日/月/周期串、>40 点自动 dataZoom、resize 与 dispose 齐全。 | `c140b26`（已推送，vite build 通过；未实机验证，锁文件未动，其他环境需重装依赖） |
| **2026-09-09** | **flowerpot-admin (花盆后台)** | ssh / `main` | **侧栏失效菜单过滤**：后端残留已下线模块菜单行（`appUrl=config`），`RouterLink` 解析不存在的路由名在渲染期抛 `No match`，整块左侧菜单不显示。`Sidebar.vue` 渲染前用 `router.hasRoute` 过滤，屏蔽逻辑收进 `visibleMenus`，空分组不留标题，dev 每个失效 `menuUrl` warn 一次。 | `61f8e76`（已推送，vite build 通过；未实机验证，后台菜单行待人工清理） |
| **2026-09-08** | **flowerpot-app (花盆APP)** | ssh / `main` | **设置/我的/关于十项**：分享入口隐藏、帮助中心搬到设备设置、OTA 进度弹层、App 强制/提示升级链路（按 swagger 修正字段）、昵称刷新与头像加载失败回退、列表行高与下划线、养护建议改本地中英文案；161 未下发定位为后台分类未配置。 | `992b8f8`（已推送；本机无 Flutter SDK，未跑 analyze/test） |
| **2026-09-08** | **flowerpot-admin (花盆后台)** | ssh / `main` | **模块下线与表单精简**：删除用户设备、用户产品图片、产品版本、系统配置四个模块及其接口封装；植物去掉所属产品；产品表单精简七字段、列表去两列（产品列表按确认保留）。 | `690a70b`（已推送，vite build 通过） |
| **2026-09-08** | **flowerpot-app (花盆APP)** | ssh / `main` | **连接 Wi-Fi 页输入框聚焦态**：两格凭据输入抽成同一组件，去掉 24px 固定高改由 `isDense` + 留白撑开，补品牌色聚焦下划线；保持设计稿的卡片版式，未改成登录页的胶囊输入框。 | 已由用户提交为 `85854f6` 并推送 |
| **2026-09-08** | **花盆、相册系列 5 个项目** | home / `main` | 家里环境映射接入；对干净仓库执行 `git pull --ff-only`，同步已有 CodeGraph 索引。花盆后台因 `dist.zip` 本地修改暂缓拉取。 | 花盆 APP `9dfc52d`；相册 APP `be2d80f`；相册后台 `746407d`；小程序 `487869b`；花盆后台待处理 |
| **2026-09-08** | **minerals-admin (正矿)** | ssh / `feature-v1.8.3` | **进口采购单新增/编辑校验修复**：修复定价依据缺少 el-form 上下文导致成分要求报必填，修复合同金额错误态不清除，补清空校验。 | `08dfce1`（已提交待推送） |
| **2026-09-08** | **flowerpot-app (花盆APP)** | ssh / `main` | **多语言框架 + 首页与设置 7 项**：新增可扩展的界面文案框架（`AppLanguage`/`AppL10n`，简中 + 英文，对齐相册 APP 做法）；首页顶栏改显示设备名；「自动检测植物」改为独立页；其他设置去掉系统文件两项；纪念日补日期校验与输入框样式修正；新增休眠模式页（DP 151 开关 + DP 152 延迟，入口在行为页）。 | `2903cf7`（已推送；本机无 Flutter SDK，未跑 analyze/test） |
| **2026-09-08** | **flowerpot-admin (花盆后台)** | ssh / `main` | **接口地址由临时 IP 改回域名**：`.env` 的 `VITE_APP_API_ORIGIN` 与菜单同步脚本 `DEFAULT_API_BASE` 改为 `https://api.yikaltd.com`，文档与注释同步；遗留支付/上传服务（39.108.153.239）无域名可用，未动。 | `468d76f`（已推送，vite build 通过）；遗留支付/上传配置与 `requestPay` 实例的清理见 `7bb1f8b`（已推送） |
| **2026-09-08** | **flowerpot-app (花盆APP)** | ssh / `main` | **设备图库接口收敛 + 配网与首页文案清理**：图库改按涂鸦 `deviceId` 直调 `getUserProductImgList`（删掉换 `userProductId` 的 userProduct 前置链路，此前该链路 404 导致图库整页加载失败）；搜索页加 45 秒搜索窗口并删除扫描台数/当前连接/手动选择，选择页删除「显示附近全部网络」「设备已在配网状态，继续」，动画页删除文件同步与权限提示条，首页空态文案与四张指标卡对齐修正；首页「今日养护」改为轮播四条状态（107/108/113/115）的养护建议（5 秒一条），并给这批状态文案补中英双语表（跟随设置页语言开关，非英文回落中文）。 | `2903cf7`（已推送；本机无 Flutter SDK，未跑 analyze/test） |
| **2026-09-08** | **minerals-admin (正矿)** | ssh / `feature-v1.8.3` | **进口采购单新增/编辑校验修复**：修复定价依据缺少 el-form 上下文导致成分要求报必填，修复合同金额错误态不清除，补清空校验。 | `08dfce1`（已推送） |
| **2026-09-08** | **minerals-admin (正矿)** | work / `feature-v1.8.3` | **私有目录 Symlink 方案落地与原文件迁移**：将正矿的 docs、.codegraph、logs、AGENTS 等私有资料安全迁移至 Hub，正矿原物理实体彻底删除并替换为 Windows NTFS Junction / SymbolicLink 链接，双重本地忽略防团队污染。 | `private/minerals-admin` 纳入 Hub 管理，业务仓库干净 |
| **2026-09-08** | **minerals-admin (正矿)** | work / `feature-v1.8.3` | **堆场提货详情状态机补齐**：补齐提货详情页中「提货中」状态显示与按钮交互逻辑。 | `c16df7d`（已推送） |
| **2026-09-08** | **flowerpot-admin (花盆后台)** | ssh / `main` | **植物分类与养护建议字段支持**：后台植物新增/编辑/详情增补 categoryType 与 4 条环境建议字段（光照、浇水、温度、湿度）。 | `60eee3a`（已推送） |
| **2026-09-08** | **flowerpot-app (花盆APP)** | ssh / `main` | **植物分类数据展示与硬件 DP 下发**：读取植物详情新增字段，并将 categoryType 下发至设备 DP 161。 | `9dfc52d`（已推送） |
| **2026-09-08** | **album-miniapp (相册小程序)** | ssh / `main` | **套餐卡视觉优化与留白收窄**：套餐卡赠送角标位置与配色固定（恒为橙底白字），右侧留白自 300 逐步收窄至 208rpx。 | `c33125f`, `01e7b6c`, `fcedd6a`, `487869b`（已推送） |
| **2026-09-08** | **album-app (相册APP)** | ssh / `main` | **Flutter 端样式同步对齐**：同步相册小程序视觉改动，卡片右侧留白缩短至 104。 | `0969685`, `4da1397`, `b37d5f4`, `be2d80f`（已推送） |

---

## 维护规范

1. **宏观粒度**：本日志仅记录“改动了哪个项目、为什么改、交付了什么”，保持全局清晰。
2. **私人隔离**：凡属正矿等有私人需求项目的内部深层业务细节、个人开发笔记与排障记录，记录在其专属目录 private/<project_id>/logs/ 下，不在此处展开。
3. **沉淀方案**：若改动中产出了具有跨项目复用价值的技术方案（如打包优化、跨平台隔离等），在 logs/solutions/ 提炼为独立方案文档并在此处关联。

## 2026-09-10 花盆APP 搜索设备扫描排班 + 涂鸦能力核对

- 项目：花盆APP（`/pgdata/pg/dh/flowerpot`），环境 home，分支 `main`。
- 提交：`4543917`（扫描排班改均匀 + 取令牌预取）、`7cac9e7`（涂鸦能力核对文档）。
- 起因：测试反馈搜索延迟不对称——「先开设备再搜索」正常，「先搜索再开设备」很慢。
- 诊断：**不是配额被打满**，是 4 次/2 分钟的预算分布错了。旧排班 0/6/46/86s 把两次
  押在头 6 秒赌设备已开机，赌输时有用的第一次要等 46s、错过就是 86s。
- 改动：主动扫描改均匀 32 秒一次（0/32/64/96/128s，最坏 86s → 32s）；读缓存 2s → 1s
  （受配额约束的只有 `startScan`）；补回 `prepareForPairing()` 预取——涂鸦要求令牌必须
  在联网状态下取，而新流程在搜索页就连上了没有外网的设备热点，取令牌却还留在下一页，
  改新流程时漏了这个调用点。
- 核对结论（`docs/TUYA_CAPABILITY_AUDIT.md`）：涂鸦的 AP 配网**没有「发现设备」能力**，
  这一页只能自研、配额绕不过去；顺带查出 `createShareLink` 挂在未集成的业务拓展包上，
  而核心 SDK 本来就有 `getDeviceShareInstance`（待产品确认要「按账号分享」还是「链接」）。
- 交付状态：已推送。**未验证** —— 本机无 Flutter/Dart 工具链，analyze / test / 真机均未跑。

## 2026-09-10（晚）花盆APP 去掉卡死的配网前置步骤 + 配网页间距

- 项目：花盆APP（`/pgdata/pg/dh/flowerpot`），环境 home，分支 `main`，提交 `f6e9b73`。
- 报告：搜索到设备后卡在「正在连接【SmaXXXX】」直到超时，走不到输密码页；配网页插图
  上下间距过大，首屏放不下。
- 定位：卡住的是**新流程第一步** `queryDeviceConfigState`（读设备自己扫到的 Wi-Fi
  列表），它只对 TuyaOS ≥ 3.6.1 的固件有效，而固件版本一直是假定的、从未确认。
- 产品定调：配网就用手机当前连着的那个网络，不关心设备能看见哪些网络 ⇒ 这一步换来的
  唯一收益不需要了，整步删除。连热点交给 `startActivator` 自己做（官方文档：「在配网
  过程中，SDK 会在指定时间内自动去连接 AP 热点」），原生 `apStartPairing` 改为按需
  新建配网器。
- 同时：补齐涂鸦 207xxx 失败码映射（之前一个都没映射，失败只剩一句笼统文案）；配网
  进度页插图上下留白收紧，三步进度完整进首屏。
- 交付状态：已推送。**未验证** —— 本机无 Flutter/Dart/Kotlin 工具链，只做了括号配平
  与现有测试断言的静态核对。**配网本身能否成功仍待真机**；另需设备团队确认固件版本。

## 2026-09-10（晚，续）花盆APP 固件确认后补齐新流程安全配置

- 项目：花盆APP，环境 home，分支 `main`，提交 `649d22d`。
- 设备团队确认固件 **TuyaOS > 3.6.1**，新流程固件前提成立。这推翻了上一条「卡在正在
  连接是固件不支持」的假设：真正原因应是 `queryDeviceConfigState` 要求手机**已经连在
  设备热点上**才问得到设备（文档里「SDK 自动连 AP 热点」那句写在*配网过程*里，不是
  查询那一步的保证），当时手机还在路由器上所以一直等到超时。结论不变，该步已去掉。
- 新增：官方新流程的第一步 `getDeviceSecurityConfigs()` 在项目里**一次都没调用过**，
  `setSecurityConfig` 分支是死代码。现在跟着 `prepareActivatorToken` 一起预取并缓存，
  `apStartPairing` 自动带上；取不到不拦路。
- `207206` 提示改掉（不再指向固件版本）。
- 交付状态：已推送。**未验证** —— 本机无工具链，只做了括号配平与反射签名静态核对。

## 2026-09-10（晚，续2）花盆APP 键盘避让 scrollPadding + 失败码可见 + 失败页间距

- 项目：花盆APP，环境 home，分支 `main`，提交 `816f512`。
- 键盘挡输入框：框架默认只做对了一半。Scaffold 的 resize 确实把 body 缩矮、光标也确实
  被滚进视口，但 `TextField.scrollPadding` 默认只留 20px，而视口底部就是键盘顶部，那
  20px 正好被浮在底部的按钮占着 ⇒ 输入框停在按钮后面。把按钮占位算进 `scrollPadding`
  （`pairing_page` 新增 `_startButtonInset = 92`，`memorial_edit_page` 用 96）。
  `plant_picker` 搜索框在列表顶部，键盘挡不到，未改。
- 失败码看不到：`hintFor` 认得才带 `（code）`，认不得那一支把 code 整个丢了——而认不得
  恰恰最需要它。两支现在都带上；涂鸦那句没翻译的 `out of time` 另给一句能照着做的话。
- 失败页间距收紧约 90px，底部「返回搜索设备」不再被挤出首屏。
- 交付状态：已推送。**未验证**（本机无工具链），新增一条回归测试。
- **配网失败本身未解决**：等下次失败把码带回来再定——207xxx ⇒ 通道已建立、是设备侧原因；
  仍是 out of time 之类 ⇒ 通道没建起来，需把连热点显式加回「点开始配网之后」。

## 2026-09-10（晚，续3）花盆APP 按设备方流程把「手机连接设备热点」加回配网

- 项目：花盆APP，环境 home，分支 `main`，提交 `ad7c6c1`。
- 设备方给出配网流程要求核对。逐条对照结论：**不一致，缺了第 2 步「手机连接该热点」**。
  其余四条（热点前缀白名单、下发 SSID/密码、设备切网连云、开机即可配网）都一致。
- 第 2 步是当天白天被整个删掉的，依据是文档「在配网过程中，SDK 会在指定时间内自动去
  连接 AP 热点」。已被证伪：失败提示 `out of time` 且**没有任何 207xxx**——那批码全部
  来自「设备收到配网信息之后」，一个都没出现说明设备从没收到过东西、通道没建起来。
- 改动：`pairViaDeviceHotspot` 改为「先 `_joinHotspotForPairing` 连热点、再
  `apStartPairing` 下发凭据」，新增 `hotspotSsid` 参数由搜索页带过来；失败按原流程规则
  清理热点与令牌。连热点放在配网这一步而不是搜索页——一连上热点手机就没外网，取令牌与
  取安全配置都要走云端，已由搜索页 `prepareForPairing` 预取完。
- 代价：Android 10+ 会弹一次系统入网授权框（关不掉），但只在点了「开始配网」之后出现，
  已连在该热点上时跳过。能配网成功 > 没有弹框。
- 交付状态：已推送。**未验证**（本机无工具链），现有测试断言逐条核对过。

## 2026-09-10（晚，续4）花盆APP 配网全按新流程补齐三步；失败码表补到官方全量

- 项目：花盆APP，环境 home，分支 `main`，提交 `449d911`。
- 测试给回确切码 **207220**。存档的中文错误码表只到 207218，从英文页补齐后确认漏了三条：
  207219（连云端 iot-dns 失败）、**207220（配网任务整体超时）**、207222（获取设备 Wi-Fi
  列表失败）。存档文档已同步。
- 判读：关键不在 207220，而在**哪些码没出现**——没有 207201，也没有 207209–207213
  （设备收到配网信息之后的失败）。任务空转到整体超时、设备从未报过进展 = 手机压根没连上
  设备热点。该反馈对应 `816f512`，还不含连热点步骤。
- 三次实测结论：官方新流程三步一步都不能少。`pairViaDeviceHotspot` 补成
  「连热点 → queryDeviceConfigState（建通道+查设备状态，列表不展示）→ startActivator」，
  每步记耗时并在失败页单独一行显示。
- 用户定调「都按新流程来」：中途曾按「设备方流程=原流程」切到 `pairViaHotspot`，已撤回。
- 交付状态：已推送。**未验证**（本机无工具链）。**需用最新包复测**。

## 2026-09-10（晚，续5）花盆APP 搜索页预热读缓存；并核实产品路径无 mock 数据

- 项目：花盆APP，环境 home，分支 `main`，提交 `3ec6577`。
- 搜索页反馈（首次进入要授权来不及点设备 / 非首次希望马上搜出来）定位为同一根因：
  `scanWifi` 在原生侧要权限，首次进入弹系统授权框、原生把调用挂起等用户答完，而改之前
  第一次取数就是真扫、3 分钟窗口却已开始计时 ⇒ 授权越久前面越空。
- 改法：`_scan()` 拆出 `_startSearchWindow()` —— 先 `probeWifi(refresh:false)` 免费读一次
  缓存（**权限框挡在这一步，读缓存不占配额 ⇒ 授权前一次真扫都不浪费**），命中就直接带走；
  之后才开窗口与 32 秒节奏。非首次进入时缓存里往往已有热点，设备进页面瞬间就出现。
- 系统弹框（「要与智能花盆搭配使用的设备」）**删不掉**：Android 10+ 的 `WifiNetworkSpecifier`
  必弹，无 API 可抑制或代点。已做到的是「已连在该热点上就跳过、不白弹」。唯一能降为一次性的
  是 `WifiNetworkSuggestion`，代价是连接时机由系统决定、不可控，待产品决定。
- 核实 mock：`lib/` 对任何 mock/fake/demo 的引用为 **0**，产品固定用
  `MethodChannelTuyaRepository`（真实涂鸦桥接）；`MockTuyaRepository` 只存在于
  `test/support/`，仅被单元测试构造。产品路径唯一的非真实行为是配网第三步「连接云端」的
  1–2 秒随机停留，那是 2026-09-10 产品明确要求的（该步没有实际业务接入）。
- 交付状态：已推送。**未验证**（本机无工具链）。

## 2026-09-10（晚，定稿）花盆APP 配网新流程全程不用 WifiNetworkSpecifier

- 项目：花盆APP，环境 home，分支 `main`，提交 `b3d0d09`。
- 用户口径：不要弹框；新流程的意义就是绕开 Android 10+ 必弹的入网授权框。另要求
  **文档不要来回乱改**。
- 纠错：我此前把 `_joinHotspotForPairing`（`WifiNetworkSpecifier`）加回配网的依据不成立。
  那次「只调 startActivator 失败」的对照**已经把 `queryDeviceConfigState` 删掉了**，而新流程
  里建立与设备通道的正是它；更早那次又缺 `getDeviceSecurityConfigs`。完整序列从未被完整
  试过一次。
- 改动：`pairViaDeviceHotspot` 收敛为两步 —— `apQueryDeviceWifi`（SDK 自己连热点并查设备
  状态）→ `apStartPairing`；App 侧不再碰任何连 Wi-Fi 的系统 API。`queryTimeout` 25s→45s；
  失败收尾改 `apStopPairing`（连接挂在 SDK 配网器上，不能用 `leaveDeviceHotspot`）。
- 文档：`AI_CONTEXT.md` 那段已堆成自相矛盾的过程记录（同一问题来回三遍），按它自己的规则
  （current facts 快照、不是时间日志）**一次性收拢成定稿块**，删掉两处矛盾旧句；过程细节只
  留在 `docs/history/`，以后不在 AI_CONTEXT 来回改。
- 交付状态：已推送。**未验证**。这是第一次完整跑官方序列，需真机复测；若仍超时，下一步
  **不是**把 `WifiNetworkSpecifier` 加回来，而是看失败消息的耗时行、查 `207201`，必要时走
  涂鸦工单确认 `queryDeviceConfigState` 内部如何连 AP。

## 2026-09-10（晚，续6）花盆APP 用户在系统 Wi-Fi 面板连热点 + 配网进度接真实 onStep

- 项目：花盆APP，环境 home，分支 `main`，提交 `da5a054`、`3ea5ea5`。
- 产品决定：**不要入网授权框**，改由用户在系统 Wi-Fi 面板点一下连设备热点。原生新增
  `openWifiPanel`（Android 10+ 用 `Settings.Panel.ACTION_INTERNET_CONNECTIVITY`，浮在 App
  之上的底部面板）；配网页不在热点上就进引导态、拉面板、每秒轮询（读缓存不占配额），
  连上后自动续跑配网。顺带修掉「从面板回来时 `resumed` 会把用户填好的路由器名清空」。
  旁证：智能生活 AP 流程里本来就有「去连接」跳系统 Wi-Fi 这一步，这解释了它为何不弹框。
- 测试提供的智能生活进度串（设备连接建立成功 / Wi-Fi配置已下发 / 设备连接路由器成功 /
  设备激活中 / 设备即将上线）正是涂鸦 `onStep` 回调的 UI 映射 ⇒ SDK 会报真实进度，而我们
  第三步「连接云端」一直是装的。现在把 `onStep` 接出来驱动进度（**页面文案一行没动**），
  失败消息带上最后到过的那一步；原生每收到一条都打 `pairing step: …` 日志，真机跑一次
  就能确认常量名。
- 测试改动：`MockTuyaRepository` 加可变 `currentSsid` / `wifiPanelOpens` / `pairingSteps`；
  4 处点「开始配网」的用例插入 `_connectDeviceHotspot()`；`widget_test._pumpApp` 改为返回
  repository；`a refused hotspot join` 整条改写（它覆写 `joinDeviceHotspot`，而新流程不调它，
  从 `b3d0d09` 起已测不到东西）。
- 交付状态：已推送。**未验证**（本机无工具链）。

## 2026-09-10（晚，续7）花盆APP 新增产品口径文档 PRODUCT_RULES.md

- 项目：花盆APP，环境 home，分支 `main`，提交 `8d00c29`。
- 起因：产品要求「将我说的慢慢总结归纳到 .md 中，不要我反复强调」。
- 新增 `docs/PRODUCT_RULES.md` 作为**产品口径与硬性要求的唯一出处**，六块：配网 /
  搜索设备页 / 连接 Wi-Fi 页 / 通用 UI / 实现底线 / 协作方式。每条带日期。
- 明确三者分工：**口径** → `PRODUCT_RULES.md`；**技术事实** → `AI_CONTEXT.md`；
  **试错过程** → `docs/history/`。不重复。已在 `docs/README.md` 登记并在 AI_CONTEXT
  顶部加指针。
- 同时澄清两条口径：智能生活只作参考、不照抄（页面展示内容保持现状）；**只做 Wi-Fi 配网，
  不需要 4G/蜂窝路径** —— 已核查代码 `mode` 写死 `'ap'`，`THING_4G_GATEWAY` 只出现在注释
  的能力清单里、无任何调用路径。
- 交付状态：已推送。本次只改文档。

## 2026-09-10（晚，续8）花盆APP 连热点改回「自动选中 + 一次确认」

- 项目：花盆APP，环境 home，分支 `main`，提交 `39d29d6`。
- 产品指出：搜索页已经搜到设备，不该让用户去 Wi-Fi 面板再挑一遍。上一版（`da5a054`）
  为了彻底消掉系统框走了那条路，确实多余。
- 写死的事实（避免再来回）：**「搜到」≠「能连上」** —— `getScanResults` 只能看见热点名，
  要真连上 Android 10+ 只有 `WifiNetworkSpecifier` 一条公开 API、必然弹一次确认框；涂鸦
  SDK 同样没特权（实测 `queryDeviceConfigState` 跑满 45 秒报 207220、全程无框、手机始终在
  路由器上）。⇒ 零确认做不到，自动选中做得到，两者只差一次点击。
- iOS 实测对照印证动线：用户选的是**路由器 Wi-Fi 不是设备**，连设备热点由 App 自己做
  （`NEHotspotConfiguration(ssidPrefix:)`，系统也只弹一次）。我们本来就是这样。
- 改动：`pairViaDeviceHotspot` 恢复三步（连热点 → 建通道查状态 → 下发凭据）；失败收尾
  两样都放（`apStopPairing` + `leaveDeviceHotspot`）；配网页撤掉引导态；测试回到含连热点
  那一版（`_RefusedHotspotRepository` 重新有意义）。
- 文档：`PRODUCT_RULES.md` 1.2 整节重写；`AI_CONTEXT.md` 动线第 3 步改准并写明三步各由
  哪次实测证明不能少。`openWifiPanel` 保留但不在主流程上。
- 交付状态：已推送。**未验证**（本机无工具链）。需真机复测三步序列——这是①②③第一次同时到位。

## 2026-09-10（晚，续9）花盆APP 动线改为「先连热点、再选 Wi-Fi」

- 项目：花盆APP，环境 home，分支 `main`，提交 `78afe2a`。
- 产品参照智能生活后给出新顺序：搜到设备 → **自动连这台设备的热点** → 点「连接」→ 弹
  Wi-Fi 列表（此时不再显示设备）→ 选 Wi-Fi → 输密码 → 配网。并问「我的理解对不对、能否实现」。
- 核对结论：**可以实现，且比原顺序更稳**。原来是「输密码 → 连热点 → 配网」，而手机一旦挂在
  设备热点上，「带出当前 Wi-Fi 名」只能留空（填热点名等于让设备连它自己）；新顺序里用户本来
  就要自己选网络，矛盾消失。三点说明：①取令牌/取安全配置/确认家庭必须在连热点**之前**完成
  （都走云端）——已由搜索页预取满足；②`WifiNetworkSpecifier` 的连接是进程专属一次性的，可能在
  用户选网络那段时间被系统掉掉，所以配网第①步照常保留（已连跳过、掉了重连）；③手机连在设备
  热点上时扫描照样能用，Wi-Fi 列表拿得到。
- 一处没照抄：「无 4G 信号或信号不佳」是说设备没蜂窝信号，**本设备没有蜂窝模块**，照搬会误导；
  改成「设备本身不联网，需要给它配置一个 Wi-Fi 网络」。
- 改动：state 新增 `connectDeviceHotspot()`；搜索页连上热点后不再自动跳页、出现「连接」按钮
  （失败给「重试连接」）；Wi-Fi 页删掉「已选择设备」行、`hotspotConnected` 为真且 SSID 为空时
  自动弹列表；两条用例随之改写。
- 文档：`PRODUCT_RULES.md` 1.4 整节改为新动线表；`AI_CONTEXT.md` 动线 1/2 同步。
- 交付状态：已推送。**未验证**（本机无工具链）。另记：`widget_test` 端到端用例**先前就已损坏**
  （仍断言已删的「选择设备」页与 `pairing-hotspot-step`），未盲改。

## 2026-09-10（晚，续10）花盆APP 每条退出路径还原 Wi-Fi，并修掉配网成功漏放

- 项目：花盆APP，环境 home，分支 `main`，提交 `16efc92`。
- 起因：产品指出自动连设备热点会让手机没网，要求取消/退出 App 等情况一律把 Wi-Fi 还原。
- 机制：原生 `leaveDeviceHotspot` → 取消 `WifiNetworkSpecifier` 注册 + 解开进程绑定，系统
  随即自动切回已保存的路由器。**原语本来就对，缺的是"保证调到"。**
- 审计出四条漏网，其中一条是**真 bug**：**配网成功不放** —— 凭据交出去后设备立刻关掉热点，
  进程还绑在已消失的网络上，紧接着读设备列表必然失败，正是代码里那句兜底「配网成功，但暂时
  读不到设备信息」的成因。另三条：搜索页连完热点后返回、进了 Wi-Fi 页又退回来（原来只在配网
  真跑起来过时才放）、App 切后台（进程还活着会一直没网）。
- 改动：state 新增 `releaseDeviceHotspot()`（不走 `_guard`、不抛错、可重复调）并在成功路径
  await；两个页面的 `dispose` 与 `paused` 都补上；唯两个不放的时机 —— 配网进行中、系统确认框
  正显示（那时页面也 paused，放等于撤回刚发出的请求）。
- 文档：`PRODUCT_RULES.md` 新增 1.4.1（每条退出路径一张表）；`AI_CONTEXT.md` 同步。
- 交付状态：已推送。**未验证**（本机无工具链）。真机验证重点：返回后是否自动回到原 Wi-Fi、
  切后台回来能否重连、**配网成功后设备列表能否立刻读到**。

## 2026-09-10（晚，续11）花盆APP 确认框只弹一次；补打包失败的 import

- 项目：花盆APP，环境 home，分支 `main`，提交 `736f2d1`（修打包）、`02a38f0`（只弹一次）。
- **打包失败**：`Type 'FlowerpotState' not found`。`device_search_page.dart` 只 import 了
  `app/flowerpot_app.dart`（那里是 `FlowerpotScope`），而 `FlowerpotState` 在 `lib/src/state.dart`。
  已补。顺带把两处本机无法验证的新语法（带 `when` 守卫的模式 switch、记录模式解构）换成
  if 链 + 局部变量，并在 `PRODUCT_RULES` §6 加了「编译不了就自己抓」的自检清单。
- **产品问「为什么还有那个系统框、自动连接不行吗」**：自动连接已做到（App 自己挑中搜到的
  那台、自己发起），但那个框是系统在问是否允许本应用加入该网络，Android 10+ 对所有第三方
  应用必弹、无 API 可抑制。**唯一真能没有框的情形**是该热点已在手机「已保存的网络」里
  （设备开机即自动连上、不经过 App API）；而我们用 `WifiNetworkSpecifier` 连的那次不会被系统
  保存，所以只能由用户在系统设置手动连一次才会变成「记住了」。建议在测试机查「已保存的网络」
  里有没有 `smartlife_…`，以验证智能生活不弹框的成因。
- 顺带修掉**会让框多弹一次**的真问题：判断「是否已连上目标热点」取自 `connectionInfo.ssid`，
  没有定位权限时它读成 `<unknown ssid>` ⇒ 判断成还没连 ⇒ 再发一次请求 ⇒ 第二个框。而
  Android 13+ 门禁里定位权限只是 requested，「给附近设备、拒定位」完全可能。改为原生
  `boundHotspotSsid` 自己记账，不依赖任何权限。
- 交付状态：已推送。**未验证**（本机无工具链）。

## 2026-09-10（晚，续12）花盆APP 改回「用户手动点设备行的连接」

- 项目：花盆APP，环境 home，分支 `main`，提交 `e7603b9`。
- 产品要求回到原来那种：设备列表每行旁边一颗「连接」按钮，手动点，不要自动连接。
- ⚠️ 已向产品澄清：**手动点不会让系统授权框消失** —— 那个框由 `WifiNetworkSpecifier` 触发，
  与「自动发起还是用户点的」无关。但产品直觉有一半对且重要：自己冒出来的框，用户完全不知道
  发生了什么；由用户点触发时框出现在他刚表达意图的那一刻。**收益在时机，不在有没有。**
- 改动：设备行加 `device-search-connect-$index`「连接」按钮替掉箭头；`_maybeAutoOpen()` 只停
  扫描不再自动连接；删掉 11 个随之无用的符号（含 `WidgetsBindingObserver` 与搜索页的网络还原
  —— 本页不再持有连接）；配网页去掉 `hotspotConnected` 与自动弹 Wi-Fi 列表（热点改在点
  「开始配网」那一刻才连，所以进那页时手机还在路由器上、SSID 照常自动带出）。
  `pairViaDeviceHotspot` 三步一行未改，系统框因此只在配网那一刻出现一次。
- 文档：`PRODUCT_RULES.md` 1.4 改为新动线表并写明「手动点不等于没有框」，1.4.1 相应调整。
- 交付状态：已推送。**未验证**（本机无工具链），按 `PRODUCT_RULES` §6 清单自检：括号配平、
  11 个删除符号引用全部归零、删 import 前确认无按类型使用、未引入新语法糖。

## 2026-09-10（晚，续13）花盆APP 搜不到设备 40 秒给指引 + DP 162 探针

- 项目：花盆APP，环境 home，分支 `main`，提交 `e01bc8d`。（提交前确认两仓库均干净已推送。）
- **产品反馈修正了一项产品事实**：`PRODUCT_RULES` 1.5 原写「设备开机就一定处于可配网状态」，
  现加限定 **「只在上电后一段时间内成立」** —— 静置后设备退出配网模式、不再广播热点。
- **「加快频率」走不通**：Android 9 起前台应用每 2 分钟只许 4 次 `startScan`（平均 30 秒一次，
  我们取 32 秒均匀铺满），超了静默返回旧缓存。这是 OS 配额、不是参数。设备已退出配网模式时，
  再怎么排扫描都搜不到。
- 改的是**尽早把正确动作交出去**：原来「重新扫描」要等整个 3 分钟窗口走完；现在 40 秒
  （已真扫两次：0s/32s）还没搜到就换标题「还没搜到设备」、正文说明「设备静置会退出配网状态，
  请断电重启」并立刻给出按钮。重启后热点一定在，下一次扫描就能看见 —— 把「碰运气等重叠」
  换成「确定性对齐」。
- **DP 162 探针**：`PlantConfirmState.fromDp` 把原始值丢了（只认 1、其它归 hidden），新增
  `SmartPlanterDevice.plantConfirmRaw` 保留原文；「更多设备信息」页底部加按钮，点开系统
  `AlertDialog` 列出上报原值 / App 解析结论 / DP 116（162 跟着 116 走）/ 设备名 / devId。
  ⚠️ **正式包里也可见**，测完需决定移除或加开关。
- 交付状态：已推送。**未验证**（本机无工具链），按 §6 清单自检。

## 2026-09-11 花盆APP 「连接」按钮在那一刻就连热点，框不再出现在密码之后

- 项目：花盆APP，环境 home，分支 `main`，提交 `a07820c`。
- 产品反馈「输完 wifi 密码后又弹框授权，很早的版本不需要，查一下 git」。
- **查 git 的结论**：被删的「选择设备」页那颗 `connect-device-$index` 按钮注释原话是
  *Nothing is "connected" here* —— **更早那版的「连接」同样不连热点、只把热点名带到下一页**，
  所以那一版的框也在密码之后。「早期不需要」最可能是当时测试机**已保存过该热点**（保存过由
  系统自动重连、不经过 App API，自然没框）。这条已记入 history，免得以后再找那个不存在的旧实现。
- 但要求本身对：按钮叫「连接」却什么都不连。改成**点「连接」就在那一刻连** —— 框出现在用户
  刚表达意图时；配网第①步检测到已持有该连接会原地跳过（原生 `boundHotspotSsid` 记账，不依赖
  读 SSID 权限），**输完密码不再弹第二次**。
- 连带副作用已解：连上热点后手机离开路由器、SSID 带不出来 ⇒ 趁还在路由器上先抓路由器名带给
  下一页（`PairingArguties.routerSsid` + `_applyCurrentSsid` 回落），用户到下一页仍只需输密码。
- 搜索页同时恢复网络还原（`dispose` / `paused`，正在连的那一刻除外），并加了按行的进行中态。
- 文档：`PRODUCT_RULES` 1.4 动线表重写（框在第 2 步、第 4 步明确不再弹），1.4.1 补退出路径。
- 交付状态：已推送。**未验证**（本机无工具链），按 §6 清单自检。

## 2026-09-11（续）花盆APP 配网全程去掉系统入网授权框 + 纠错

- 项目：花盆APP，环境 home，分支 `main`，提交 `74f826d`。
- 产品两次强调「系统框从始至终都不会出现」并要我核对提交。`git log -S"_joinHotspotForPairing"`
  查出：**`b3d0d09` 是最后一个无框状态，框是我在 `39d29d6` 加回来的**，`78afe2a` / `a07820c`
  只是换了它出现的位置——正是产品说的「改为自动连接的那几次改动」。
- **纠正一个我的错误结论**：加回来的唯一依据是那次 `207220 / 失败 45073ms`（跑满 45 秒、
  全程无框、手机始终在路由器上），我据此判「SDK 不会替我们连热点」。但产品**在那之后**才
  告知「设备静置一段时间会退出配网模式」——那 45 秒里设备很可能早就不广播热点了，连不上一个
  **已经不存在**的热点，超时是必然的，与「SDK 会不会连」无关。**实验被污染，结论作废。**
- 改动：`pairViaDeviceHotspot` 去掉第①步连热点，收敛为 ①`queryDeviceConfigState`（SDK 在这
  里连热点）②`startActivator`；连带去掉 `hotspotRequested`、`releaseHotspot` 参数与
  `hotspot_manual_required` 支；`_releaseDeviceHotspotPairing` 改为**无条件**解一次进程网络
  绑定。搜索页「连接」只选定设备（抓当前 Wi-Fi 名 + 等预取落地后跳页）。
- 文档：`PRODUCT_RULES` **1.2 整节重写为硬性要求**，并专列「⚠️ 不要再凭一次超时把
  `joinDeviceHotspot` 加回来」（错在哪 / 复测前提 / 真要推翻走工单）；1.4 动线表改为无框版。
- 交付状态：已推送。**未验证**。**真机复测必须用刚断电重启过的设备**，否则同一个超时会把
  同一个错误结论再推一遍。

## 2026-09-11（续2）花盆APP 回到能配网成功的路径；授权统一收在「连接」按钮

- 项目：花盆APP，环境 home，分支 `main`，提交 `fbf1f76`（前置检查+诊断）、`03efb05`（回到老路径）。
- **按产品要求查 git，拿到确定答案**：`223bdae^` 是最后一版能配网成功的代码，配网页调
  `state.pairViaHotspot` —— 序列「取令牌 → `_joinHotspotForPairing`（即 `WifiNetworkSpecifier`，
  **App 自己把手机连上热点**）→ `pairWifiDevice`（原流程 TY_AP）」。提交 `223bdae`「配网切到
  新流程，SDK 自己连热点」把这一步换成"指望 SDK 自己连"，**从那以后全是 207220 超时**。
  反复实测证明 **SDK 并不连** —— 这就是「为什么现在超时」的答案。
- 产品给的出路（「假如必须要授权，就在那个按钮上统一处理」）同时满足两件事：配网能成 +
  系统 UI 只在一处出现一次。
- 改动：搜索页「连接」恢复为**真的连热点**（抓路由器名 → `await _prepared` → 连 → 成功才跳页）；
  配网页改回 `pairViaHotspot`，其内部连热点一步会检测「已在目标热点上」而跳过 ⇒ **输完密码
  不再弹框**。新流程代码全部保留，换一处调用点即可回去。
- 另（`fbf1f76`）：失败消息末尾追加「手机在「xxx」(设备热点/不是设备热点)」；配网前做只读
  前置检查，手机不在热点上就**立刻**提示并给「打开系统 Wi-Fi 列表」，不让用户空等 45 秒。
- 文档：`PRODUCT_RULES` 1.2 重写为「系统 UI 只允许出现在一处：搜索页那颗『连接』」，写入 git
  查证结论（这一步不能省）；1.4 动线同步。
- 交付状态：已推送。**未验证**（本机无工具链）。

## 2026-09-11（续3）花盆APP 查证「永远不弹系统框的配网流程」

- 项目：花盆APP，环境 home，分支 `main`，提交 `898841b`。**本轮只查证与记录，无代码改动。**
- 产品给出目标流程（搜索列表 → 点连接 → 输/切 Wi-Fi 密码 → 确认配网，没有多余操作）：
  **该流程结构上就是当前实现**，唯一侵入是第 2 步那一次系统确认框。
- 把最后一条候选查到底 —— **`WifiNetworkSuggestion` 不可用**。Android 官方文档两条原文致命：
  ①「On Android 11 and higher, the user sees a **dialog** if the app is running in the foreground」
  首次在前台仍是对话框；②「The platform **ultimately chooses** which access point to accept」
  应用无法强制立刻连上指定网络，而平台倾向于不切到**没有互联网**的网络。
  另排除 `CompanionDeviceManager`（本身即系统选择弹窗、不授予静默连网能力）与降 targetSdk。
- 涂鸦文档侧：UI 业务包与「设备配网」页对 Android 10+ 限制**一字未提**；其 AP 定义原话反而是
  「**但用户需要手动切换手机的 Wi-Fi 设置**」——涂鸦自己的 AP 标准流程比我们现在**多一步**。
- **真正的零弹框答案在设备端：EZ/SmartConfig**。该模式手机全程留在路由器上、App 广播凭据、
  不需要连热点 ⇒ 零系统 UI。设备开发原话是「**没使用** EZ/SmartConfig」，而「没使用」≠「不能用」
  ⇒ **待设备团队确认固件能否同时开启 EZ**。桥接层 EZ 代码仍在（死代码），启用只需换 `mode`；
  **未经产品与设备团队确认不擅自切换**。
- 临时办法：让用户在系统设置里手动连一次该热点，系统保存后设备一开机自动重连，我们检测到
  「已在目标热点上」全程跳过 ⇒ 此后零框。这也最可能是"以前都不弹框"的真相。
- 文档：`PRODUCT_RULES` 1.2 增补「真正的零弹框只有两条路」与「已排除的（不要再试）」。

## 2026-09-11（续4）花盆APP 加入 EZ 快连配网，与 AP 页面可切换

- 项目：花盆APP，环境 home，分支 `main`，提交 `bf5878f`。
- 产品要求「改一个 EZ 配网模式我测试一下，原来的也备份下，不行就切回 AP」。
- 顺带回答「智能生活用什么模式」：两种都支持，但对 Wi-Fi 设备**默认先走 EZ（快连）**。产品自己
  在 iOS 上的观察正是 EZ —— 「选了一下 WIFI（不是设备），输密码就去配网」，不选设备、不连热点、
  直接广播凭据，这就是"从始至终没有系统框"的原因。
- 改动：新增 `lib/src/tuya/pairing_mode.dart`（`enum PairingMode {ez, ap}` + 运行时开关，
  **默认 ez**，做成运行时开关是为了同一个包里两种都能测）；state 新增 `pairViaEz`
  （取令牌 → `_pairInternal(mode:'ez')`，**全程不调 `_joinHotspotForPairing`** ⇒ 零系统 UI）；
  「连接 Wi-Fi」页加测试开关 `_PairingModeSelector`；搜索页 EZ 模式跳过连热点。
  **原生无需改动** —— `pairWifi`/`activatorFactory` 早有 EZ 分支（`newEZWifiConfigDevActivator`）。
- 测试：mock 加 `hotspotJoins` 计数；`pairing_page_test` 用 setUp/tearDown 钉成 AP（该文件用例都是
  按 AP 写的）；新增 EZ 用例断言 `hotspotJoins == 0` / `tokenCalls == 1` / `pairCalls == 1`。
- 文档：`PRODUCT_RULES` 1.1 重写为双模式，并**修正旧口径**——「永远不考虑 EZ，设备不支持」源自
  设备开发的「**没使用** EZ」，「没使用」≠「不能用」。
- 交付状态：已推送。**未验证**（本机无工具链）。测试前请确认手机连的是要配给设备的那个
  **2.4GHz** Wi-Fi；EZ 失败最可能两个原因：手机不在目标网络上、或固件没开 EZ（需设备团队确认）。

## 2026-09-11（续5）花盆APP 切回 AP、屏蔽 EZ；智能生活截图分析

- 项目：花盆APP，环境 home，分支 `main`，提交 `e43513c`（切回 AP + 截图分析）、`9d48a63`（屏蔽 EZ）。
- **实测结论：设备不支持 EZ/SmartConfig**，入口已全部屏蔽（删 `pairing_mode.dart`、
  `_PairingModeSelector`、两个页面的模式分支与 EZ 用例）；`pairViaEz` 方法体保留仅作备查，
  无任何入口。设备开发原先的「采用 AP-cfg，**没使用** EZ」就此坐实为「不能用」。**不要再提议 EZ。**
- **智能生活截图分析（`docs/配网1.jpg` / `配网2.jpg`）**：配网2「选择Wi-Fi」页副标题写
  「选择**设备工作**Wi-Fi并输入密码」，列表标题「可用Wi-Fi」，每行带锁图标 + 信号强度格数 ——
  正对应涂鸦 `WifiInfoBean` 的 ssid/rssi/sec，是 **`queryDeviceConfigState` 返回的设备视角列表**。
  配网1 那 5 步只有第一行转圈，是整条计划清单。⇒ **智能生活走的是涂鸦「新流程」AP**：
  连上设备 → 让设备扫 Wi-Fi → 用户从**设备扫到的列表**里选 → 输密码 → 配网。
- 由此修正两条旧判断：①不是 EZ（此前据 iOS 观察误判）；②**设备扫到的 Wi-Fi 列表是要展示的**
  （此前口径是"不需要读设备能看到的网络"，截图证明智能生活正是让用户从这份列表里选）。
- 另回答产品「系统弹框能否改成自己页面的样式」：**不能**。该框由系统进程渲染、在应用之外，
  App 既改不了样式也替换不掉；截图那两页是智能生活自己的页面。
- 交付状态：已推送。**未验证**（本机无工具链）。
- **下一步值得试**：照截图把新流程补齐 —— `queryDeviceConfigState` 成功后把设备扫到的 Wi-Fi
  列表展示给用户选、进度页按那 5 步显示。前提是该调用能连上，**必须在刚断电重启过的设备上验证**。

## 2026-09-11（续6）花盆APP 照截图实现新流程（五步进度 + 设备扫到的 Wi-Fi 列表）

- 项目：花盆APP，环境 home，分支 `main`，提交 `b72a950`。
- 依据产品提供的智能生活截图，按其**步骤**实现新流程；**UI 风格保持本项目现有的**
  （产品：「UI 风格不用改，只是改步骤」）。
- 改动：
  - `PairingStage` 三步 → **五步**（连接设备 / 设备找网络 / 设备连路由器 / 云端激活 / 设备上线），
    用词沿用本项目短标签，细节放 `hint`；进度页标题副标题未动。
  - 后三步由 `startActivator` 的 `onStep` **真实驱动**；前两步由 `connectDeviceForPairing` 覆盖
    （列表拿回来即「设备找网络」完成，成功后阶段留在 `deviceScanning`）。
  - 搜索页点「连接」改走 `connectDeviceForPairing()`（SDK 自己连，App 不碰
    `WifiNetworkSpecifier`），期间整页盖进度视图，标题仍是「搜索设备」；新增取消。
  - 连接 Wi-Fi 页的网络列表改为 **`state.deviceWifiNetworks`**（设备扫到的，按 rssi 画格数），
    「刷新」= 让设备重扫；进页面未选网络时自动弹出列表（只弹一次）；配网改回
    `pairViaDeviceHotspot`。
  - `PRODUCT_RULES` 1.4 按新流程重写，写明两条路径的切换点。
- **AP 原流程完整保留**，两处调用点都写了注释指路，随时可切回（`223bdae^` 那版能配成的路径）。
- 交付状态：已推送。**未验证**（本机无工具链）。
- ⚠️ **复测必须用刚断电重启过的设备** —— 此前三次 45 秒超时（`207220`）都可能撞上设备已退出
  配网模式。请带回：有无系统弹框 / 进度停在哪一步 / 失败消息整行 / logcat 的 `pairing step: …`。

## 2026-09-11（续7）花盆APP 新流程全程嫁接给 SDK：清掉会误伤它的门禁与死 UI

- 项目：花盆APP，环境 home，分支 `main`，提交 `7ea483b`。
- 产品澄清：新流程**也包括把「连设备」整件事嫁接给涂鸦 SDK，不用弹框授权设备**。
- 核对当前动线：App 侧已经一次都不调 `WifiNetworkSpecifier`。但发现两处残留会碍事：
  1. `pairViaDeviceHotspot` 开头那道硬门禁（不在设备热点上就抛 `not_on_device_hotspot`）
     是为「没有任何东西连热点」的旧形态写的；新流程由 SDK 连，而该判断依赖
     `connectionInfo.ssid`——没有定位权限时读成 `<unknown ssid>`，**会把新流程直接拦死**。
     已降级为**纯诊断**（只写进失败消息末尾的「手机在「xxx」」）。
  2. 随之永远触发不到的「打开系统 Wi-Fi 列表」引导 UI，连同 `_needHotspotHint` /
     `_openWifiPanel` / `notOnHotspotCode` / 失败页那条映射一并删除，底部按钮回到单层。
- **自检结论**：UI 只调 `connectDeviceForPairing` / `pairViaDeviceHotspot` / `probeWifi` /
  `stopDevicePairing` / `cancelPairing` / `prepareForPairing` / `releaseDeviceHotspot`，
  **七个都不触达 `_joinHotspotForPairing`**；`pairViaHotspot` / `connectDeviceHotspot` 仅作
  AP 回退路径保留，两处调用点注释写了怎么切。
- 文档：`PRODUCT_RULES` 1.2 按定稿口径重写，并列出「当前动线上唯一允许调的 state 方法」。
- 交付状态：已推送。**未验证**（本机无工具链）。

## 2026-09-11（续8）花盆APP 给 SDK 留扫描配额 + 失败原文打到页面

- 项目：花盆APP，环境 home，分支 `main`，提交 `d7d48c8`。
- 现象：第一步「连接设备」卡几十秒后退回搜索页，中间提示 `time out`。
- **新假设（具体且可修）**：`startScan` 配额**按 UID 算** —— 涂鸦 SDK 跑在我们进程里，与搜索页
  **共用** 4 次 / 2 分钟。原来 32 秒一次真扫两分钟正好用满；用户紧接着点「连接」，SDK 想扫一次
  找热点却被限流，**在等一个永远不会来的扫描结果广播**，于是挂到超时——症状完全吻合。
- 改动：搜索页新增扫描预算 `_quotaReservedForSdk = 2`（自己最多 2 次/2 分钟、62 秒一次），
  `_ownScans` 如实记账且**不清零**（配额由系统按时间回补）；预算用完改读缓存。
  `connectDeviceForPairing` 超时 60s → 35s。
- 按产品要求**把错误原样打到页面**：失败时把「原始码 + 原文 + 用时 + 手机当时连的网络」拼进
  异常并 `debugPrint` 一行；搜索页连同【错误码】显示，且**长按可复制**。
- 文档：`PRODUCT_RULES` 记下「搜索页必须给 SDK 留扫描配额，不要改回 0」。
- 交付状态：已推送。**未验证**（本机无工具链）。

## 2026-09-11（续9）花盆APP 失败文案改为事实在前；原生每步打日志

- 项目：花盆APP，环境 home，分支 `main`，提交 `d242aa8`（+ tag 修正）。
- 产品反馈页面上只看到我那两条"最常见原因"，且**「感觉不是这个问题」**——说明把猜测排在最前
  是错的，真正的诊断被挤到看不见的地方。
- 改动：
  - 失败文案**事实在前**：第一行即 `【错误码】涂鸦原文｜用时 Xms · 手机在「Y」(是否设备热点)`，
    建议缩成一行放最后；该段**长按可复制**。
  - `connectDeviceForPairing` 把诊断抽成 `_connectDiagnostic()`，**非涂鸦异常**（反射签名对不上、
    平台没实现）也一并带上——那类问题最需要看到原文。
  - 原生 `apQueryDeviceWifi` 每步打日志（tag **FlowerpotTuya**）：`begin` / `activator=…` /
    `builder ok` / `wifi before` / `handed to SDK, waiting for callback` / `success|error … wifi now`，
    并记耗时；新增 `currentSsidForLog()`（读不到就写"(读不到)"，不猜）。
    用来分辨「配网器没建起来」「反射签名对不上」「调出去了但回调永远不来」——三种修法不同。
  - `PRODUCT_RULES` 新增 4.1「配网排障：先看事实，别先猜」。
- 交付状态：已推送。**未验证**（本机无工具链）。

## 2026-09-11（续10）花盆APP 涂鸦官方回复定案：连热点是 App 的活；日志直接上屏

- 项目：花盆APP，环境 home，分支 `main`，提交 `9449e4e`。
- **涂鸦 SDK 官方回复**给出 Android AP 六步，**第 2 步写明「连接热点：App 调用系统 API 自动连接
  设备热点」** —— 连热点是 **App** 的活，不是 SDK 的。至此四条独立证据指向同一件事：
  ①官方回复 ②官方 AP 文档定义「用户需要手动切换手机的 Wi-Fi 设置」 ③git（`223bdae^` 有这步能成、
  `223bdae` 删掉后全是 `207220`） ④四次实测失败时手机始终在路由器上。**「SDK 会自己连」作废。**
- 改动：搜索页 `_connectAndOpen` 按涂鸦顺序 ①预取 Token+安全配置 → ②`connectDeviceHotspot`
  （App 连热点，**系统框只在这一刻出现一次**）→ ③`connectDeviceForPairing`（让设备扫 Wi-Fi）
  → ④跳选网络页。**与涂鸦步骤表有一处有意偏差**：它把取 Token/安全配置排在连热点之后，那样
  走不通（连上热点就没外网），我们提前到搜索页预取。
- 产品「不看 logcat，把日志打到页面上」：原生新增 `trace()`（`Log.i` 照打 + 推给 Dart）；
  repository 加 `pairingLogs`；state 收集（每次清空、留最近 20 行）；搜索页失败时画
  `_PairingLogBox`（等宽、左对齐、**长按复制**），可直接截图。
- 失败文案改为「事实在前、猜测在后」。`PRODUCT_RULES` 1.2 重写为「以涂鸦官方步骤为准」。
- 交付状态：已推送。**未验证**（本机无工具链）。

## 2026-09-11（续11）花盆APP 连热点只走静默连接、不兜底；日志直接上屏

- 项目：花盆APP，环境 home，分支 `main`，提交 `ec6a7f0`、`e861aff`。
- 涂鸦回复称智能生活用 `WifiManager#connect()` 静默连接、系统不弹框。**我的判断仍是它属
  `@SystemApi`（需 `NETWORK_SETTINGS`，signature|privileged），普通应用拿不到**——这与上次
  `ThingSmartHotspotCredentialKit`（经查系编造）是同一类。但与其争论，不如在真机上跑一次。
- 产品口径「不要退回、不要给兜底」：`joinDeviceHotspot` **删掉整段 `WifiNetworkSpecifier`
  路径**，失败不再偷偷退回（那会弹出产品不要的框，还会掩盖结论）。
- `silentConnect()` 失败时返回**原因原文**：拿不到 WifiManager / Wi-Fi 没开 / 反射找不到方法
  （并列出该类上**所有 connect 重载**）/ 调用抛异常（类名+message）/ 调用成功但 2.5 秒内没关联。
  等待上限 2.5 秒，远低于 ANR 阈值。
- **日志直接打到页面**（产品：不看 logcat）：原生 `trace()` 同时 `Log.i` 与推给 Dart；
  `state.pairingLog` 收集；搜索页失败时画 `_PairingLogBox`（等宽、长按复制），可直接截图。
- 已核实清单里 `CHANGE_WIFI_STATE` / `ACCESS_WIFI_STATE` / `ACCESS_FINE_LOCATION` /
  `NEARBY_WIFI_DEVICES` **都已声明**，失败不会是权限缺失。
- 文档：`PRODUCT_RULES` 新增 4.0「连热点：只走静默连接，不兜底」。
- 交付状态：已推送。**未验证**（本机无工具链）。

## 2026-09-11 花盆：接入扩展 SDK 的 ThingActivatorCoreKit，并修掉「失败回调根本没接上」

- 涂鸦两条回复拆包核实，**一真一假**：
  - ✅ 「Flutter 场景下必须用 `ThingActivatorCoreKit`」——真。`ThingActivatorCoreKit` /
    `IThingActiveManager.startActive` / `ThingDeviceActiveBuilder` /
    `ThingDeviceActiveModeEnum`（含 `AP`、`EZ`）全部从 AAR 实拆确认；而且
    `thingsmart-activator-core-kit` 本来就是 `thingsmart-expansion-sdk:7.8.0` 的传递依赖，
    不用加任何东西。已接成第三套配网路径 `pairViaActivatorKit`。
  - ❌ `IThingOptimizedActivator.startAPConfig(...)` + `WifiManager#connectSta()`——编造。
    官方文档里该接口只有 `queryDeviceConfigState` / `startActivator` /
    `resumeAPConfigWifi` / `stopActivator` / `onDestroy`；`ApHandlerBean` 是
    `resumeAPConfigWifi` 的参数；Android 没有 `connectSta`。
- **修掉一个会吞错误的 bug**：扩展 SDK 的失败回调叫 `onActiveError`，而通用回调代理只认
  `onError` / `onFailure`，所以失败时原生什么都不报，Dart 侧只能等自己的超时——页面上就是
  一条没有成因的「超时」。已补 `onActiveError` / `onActiveLimited` / `onFind` / `onBind`，
  并让代理同时实现 `IThingDeviceStatePauseActiveListener`，把「密码错 / 连不上路由器」的
  暂停状态也原文报出来。
- 查到了关键一句官方口径：**只有「新流程 + 新设备固件」这条路上 SDK 才会自己连热点**
  （`docs/reference/tuya-ap-mode-android.md:216`），经典 AP 流程文档开头写的是
  「用户需要手动切换手机的 Wi-Fi 设置」，iOS 时序图写的是「App 引导用户连接到设备热点」。
  下次问涂鸦只问一句：我们这台设备的固件，`queryDeviceConfigState` 会不会自己连热点。
- 文档：`PRODUCT_RULES` 新增 5.1「外部给的 SDK API 先拆包核实再写代码」（含 4 次不存在
  API 的台账、`strings -n 2` 的坑）；新增
  `docs/history/2026-09/2026-09-11-activator-core-kit.md`。
- 交付状态：已推送（`1b77118`、`61da15c`）。**未验证**（本机无 Flutter/Dart/Kotlin 工具链）。

## 2026-09-11 花盆（续）：静默连接判死，改走 WifiNetworkSuggestion → WifiNetworkSpecifier

- 真机两次跑完，`WifiManager#connect()` 这条路**判死**：方法存在、反射调用不抛异常、但
  注册进去的 `ActionListener` **一个回调都没来**，且 `addNetwork()` 返回 **-1**。
  ⇒ 本应用没有 `NETWORK_SETTINGS` 特权，涂鸦「智能生活用 `WifiManager#connect()` 静默连接」
  对第三方应用不成立。探针代码已删（结论已拿到，留着是死代码）。
- 按产品指定接入 `WifiNetworkSuggestion`（「我是安卓 10 就用这种」）：状态码翻成人话打到
  页面，等 20 秒、每秒打一行当前 SSID；连上就零系统框，没连上撤掉建议让位给
  `WifiNetworkSpecifier`（Android 10+ 唯一能按需连"没有外网的指定热点"的公开 API，系统框
  按 §1.2 收在「连接」按钮上、只出现一次）。
- 建议是进程外状态，退出时必须 `removeNetworkSuggestions`，否则用户退出 App 后系统还会继续
  往没外网的热点上连（违反 §1.4.1）。
- 文档：`PRODUCT_RULES` §4.0 整节重写；§5.1 新增「外部 SDK API 先拆包核实」。
- 交付状态：已推送（`461748f`、`747d871`）。**未验证**（本机无工具链）。

## 2026-09-11 花盆（结案）：涂鸦官方确认「零系统框」在 Android 10+ 不可行

- 涂鸦书面回复四条：① 第三方 App 无法用 `WifiManager#connect()` 静默连接（需
  `NETWORK_SETTINGS`，不可申请）；② **`WifiNetworkSpecifier + requestNetwork()` 是唯一可行
  路径，系统授权框无绕过方案**；③「SDK 自动连热点」只适用于 TuyaOS ≥3.6.1 固件 + 智能生活
  App（预置/白名单应用）；④ 文档里「SDK 会在指定时间内自动连接」指**设备端行为**，不是手机侧
  静默连接。
- **第 4 条就是 `223bdae` 返工的根因**——当时把它读成"手机侧 SDK 会自己连"，删掉了连热点这
  一步，之后全是 `207220` 超时，来回折腾好几天。第 3 条解释了为什么照抄智能生活不成立。
- 代码：删掉 `WifiNetworkSuggestion` 整条路（前提已被官方否掉，留着只在配网关键路径上白等
  十秒，而设备静置会退出配网模式，直接降低成功率）；`joinDeviceHotspot` 直接走
  `joinViaSpecifier`，涂鸦四条原文抄在调用点上方防止后人再"优化掉"这一步。
- 回复末尾两处 artifact 归属不准，已拆包核对记下：`thingsmart-activator-core-kit` 里**没有**
  `IThingOptimizedActivator` / `ThingApActivatorBuilder`（在 Home SDK 里）；7.5.1 只有
  `THING_*` 没有任何 `TY_*`。
- 文档：`PRODUCT_RULES` §4.0 整节重写并置顶官方原文；提问稿
  `docs/reference/tuya-question-ap-hotspot-join.md` 补回复全文。
- 交付状态：已推送（`5e17c4f`、`f7928ec`、`b2e87d8`）。**未验证**（本机无工具链）。

## 2026-09-11 花盆（收尾）：把那一次系统授权框做成预期之内的一步

- 没有新增"引导页"——在系统框前面再加一层自己的弹框等于两个框、更烦。改成三处文案 + 一条记账：
  ① **按钮正上方**预告「系统会问一次…只在这一步问一次，后面输密码、配网都不会再弹」（位置选
  在按钮正上方而非页面顶部，离动作最近才会被读到；手机已在设备热点上时这行不出现）；
  ② 等待期间把进度页副标题换成同一口径（系统框盖在进度页上，点完框消失后这页是用户看到的第一
  屏，原来那句「预计 10-30 秒」答不上他心里的问题）；③「取消」不是故障，`hotspot_join_cancelled`
  单独给话术，不再把"断电重启设备"推给他；④「只弹一次」靠原生 `boundHotspotSsid` 记账复用。
- 文档：`PRODUCT_RULES` §1.2「系统 UI 的位置」写全这四条并指向 §4.0 的官方结论。
- 交付状态：已推送（`08680ab`）。**未验证**（本机无工具链）。
- 遗留（与本轮无关，早前就记着）：`test/widget_test.dart` 仍断言已删除的「选择设备」页
  （`请选择需要连接的设备` / `connect-device-0` / `pairing-hotspot-step`），跑测试必红；
  设备详情页的 DP 162 探针按钮测完要删。

## 2026-09-11 花盆：OTA 升级弹框改为贴底

- 产品：「OTA升级的弹框底部定位就行不要在中间」。
- 改了动线上**两个**弹框：「检查更新」（`firmware-update-dialog`）+ 升级进度
  （`ota-progress-dialog`）。只改后者会让点完「立即更新」从居中跳到底部，更难看。
- 只改位置、不动样式：各加 `alignment: Alignment.bottomCenter` 与 `insetPadding`，底边取
  `viewPadding.bottom + 16`（全屏手势机型底部有 home indicator，贴着会被压住）；左右留边、
  圆角、`maxWidth: 327`、所有 key 都保留。
- 自己踩的弯路：第一版把进度层改成了 `showModalBottomSheet`——那会拉成满宽、顶部切成直角，
  等于重做视觉，不是"换个位置"。已回退，并写进 `PRODUCT_RULES` §4.2 禁止。
- 未动：APP 版本更新弹框（不是固件 OTA）、设置项选择表单（本来就贴底）。
- 交付状态：已推送（`2d99c5a`）。**未验证**（本机无工具链）。

## 2026-09-11 花盆：配网回到最稳定那一版（净删 1388 行）+ 搜索频率提上来

- 产品口径：安卓绕不开弹一次系统框，那就还原回最初的**三步进度**，保留「先连设备、后输密码」
  的顺序，删掉多余代码，要最稳定最简洁。
- **四条走不通的配网路径全删**，只留 git 里最后一版配成功的 `pairViaHotspot`（取令牌 → 连热点
  → `pairWifiDevice`，标准 AP）：EZ（实测设备不支持）、涂鸦「新流程」
  （`queryDeviceConfigState`，前提"SDK 自己连热点"已被涂鸦书面否掉）、扩展 SDK
  `ThingActivatorCoreKit`（同上）、`WifiManager#connect()` 静默连接与 `WifiNetworkSuggestion`
  （真机判死）。连带清掉仓库层、mock、原生 handler、死字段与 EZ/双模常量。**净删 1388 行。**
- `PairingStage` 五步回三步。第一步的说明文案原本就是「系统若弹出连接热点的确认框，请点
  「连接」」——与"允许弹一次"的结论天然一致。
- 顺序不回退：路由器名在连热点**之前**抓好（`routerSsid`），下一页只需输密码；「切换」弹层回到
  手机扫到的列表。
- **搜索频率跟着提**：新流程删了之后没有东西再跟我们抢 `startScan` 配额，SDK 预留 2 → 1，
  真扫 62s → **42s**，`_stalledAfter` 40s → 48s（挪到第二次真扫之后）。最坏发现延迟降 20 秒。
  不降到 0：省下的 10 秒换不回一次配网卡死。
- 顺手合并了两处层层叠加、互相矛盾的注释/文档段（`_forceScanGap` 与 `PRODUCT_RULES` §2）。
- 文档：`PRODUCT_RULES` §1.2、§1.4、§2 重写；新增
  `docs/history/2026-09/2026-09-11-pairing-back-to-one-path.md`。
- 交付状态：已推送（`aef6ccd`、`d065891`）。**未验证**（本机无工具链）。
- 遗留：`test/widget_test.dart` 仍断言已删除的「选择设备」页（早就存在，跑测试必红）；
  设备详情页 DP 162 探针按钮测完要删。

## 2026-09-11（晚）花盆：「零系统框」终审 + 删假延时 + 搜索到系统上限

- 产品要求核查「早期有一版全程没框、只是 Wi-Fi 名不对」。翻了两天 40 个配网提交：那版
  （`78afe2a` 前后）把连热点交给涂鸦新流程 `queryDeviceConfigState`，而它根本不连——
  **没框和 `207220` 是同一件事，从未配成过，不是基线**。Wi-Fi 名 bug 现版已修。
- 零系统框技术上有一条：系统 Wi-Fi 面板 + 标准 AP（从没完整试过）。但步骤更多、连接归系统
  持有会被中途切回路由器、还冒「无法访问互联网」通知。**产品拍板：保留一次系统框。**
- 删 `_pairInternal` 第三步 1–2 秒随机假延时（SDK 成功回调时设备已在云端）；核实成功路径
  `stopActivator → unbindProcessNetwork` 会放热点。
- 搜索页：SDK 扫描预留 1 → 0，真扫 42s → **32s**（系统上限），stall 提示 40s（`febe84a`）。
  将来若重引入任何「SDK 自己扫描」路径必须把预留改回 ≥1，代码与 §2 都写了。
- pubspec `1.0.0+1 → +2`，此后每包 bump；关于页版本硬编码，`package_info_plus` 待办。
- 交付：已推送（`febe84a`、`a0aa3bf`）。**未验证**（本机无工具链）。

## 2026-09-11 相册小程序：上线前屏蔽调试台入口（APP 侧本来就已屏蔽）

- 调试台 `subpackages/device/debug` 能对设备发任意 BLE 指令（含 `0x12` 删图、覆盖全局传输
  参数）且未接 i18n。**查到两条入口**：绑定页顶部「🔧 硬件联调调试台」卡片，以及**附近设备
  列表每行的 `bindlongpress="openDebug"`——隐藏入口，只改 wxml 会把它留在线上。**
- 改法：按环境版本关，不删代码。沿用项目已有口径 `envVersion === 'release'`
  （`utils/request.js` 判 mock 同一条），抽成 `utils/system.isReleaseEnv()`，**取不到环境
  信息按正式版处理**。开发版/体验版联调不受影响。三道拦截：`wx:if` 不渲染 → `openDebug()`
  开头拦截（兜长按那条）→ `debug.js onLoad` 正式版 `navigateBack`（兜分享卡片/扫码）。
- **相册 APP（Flutter）无需改动**：`bleDebug` 已是双重 `kDebugMode` 门禁（入口卡片 + 路由），
  绑定三态共用同一组件。另有「投屏性能自检」页（设置→更新 BoltStar→连点版本号 7 次）刻意在
  正式包保留，只读诊断不发写指令，是 iOS 正式包里唯一能自证连接间隔的手段，**未动，待产品定**。
- 验证：`node --check` 过；`node --test` 57/58，唯一失败的 `token-page-layout` 经 stash 复跑
  确认为**既有破损**（token 页 wxss 缺一条规则），与本次无关。⚠️ 未在开发者工具/真机验证
  环境版本，记录里附了开发版/体验版/正式版三档自检清单。
- 交付：photo-album `8843bdf`。

## 2026-09-11 花盆：修我自己造成的打包失败 + DP 162 改布尔

- **打包报错 `MainActivity.kt:34 Expecting a top level declaration`（几十条）是我上一轮删代码
  造成的**：删除脚本的 `cut()` 保留 `s[:index+1]`，那个 `+1` 本是为"匹配串以 `\n` 开头"设计
  的，而那一处匹配串以 `/**` 开头，于是留下一个 `/`，与插入文本的 `/**` 拼成 **`//**`** ——
  行注释让整个 KDoc 块降级，块里每一行都成了顶层裸文本。已改回。同批残留（单空格空行 1 处、
  5 空格缩进的 `private fun` 3 处）一并清掉。
- **上一轮静态自检为什么没抓到**：查的是括号配平、被删符号残留、枚举引用——`//**` 这三项
  全不触发。已补进 `PRODUCT_RULES` §6：数 `/**` 与 `*/` 是否相等、`//**` 是否为 0；脚本删
  代码的匹配串一律以 `\n` 开头。
- **DP 162 `plant_confirm` 由数值改布尔**（产品：0→false 不弹、1→true 弹）。原 `fromDp` 遇到
  `true` 会走 `int.tryParse('true')` → null → 归 `hidden`，**引导窗永远不弹且不报错**。改成
  先认 `bool`，再保留数值/字符串兜底（两种固件会并存一段时间）。`dpValue` 随之 `int` → `bool`。
- 交付：flowerpot `e3d3ae0`。**未验证**（本机无工具链）——打包请先 pull。

## 2026-09-11 相册小程序（追加）：调试台入口改为只放行开发版，体验版一并屏蔽

- 产品追加口径：「只要开发版可以看到就行，体验版也屏蔽入口，包括正式版。」
- 判定从「拦正式版」改成「只认开发版」：`isReleaseEnv()` → `isDevEnv()`，
  `envVersion === 'develop'` 才放行，`trial` 与 `release` 一律拦；**取不到环境信息返回 false**
  （按"不是开发版"处理）。`isReleaseEnv` 随之删除（只有这三处用过，留着是死代码）。
- 理由写进文档：体验版是要发给外部人试用的，调试台能 `0x12` 删图、能覆盖全局传输参数，
  发出去一样是事故。开发版含微信开发者工具，日常联调不受影响。
- 三处调用点同步（`bind.js` 的 `showDebugEntry` 与 `openDebug()` 守卫、`debug.js` 二次拦截）。
- 验证：`node --check` 过；`node --test` 57/58（唯一失败仍是既有的 `token-page-layout`）。
  ⚠️ 自检清单改成三档表格，**体验版那档必须真发一个体验版才能验证 `envVersion === 'trial'`**。
- 交付：photo-album `6cf4170`。

## 2026-09-11 花盆：第二轮打包失败修复 + 加 Kotlin 悬空引用检查器

- 同一批删除的另外两处漏网：
  - `currentSsidForLog` 夹在 `[optimizedActivator KDoc, startActivator)` 这一刀区间里被一起
    删掉，连热点那条路还有两处在用。已恢复。
  - `requested` 随「只留 AP 模式」的 `when` 分支删掉，但 `startActivator` 后面两处在用。
    **没把变量加回来**，而是顺着 AP-only 改干净：诊断串写死 `ap`；绑定改无条件——原来那句
    `if (requested == "ap")` 恒真，且万一 Dart 漏传 mode 会**静默跳过绑定**（凭据发不到设备
    还不报错），留着是陷阱。
- **根因是自检项不够，不是手滑**：三次失败（`//**`、`currentSsidForLog`、`requested`）都在
  同一轮大删除之后，而括号配平 + 被删符号 grep + 枚举引用检查**三次全部放过**。
- 新增 `tools/kt_dangling_refs.py`：① 块注释配平 / `//**`；② **按函数作用域**找「用了但在可见
  范围内没声明」的标识符。作用域这点是踩出来的——第一版全文件比对，`requested` 在别的函数里
  声明过就被漏掉，改成「统计文件级声明时先挖掉所有成员函数体」才抓到。
- 检查器已自验：坏版本报出全部 3 处、零误报；当前版本与 `FlowerpotApplication.kt` 均 OK。
  写进 `PRODUCT_RULES` §6：改完 Kotlin 必须跑一遍。
- 交付：flowerpot `2b0a4b8`。**仍未编译**（本机无 Kotlin 工具链）——请 pull 后重新打包。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 离线门禁 + 全局联调日志 + 帮助中心富文本

- **先修一个会炸的回归**：`FlowerpotState._publishDps` 在调自己而不是 `_repository.publishDps`。
  上一轮把各调用点的 `_repository.publishDps(` 批量改成 `_publishDps(` 时，**方法体内那一行也
  被改掉了**，于是任何一次 DP 下发都无限递归——开关、校准、选植物、动画全废。教训同上一条：
  批量替换要把「定义自身」排除掉，替换后回看定义处。
- **设备在线门禁（产品新需求）**：判断收口到 `FlowerpotState.isDeviceOnline` 一处；
  `_publishDps` 拦「认识且确实离线」的设备（刚配网完还没进列表的查不到，那种照常发，否则会
  把配网收尾的写操作一起拦掉），抛 `device_offline`；页面侧 `device_online_guard.dart` 的
  `ensureDeviceOnline` / `showDeviceActionResult` 统一提示「设备已离线」并 `popUntil(isFirst)`
  退回列表页（列表页就是 shell 首页，不另 push `/devices/list`，免得栈里两个列表）。
  19 处手写的 `showAppMessage(context, result.message, …)` 统一换成 helper——**页面漏加门禁时
  指令也发不出去、提示也不会漏**。
- **通用做法：逐页插控件插不动就往上挂一层**。联调日志框要「所有内容多的页面都有」，逐页往
  `children` 里插试过一轮，十个候选页里三个结构对不上、还容易落进嵌套列表。改成挂在
  `MaterialApp.builder` 的浮层 + `navigatorObservers` 的路由观察者：**一处改动覆盖全部页面，
  不动任何页面布局**，新增页面只加一行路由映射。注意 `Stack` 要 `fit: StackFit.expand`，
  否则 Navigator 拿 loose 约束会塌；`didPush` 里不能直接 `notifyListeners`，要推到
  `addPostFrameCallback`。
- **后台富文本进 App 要按标签渲染**：帮助中心正文是 wangEditor v5 存的 HTML，原来直接
  `Text()` 就把 `<p>` 显示给用户了。没引第三方库——wangEditor 的输出标签集合很小且固定，
  自己写了 `AppRichHtml`（段落/标题/粗斜体下划线删除线/行内 style 颜色字号/对齐/有序无序
  列表含嵌套/引用/分割线/链接/图片/pre code/表格行/HTML 实体），认不出的标签当透明容器。
  同批把 `HelpCenterPageModel.figma` 的静态兜底删了，没配就空态。
- **没有 Dart 工具链时怎么验解析器**：本机与 nas 都没有 Flutter/Dart。新增
  `tools/html_blocks_sim.py`，把解析器的控制流（标签栈、列表符号传递、空块裁剪）按同样算法
  转写成 Python，拿真实 wangEditor 输出跑 9 组样例——这比「看着像对」实在得多，也留给后面改
  解析器的人用。样式那半是纯查表，没转写。
- 交付：flowerpot `8256827`（已 push）。`flutter analyze` / `flutter test` **未跑**，
  **未真机验证**；新增 10 个 Dart 单测待有工具链的环境执行。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 打包失败的 4 个编译错误 + Dart 跨类引用检查器

- Windows 侧 `assembleRelease` 报 4 处，都是本机没工具链没拦住的：
  1. `getProductPlantDetail` 里 `json['retData']` —— `ApiClient.getJson` **已经拆过信封**
     （retCode 非 200 直接抛，成功时 `return body['retData']`），多取了一层；而且它的静态
     类型是 `Object?`，`[]` 根本没定义。**通用教训：先看清楚 client 到底返回信封还是净荷。**
  2. 调试行留在了 StatelessWidget 里，却读 State 的 `_loading` / `_detail`。
  3. 可空的 `id` 同时喂给 `plantMissing(String?)` 和 `deviceById(String)` 两个签名不同的方法。
- **新增 `tools/dart_dangling_refs.py`**，思路同 `kt_dangling_refs.py`：Dart 的 `_foo` 是库
  私有，类体里光秃秃的 `_foo` 只能解析到本类 / 同文件父类的成员、局部变量或库级声明，所以
  「它是**别的类**的成员而本类和库级都没有」必错。只报这一种，力求零误报。自测方式也一样
  ——拿改动前的坏文件跑，**报出的行号与编译器完全一致**，全库 281 文件零误报。
- **仍然查不出类型错误**：括号配平、字符串闭合、跨类引用三个脚本加起来也只是词法/作用域层面。
  上面第 1、3 条只能靠人看签名，已一并写进 `docs/PRODUCT_RULES.md`，提醒动手前先 grep 签名。
- 交付：flowerpot `c6189bc`（已 push）。仍未编译验证，请重新打包。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 今日养护横排间距与轮播间隔

- 图标 → 文字间距 16 → 8；**有植物 / 没植物两支共用同一个常量**，只改一边的话切换状态时
  文字会横向跳（同一张卡的两个状态，间距、内边距、高度都得对齐——这是第三次栽在这上面了）。
- 轮播间隔 5 秒 → 8 秒。注意这和上一轮的「滚动速率慢一点」（切换动画 420ms → 900ms）是
  **两件不同的事**，代码注释里已经写明，免得下次又改错那一个。
- 轮播用例同步改成 8 秒。交付：flowerpot `2e49473`（已 push）。未编译验证。

## 2026-09-12 | flowerpot-web | SSH 开发机 | main | 产品表单「广播ID」改名「涂鸦产品ID」

- 新增 / 编辑 / 详情三个页面共用 `template/DetailForm.vue`，改一处三处都变：label、placeholder、
  必填提示统一改成「涂鸦产品ID」，输入框下加一行备注说明沿用旧的 `broadcastId` 字段。
- **只改文案不改字段**：`prop` / `v-model` / 提交字段仍是 `broadcastId`，后端与 App 都没改。
  模板和 `getData()` 两处注释都写明了，防止后面有人「顺手统一一下字段名」。
- **没有 lint 脚本时的轻量校验**：这个仓库 `package.json` 里只有 `vite build`（太重）。改用仓库
  现成依赖——`@vue/compiler-sfc` 的 `parse` + `compileTemplate` + `compileScript` 跑改动的 SFC，
  `sass.compileString` 编译 scoped 样式块，两项都过。可复用到任何 Vue SFC 改动上。
- ⚠️ **留了一条跨项目风险**（未改代码）：App 侧 BLE 扫到的 `getProductId()` 是**广播 ID**
  （实测 `ehbx83xdh9jkmxvz`），不是涂鸦平台产品 ID（`yciq4kssu1fv8umn`）。当前这款靠本地常量
  兜底不受影响，但**以后新增产品若按新文案填平台产品 ID，App 搜索页会配不上那台设备**。
  要么继续填广播 ID，要么后端加字段、App 两个都比——待产品拍板。
- 交付：flowerpot-web `c0891e9`（已 push）。未起开发服务器、未在浏览器确认效果。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 产品ID口径、植物/FAQ 新参数、历史体检、162 重弹

- **后台把 `broadcastId` 改存平台产品 ID 之后，App 搜索还认得出设备**：靠的是本地常量
  `TuyaConfig.broadcastId`（`ehbx83xdh9jkmxvz`，设备广播里的值）。受影响的是「后台新增产品、
  App 不发版就能识别」那条路——后台清单现在给的是平台产品 ID，和广播值对不上。要恢复得让
  后端单独存一个广播标识字段。已在代码注释里标明那个本地常量**不能删**。
- 植物详情接口改成 `tuYaRemark` / `id` 二选一，**优先涂鸦标识**（DP 116 报的就是它，且不重复），
  只发其中一个；FAQ 列表加 `broadcastId` 筛选。
- 植物详情页的「确认选择」按钮**不自己下发**，只 `pop(true)` 回选择植物页执行——添加/更换两种
  跳转、防重复点击、结果提示只写一遍。**通用做法：新入口复用旧流程时，让新入口只回传意图。**
- **「A 有数据 B 没有」先分清数据源**：需水状态没历史，是因为本 App 读的是设备上报的裸 DP
  131–139，而智能生活 APP 读的是涂鸦**付费云端统计**——两边可以同时成立。本机没设备，加了
  `historyDiagnostics` 把每条历史 DP 的原始长度和解出点数打进页面日志框，先取证再定位。
- **DP162 弹窗的触发依据换到第三版**：①「只要 pending 就弹」→ 重建就重弹；②「false→true
  跳变才弹」→ 返回键关掉后 162 一直是 true，再也不弹；③ 现在按**上报次数**触发——
  `DeviceUpdate` 带上本次报文的 `changedDps`，只有真的报了 162 才计数。**教训：区分「状态是
  true」和「这次报文带了它」，前者会被无关重建放大。** 计数必须在状态合并之后再加，否则页面
  会拿旧状态判定「不用弹」把上报吃掉。两条新测试分别守住①和③。
- 交付：flowerpot `7ddcc2f`（已 push）。未编译、未跑测试、未真机验证。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 在线状态不及时、去静态兜底、OTA 弹层

- **「关机了 App 还显示在线」先查是不是自己改坏的**：`git diff e49c03b..HEAD -- lib/src/tuya/ android/`
  证明本轮只给 `DeviceUpdate` 加了 `changedDps`，`online` 解析和 Android 侧一行未动。
  **通用做法：被问「是不是你改出问题了」，先用 diff 划清范围再谈原因，不要急着认也不要急着否。**
- 真因：涂鸦 SDK 确实有 MQTT 心跳，App 也挂在 `IDevListener.onStatusChanged` 上，但
  **切后台 / MQTT 重连期间漏掉的状态不会补发**，而此前 App 没有任何主动刷新（只有下拉刷新）。
  → 加 `deviceOnlineStates` 原生方法读 `DeviceBean.getIsOnline`（**纯本地缓存、不发网络**，
  bean 由心跳维护所以准），前台每 8 秒对一次；根 widget 挂 `WidgetsBindingObserver`，回前台
  立刻补一次并整体刷清单，进后台停轮询。**推送为主 + 轮询兜底**这个组合可复用到任何 MQTT 场景。
- 继续清静态假数据：设备列表缩略图此前**无条件**画一张「带植物的花盆」，首页主图在后端没配图
  时也回落到同一张——都改成读后端、没有就留空位。只保留「116 报 -1 画空花盆」，那是事实不是编的。
- OTA 两个弹框按新口径各归各位：决策框（检查更新）居中，进度层做成满宽底部弹层
  （`insetPadding` 归零 + `bottomCenter` + 顶部圆角 + 显式黑色 42% 遮罩）。没用
  `showModalBottomSheet`——进度层要跑完才允许关，bottom sheet 的下拉关闭那套还得一个个关掉。
  **推翻了 09-11 的口径，两处注释都写了沿革**，免得下次又改回去。
- 交付：flowerpot `dce4732`（已 push）。未编译、未跑测试、未真机验证。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 无植物占位图与清掉本地植物图表

- 产品把「去掉静态兜底」和「-1 要有占位」的边界划清了，全站统一成三种情形：
  **没植物（116=-1）→ 画空花盆 `smart_planter_device.png`**；**有植物且后端有图 → 画后端那张**；
  **有植物但后端没图 → 留空**。第一种画的是事实，不算假数据；第三种拿带植物的产品图去填
  才是冒充。**判断「算不算静态假数据」看的是它陈述的内容真不真，不是它是不是本地资源。**
- 顺出两处同类兜底并删掉：选择植物列表 / 植物详情页在后端没给图时会回落到
  `AppAssets.plantImage(id)`——一张按 id 查的**本地图片表**，后台的植物 id 根本不在表里，
  最后统一退成通用图标，于是**整页看起来"都有图"，实际一张都没取到**。产品之前反馈的
  「选择植物列表读不到图片」就是被这个兜底盖住的，找了几轮没定位到。
  **通用教训：兜底会把"取数失败"伪装成"取数成功"，排查时先把兜底摘掉再看现象。**
- 两条测试从「断言画出了那张静态图」改成「断言图位底下没有 Image」，用 `find.descendant`
  精确到那个 key，不会被页面上别的图干扰。
- 交付：flowerpot `47c018d`（已 push）。未编译、未跑测试、未真机验证。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 162 第二条到货路径、确认日志、植物列表 loading

- **同一个事实可能有两条到货路径，只认一条就会漏**：162 上一版只认「报文里带了该 DP」
  （`onDpUpdate`，`changedDps` 含 162），但原生还有 `onDevInfoUpdate` 会发**整包设备快照**、
  事件里没有逐条 DP，走那条路计数不加、弹窗不来。现在补上「162 由别的值翻成 prompt」这一
  判据（记前后值对比），并在日志里写明本次是哪条路径触发的。
  注意**整包快照里本来就是 true 不算**——那不是新上报，进页面那次检查已经负责，否则又会
  退回「重建就弹」。
- ⚠️ **上限要跟产品说清**：涂鸦只推 DP **变化**。固件在 162 已经是 true 时再写一次 true，
  云端通常不产生新上报，App 无从得知。要「每次都弹」，固件得真的翻转一次（0 → 1）。
- **等接口时别画空态**：选择植物页在等 `getProductPlantList` 的几秒里画的是「没有搜到植物」，
  看着像后台一株都没配。加 `loadingPlants`，**在 `finally` 里收**（成功/异常/后端没开都要收，
  只在 try 末尾收会漏成永久转圈），加载中同时禁用底部确认按钮。
- 交付：flowerpot `9e1e62c`（已 push）。未编译、未跑测试、未真机验证。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 162 主动翻转 + 设备列表改用涂鸦产品图

- **162：由 App 主动写回 false 来"制造变化"**。涂鸦只推 DP **变化**，162 停在 true 时固件再
  写一次 true 不产生新上报，弹窗只出现一次。产品要求两个按钮都多发一次 `162: false`。
  动手前先解包 `docs/*_09_12.xlsx` 核实——**162 是「可下发可上报（rw）」**，App 写它合法
  （推翻了代码里 09-09 留的「只由设备上报」那句）。**通用做法：要写某条 DP 之前，先查功能点
  表的读写属性，别照抄旧注释。**
- ⚠️ **本地乐观更新不能污染「上一次从设备收到的值」**：`_lastPlantConfirm` 是用来认出整包
  快照翻转的，把 App 自己写的 false 也记进去，就会在"写完 false、固件还没回 0"的窗口里，
  把任意一条电量上报当成「设备又要求弹一次」——直接退回「点任何按钮都冒弹窗」的回归。
  **凡是「上一次收到的值」这类状态，只能由接收路径写。**
- 顺手修了个连带 bug：`_publishPlantSelection` 原来用 `dps.length > 1` 判断「带上了 161」，
  162 每次都发之后这个判断恒真，改成直接看 161 有没有进 map。
- **设备列表的图三换其口径**：写死静态图 → APP 后端植物图 → **涂鸦 `DeviceBean.getIconUrl`**。
  定论是「这一页的数据全来自涂鸦，不该混进后端的东西」。后端植物图那套继续服务详情/设置/
  状态卡——那几页画的是「盆里种的这一株」，列表页画的是「这台设备」，不是一回事。
- 交付：flowerpot `c938d3f`、`6aa4c9e`（已 push）。未编译、未跑测试、未真机验证。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 防重复点击公共件 + 定制动画底部栏改版

- **「按钮禁用」不等于「防住了重复点击」**，这次补的三条缝隙值得记住：
  ① 状态层的 busy 要等动作真的开始才翻，**点下去到翻起来那几十毫秒按钮是活的**；
  ② 动作前面夹着系统弹层（选图、确认框）时，那一段根本不在 busy 里；
  ③ **一串**请求（逐张删）两次之间 busy 会掉回 false，按钮闪回可点。
  解法：把首页那个 `_withBlockingProgress` 抽成 `shared/widgets/blocking_progress.dart`，
  罩住**整段**而不是单次请求；一串请求的页面再加一个页面级 `_busy` 管按钮禁用态。
- 补齐范围：定制动画（上传/置顶/删除）、其他设置（设置项、重新配网、移除设备、恢复出厂）、
  纪念日删除、设备改名、选择植物的确认。**选择植物那条值得单说**：底部按钮本来按 busy 禁用，
  但植物详情页的「确认选择」是**程序化**调过去的，压根不经过那颗按钮——
  **凡是"靠按钮禁用来防重复"的地方，都要查一遍有没有别的入口绕过按钮。**
- 已有保护的没动：七个设置页有 `updating` 并传给开关卡片显示进度，纪念日编辑页有 `_saving`
  且按钮已经是 `loading:` 状态。
- 定制动画底部栏改成**按「有没有选中图片」换面孔**：没选中是约 80vw 的圆角长按钮（原来 56
  的小圆钮产品嫌小），选中后换一排圆钮，**第一颗是置顶 DP157**（原来那颗挂的是上传、DPID
  对不上），上传两种状态都保留。置顶只在恰好选中一张时可用——DP157 一次只带一个文件名。
- 交付：flowerpot `0421052`（已 push）。未编译、未跑测试、未真机验证。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 修打包类型错误 + 新增可空返回检查器

- 错误：`withBlockingProgress` 返回 `T?`（null = 页面已不在），`_updateSetting` 漏判空就喂给了
  只收非空的 `showDeviceActionResult`。**八个调用点只有这一个漏**——抽公共件之后逐个补调用点
  时漏了一处。**教训：新引入一个「返回可空」的公共件时，要把所有调用点列出来逐个过，别凭印象。**
- **新增 `tools/dart_nullable_await_check.py`**：这是没有 Dart 工具链之后踩到的第二类类型错误
  （上一次是 `getJson` 的 `Object?` 被当 Map 索引）。第一类没法机械查，这一类可以——它形状很窄：
  **名单里已知返回可空的辅助函数**，返回值赋给变量后第一次被用到时必须是一次判空。
  名单写死在脚本里，所以不会到处误报；自测方式同前两个检查器：拿坏文件跑，**报出的行号与
  编译器完全一致**，全库 282 文件零误报。
- 现在改完 Dart 要跑三个：`dart_string_check`（字符串闭合）、`dart_dangling_refs`（跨类引用私有
  成员）、`dart_nullable_await_check`（可空返回未判空）。已写进 `docs/PRODUCT_RULES.md`，并注明
  **新增同类辅助函数时要往名单里加**，否则防线对它无效。
- 交付：flowerpot `3533ee3`（已 push）。仍未编译验证，请重新打包。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 新增「未检测到植物」弹窗（116=-1 且 162=true）

- 162 的弹窗从两支变三支：正常植物（确认/选择植物）、通用植物（只给选择植物）、
  **没有植物（只给「我知道了」）**。代码里原来留着一句「116 为 -1 时固件同样报 0」的假设，
  这次被现实推翻了——**注释里写的固件行为假设要当成"当时的观察"，别当成契约。**
- 版式上要求提示文案在**按钮下面**，而 `AppDialog` 原来只有按钮上方的 `content` 槽位，
  于是加了一个 `footer` 槽位（和按钮同样缩进，避开左边图标框）。**公共弹窗组件加槽位比在
  调用方拼一个自定义弹窗划算**——后面还会有同类版式。
- 点「我知道了」同样下发 `162 = false`，和另外两个按钮一致：涂鸦只推 DP 变化，不主动翻转
  下次就推不上来。
- 交付：flowerpot `f0aea14`（已 push）。未编译、未跑测试、未真机验证。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 搜索页设备名闪烁、定制动画选中态去掉上传图标

- **「闪一下」类问题看的是回落顺序**：搜索页设备名在云端产品名回来之前直接退到
  `BleDevice.label`，而 BLE 广播常常没名字、mac 也是空的（真机就是 `mac=''`），它只能再退成
  `设备 <uuid>`——一串十六进制先画出来再被真名顶掉。改成**查的过程中留白**，有定论再画。
- ⚠️ **「有定论」必须判全，否则会留下永远转不完的占位**。这次分了四种：查过了（含查空/失败）
  / 正在查 / 还没轮到（在待查名单里）/ **名单外**。最后一种是特意补的——只看 in-flight 的话，
  信号弱、排在前 20 名之外的设备压根不会被查，会永远停在「正在识别设备…」。
  **通用教训：加"加载中"占位时，先列全"永远不会加载"的分支。**
- 定制动画选中态撤掉上一轮按「原来的上传你也可以保留」加的那颗图标——产品二次明确不要。
  选中态只留置顶/删除/取消选择。**同一处 UI 连着两轮口径相反时，注释里写清最新那条是哪一次
  说的**，否则下次又会照着旧注释改回去。
- 交付：flowerpot `0b60329`（已 push）。未编译、未跑测试、未真机验证。

## 2026-09-12 | flowerpot | SSH 开发机 | main | 编辑纪念日样式按设计稿校正 + DP154 核对

- **没有设计工具就自己解 PNG**：手写 zlib + 五种行过滤器把设计稿解出来取样、量框的尺寸，
  不用装 Pillow。量出「填充 #F7F7F7 / 字段高 48 / 卡片内边距 24 / 内容框总高 109」，
  代码原来是「canvas #FAFAFA / 56 / 20 / 150+」。**这个办法比对着截图目测靠谱得多，
  以后凡是"样式不对/边距不对"的反馈都该先这么量一遍。**
- **根因是拿页面底色当了字段填充色**：`canvas`(#FAFAFA) 是页面底，摆在白卡片
  (`surface` #FFFFFF) 上只差 2%，框和卡片几乎分不出来——产品说的「白色和灰色背景有问题」。
  新增 `AppColors.fieldFill`(#F7F7F7) 并在注释里写明别再拿 canvas 当它用、值的出处是哪张稿。
  **同类隐患还有 `AppDialogTextField` 和 `schedule_slot_dialog`，本轮没动（产品没提）。**
- **DP154 逐条核对下来只有一个缺口**：帧格式、大端、ID upsert、000000 停用、111111 删除、
  type 1/2、停用删除帧填 0 全部符合；文字上限只挡了 15 个**字符**、没挡 **45 字节**——
  15 个 emoji 是 60 字节，只数字符会让帧超长被固件截断。**"最多 N 个汉字(M 字节)"这种写法，
  两个数都是硬约束，要各挡一次。**
- ⚠️ **一个一直没验证的前提**：raw DP 写出去用的是大写十六进制字符串（上报回来是 base64），
  代码注释自己写着「这是约定、不是实测」。154 纪念日、155 删图、157 置顶都走它——
  **如果约定错了这三件事都发不出去**，建议真机先验一次纪念日保存。
- 交付：flowerpot `ce8d051`（已 push）。未编译、未跑测试、未真机验证。

## 2026-09-13 | flowerpot | SSH 开发机 | main | 纪念日接口 404 + 需水状态报表解不出数据

- **「接口 404」先别盯着报错的那个接口**：纪念日 6 个接口在 swagger 里都在，不带 token 调回
  `406`；打出 404 的是保存前的**前置步骤**——拿涂鸦 deviceId 去 `getUserProductList` 换
  `userProductId`，而这 6 个用户产品接口已经从 swagger 整体下线。**把 App 用到的全部路径和
  swagger 做一次集合差**，一眼就找到了（34 条里缺 6 条）。同一条链路 09-08 已经坑过一次图库。
- **后端契约换了关联键**：纪念日从 `userProductId` 改成涂鸦 `deviceId`，新增/编辑 body 与列表
  返回行都是 `deviceId`，列表入参却没有设备过滤——客户端照带并再按返回行滤一次。
- **「日志有数据、页面没数据」= 编码认错了**：解包涂鸦 SDK 7.5.1 的字节码，`DevUtil.decodeRaw`
  把 raw 上报的 base64 先转成**十六进制串**再交给 App，`encodeRaw` 下发时反向转回。App 一直按
  base64 解上报——十六进制字符全在 base64 字母表里，**不会报非法字符**，奇数字节的包直接失败
  （页面「暂无历史数据」）、偶数字节的解出乱码。文档里「上报 base64、下发 hex，两个方向不一样」
  这条旧约定是错的，**App 侧两个方向都是 hex**。
  **通用教训：SDK 交出来的数据格式以解包为准，不以云端 / 协议文档的格式为准——SDK 中间可能转过一道。**
- **诊断日志要打"解码后的量"，不要只打原始长度**：旧日志 `198字符/0点` 看着像「有数据」，改成
  `hex 99字节/96点` 后编码认没认对一眼可见。
- 顺带：水位曲线纵轴沿用默认 100，量程其实是 0–200 mL；光照历史在智能生活里也是 0，属固件/传感器侧。
- 交付：flowerpot `c618212`（已 push）。未跑 flutter analyze/test（本机与 nas 无工具链），未真机验证。

## 2026-09-13 | flowerpot | SSH 开发机 | main | 需水状态指标行对齐 + 纪念日输入框白底胶囊

- **「灰框里有个白胶囊」是主题漏进来的，不是框画错了**：量稿发现灰框的高度、圆角、内边距和代码
  完全一致，稿子里根本没有白色内框。全局 `inputDecorationTheme` 是 `filled` 白底 + 圆角 999 的
  `enabledBorder`/`focusedBorder`，`TextField` 只写了 `border: InputBorder.none`——`InputDecoration`
  里没写的项会从主题补回来，`border` 管不到 `enabledBorder`/`focusedBorder`。
  **通用教训：在自画底框里放输入框，`filled` 和四种状态的边框要写全，只关 `border` 等于没关。**
- **「竖线和右边内容重叠」是主题尺寸**：`VerticalDivider` 不写 `width` 时取 `dividerTheme.space`，
  本项目设成 1，于是线两边 0 留白；两组又在半边里居中、标签字号比稿子大 2 号，右组图标贴线。
  改为等分靠左、竖线显式留白 9。**同类坑：主题里改过 `space` 的项目，`Divider`/`VerticalDivider`
  的默认留白都不是 Material 文档里写的 16。**
- 量稿沿用手写 PNG 解码取像素（375 @3x），两条结论都先量稿再下手，避免对着截图猜。
- 顺带发现未改：`AppDialogTextField` 同一种写法，也会漏白胶囊；土壤湿度图标切图圆底色与稿子不一致。
- 交付：flowerpot `116a213`（已 push）。未跑 flutter analyze/test（本机与 nas 无工具链），未真机核对。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 搜索页：设备名不闪、不缓存扫到的设备、重新扫描真的重扫

- **「关了设备还能搜出来」和「点重新扫描扫不到」是同一行代码**：`startBleDiscovery` 开头
  `if (_bleScanning) return true`。扫到的设备挂在全局状态上从来不清（不是 SDK 或系统在缓存）；
  原生扫描 60 秒到时发的 `bleScanStopped` **Dart 从没订阅**，`bleScanning` 恒为 true，重新扫描
  被那句 return 挡成空操作，页面雷达照转。改为每次全新一轮（停旧、清列表、真开扫），接上结束事件，
  原生只替当前回调代理上报，停扫认 owner（失败页 `pushReplacement` 会叠出两层搜索页），
  从上层页面退回（`RouteObserver.didPopNext`）也重开。
  **通用教训：原生发了、Dart 没接的事件，会让状态里的布尔值变成"只进不出"，所有建在它上面的
  早退分支都会悄悄失效——查"点了没反应"时先看守门的那个标志有没有复位路径。**
- **「闪一下」第二次修**：09-12 用「正在识别设备…」占位，行先出来、字后定，照样换一次字。
  这次名字未定整行不画，云端名加 5 秒超时兜底。**教训：要消灭"字换一次"，得在列表层整行等，
  不能在行内放占位。**
- 「还没搜索到设备」改一句话 + `pairing_failure_illustration.png`，产品口径写进 PRODUCT_RULES。
- 顺带发现未改：搜索页测试里 `_runOutSearchWindow` 函数体内嵌了 4 条 `testWidgets`（早于本轮的
  括号错位），它们不会独立运行且断言已过期。
- 交付：flowerpot `a30a418`（已 push）。未跑 flutter analyze/test（本机无工具链），未真机验证；
  项目内 4 个静态检查器已跑通过。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 帮助中心产品 ID 核对、定制动画上传补下发 DP 142、去掉「或拖拽」

- **帮助中心已经在传产品 ID**：线上 swagger 里客户端 `getProductFaqList` 唯一的产品筛选参数就是
  `broadcastId`（「平台设备id」），App 一直带涂鸦平台产品 ID（当前设备 → 已绑设备 → 本地常量）。
  产品「看不到」是因为 `ApiClient` 的请求日志只 `debugPrint`，不进 App 内联调日志；补了一行明文。
  线上数据要登录 token，未核后台是否按该 ID 配了 FAQ。
- **定制动画上传确实一条 DP 都没发**：只传后端 + 刷新列表。09-12 记录里写「142 等设备方给协议」，
  而 09_12 功能点表早已写明 `url_len(1B)+url+name_len(1B)+name`。补上 DP 142 `dl_url`，文件名与
  155 删除 / 157 置顶统一取 URL 最后一段。
  **通用教训：「等协议」类待办要在新一版功能点表到手时回头扫一遍，否则会一直挂着没人接。**
- 上传区文案去掉「或拖拽」。
- 交付：flowerpot（提交号见下行）已 push。未跑 flutter analyze/test（本机无工具链），未真机验证；
  固件对 URL 长度 / https / 文件名的实际限制未知。
  - flowerpot 提交：893a8e2

## 2026-09-14 | flowerpot | SSH 开发机 | main | 定制动画上传区文案定稿

- 「点击文件到这里上传」→「点击此处上传文件」（产品定稿），PRODUCT_RULES §4.3 同步。
- 交付：flowerpot `ecbea31`（已 push）。未跑 flutter test，未真机。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 配网失败页一屏平铺、进度转圈、恢复第三步停留、第二步文案

- **失败页不再滚动**：失败原因（提示语 + 码 + 各步耗时）四五行就出滚动条。改成固定一屏，量出文字
  高度后让插图让位（200→96），小提示贴按钮上方，最坏情况整块等比缩，文字不截断。
- 配网进度：进行中那步画转圈；第二步文案「正在把Wi-Fi信息同步给设备，请勿离开本页面」。
- **第三步 1–2 秒假停留恢复**：09-11 以「最简洁」删掉（`a0aa3bf`），产品要回来了。做成测试可替换的
  静态函数，测试配置统一置零，避免叠加 Mock 的固定延时后用例时好时坏。
  **通用教训：产品要的「流程感」延时不是技术债，删之前先问；删过又加回来的，注释和口径文档里写明别再删。**
- 交付：flowerpot `583e215`（已 push）。未跑 flutter analyze/test（本机无工具链），未真机。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 记录后端「产品ID」口径

- 产品明确：接口入参「产品 ID」＝ 产品列表返回的 `broadcastId`（当产品 ID 用，存涂鸦平台产品 ID）。
  写进 PRODUCT_RULES §4.4 与 AI_CONTEXT，并区分同名的 `TuyaConfig.broadcastId`（BLE 广播标识）
  和 `ProductApiOut.productId`（自增主键）。
  **通用教训：后端字段名与含义脱节（叫 broadcastId、存产品 ID）时，第一时间把口径写进项目文档，
  否则每轮都要重新猜。**
- 顺带发现：App 仍在调的 `/Client/Product/getProductList` 已不在 swagger，未改代码。
- 交付：flowerpot `766ff95`（仅文档，已 push）。

## 2026-09-14 | album-app | SSH 开发机 | main | AI 助手生图进度文案与「思考中」占位跟语种变

- 产品问「AI 助手文案是否跟语种动态变化，好像已经实现了」。核对结论：**顶栏「新对话」09-11 已修**；
  弹框/toast/错误码等都已本地化；**生图进度文案（「初稿已完成」等）与第一条 pre_text「星宝努力思考中」没做**。
- 根因：BoltStar 接口约定文案归前端，请求里没有语种参数，但流式接口仍推写死的简中
  （progress.message、思考占位）；进度文案还存成算好的字符串，切语种不重算。
  改为英/日按 stage 取本地文案、简/繁仍用服务端 message；占位识别后替换；渲染时现算。
  **通用教训：「文案归后端」只在后端拿得到语种时成立；拿不到语种的服务端文案，端上要么识别替换、要么只在默认语种用。
  判断「多语种做完没」要扫字面量，也要查「算好的文案被存下来」这种切语种不重算的写法。**
- 交付：album-app `8666204`（已 push）。未跑 flutter analyze/test（本机无 SDK），未真机；小程序同类问题未查。

## 2026-09-14 | album-app | SSH 开发机 | main | 繁体中文支持核对：转换表补齐（AI 模块为主）

- 繁中是简中经手写字表（约 400 字）现转的，**表里没有的简体字原样显示**。用 OpenCC 台湾标准（s2tw）把全部简中
  源文案逐段比对：界面文案 180/772 段有问题，**AI 模块 34/112 段**；另有两处码点错位（浏→濟、赞→賞）和 复制→復制。
  补 48 字 + 26 词、修错位，OTA 失败细节对繁中也转换；改后 919 段与 OpenCC 全一致。
- 语种设置 / 系统语言 / 后端 language=3 / Material zh-Hant 本来就支持；iOS 权限弹框无多语种（全语种简中）未改。
  **通用教训：「繁中靠简转繁自动生成」的项目，验收不能靠抽看几页——要拿权威词典（OpenCC）对全部源文案做机器比对；
  一字多繁的字只能按词加，单字表加了会误伤（注意/註意）。自己写的比对脚本也要自检解析结果（这次第一遍把词表解析成 0 条，数字偏了）。**
- 交付：album-app `28285d8`（已 push）。未跑 flutter analyze/test（本机无 SDK），未真机。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 配网失败页删掉原因/失败码/耗时

- 产品要求删掉失败页上「等待设备回应超时……（142）/ 令牌(复用) 0ms · 失败 19131ms」那段。页面只留设计稿一句；
  原因、失败码、各步耗时改记联调日志（`配网失败 ✗ …`），排查不丢。PRODUCT_RULES §1.7 同步改口径。
- 交付：flowerpot `6e03257`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 取消配网确认、首页帮助中心调整、今日养护滚动、帮助中心不显示排查

- **取消配网二次确认画在进度页内**：配网可能在框开着时结束，配网页随后 `pushReplacementNamed` 会把路由式弹框当成
  「当前路由」替换掉，配网页留在成功页底下。**通用教训：流程页上会被异步结果触发跳转的地方，确认框别用 showDialog；
  要么内嵌，要么跳转前先关框。**
- 帮助中心挪到首页快捷列表电池状态下方（设置页移除），用纯 Python 解/编 PNG 合成同风格图标；帮助卡纯文本；今日养护改上下滚动。
- 帮助中心不显示：接口与解析都对；从管理后台表单看，新增常见问题「语种默认英语、所属产品默认全部」，
  简中 App（language=2）+ broadcastId 筛选下很可能被筛掉。未实调（无 token）。客户端补了「未请求也要记日志」。
- 交付：flowerpot `ed7c3b0`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 帮助中心页面打印接口调试信息

- 帮助中心仍无数据。核对后台：那条 FAQ 属产品 15「智能花盆」、简中、有效，产品 15 的 broadcastId = `yciq4kssu1fv8umn`，
  与 App 传的一致；客户端接口需 App 用户 token，管理端 token 调不通（406），无法在服务器侧复现。
- 按产品要求在帮助中心列表下方打印原样请求记录（地址 / 参数及含义 / 请求头 / 状态 / 返回体 / 解析条数 / 未请求原因），
  令牌打码；开关 `_showApiTrace`。
  **通用教训：「后台有数据、App 不显示」这类问题，与其来回猜，不如第一时间把原始请求和返回打到真机页面上。**
- 交付：flowerpot `db5a2fd`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 帮助中心无数据根因：产品ID取了设备值

- 页面调试信息一打出来就看到：请求带的是 `broadcastId=ehbx83xdh9jkmxvz`。`faqBroadcastId` 优先取设备的
  `productId`，而涂鸦 `DeviceBean.getProductId()` 对这台花盆报的是 BLE 广播标识；后台产品列表维护的是
  `yciq4kssu1fv8umn`。改为取后台产品列表的 broadcastId、兜底本地常量，不再用设备值。
  **通用教训：我上一轮「查过后台数据、App 传的值一致」的结论，是按代码意图推的（以为设备报的就是平台 PID），
  没有看到真机实际传了什么——结论要以真机上的原始请求为准，这正是打印原始请求的价值。**
- 交付：flowerpot `2e54c82`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 帮助中心产品ID改取 getBasicData.deviceIdList，去掉写死兜底

- 产品：不要写死数据；broadcastId 取 `/Client/Basic/getBasicData` 的 `deviceIdList` 第一个。
- 顺带发现：App 解析 getBasicData 时把返回体拍平成标量键值对，**字符串数组整个被丢**，这个字段从来没拿到过；
  另外 App 一直在调的 `/Client/Product/getProductList` 线上不存在（与乱写路径同样 500）。
  **通用教训：「拿不到就用本地常量兜底」会把接口不通的问题整个藏起来——上一轮我正是这么做的，产品一句「不要写死」才逼出真实数据源。**
- 交付：flowerpot `5e52aea`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-14 | flowerpot | SSH 开发机 | main | 帮助中心调试信息下线、删除不存在的产品列表接口

- 帮助中心已有数据。页面下方调试块、ApiClient 请求记录按加入前原样还原；取 `getBasicData.deviceIdList[0]` 的修复保留。
- `/Client/Product/getProductList` 整条删掉（搜索页调用、状态层缓存、仓库方法与解析）。
- 交付：flowerpot `b50791d`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-15 | flowerpot | SSH 开发机 | main | 四个状态子页按 DP 读取核对、光照历史改读 137–139

- 需水 / 光照 / 空气温度 / 相对湿度按 `09_12` 功能点表逐条核：实时与状态 DP（105–115、146）解析都对。
- 光照历史图一直读 `SensorMetric.dli`，137–139 却解在 `light` 名下，真机永远空态；改读 137–139 按 lux 画（纵轴不再写死 0–1）。温度、湿度功能点表无历史 DP。
- 四页进页面都在联调日志记本页 DP 号 + 设备原始上报值（`logStatusDps`），需水 / 光照页只打本页那组历史 DP。
- 交付：flowerpot `9f7d444`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-15 | flowerpot | SSH 开发机 | main | 状态页曲线跟随涂鸦推送实时刷新

- 核对「四个子页面报表数据会不会跟着涂鸦推送的 DP 实时变」：推送链路通，顶部实时值 / 状态本来就实时；曲线只在进页面 / 切日周月时取一次，推来的历史 DP 不上图。
- 改为页面记下设备快照里本页那一段历史，推送后比对，变了就重取曲线并记联调日志；电量等无关上报不重取。温度、湿度无历史 DP，不拿实时值拼曲线。
- 交付：flowerpot `1f5cfb4`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-15 | flowerpot | SSH 开发机 | main | 状态页曲线改为推送即往前移动

- 产品：不需要特殊处理，只要涂鸦推送了报表就要实时动、往前移动。撤掉上一版「历史包变了才重取」的比对与日志。
- 四个状态页曲线改为和顶部读数一样现读现画：日视图 = 设备历史日包 + 每次推送的实时值（105/106/109/112/114），满 96 点挤掉最左边整条前移；新日包以包为准；周 / 月只画包。温度、湿度日曲线由推送攒出来。
- 交付：flowerpot `3691d35`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-15 | flowerpot | SSH 开发机 | main | 修复 release 打包失败（三元分支里的 `?[`）

- `3691d35` 打包报 `state.dart:2033 Expected ':' before this`：`chartSeries` 在三元分支里写了 `map[a]?[b]`，被解析成嵌套三元。改为先取局部变量判空。
- 新增 `tools/dart_ternary_null_index_check.py`（对坏版本报出同一行，全库零误报），写进 PRODUCT_RULES 自检清单。
- 交付：flowerpot `9e0b85c`（已 push）。本机仍无工具链，需重新打包确认。

## 2026-09-15 | flowerpot | SSH 开发机 | main | 设置页 LED 字重与其他设置行高

- 设置页「LED设置」显粗：没打包字体，Android 上英文走 Roboto（w500 画成中粗）、中文走思源黑体（w500 仍常规）。功能设置列表标题统一改 w400。
- 其他设置页 7 行行高 42 → 56，375×812 仍一屏。
- 交付：flowerpot `168d843`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-15 | flowerpot | SSH 开发机 | main | 全局「网络异常」弹窗

- 标题「网络异常」/ 正文「当前网络不可用，请检查网络后重试」/ 取消、重试；重试 = 重新刷新当前页。
- 不加 `connectivity_plus`、不动原生：闪屏结束、回前台 2 秒后、请求因网络失败后（`ApiClient` 网络失败、`_run` 的涂鸦失败）解析一次后端域名，解析不了才弹。
- 配网四个路由不弹（§1.6）；盖着别的弹框时等它关掉再弹；取消后 3 秒内不弹。重试调当前页 `NetworkRetryAware.reloadForNetworkRetry`（13 个页面已登记），未登记页面重读设备列表。
- 交付：flowerpot `4e5cb17`（已 push）。未跑 flutter analyze / test（本机无工具链），未真机。

## 2026-09-15 | flowerpot | SSH 开发机 | main | 光照 / 湿度 / 温度状态页图标对齐需水

- 卡片底部指标图标：光照 32 且居中、湿度 32、温度 48 但左边空 28；`status_*_icon` 还带透明边，圆比标称小。
- 按需水卡统一：可见圆底 40、距卡片左沿 26、间距 8，新增 `StatusMetricIcon`；光照两组改为靠左各占一半。需水卡未改。
- 交付：flowerpot `5822a17`（已 push）。未跑 flutter test（本机无工具链），未真机。

## 2026-09-15 | flowerpot | SSH 开发机 | main | 固件升级提醒分流、无网络缺省页、电池状态挪进设置

- 升级状态「下载 / 传输 / 安装」：解包 SDK 7.5.1 + 涂鸦官方文档，只有排队 / 准备 → 升级中(%) → 已下载到设备 → 成功 / 失败 / 超时，没有这三段，按「没有就不做」未做。
- 升级提醒按 `upgradeType`（0 提醒 / 2 强制 / 3 检测，解包核对）分流：设备页弹可取消 / 不可取消框，检测只留红点；立刻更新跳其他设置直接发起升级；设备列表、「我的」不监控。
- 没网读不到设备不进「添加设备」页，进设备列表缺省页「当前网络不可用，请检查网络后重试」+ 重试，全局弹窗保留。
- 电池状态挪进设置页（描边电池图标），删历史报表，底部图标对齐，描述固定两行高。
- 交付：flowerpot `3a7e48a`（已 push）。未跑 flutter analyze / test，未编译 Android / iOS（本机无工具链），未真机。

## 2026-09-15 | flowerpot | SSH 开发机 | main | 固件升级进度文案按阶段动态显示

- 产品反馈升级一直卡在 0% 像出问题。涂鸦仍无下载 / 传输 / 安装三段，改为按阶段动态换文案：0% 固件准备中（进度条动画、不写数字）→ 有进度固件升级中 xx% → 100% 未成功或涂鸦码 6 固件安装中，码 5 等待设备唤醒。
- Android 转发 OTA 监听器 `onStatusChanged` 的进行中码；iOS 只靠进度。成功 / 失败后迟到的进行中事件不回退。
- 交付：flowerpot `e5c3137`（已 push）。未跑 flutter test，未编译（本机无工具链），未真机。

## 2026-09-16 | flowerpot | SSH 开发机 | main | 状态文案改版、温湿度日历史 164/165、光照默认日+折线、上传前压缩

- 四条状态功能点（107/108/113/115）文案按产品新稿整体重写，中英同步；判据与兜底阈值未动。⚠️ 108 的 `very_good` 从「晒太阳中」改口成「太晒了」，代码里不要再按档位写死哪一档算警告。
- 空气温度 / 空气湿度接 09-16 功能点表新加的日历史 DP 164 / 165（**只有日**）：曲线改成「日包 + 实时推送」。点宽表里没写、按实时 DP 量程当 uint16 BE 解再 ÷10；两行帧头在导出里写得不一样（164 三字节、165 四字节，且 165 那格说明疑似抄了周/月口径），`TuyaHistoryCodec` 改为**按帧长判帧头**（点宽 2 时两种解释帧长奇偶不同，判定精确）。
- 光照状态页默认范围 周 → 日；日视图柱状图改折线（周 / 月仍柱状）——日包 96 根柱子挤成一片。
- 定制动画与纪念日图片上传前压到总像素 ≤ 480,000（按总像素算，不套 800×600 的框）、≤ 1MB，输出仍是 JPEG；新增 `UploadImage`（`dart:ui` 解码缩放 + 新依赖 `package:image` 编 JPEG，跑在 `compute` 里），压缩失败原样传原图。
- 额外产出用户要的简易说明 `docs/更新说明-2026-09-16.md`；顺手修好 `tuya_config_test` 里本轮之前就已经红的 DP 计数断言。
- 交付：flowerpot `99e85bd`（已 push）。⚠️ 本机无 Flutter 工具链：未 `flutter pub get`（**pubspec.lock 未更新，下一台机器先 pub get**）、未 analyze、未跑 flutter test、未编译、未真机；只跑了项目自带四个 Dart 静态自检（全绿）。

## 2026-09-17 | flowerpot | SSH 开发机 | main | 上传图片改设备口径（Baseline 4:2:0 / 320×240 / 500KB）、DP165 按 2 字节

- 跟固件 OTA 1.0.12 同步：①新增的「图片下载」要求上传图为 **JPG Baseline（不能 Progressive）/ 4:2:0 / ≤320×240（任意宽高比、设备居中显示、小图不放大）/ ≤500KB**；②**DP165 湿度日历史点宽 1B 整数% → 2B×10 大端**（与 164 对称）。
- 尺寸口径从 09-16 的「总像素 ≤480,000」换成**设备屏幕的框**：按总像素算出来的 240×320 竖图高度超出 240 的屏幕，居中显示会裁掉上下，所以按框等比缩、框内不放大。
- `encodeJpg` 显式传 `chroma: yuv420`（默认 `yuv444`），Baseline 由 `package:image` 只写 `SOF0` 保证（下载 4.10.1 源码核实）；去掉「原图够小原样返回」的快路径；Skia 给大的尺寸在 isolate 里 `copyResize` 再收一次。
- ⚠️ **推翻 09-16 的「压不动也要传原图」**：`prepare` 做不出合格的图返回 null，两处调用中止上传并提示。格式是设备解码器硬要求，传上去手机正常、花盆空白更难查。要回旧口径只需把三处 `return null` 换回 `return sourcePath`。
- DP165 代码无行为改动（09-16 按实时 DP 量程推的就是 2B×10），注释与文档改成「1.0.12 确认」；帧头仍按帧长自动判（导出那行还写着 4 字节头）。⚠️ <1.0.12 固件仍报 1B 点，湿度日曲线会错位，兜不了，需设备升级。
- `tools/dart_nullable_await_check.py` 名单加 `UploadImage.prepare`；新增 `docs/更新说明-2026-09-17.md` 与历史记录。
- 交付：flowerpot `e817468`（已 push）。⚠️ 本机无 Flutter 工具链：未 `pub get`（**pubspec.lock 仍未更新**）、未 analyze、未跑 flutter test、未编译、未真机；四个 Dart 静态自检全绿。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 搜索卡固定宽度布局、纯列表页接入、补回上一轮丢掉的列渲染

- 搜索卡从 grid+fr 改 flex+固定宽度（keyword 260 / 区间 320 / 其余 220），字段居左、查询与重置合成一块靠右；只有一个搜索框的 6 个页面不再把输入框拉满整行。
- 补迁没有搜索区的纯列表页 4 个（site/list、store/list、system/currency、system/user-group），页面只挂 ListTableCard；脚本加 `--first-table` 后把 goods-library/category 也迁了。
- 修上一轮迁移脚本三处静默丢渲染（只认 `#default="scope"`、`/操作/` 误判操作列、`</template\n >` 匹配不上）并重新生成受影响的 9 个页面；新增 `head-<prop>` 列头插槽找回 ledger-list、currency 的列头说明；market-data 的动态列手工改成 computed 列配置。
- 交付：minerals-frontend `12b8974`（已 push，留在 1.8.4-list 待用户核实后再合并）。分 3 批 vue-tsc：17 个改动文件 0 错误，余下报错为基线问题；18 个 scoped 样式块 sass 编译全过；codegraph 已 sync。⚠️ 未起 dev、未逐页看效果。
- 仍未迁：invoicing-list（展开行，需组件先支持）、system/news（无 el-table）、system/monitor/tool 下若依内置页（另一套查询表单，维持上一轮口径）。
- 追加 `a7d397e`：列表卡表格 `scrollbar-always-on`（超宽时滚动条常显）、标题行改 `min-height` + 换行，避免被面板 `overflow:hidden` 静默裁掉。溢出的具体页面待用户确认。

## 2026-09-17 | flowerpot | SSH 开发机 | main | 升级进度 98% 起显示「固件安装中」+ 准备中那套动效

- 产品：涂鸦进度到 98% 后要停一大段等设备写固件、重启，停在「固件升级中 98%」像卡死；到 98 就换成最开始「固件准备中」那套不定进度动效、文案「固件安装中」，完成仍走原来的「升级完成」。
- **逻辑只改一行**：09-15 已有「安装中」档（入口是 100% 或涂鸦码 6），本轮把门槛降到 98——新增常量 `OtaProgress.installingPercent = 98`，`displayStage` 的 `value >= 100` 改成 `>= installingPercent`。动效、不写数字、功能行文案本来就按 `displayStage != upgrading` 走，成功 / 失败收尾未动；码 6 优先级不变。
- ⚠️ 顺手修掉 `device_other_settings_page_test` 里 09-15 写的红断言：`find.text('固件准备中')` 会同时数到弹层标题和「其他设置」功能行（共用 `otaRunningLabel`，准备中 / 安装中都不带百分比），改成按 key 取标题比 `.data`。
- 测试：档位表 97 升级中 / 98、99、100 安装中；流程用例插一步 98%，断言标题、空百分比行、进度条 `value == null`。
- 交付：flowerpot `22084b7`（已 push）。⚠️ 本机无 Flutter 工具链：未 analyze、未跑 flutter test、未编译、未真机；四个 Dart 静态自检全绿。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | ListTableCard 按 Figma 节点还原视觉 + 思源黑体子集

- 按 Figma 节点 `2-16209`（提单业务列表）逐项对齐：标题 17/500 `#29415c`、**表头改成与正文同色 `#29415c` 的 400 常规字重**（原来是 800 浅灰蓝，差异最明显）、徽标去描边改主色 10% 底 + 500 字重、hover `#fafbfe`、选中 `#edf5ff`、链接与操作列 `#1771dc`、操作项间距 10、复制按钮 18×18 常显 72%、固定列投影 `-3px 0 19px rgba(16,51,91,.25)`、序号列 60% 透明度。
- 日期副行拆成两态：默认弱化 11/400/60%（创建/更新时间的时分），给了 `subTone` 才是 13/700 彩色（预计到港的「剩余 N 天」）；bill-lading-list 的预计到港列补上 `subTone`。
- ⚠️ 真 bug：`utils/ruoyi` 的 `parseTime(time, _pattern)` **根本没用 pattern**，列表卡的 `dateFormat` 一直无效、带时间的值把日期主行撑成两行。改为组件内自己做占位符替换（归一化沿用同一口径），**未动共用的 parseTime**。
- 字体：设计稿指定思源黑体。官方 18MB `.otf` 用 pyftsubset 子集化为 **2.2MB woff2**（GB2312 全部 6763 字 + ASCII + 中文标点 + 扫描本仓源码得到的全部非 ASCII 字符 = 7198 字，保留 `wght 250–900` 可变轴）；只留一级字能到 1.3MB，但公司名/人名/地名大量落在二级字上，会掉字，故选全集。`.otf` 已删并 gitignore，生成方法写进 `public/fonts/README.md`。
- ⚠️ 18MB blob 已在 `origin/1.8.4-list` 历史里（`092d68b` 已推送），本轮只删文件，历史仍在，clone 还是要付这 18MB；彻底清理需改写历史 + 强推共享分支，待用户决定。
- ⚠️ `.mcp.json`（含 Figma token）原本未被忽略，`git add -A` 会把令牌带进团队仓——已加进 `.gitignore`。
- 交付：minerals-frontend `ebaf6f1`。验证：Playwright 起 dev 实测，computed style 与设计稿逐项吻合、字体 200/loaded、可变字重实测有效（非伪粗）、页面零 error；改动文件 vue-tsc 0 错误（全量 1024MB 堆 OOM，按约定不加堆，改用只含改动文件的临时 tsconfig）。⚠️ 只验了组件自带 example.vue，未逐个业务页面看效果。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 固定列左缘的投影改回 inset

- 用户反馈固定列左边多一条与表格等高、几 px 宽的透明线条。根因：Element 的固定列投影是在列外侧放一条 **10px 宽、自身透明**的 `::before`，靠 **`inset`** 阴影在盒内画渐变；上一轮写成了外阴影，外阴影画在盒子外面，于是变成「左一道影 + 中间 10px 透明带（看得见底下滚动内容）+ 右一道影」。
- 第二个毛病：我的选择器权重 (0,4,1) 压过了 Element 的 `.is-scrolling-none …::before` (0,3,2)，**表格没有横向溢出时也照画**。
- 改为覆盖 Element 自己的 `--el-table-fixed-left/right-column` 变量（保留滚动态开关），并把贴边条加宽到 20px 让模糊铺得开。
- 交付：minerals-frontend `c2e2b7a`（已推送）。验证：本机已无 node_modules，改用「下载 element-plus 官方 el-table.css + 手写同结构 DOM 的静态复现页 + Playwright 截图 + 纯 Python 解 PNG 做像素亮度剖面」——旧版有 2 个中间回亮点（透明缝）且无溢出时仍画，新版单调渐变、无溢出时全白。⚠️ 复现页是手写 DOM，未在真实业务页面里看过。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 设计规范落库：DESIGN_SPEC.md + 全局设计令牌

- 从 Figma《正矿后台设计重构》「设计规范」画布全量读取（菜单栏除外，导航不归用户负责），产出团队可见的
  `DESIGN_SPEC.md`（仓库根目录，README 置顶链接）：色彩、字体 10 级、圆角尺寸、按钮与表单控件、
  列表页、详情页、AI 助手、页面框架、代码用法、待统一、变更记录。
- 接入 `src/assets/styles/design-tokens.scss`：`--zk-*` 单一来源 + Element Plus 主题全局映射
  （主色 `#1771DC`、圆角 9、基础字号 13、文字/描边色）；`index.scss` 首位引入，`body` 换思源黑体。
- `list-card-tokens.scss` 本轮不动（已验收视觉），只加注释指路，与 Figma 的色差记进「待统一」。
- 交付：minerals-frontend `909341c`（已推送）。⚠️ 验证：无。本机无 node_modules、磁盘 93%，没装依赖、
  没起 vite、没截图；全局 Element 映射影响全站，需在有依赖的机器上复核。

## 2026-09-17 | flowerpot-app | SSH 开发机 | main | 定制动画改单选 + 日报表按日期解 7 天日包

- 产品四条，**第 1 条（定制动画/纪念日图片压成 JPG Baseline 4:2:0 / ≤320×240 / ≤500KB、等比缩放）同日 `e817468` 已落地**，本轮只核对确认口径逐条一致，无代码改动。
- 定制动画单选：选中态 `Set<String>` → `String? _selectedId`，**多选在类型上就不成立**；未选中的格子不再画半透明空圈（原来九宫格像一排待勾复选框），说明文字去掉「支持多选」。删除/置顶改单目标，「删的正好是全部」只剩「图库里就这一张」一种，仍走 DP156。DP 侧本来也只认单个（157 一次一个文件名、155 按名删一张）。
- 日报表：131/134/137/164/165 五条日 DP 一次上报 7 天。新增 `TuyaHistoryCodec.decodeDaily`，**按帧长认**三种布局（每天一块带日期头 / 一个帧头+多天点连排 / 旧单天兜底），两种帧长撞不上（点宽 1：99D vs 675；点宽 2：195D vs 1347），认出长度后再过日期头校验（月 1–12、日 1–31、逐日连续，升降序都认）。`DeviceHistory` 多存一份按天的（键 `MM-DD`，**不含年**——年偏移基准年功能点表没写，而 7 天窗口里 (月,日) 唯一）。
- **`series(metric, day)` 保持「最新那天」**，所以状态页/首页/实时接点那一整套一行没改，老固件只发一天时行为与以前完全一样。报表页加日期切换条，窗口固定当天+往前 6 天、到边禁用；过去某天右端标 23:45；空态分「没有历史 DP」「缺这一天」「整条没到过」三句。
- ⚠️ **7 天帧布局是推断的**（09_12 功能点表的日帧仍写单天「3 字节头+96 点」，新固件那版没导出）。用户本轮明确选「按帧长自动判、两种都支持」。真机上照联调日志那行核对：`日 DP131 hex 693字节/7天×96点（每天一块带日期头）09-11→09-17`。拿到新表后把 `decodeDaily` 收成认死那一种即可。
- 「4 个水仓」按「这五条有日历史 DP 的指标」理解；设备只有一个水仓，功能点里也只有一条水位 DP。
- 交付：flowerpot `e557046`（已 push）。⚠️ **未编译、未跑测试、未真机**：本机无 Flutter/Dart 工具链，内网 nas 也没有。做到的是逐段人工复核 + 改动文件括号配平检查 + grep 查残留；测试按新行为补好但一条都没运行（codec 13 条、定制动画 2 条、新文件 reports_page_date_test 6 条）。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 提单详情页按设计规范换皮

- 范围 `src/views/bill-lading` 的详情页（新增/编辑/查看共用 handleDetail）；导航与页面框架按用户要求不碰。
- 没有改公共组件（Collapse 被 79 个文件引用、BottomFixedBtnsBox 9 个），改为模块内 `detail-theme.scss`，
  规则全收在 `.zk-bill-detail` 下；作用域类重复写两遍抬权重，避免和公共组件 scoped 样式打平后靠打包顺序决胜负。
- 落地：Tab 条、区块卡、一/二级标题、表单控件、表格、按钮、状态标签、提示条、附件区、底部操作栏。
  顺带清掉 4 处 `#13ce66` 开关色、2 处 `#409eff` 按钮色，附件标题拆成「标题 + 12px 说明」。
- 交付：minerals-frontend `6df564c`（已推送）。验证：sass 逐文件编译通过；本机无依赖，未起页面、未截图。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | Tab 药丸 bug + 详情页皮肤升为全局一层

- 顶部 bug 真因：`el-segmented` 的选中指示器由 JS 写**内联** `height:100%`，CSS 的 `height:3px` 被压掉，
  渲染成整块蓝药丸、选中文字看不清。改为指示器透明 + 下划线画在 `.is-selected::after`（不用 !important）。
- 底部按钮复现页量测与稿一致（38/圆角 9/渐变），只把「返回」描边改成稿里的 `#CAD9EA`；
  稿里的右侧「数据已自动保存」页面没有这块内容，未自行添加。
- 全局规划：模块私有主题 → 页面皮肤层 `src/assets/styles/zk/detail-page.scss`，全局引入、开关类 `.zk-detail-page` 生效，
  可按模块渐进迁移；DESIGN_SPEC 新增第 10 节样式重构路线图。
- 补漏：上一轮读「详情页基本组件」按 depth 截断，漏了叶子内容；重读后补全 6.1 顶部固定卡 / 6.5 附件区 / 6.6 底部状态。
- 验证手段升级：真组件复现页（本地 Vue+ElementPlus UMD + 仓库编译样式 + scoped 样式补 data-v）+ Playwright 截图与 computed style 量测。
- 交付：minerals-frontend `c72bba3`（已推送）。⚠️ 仍未在真实业务页面里验证。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 设计稿逐块重读，补全规范并修正表格

- 按用户给的 9 个板子链接逐个读全（不再用 depth 截断），发现并修正：详情页内嵌表格表头应为 12 Medium `#516880`
  （原写 13/19.5 `#29415C`）、单元格输入框 36 高、合计行 42、行内开关 32×18；代码与文档同步改。
- 另修正三处规范错漏：搜索卡字段标签 13 Bold、列表卡头 52 高、右固定操作列 202 宽且图标钮默认 opacity .2。
- 补全右侧栏四种卡、AI 助手抽屉全量规格、左侧 Rail 与 AI 业务洞察条（框架部分仍只记录不改）。
- 交付：minerals-frontend `fb4ac2f`（已推送）。验证：复现页截图确认表格；仍未在真实业务页面验证。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 对照提单详情整页稿逐盒核对

- 查出两处实际问题并修复：①区块卡误用了顶部固定卡的渐变底 + 圆角 16，整页稿里是纯白 + `#DFE9F4` + 圆角 14、
  卡间距 12、内容 padding 18；②页面在 `.app-main` 已有的 20 留白里又加了一层 20 横向内缩，导致对不齐。
- 页面底色改为稿里的工作区渐变；DESIGN_SPEC 新增 6.0 页面骨架（内容 1454 + 间距 24 + 右栏 310、底部栏 1832）。
- 仍缺顶部固定信息卡与右侧 310 栏（结构性新增，待用户确认后做）。
- 交付：minerals-frontend `798f1f0`（已推送）。验证：复现页加入 `.app-main` 后截图确认对齐与卡片皮肤。

- 补充（`2955d65`）：底部按钮与卡片左缘错开 16px —— 公共组件默认左右各留 18，稿里是贴边铺满。
  已在详情页作用域内改为贴边，实测按钮 258 / 卡片 260（稿里是 106 / 108），公共组件未动。

## 2026-09-17 | album-admin / album-miniapp / album-app | SSH 开发机 | main | 核对「形状类型=圆形」两端预览 —— **只核对，无改动**

- 用户问：后台产品配置选了「形状类型 = 圆形」，小程序和 APP 预览页的框是不是圆的。**答案：都不是，两端都没消费这个配置。** 用户指示「先放着记录一下」，三个仓一行没改。
- 后台在下发：`shapeType` `0=方形 / 1=圆形`（`web-ui-v2` `src/views/sms/productList/template/DetailForm.vue:21`）。
- 小程序：`shapeType` **全仓命中 0 处**。预览页只有 `subpackages/projection/preview/`，框固定圆角矩形（`.photo-wrap` / `.edit-clip` 都是 `border-radius: 40rpx`）。比例按后端 w/h 走（`preview.js:411`），所以 500×500 会得到 1:1 **正方形 + 40rpx 圆角**，不是圆。顺带发现 `preview.js:9` 那条「接口暂未返回该字段」是**过期注释**——`normalizeDevice` 是 `Object.assign({}, device, ...)`（`utils/api.js:184`），后端字段全量透传，`device.shapeType` 现在就拿得到。
- APP：`shapeType` 只出现在一行注释（`lib/src/state.dart:3175`），`_deviceFromJson` 没解析 → `DeviceItem` 没这个字段。预览框 `_kClipRadius = 20` 圆角矩形。**连宽高比都不对**：`_deviceSize` 取 `FrameProtocol.screenTypes`（只有 480×720 / 680×960 / 7.3寸 0×0），`screenType` 又被 `_screenTypeFromSize` 归一化（只认那两个尺寸，其余回落 5.89寸）——500×500 的圆形产品在 APP 里是 2:3 竖向矩形。
- ⚠️ **动手前必须先问掉**：圆屏的帧数据是不是仍按方形矩阵传、四角填白？不定就做，会造出「手机预览是圆、设备显示是方」。详见 Hub `iterations/current.md` 同日（六）。

## 2026-09-17 | flowerpot-app | SSH 开发机 | main | 修 BUG：状态页日期能无限往前翻，且曲线不跟日期换

- 用户实测：「日期时间 7 天限制有 BUG，历史数据日期可以无限调。」**是我上一轮做漏了位置**——上一轮在**报表页**新加日期条并限制了 7 天，而用户日常点的切换条在**四个状态页**顶部（需水/光照/空气温度/相对湿度，共用 `DateRangeNavigator`），那四处一行没改。
- 两条根因：① `onPrevious` 是裸的 `periodOffset--`，无下限，一直点能翻到去年；② 更要紧的是 `chartSeries` 压根不接受日期、也不看 `periodOffset`，所以日期条一直只是**标签动、曲线不动**——上一轮「app 根据日期解析对应值渲染」在状态页一侧完全没落地。
- 改法：新增 `features/devices/models/history_period.dart`，窗口规则**一处定义、五处共用**（日 6、周/月 0）；`chartSeries` 加可选 `date`（过去某天走 `daySeries` 且**不接实时点**，缓存 key 带日期）；四个状态页改走它并把日期传进去；报表页内联算式一并收敛。
- 待产品：周/月「一格都不给往前翻」是按「设备只有当期一包」推的，没产品口径（现在箭头恒灰，也可以改成周/月不画这条）；翻到无数据那天的空态文案未区分「设备那天没报」。
- 交付：flowerpot `5419907`（已 push）。⚠️ **未编译、未跑测试、未真机**（本机与 nas 都无 Flutter 工具链）。人工复核 + 括号配平 + grep 调用点；新增 `status_history_date_window_test`（4 条单测 + 2 条湿度页 widget 测试，含「到边再点标签不变」）未运行。
- 教训：**「限制某个控件」的需求，先把那个控件在全仓找一遍再动手。** 我直接新建了一个日期条，限制了用户看不到的那个，真正在用的四个原地不动。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 详情页补上顶部固定信息卡

- 新增可复用组件 `DetailHeaderCard`（标题 + 副标题 + 可选提示条 + 关键字段条 + actions 插槽），提单详情接入 8 格字段。
- 数据全部取页面已加载的 allFormData，不额外请求；异常预警后端无字段，占位破折号，未编数据。
- 验证：复现页截图与稿一致；用 @vue/compiler-sfc 对新组件与 6 个改动 SFC 逐个编译，全部通过。
- 交付：minerals-frontend `0708899`（已推送）。仍未做右侧 310 栏与内容收窄（用户选择先不做）。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 底色接缝与阴影过重

- 底色原来三层各画一层（app-main `#f6f8fc` + 页面根渐变 + Tab 条再来一条 69px 高的渐变），留白处露出不同底色、
  Tab 条上下各一条硬边。按整页稿改成只在 `.app-main` 画一层，页面根透明，Tab 条仅固定态铺半透明白 + 毛玻璃。
- 阴影照抄 Figma 标注值在 CSS 里明显偏重：导出透明底 PNG 量 alpha 剖面，卡片重 1.7 倍、主按钮重 2.5 倍。
  按拟合结果改为卡片 `0 6px 18px rgba(16,51,91,.035)`、主按钮 `0 5px 12px rgba(15,105,229,.14)`，其余同比例换算。
- DESIGN_SPEC 1.4 同时记标注值与实现值并写明原因；待统一新增「表单应为上下结构」。
- 交付：minerals-frontend `24778bc`（已推送）。

## 2026-09-17 | album-miniapp + album-app | SSH 开发机 | main | 圆屏产品预览裁成圆，导出仍是方的

- 同日「形状类型=圆形」那次核对（两端都没消费 `shapeType`）用户给了结论：**预览裁成圆、导出还是方的**。设备屏幕是圆的、方框四角本来就显示不出来，预览裁圆才是所见即所得；帧数据仍按方形矩阵传（四角留白）。⚠️ 红线：**只在圆形时改，别动现有方形的逻辑和代码。**
- 小程序（`a6cd435`）：只改 `preview.wxml` / `preview.wxss` 两个文件，给 `.photo-wrap` 与 `.edit-clip` 各加 `{{device.shapeType === 1 ? 'is-round' : ''}}` + 两条 `border-radius: 50%`。判据写模板里不进 `data`。`preview.js` 一行没改，导出画布照旧设备物理分辨率 + 白底、无 `ctx.clip/arc`。
- APP（`be1268f`）：`DeviceItem` 加 `shapeType`（可选、默认 0=方形）+ `roundScreen`（**只认 1**，没见过的形状值退回方形）；`_deviceFromJson` 解析；新增 `_ScreenClip`（圆→`ClipOval`，方→原样 `ClipRRect` + 同半径），展示层与编辑层两处换成它；编辑层 `DecoratedBox` 按形状分两份写（`BoxDecoration` 不允许 `shape:circle` 与 `borderRadius` 同时给）。拖拽阴影抽常量共用，数值逐字节一致且仍只在拖拽时挂。
- **刻意不动 `_deviceSize`**：它同时是取景比例②导出画布尺寸，还与 BLE 图传的 `screenCode` 绑定，改它就是改导出。代价：框比例来自 `FrameProtocol.screenTypes`（只有 480×720 / 680×960 两条竖向矩形），圆屏产品屏型进表前 `ClipOval` 裁出来是**椭圆**不是正圆 —— 屏型码与真实分辨率要设备侧给。⚠️ 别绕过去改 `_deviceSize`。
- 验证：**小程序侧真跑通了** `node tests/projection-round-screen.test.js`（圆形态存在 + 方形 40rpx 未动 + 「50% 必须带 .is-round」防回归 + 导出无裁圆）。APP 侧仍未编译未跑测试未真机（无 Flutter 工具链），做了人工复核、括号配平、diff 逐行核对方形路径未变、grep 确认导出零改动；新增 `test/device_round_screen_test.dart` 未运行。
- ⚠️ 顺带发现：小程序 `tests/token-page-layout.test.js` 是红的（找不到 `.package-card--active .package-gift`），**stash 复核确认本轮改动之前就红**，与本轮无关，未处理。

## 2026-09-17 | album-miniapp | SSH 开发机 | main | 修那条红了 9 天的 token 页布局用例

- 上一条里顺带发现 `tests/token-page-layout.test.js` 是红的（`找不到规则 .package-card--active .package-gift`）。**测试过期，样式是对的**：`487869b`（2026-09-08「赠送角标固定为橙底白字，不随选中状态变化」）故意删掉了那条选中态规则，`position: absolute` 合并进 `.package-gift` 本身；那次只跑了 `tests/token-pay.test.js`，所以这条用例从那天起一直红着（9 天）。
- 要守的判据一个字没变（**角标绝对定位 ⇒ 必须有等高占位行 `.package-gift-slot`**，否则默认选中的 500 Token 那张卡内容比左右两张高半格），只是把查询从已删除的选择器挪到 `.package-gift` 上，并把这段来历写进注释，免得下个人又以为是样式坏了。样式与页面**零改动**。
- 交付：photo-album `8d28635`（已 push）。验证：该用例通过；**全量 `tests/*.test.js` 21 条全绿**（真跑）。
- 教训：改样式时删掉了一条被用例引用的选择器，只跑了「相关的那一条」用例，没跑全量 —— 这仓的用例 `node tests/xxx.test.js` 就能跑，**以后动 wxss 后跑一遍全量**，成本只有几秒。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 滚动条隐藏 + 工作区改白底

- 详情页内容区滚动条隐藏（原先落在卡片右缘与留白之间，还吃掉 6px 宽度）。⚠️ headless 是 overlay 滚动条，未能实测验证。
- 工作区底色由稿里的浅蓝渐变改为白底（用户决定：与上方白色框架接得更顺），盒子之间靠描边 + 阴影分隔；令牌保留可回退。
- ⚠️ 更正：本轮之前的提交我错误地用 `-c user.name=pg-dh` 覆盖了仓库身份，实际应为 `dh <duun235@163.com>`；
  已停止覆盖，共享分支上已推送的历史不改写。
- 交付：minerals-frontend `976b4e6` / `7e66085` / `e3f3989`（已推送）。

## 2026-09-17 | album-miniapp | SSH 开发机 | main | 规则升级：AGENTS.md 增加 Testing 一节

- 把上一条的教训写成仓库规矩，不再只留在这边的记录里。`AGENTS.md` 新增 `# Testing`：
  - `tests/` 下是纯 node 脚本（无构建、无依赖、无 runner 配置），给出单个与全量两条命令，注明全量几秒跑完；
  - **硬规矩：动过任何 `.wxss` / `.wxml` 就跑全量**。布局类用例（`token-page-layout`、`gallery-layout`、`bind-device-list-layout` 等）把样式和模板当文本读、断言的是**选择器名与声明本身**，删改或合并规则就会红，而页面可能完全正常、别处也不会报；附上刚发生的实例（`487869b` 只跑了看起来相关的那一条，`token-page-layout` 红了 9 天）；
  - 用例红了**先判哪边过期**：规则是有意删/改名/合并的 → 把查询挪到声明现在的位置、保住原判据、在用例里写明为什么挪；规则是误删的 → 修样式、别动用例。**任何情况下不许靠删断言让它变绿。**
- 语言：最初按该文件既有惯例写了英文，**用户要求改中文，已改**（`3490f88`，内容不变只翻译）。文件其余部分仍是英文模板（与花盆那仓共用同一份骨架），未动。已自查文件内无 Hub / 私人目录痕迹，引用的三个用例文件都存在，文档里写的两条命令也原样跑过。
- 交付：photo-album `844d86a` + `3490f88`（均已 push）。验证：全量 `tests/*.test.js` 21 条全绿（真跑）。
- 未做：相册 APP（flutter）那份 AGENTS.md 没加同类规则——那仓本机跑不了 Dart 用例，规则落下去也执行不了，等有工具链的机器再说。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 底色改回渐变，卡片阴影收到 3px 3px

- 用户定位到真因：卡片阴影模糊 18px 太大，在每张卡四周铺开一圈暗、把卡之间的工作区底色熏脏，
  才显得「底色不搭」。上一条改白底是治错了症，已还原稿里的浅蓝渐变。
- `--zk-shadow-card` 改 `0 3px 3px rgba(16,51,91,.035)`。实测：边缘 alpha 8（稿 7.7），总量 24（稿 56）。
- 交付：minerals-frontend `b3de9df`（已推送）。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 表单控件高度/标签对齐/Tab 下划线动画

- el-select 的 `.el-select__wrapper` 写死 `min-height:32px`、不跟 `--el-component-size`，补规则后与输入框同为 40；
  表格内 36 的一档同时补 min-height，避免被 40 压过。
- `.el-form-item__label` 的 32 高改为与控件同高，实测标签与控件中线差 0px。
- Tab 下划线改回用 Element 自带指示器（自带 .3s 过渡）实现滑动，仅用一处 !important 压内联高度，
  宽度用透明边框 + background-clip 收窄到稿里的比例。
- 顶部卡按导出图取色改白底（稿标 135deg 渐变，实际渲染基本是白）。
- 交付：minerals-frontend `1bbbb84`（已推送）。

## 2026-09-17 | minerals-admin | SSH 开发机 | 1.8.4-list | 标签垂直居中 + Tab 样式误伤海运状态

- 表单标签文字比控件高 10px：`font:` 简写把前面写的 `line-height:40px` 重置成 20，加上 label 是
  `align-items:flex-start` 的 inline-flex，文字贴顶。改为 `align-items:center` + `line-height` 写在 `font` 之后。
- 「海运状态」（海运基本信息右上角的 el-segmented）被 Tab 条样式误伤：裸 `.el-segmented` 选择器把它也改成了
  下划线样式。收窄为 `.tab-box .el-segmented`，恢复原生药丸交互。
- 交付：minerals-frontend `8099dc7`（已推送）。

## 2026-09-18 | minerals-admin | SSH 开发机 | 1.8.4-list | 详情页文本域高度翻倍

- `type="textarea"` 统一给 `min-height: calc(var(--zk-size-control) * 2)`（80，输入框的两倍），页面皮肤层兜底。
- ⚠️ 必须带 `!important`：Element 按 `rows` 算出内联 `min-height`（rows=1 → 36px）压过选择器。实测 280×80，2.00 倍。

## 2026-09-18 | minerals-admin | SSH 开发机 | 1.8.4-list | 数字输入框步进按钮按稿重做

- 稿里是右侧 16×24 的细线步进图标、数值左对齐；Element 默认是两个 32 宽带底色的方块（还可能分列左右）。
  在皮肤层把两种变体统一，模板不改。
- 箭头用 `download_figma_images` 导出的 SVG 原件做 mask + `currentColor` 上色，hover/disabled 只改 color。
- ⚠️ 覆盖 `.el-input__wrapper` 的 padding 时把上下 1px 清零会让框矮 2px，和旁边下拉对不齐；已补回。

## 2026-09-18 | minerals-admin | SSH 开发机 | 1.8.4-list | 折叠开关按稿换皮

- 稿里折叠开关是 29×29、圆角 8、底 `#F5F8FC` 的方块按钮 + 15px 细线 chevron；当前是裸的 18px el-icon。
  在详情页皮肤层换皮，**未改 Collapse 组件**（79 个文件共用）。
- 确认 `download_figma_images` 可导矢量节点的 SVG 原件（本轮取了数字步进、折叠 chevron 两个）。

## 2026-09-18 | minerals-admin | SSH 开发机 | 1.8.4-list | 折叠开关提到通用组件层

- 样式从详情页皮肤层移进 `src/components/Collapse` 自身，全站 79 个用到该组件的文件都会变成
  29×29 圆角 8 底 `#F5F8FC` 的方块按钮（用户明确要求全站生效）。
- 组件 scoped 样式里选 Element 图标的 svg 要用 `:deep(svg)`。
- 交付：minerals-frontend `13f183d`（已推送）。

## 2026-09-18 | album-miniapp | SSH 开发机 | main | 虚拟支付 -15013 定位与端上金额自检

- -15013 官方含义 = goodsPrice 道具价格错误（抓官方文档页确认），顺带补全 -15011~-15021 对照表。
- 根因假设：服务端元转分用截断，`79.99*100=7998.999999999999→7998` 少 1 分；
  1 元与 298.99 元不受影响，与线上三条数据完全吻合。可证伪：19.99、69.99 应同样失败。
- 客户端不产出 goodsPrice（只发 goodsId+payType），故未改价格，只加「订单 amount×100 vs 签进的 goodsPrice」
  自检告警 + 错误码文案。用例 `virtual-pay-amount-guard.test.js`，全量 60 个通过。⚠️ 真机未复验。
- 交付：photo-album `8440633`（已推送）。⚠️ 该提交作者落成了 pg-dh（仓无 local config），已补配置，历史未改写。
- 实锤（`04dbc20`）：线上失败报文 `amount 79.99` vs `goodsPrice 7998`，少 1 分，推断成立；
  记录里补了服务端三种修法，并提醒改完要重算 paySig/signature。

## 2026-09-18 | flowerpot-app | SSH 开发机 | main | 周/月不给翻页 + 固件 98% 先亮一拍

- `DateRangeNavigator`：两个方向都翻不动时不画箭头（周/月本就一直传 null，箭头一直灰着），日视图不受影响。
- OTA 弹层：收到进度 ≥98 的第一拍先按升级中显示 98%，900ms 后才切「固件安装中」；模型 displayStage 未动。
- widget 用例按新节奏改写，原断言一条没删只是挪到一拍之后。
- 交付：flowerpot `f7de1b3`（已推送）。⚠️ 本机无 Flutter 工具链，analyze/test 未跑，需真机复看。

## 2026-09-18 | album-app | SSH 开发机 | main | iOS 屏蔽星币管理 + 核查「新对话」语种问题

- iOS 屏蔽星币管理：开关一处定义（`StarPayType.moduleHiddenOnThisApp`，用 defaultTargetPlatform），
  三个生效点（我的页行 + 间距、AI 胶囊不可点且去 `>`、路由兜底空页），旧口径注释就地标注已被覆盖。
- 「新对话」不跟语种变：**代码在 main 上已修**（`858ad7d` 2026-09-11 + `8666204` 09-14），
  HEAD 上 8 处渲染路径逐条核过、全有护栏。给了「看启动页 slogan 判断包新旧」的办法
  （新包 ≥9-16 显示「呈现美好」）。⚠️ 版本号常年 1.0.0+1，出包不递增，建议改流程。
- 交付：flutter `dde5eb6`（已推送）。⚠️ 本机无 Flutter 工具链，analyze/test 未跑。

## 2026-09-18 | flowerpot-admin | SSH 开发机 | main | 恢复系统配置菜单 + 去掉平台设备id

- 把 09-08 下线的四个模块里的**系统配置**单独恢复：api/config.js、views/ums/config/index.vue、
  `config` 路由、菜单脚本 checklist 的「基础信息配置」节点，按删除前版本原样还原；另外三个仍下线。
- 「平台设备id」按**配置名称**识别（configContent/configKey 归一化后比对三种写法），
  **展示与 setConfigDataEdit 负载同时排除**——只藏不排除会把隐藏字段原样写回。
  不按 configType 过滤：Swagger 不公开枚举含义，按类型会误杀后端以后新增的同类型配置项。
- 脚本节点没加 aliases：`findMatchingChild` 只对 appCode 为 `#` 的分组节点按名称查重。
  ⚠️ 后台那条菜单若现叫「系统配置」，`--apply --update` 会把它改名成「基础信息配置」。
- 交付：flowerpot-web `df9f74c`（已推送）。⚠️ 无 node_modules + 磁盘仅剩 ~1.3G，未跑 vite build，
  未真机验证；被排除项不回传是否安全取决于后端更新语义，首次保存后要回查配置还在不在。

## 2026-09-20 | minerals-admin | SSH 开发机 | feature-v1.8.4 | 底栏适配 + 详情页全量换皮 + 开关误触发修复

- **底部操作栏**：菜单收窄到 88 的 Rail 后底栏对不齐，根因是同一条宽度规则被抄了五份
  （组件 276/100、详情页皮肤 240/64、质押页 284、码头与堆场补录各 284、融资页 260/280）。
  改由框架下发 CSS 变量（`--zk-layout-sidebar` / `--zk-layout-ai-panel`），全仓不再出现
  `100vw` 减菜单宽度；AI 抽屉展开时底栏也会让位。下边距四种值（60/80/84/86）并成皮肤层一条。
- **详情页**：54 个 `handleDetail.vue` + 2 个补录页接入 `zk-detail-page`，删页面自画皮肤，
  88 处字面色值换令牌；皮肤层新增 `el-descriptions` 规范化（18 个页面在用）。只换皮肤，
  顶部信息卡与右侧栏未补（要按页定字段）。`DESIGN_SPEC.md` 同步。
- **顺手修基线**：`ledger-list` / `customs-data` / `car-list` 三个列表页此前被列表页迁移脚本截断，
  分支本来就构建不过，按 git 历史补回。
- **BUG（用户追加）**：咨询列表、帮助中心管理进页面就弹确认框并发状态接口 —— Element 的
  `el-switch` 在绑定值不等于 active/inactive 时创建即 emit change。归一 + 首帧丢弃双保险，
  并修了应付采购、进口采购、提单、出库计划单/出库单的同类问题。
- 交付：`vite build` 通过（1024MB 堆，31.7s），477 个 SFC 解析 0 失败；
  ⚠️ `vue-tsc` 在 1GB 堆下 OOM（不加堆、nas 无 node），未跑全量类型检查；无浏览器验收。

## 2026-09-20（追加） | minerals-admin | SSH 开发机 | feature-v1.8.4 | 开关弹框返工 + 海关数据页卡片重构

- **返工**：上一轮把「进页面弹确认框」的兜底放在页面层（换数据那一帧），盖不住翻页/改列设置等时机。
  改为组件层 `StatusSwitch`：值归一 + 丢弃挂载前的 change，每个开关实例各有守卫。全仓 9 处已换。
- **海关数据页**：错乱根因是三层 `el-card` 套住自带卡片外观的搜索卡/列表卡（卡中卡 + 双层卡头）。
  去掉 el-card，新增 `zk/list-page.scss`（`zk-panel` / `zk-stat-card` / `zk-chip`），统计卡按规范 5.2 重做。
- 交付：`aaaab2d`、`d8e9fd8`，合并远端后推送 `b6be1ec`；`vite build` 通过（33.6s）。
  ⚠️ 仍无浏览器验收；`vue-tsc` 依旧 1GB 堆 OOM，未跑。

## 2026-09-20 | album-app | SSH 开发机 | main | Wi-Fi 版分析三稿：TF 卡播放与 FPGA 升级

- 只改文档，无代码。协议原件用 pdf-parse 抽文本后逐条核对，结论写进 `WIFI_FRAME_FEATURE_GAP_AND_DETAIL_PAGE.md` §9。
- `play_tf` 下行零参数（只有 action/msgid/stamac）→ 选图/列目录/单张删除都做不了，
  App 只该出「播放 TF 卡内容 + 清空 + 容量显示」，不要做文件管理。
- `fpga` 与 `ota` 报文逐字段相同、都由设备自己下载 → 后台加「固件类型」维度即可；
  但 App 现在是「自己下包 + BLE 推送」，Wi-Fi 版没有进度上报，升级页要按状态式重做。
- 顺带修正二稿里 `ota_status` 这个协议中并不存在的 action；待确认清单扩到 32 条。
- 交付：album-app `61f3e6b`（已推送）。⚠️ 结论未经硬件确认。

## 2026-09-20（追加） | album-app | SSH 开发机 | main | 复查文档写入 + 顶部「更新记录」约定

- 用户复查：§9 在工作区文件、`origin/main` 同名文件里都在，本地与远端同为 `61f3e6b`，确实已写入并推送。
- 新约定（用户定）：**文档每次更新都在顶部写日期 + 简单主题**。
  `WIFI_FRAME_FEATURE_GAP_AND_DETAIL_PAGE.md` 标题下新增 `## 更新记录` 表（日期 / 主题 / 落点，倒序），
  原先埋在引言块里的「修订：」行提上来并补齐一稿~三稿；其余分析文档下次动到时照同一格式补。

## 2026-09-20 | album-app | SSH 开发机 | main | 评审 XT-IoT 平台实现方案 v1.0（重点：删图链路）

- 只改文档。产出 `docs/integration/XT-IoT平台_方案评审_协议与规格书对照_v1.0.md`（440 行），
  对照 `XT相框通讯协议_V1.3.1` 与 7.09/10.1/13.3 三份规格书。
- **删图链路不成立**：`image_refresh` 原文只说「清空 TF 卡」且回执无 `result`/`ack_msgid`；
  电子纸双稳态，不刷屏就一直显示被删那张；`strategy_bin` 的整包 bin 落在 TF，7.09 切图键
  「仅支持 TF 卡切图」还能把它翻出来；清 TF 会连 `down_int_img` 的六张内置图一起清；
  定时通讯默认 240 分钟才醒 600 秒，"立即下发"不成立。
  解法：先 `play` 换图、再择机 `clean_tf(OTHER)`，OSS 文件延后删；首推协议增补 `strategy_ack` 带 `imgid`。
- 另 14 条：投屏缺服务端转六色 4bpp bin（7.09 与 13.3/10.1 分辨率横竖相反）、`play` 地址不是 OSS URL、
  绑定未用 `device_config`、解绑不下发指令、状态码表里没有示例用的 `result:1`、`wifi_sleep` 字段自相矛盾等。
- 交付：album-app `7e1f9f3`（已推送）。⚠️ 全部结论未经硬件确认，A1~A18 待确认已列。

## 2026-09-20 | minerals-admin | SSH 开发机 | feature-v1.8.4 | 列表页五处按设计规范返工

- 五条需求里三条的根因在共用组件：① `ListTableCard` 新增 `tabs` + `v-model:active-tab`，
  审批任务的「待处理/已处理/我发起」从两张卡之间的裸 `el-tabs` 挪进列表卡白色卡头；
  ② 操作按钮改成**按文案自动分语义色**（删除红 `#E34855`、取消/禁用橙 `#ED8B18`、
  启用/确认绿 `#0A9B62`、其余品牌蓝），页面显式写的 type 仍优先——现状是 156 个按钮几乎全是
  `type="primary"`，按 type 分色等于没分；③ 列全写死宽度的表让出弹性列，表格才铺得满卡片。
- `ListSearchCard`：空标签的 div 高度塌成 0，整格控件高出一行 —— 价格行情、海关数据的日期筛选
  没对齐就是这个；补 `min-height` 兜底，并给两个字段补上真名字。
- 操作列宽按实际文案加宽：进口采购单 190→230、代理订单 220→230、站点列表 200→220；
  列比内容宽时整组按钮改居中，不再在按钮与 AI 钮之间豁洞。
- 规范同步更新 `DESIGN_SPEC.md`（5.3 标签不能留空、5.4 页签进卡头 + 表格铺满卡片、5.4.1 语义色表），
  两个组件的 README 一并更新。
- 交付：minerals-frontend `feature-v1.8.4`。⚠️ 本机无依赖，未跑 lint/构建，也未在浏览器里看过效果；
  已用 `@vue/compiler-sfc` 编译校验 7 个 SFC、dart-sass 编译两段样式、解包 element-plus 2.14.5 核对列宽算法。

## 2026-09-20（二稿） | album-app | SSH 开发机 | main | 平台侧澄清两通道后的评审修正

- 撤回一稿两条：`strategy_bin` 不是整包落 TF（协议没写落盘位置），7.09 切图键翻不出 App 通道的图。
  但结论更强：`image_refresh`/`clean_tf` 属于 TF 通道，**方案 §6 拿 image_refresh 删图是用错通道**；
  删 App 通道的图只需「服务端改列表 + 当前显示图推一次 play」。
- 「立即下发无法实现吗」：能实现，一稿把默认参数说成能力上限。按电气参数反推，
  2.4G 常连 4.59mWh/h ≈ 175 天，规格书「一天一刷 6 个月」本来就是这个工作点；要避开的是 5G 常连（≈42 天）。
- 三份规格书功能栏确实一致，但 **10.1 是横屏、7.09 与 13.3 是竖屏**（13.3 那栏按长边×短边写，一稿被误导）；
  另有刷图时间/续航/峰值电流/切图键/格式行五处差异。转 bin 按每台设备 width/height + 两个旋转角。
- 交付：album-app `d7dfb80`（已推送）。新增待确认 A19~A24。

## 2026-09-20 | minerals-admin | SSH 开发机 | feature-v1.8.4 | 工作区高度口径 + 滚动条藏起来

- 用户问「很多列表页都有滚动条，是高度没算好吗」。两种都有：
  ① **算错**：`.app-container`（14 个老页面）`min-height: calc(100vh - 130px)` 比可用高度多 8px、
  首页与工作台 `calc(100vh - 98px)` 多 40px（都漏了工作区自己的 20 上下留白）→ 常驻无用滚动条，
  统一改成 `min-height: 100%`；顶栏 fixed 时 `.app-main` 把顶栏扣了两遍（padding-top 已让过一次），
  内容区少一个顶栏、屏底空一条 → fixed 分支改 `height: 100vh`。
  ② **本来就该滚**：10 行两行高的表 ≈ 1100 > 可用 942。
- 按详情页同口径把 `.app-main` 的滚动条藏掉（它压在 20 的留白上还吃 6px 宽度，卡片因此比稿窄 6px）；
  表格内部的横向条保留（那是「还有列没看到」的唯一提示）。规范 5.1 补了竖向高度口径。
- 交付：minerals-frontend `feature-v1.8.4`。⚠️ 未跑构建（无依赖）、未在浏览器复核。

## 2026-09-20 | minerals-admin | SSH 开发机 | feature-v1.8.4 | 顶部页签条按稿落地（node 6:10654）

- 选中样式「不对」的根因：模板上的 `:style="activeStyle(tag)"` 给选中项内联了 `#F1F2FF`，
  内联压过 class，scoped CSS 里的选中样式从来没生效。删掉该函数，选中态只由 `.is-active` 决定。
- 页签条 = 规范 8 的子系统切换行（figma MCP 拉的 node 6:10654 与规范一字不差）：行高 34→**46**、
  padding 0 22、间距 8、下边 1px `#DCE7F3`、去掉阴影；页签直接复用全局 `.zk-chip`
  （选中 `#EDF5FF` + 90° 渐变 + 1px rgba(23,113,220,.35) + 12/18 Medium `#1771DC`，尾部 11px `×`）。
- 行高一改就会牵动工作区高度，所以把两条栏高收进 `--zk-layout-navbar` / `--zk-layout-tags-view`
  （design-tokens 一处定义），`Navbar` / `TagsView` / `.app-main` 全部读令牌；
  `ScrollPane` 写死的 `height: 39px` 改成占满页签条 + 藏掉原生横条；`width: 90vw` 改成 `flex: 1`。
- 交付：minerals-frontend `feature-v1.8.4`。⚠️ 未跑构建（无依赖）、未在浏览器复核。

## 2026-09-20 | flowerpot-app | SSH 开发机 | main | 回答「是否支持涂鸦返回的日志类型区别」（只查不改）

- **不支持**：消息通知页三档（日志/提醒/告警）是稿子的静态数据，点 tab 只换高亮不换数据，
  进页面提示「当前还没有支持的 DPID」；没有任何按类型分流的实现。
- 09-18 加的 `deviceMessages` 是**调试板**（Android 反射 dump 每条消息 bean 的全部 getter，
  键名带 `type` 的标色）——它存在的目的正是去回答「涂鸦有没有类型字段」，而 iOS 未接、真机未跑，
  所以这个问题在仓库里仍然没有答案。
- 花盆侧不用涂鸦消息/日志接口；历史曲线是 DP 131–139/164/165 自解包，日/周/月帧按类型区分解码。
- 另：割草机「告警」档可由 DP18 位图（+DP111 明细，未接）驱动，不必等消息中心。
- 本轮只读：未改代码、未提交。

## 2026-09-20 | flowerpot-app | SSH 开发机 | main | 设备消息改按设备 ID 取 + 解包核实消息字段

- 产品口径：**必须用 `getMessageListByMsgSrcId`**（标准 `getMessageList` 是聚合的，拿不到某台设备的
  全量消息——上一版调的就是它，打出来的内容不对）；**iOS 是另一个方法**
  `fetchEncryptMessageDetailListWithListRequestModel`（已记进代码注释 + 能力核对文档 + AI_CONTEXT）。
- 解包核实（`thingsmart:7.5.1` → `thingsmart-personal-api` → `tools/aar_class_dump.py`）：
  `IThingMessage` 的四个重载、`MessageType` 三常量、`MessageListBean.getDatas/getTotalCount`、
  **`MessageBean` 确有类型字段**（`msgType` + `MSG_TYPE_PRD_WARN` 等 + `msgTypeContent`，
  另有 `msgCode` / `alarmType` / `extendParams`）；**Home SDK 没有设备日志接口**。
- 桥接改成必填设备 ID、按名字取枚举、从少参重载往多参试、诊断记实际签名、不退回聚合接口；
  调试板加设备 ID 输入框与类型三选一。
- 交付：flowerpot `70188e4`（已推送）。⚠️ 无工具链，analyze/test/编译/真机未跑（四个 Dart 自检 +
  kt 自检绿）；「推送等级」落在哪个字段待真机确认；iOS 桥接未接。

## 2026-09-20（追加）| flowerpot-app | SSH 开发机 | main | 告警档默认 + 空结果自证

- 从字节码读出常量值：`MessageType.MSG_REPORT=1`（**告警**，默认取它）/ `MSG_FAMILY=2` / `MSG_NOTIFY=3`；
  `MessageBean.MSG_TYPE_PRD_WARN=4`（产品预警＝告警类）。
- 新增 `msgType:"ALL"`（三档依次各取一次，`perType` 写明每档几条）与**空结果时自动探**
  `getMessageMaxTime()` / `requestMessageNew()`，用来区分「这台设备没有」与「整个消息中心就是空的」。
- 交付：flowerpot `39648f2`（已推送）。⚠️ 仍未真机验证；「推送等级」落在哪个字段待确认。

## 2026-09-20（再追加）| flowerpot-app | SSH 开发机 | main | 真机日志的结论 + 三条诊断

- 真机日志证明调用链与命中的重载都对，但「设备 + 告警档」**返回 0 条**；
  同时 `getMessageMaxTime() → 1789916821`（**秒** = 当天 15:07 UTC）说明账号消息中心不空，
  `MessageHasNew` 解包只有 `alarm` / `family` / `notification` 三个 boolean。
- 剩两种可能：消息不在告警档，或它的 `msgSrcId` 不是这台设备
  （⚠️ 后台监控列表给的 `6c2649322ed1365a00cadl` 与本次查的 `6c707c…m7hm` 不是同一台）。
- 为分清这两种，补三条诊断：每档条数、探针结果展开成字段、空结果时按类型取一页
  （`getMessageListByMsgType` ≤20 条，只打身份字段、不进 items、仍不碰聚合接口）。
- 交付：flowerpot `337fa78`（已推送）。

## 2026-09-20（再追加 2）| flowerpot-app | SSH 开发机 | main | 调试板默认设备 ID

- 默认填 `6c2649322ed1365a00cadl`（后台监控列表里那条推送挂的设备），常量 `_defaultDeviceId`，
  置空即回到「已绑定的第一台」；输入框下面列出当前账号已绑定的设备 ID，便于先确认设备在不在账号里。
- 交付：flowerpot `ac23857`（已推送）。

## 2026-09-20（再追加 3）| flowerpot-app | SSH 开发机 | main | 更正：日志接口有，在 getRequestInstance 上

- 用户贴的实例方法清单是**消息中心**的，里面没有日志；我先前据此说「Home SDK 没有设备日志接口」**是错的**。
  重新解包：`ThingHomeSdk.getRequestInstance().queryDeviceOperateLogs(String,String,int,int,String,String,String,cb)`
  （回调泛型 `String`，原样 JSON，**只覆盖 DP 上报**）；`IThingDevice#getDataPointStat` 是 DP 统计不是日志；
  iOS 是 `queryDeviceOperateLogWithDpIds:offset:limit:startTime:endTime:isASC:`。
- 全类型事件日志（1 上线 / 2 下线 / 3 激活 / 4 重置 / 5 指令下发 / 6 固件升级 / 7 DP 上报 /
  8 信号量 / 9 重启 / 10 定时）只有**云端 API** `/v1.0/devices/{id}/logs` 有，要 AK/SK 签名 → 后端代理。
- 新增桥接 `deviceOperateLogs` + Dart 三层 + 调试板「拉设备日志」按钮；四处文档的错话已更正。
- 交付：flowerpot `7ac41fb`（已推送）。⚠️ 七参顺序未经真机校准。

## 2026-09-20（再追加 4）| flowerpot-app | SSH 开发机 | main | 调试板加版本印子与现场信息

- 问题还没定位（用户仍看不到那条 text2）。前两轮实际卡在"辨认不出现场"：看不出跑的是哪一版包、
  是不是同一个账号/家庭。加了 `probe-v3` 版本印子、`state.sessionDiagnostics`（uid/家庭/设备数）、
  以及「目标设备在已绑定列表里：是/否」，复制文本以这三项开头。
- 交付：flowerpot `3ceb3a6`（已推送）。下一步等用户按清单采集一次。

## 2026-09-21 | flowerpot-app | SSH 开发机 | main | 调试板加「复制全部」按钮

- 用户反馈安卓手机上长按复制不好按：标题行右侧加 `复制全部` 按钮（与长按共用 `_copyAll`，提示带字数）；
  复制文本改成任何时候都有内容（至少带 probe 版本、uid/家庭/设备数、目标设备与类型）。版本印子升到 `probe-v4`。
- 交付：flowerpot（已推送）。仍未真机验证。

## 2026-09-21 | flowerpot-app | SSH 开发机 | main | 定位：告警档整个账号是空的

- `probe-v4` 完整采集三个口径一致（按设备取 0 条、按类型取全账号告警 0 条、`alarm=false`）
  → 后台那条 `text2` 没落进消息中心的告警档，**问题在平台侧不在查法**。
- 顺带定下：`getMessageListByMsgSrcId` 只对告警档有意义（家庭/通知报 `101001 JSON PARSE EXCEPTION`）；
  类型字段够用（家庭 `msgType=-1`/`msgCode=ADD_DEVICE_FOR_LOCATION_MSG_V2`、通知 `msgType=0`/`LOGIN_MSG_CENTER`，
  细分用 `msgCode`）；该账号实际绑的是 `6c707c…m7hm`；`getMessageMaxTime` 与通知档最新时间对得上（秒）。
- 设备日志：方法在但空 dpIds/空时间被拒（`Illegal parameter error.`），改成四种取值逐个试；
  加 dpIds 输入框（默认 `103,105,106`）与最近 7 天毫秒时间窗。
- 交付：flowerpot `712db4f`（已推送）。待平台侧确认推送是否落消息中心。

## 2026-09-21（追加）| flowerpot-app | SSH 开发机 | main | 时间筛选与产品 ID

- `getMessageListByMsgSrcId` **没有时间参数**（四个重载多出来的只有两个图片 boolean），
  带时间的只有聚合的 `getMessageList(int,int,long,long,cb)` → 接成 `messagesByTime`（诊断用，
  先按毫秒试、空了按秒试，被接受的单位写进 `unit`），调试板加起止日期与按钮。
- 用户确认推送配在产品 `ehbx83xdh9jkmxvz` 上 → 已绑定设备改打 `设备ID(pid=产品ID)` 并判一行
  「账号里有没有这个产品的设备」：规则配在 A 产品、账号绑 B 产品，是"后台看得到 App 收不到"的典型成因。
- 交付：flowerpot `9b62a97`（已推送）。probe-v6。

## 2026-09-21（再追加）| flowerpot-app | SSH 开发机 | main | 目标设备不属于当前账号

- `probe-v6`：设备日志 dpIds 非空时三种取值全是 `PERMISSION_DENIED 没权限` → 参数格式已过校验、卡在权限 →
  **`6c2649322ed1365a00cadl` 不是当前账号的设备**（账号只绑 `6c707c…m7hm`），解释了按它的 `msgSrcId` 永远 0 条。
- 聚合时间窗单位实测是**秒**（毫秒 0 条、秒 2 条）；`msgTypeContent` 随接口变。
- 加「填账号里已绑定的那台」、设备日志 PERMISSION_DENIED 自动换已绑定那台重试、复制文本补 pid。probe-v7。
- 交付：flowerpot `da42d95`（已推送）。

## 2026-09-21（再追加 2）| flowerpot-app | SSH 开发机 | main | 设备日志跑通

- `queryDeviceOperateLogs` 真机跑通：`(设备ID, dpIds, offset, limit, 开始毫秒, 结束毫秒, "false")` →
  `{dpc, dps[{dpId, timeStamp(秒), timeStr, value}], hasNext, total}`；调试板解成一行一条。
- 消息中心：设备/产品都对上后三种问法告警档仍全是 0 → 设备、产品、时间都排除；剩平台侧（投递给触发设备的主人）。
- 补探针 `getDeviceDNDSetting` / `getAllDNDList`。probe-v8。交付：flowerpot `d3947b6`（已推送）。

## 2026-09-21（结案）| flowerpot-app | SSH 开发机 | main | 消息中心排查结案

- 用户确认监控列表那几条是 `6c26…cadl`（别人账号的设备）触发的，截图来自别人 → 本账号告警档 0 条是正确结果，
  App 查法没问题。调试板默认设备改回当前账号已绑定那台（probe-v9）。
- 剩：推送等级字段（本账号设备真触发一次再看）、设备日志第七参语义、iOS 两个接口、三档接真数据、事件日志走后端代理。
- 交付：flowerpot `952de08`（已推送）。

## 2026-09-21 | minerals-admin | SSH 开发机 | feature-v1.8.4 | 提单详情报错排查

- 用户未给报错原文。13 个相关 SFC 编译全通过 → 运行时问题。找到并修掉两处确定会抛错的：
  `SettlementInfo` 对字典 `.find(...).label` 没判空（切到结算信息 / 保存时触发）、`CustomsInfo` 弹窗 `JSON.parse` 没兜底。
- 另发现队友的 automated batch synchronization 会删注释（只删注释不动代码），与本次无关。
- 交付：minerals-frontend `a818871`（已推送）。⚠️ 未确认是用户遇到的那一个，等控制台报错原文。

## 2026-09-21 | minerals-admin | SSH 开发机 | feature-v1.8.4 | 详情页顶部信息卡

- 提单顶部信息卡改为只在详情显示（新建/编辑不出现）；其余 53 个详情页补上「XX详情 + 一句副标题」
  （47 个共用 handleDetail 的用 `v-if="+pageType === 3"`，金融产品与 5 个自定义 detail.vue 直接放/包一层）。
- 跳过国内采购订单（自带标题区）与消息设置（配置页）。卡与下方留 12，紧跟 Tab 条时不加。
- 交付：minerals-frontend `de8b086`（已推送）。54 个 SFC 编译通过，未在浏览器看过。

## 2026-09-21 | minerals-admin | SSH 开发机 | feature-v1.8.4 | 工作区顶栏按稿落地

- 栏高 64→76（只改令牌，工作区与侧边栏弹出面板跟随）；品牌区、AI 入口、控制塔文字链、上下文切换框 326×40、头像区按 node 371:2852。
- 帮助中心稿里没有但留了空位，保留。交付：minerals-frontend `3fb5356`（已推送）。未在浏览器看过。

## 2026-09-21 | minerals-admin | SSH 开发机 | feature-v1.8.4 | 顶栏复核返工

- 机器人换成 Figma 按节点渲染导出的 2 倍图；帮助中心图标重画（稿里没有该入口）；文字链图标居中。
- 推送前用 headless Chromium 按真实模板/样式渲染，量图标与文字中心差 0px，并与稿并排比对。交付 `142ef82`（已推送）。

## 2026-10-09 | minerals-admin | work | feature-v1.8.5 | 仓储 Figma 页面

七个列表及共享表单补齐展示，接入 28 个 Figma 原始 SVG，修复黑底和居中；静态统计待接口。快速构建通过，类型检查保持 28 个历史错误，页面及筛选边界检查通过。交付：待提交，随后同步并处理提单校验。

## 2026-10-09 | minerals-admin | work | feature-v1.8.5 | 提单海运校验

先提交仓储 0eaf6014 并 pull 最新，再取消到港日期对必填与最少一条尾程。新增/编辑四种示例场景通过，快速构建成功，类型检查剩余 26 项历史错误，无新增。交付：本地提交中，显式推送目标待确认。

- 同日最终交付：正矿 feature-v1.8.5 已显式推送，仓储 0eaf6014、提单 f152a424；无 upstream 配置变更，业务工作区干净。

## 2026-10-10 | flowerpot-app | work | main | 删除确认与割草机稳定性

核实长按计划的二次确认，补上确认期间上报变化保护；完善首页操作异常、旧会话回调、关机指令拦截及 Android 实例回收。76 项 Flutter 回归与 Android arm64 原生编译通过，静态检查通过。交付：f5905d7，提交后再次 pull 并已显式 push origin main，工作区干净。未生成 APK；原生闪退根因仍需真机日志确认。详细实现与验证记录在目标项目文档中。

## 2026-10-10 | album-app | work | main | 恢复 iOS 星币入口

按用户要求仅开启原有入口供截图，恢复「我的」、AI 余额和「去充值」跳转，未接内购或新增业务代码。41 项现有回归、两文件静态分析及 diff 检查通过，CodeGraph 已同步，未做 iOS 真机验证。交付：68e4dee，提交后再次 pull 并已 push origin main；原有 4 个本地提交一并推送，原有 pubspec.lock 与 Android 报告修改按授权保留，不纳入本次提交。

## 2026-10-10 | flowerpot-app | work | main | 同类设备提示一致性

核对列表状态胶囊与公共 toast 已共用，统一割草机完全离线提示为「设备已离线」，保留 DP113 关机文字及进入页面连接蓝牙的例外。65 项回归、四文件静态分析及差异检查通过，CodeGraph 已同步；修复列表测试夹具轮询清理，运行时轮询未改。交付：030ed0e，提交后 pull 并已 push origin main，工作区干净；未真机、未生成 APK。

## 2026-10-10 | flowerpot-app | work | main | 启动安全与整小时设置

自动/定点/继续每次连续安全确认、时长选择，DP119成功再启动；回归/停止跳过，移除按钮蓝牙/RSSI门禁。按用户确认使用整小时和当天18点截止，不足1小时或超时友好提示，失败/取消/会话变化不启动。88项回归、8文件静态分析、四项Dart自检及差异检查通过，索引同步。交付：eb7b10f，提交后再次pull并已push origin main，工作区干净；未真机、未生成APK。Excel临时锁文件由用户关闭文档后消失，未操作该文件。


## 2026-10-12 | taiqian-front | home | master | qianrong 全局列表与详情规范

以正矿 feature-v1.8.5 的现行 DESIGN_SPEC 和 dh 改动为参照，集中令牌/详情皮肤，34 表单接入，7 负责模块头卡及返回，用户组角色权限区和资料/日志交互补齐；公开规范及详情用法随应用提交。构建、44 Vue/268 原函数、23 场景、容器降格、16 页和 demo 八种桌面尺寸回归通过；全程无 POST 或真实业务请求，未联调/部署。交付 master / 7d3dd63，提交后 pull/push 成功，原锁文件保留不提交。正矿分支与源码保持，菜单权限迁移等待后端。具体对照与验收由项目维护文档记录。


## 2026-10-12 | 全部七项目 | work | 当前同名分支 | 拉取与关联

花盆APP main/d15eef0、花盆后台 main/e653396、相册后台 main/322e960、相册小程序 main/118ff7e、相册APP main/68e4dee、正矿 feature-v1.8.5/f152a424、泰乾超级 master/7d3dd63 均 pull 成功；七索引最新。三个仓库四个原文件按授权暂存恢复、哈希一致。泰乾超级复用 home 私人资料，补公司映射与五项挂载；业务不新增受控修改、不构建或部署，统筹关联文档单独提交同步。

## 2026-10-12 | flowerpot-app | work | main | 割草机 OTA 耗时与差分核查

核对 Android SDK 原生升级链路、进度回调、版本兜底与实际 AAR，区分手机 App 和设备 TuyaOS 的接口/差分职责，审查涂鸦 AI 的超时及重试解释。记录终态回调漏接和设备上报收尾现状，仅更新业务文档；44 项回归中 42 通过、2 项花盆 DP168 基线失败，无真机，耗时根因与差分状态待实际日志/固件配置。交付 main / 7ce31b3，提交后 pull 并 push 成功，业务工作区干净；未生成 APK、升级 SDK 或修改平台。

## 2026-10-12 | flowerpot-app | work | main | 三项 OTA 收尾优化

业务已推送 61a71b7：Android 超时/文本失败回调、DP112 提前版本报告到安装阶段重验、DP116 拒绝/失败共享收尾；同步当前文档与历史记录。111 项 Flutter 相关回归和 23 项实际 SDK 断言通过，Android arm64 Kotlin 编译 17 秒通过，静态自检、链接、diff、信息隔离及 CodeGraph 检查通过。两条既有 analyze 提示和两项不相关植物后台断言失败已如实记录。提交后再次 pull、push 成功，工作区干净；未真机/打包，实际耗时仍待对照测试。


## 2026-10-14 | flowerpot-app | work | main | 弹框长内容与滚动

674e0dd 已提交、再次 pull 成功并推送。公共确认/输入/提示及专用更新、OTA、时间、校准、Wi-Fi等弹层限制正文高度、显示可交互滚动条并保持按钮可见。14项新增专项、18文件静态分析通过；相关旧失败及全量644通过/133失败和基线对照如实记录。未真机/打包，原始资料按用户选择备份不提交；详细入口在业务当前和历史文档中。后续在线状态检查另起一轮先pull。


## 2026-10-14 | flowerpot-app | work | main | 设备在线状态只依赖涂鸦

4e31fc5 已提交、再次pull成功并push；移除本地探测离线覆盖和网络回调混用，列表直接显示SDK online，DP113安全门禁保留。补iOS状态来源与DP合并/迟到查询保护。120项Flutter与9原生代理检查通过，AndroidKotlin实际SDK编译通过；无新增Dart诊断，未Xcode/真机/打包。具体契约和历史由业务文档维护。后续滚动条外观确认另起新一轮同步。

## 2026-10-14 | flowerpot-app | work | main | 常驻品牌滚动条

ac528b5已提交、再次pull/push成功；编辑周X实际组件双端两尺寸4场景及108相关回归通过，六Dart分析无诊断。品牌滑块/轨道常驻可拖，按钮固定，测试渲染核对外观；未真机/打包。后续三项离线与割草机控制需求另起一轮先pull。

## 2026-10-14 | flowerpot-app | work | main | 离线门禁与继续

80d9726已提交、再次pull/push成功；离线不可控制或修改参数、不提示OTA，停止/故障继续只发DP2、不重新选时长，待机继续置灰。核心119通过，扩展203通过/1旧布局断言失败基线复现；静态无新增诊断。未真机/打包，具体契约及验证在业务文档。复制整周修边遗漏另起同步迭代。

## 2026-10-14 | flowerpot-app | work | main | 复制整周修边

f594e0a已提交、再次pull/push成功；按V2.6修正DP101星期分组、七天沿边位和回读解释，真实编辑复制修边开/关及现场修改后七天一致；取消不发。147回归、五Dart分析通过，CodeGraph及文档核验通过；未真机/打包，协议与现场固件一致性待验。前述滚动条和离线/继续交付保留，具体实现由业务当前及历史文档维护。

## 2026-10-14 | flowerpot-app | work | main | 计划DP来源与下发核查

df47b16已提交、再次pull/push成功；移除计划本地乐观显示，收发诊断分离，修复已报停用默认时间丢失并校验完整七天/参数，计划拒绝回执提示。185回归及六Dart分析通过，SDKraw转换只读核验，未真机/打包。用户所述日期的实际默认DP仍待原始包，未把合成样例当现场数据；详细契约及边界由业务文档维护。

## 2026-10-26 | taiqian-front | ssh | master | SSH接入与私有挂载

用户称「超级泰乾-qianrong」，核实/home/cc/dh/tq-plus即泰乾超级front仓库（master/9975d7f，pull已最新），复用taiqian-front；手动建立五项私有软链接与本地忽略，业务工作区干净，无业务提交。无node/codegraph，构建与索引未运行。

## 2026-10-26 | taiqian-front/qianrong | ssh | master | 企业用户去掉超级管理员信息

536f662已提交、再次pull/push成功；新增/编辑/详情删除超级管理员分组，白名单保留orgAdmin字段编辑原样回传。无Node，未构建/浏览器验证/真实请求。

## 2026-10-26 | flowerpot-app | ssh | main | 割草计划两时段间隔10分钟

c7ccdc1已提交、再次pull/push成功；编辑周X保存要求两启用时段间隔≥10分钟（08:00–12:00后最早12:10），下发底线仍只拦相交。单测已更新，无Flutter未运行，未真机。

## 2026-10-26 | taiqian-front/qianrong | ssh | master | 角色配置权限改独立页面

a2d99e5已提交、再次pull/push成功；弹窗迁到permissions.vue独立路由，去掉静态/演示标识，数据仍为前端模型不落库。无Node，未构建/测试/浏览器验证。

## 2026-10-26 | flowerpot-app | ssh | main | 割草机倒计时改用DP121

e29a8f1已提交、再次pull/push成功；倒计时改由设备DP121当前计划（et−now）驱动，DP119不再计时、不存本机终点，隐藏规则不变。测试已重写，无Flutter未运行，未真机。

## 2026-10-26 | flowerpot-app | ssh | main | 倒计时规则+OTA日志文件

51cd0f0已提交、再次pull/push成功；倒计时只按DP121剩余为0隐藏、DP119后转圈等计划（60秒上限）；OTA进度层开着不弹提醒；OTA全过程（原生原始字段/状态判定/界面）写手机文件。未编译未测试，pubspec.lock待更新。

## 2026-10-26 | flowerpot-app | ssh | main | 五项改动简明说明

c44a8c4已提交、再次pull/push成功；docs/reports五项改动说明改为简明版（逐项说明、联调包打包命令、取日志方法与复制过长的已知限制、验收要点）。纯文档。

## 2026-10-26 | flowerpot-app | ssh | main | OTA日志改分享文件

75bb666已提交、再次pull/push成功；「OTA日志」合并保留日志为一个txt，经share_plus系统分享（微信/QQ/邮件），去掉剪贴板复制。新增share_plus，lock待更新；未编译未测试。

## 2026-10-26 | flowerpot-app | ssh | main | 10-26两份说明合并

490dc86已提交、再次pull/push成功；倒计时改用DP121说明与五项改动说明合并为 docs/reports/2026-10-26-割草机倒计时与OTA改动说明.md，按用户要求只写按DP121的当前规则、OTA提醒、OTA日志用法、打包与验收，不写改动过程；旧两份删除，导航与引用改指新文件。纯文档。

## 2026-10-26 | minerals-admin | ssh | feature-v1.8.5 | SSH接入与私有挂载

核实/home/cc/dh/zk即正矿（feature-v1.8.5/1c9e465，pull已最新，origin为GitHub），复用minerals-admin；手动建立五项私有软链接与本地忽略，业务工作区干净，无业务提交。无node/codegraph，构建与索引未运行。

## 2026-10-26 | minerals-admin | ssh | feature-v1.8.5 | 提单Tab条遮挡修复+缓存排查

55ea33a已提交、再次pull/push成功；提单详情affix偏移改按滚动区顶边，不再遮挡页签条（未构建/浏览器验证）。页面缓存失效仅分析：菜单2.0去掉路由拍平致keep-alive只包到ParentView，结论在私人维护文档。

## 2026-10-26 | minerals-admin | ssh | feature-v1.8.5 | 恢复路由拍平修复缓存

357085c已提交、再次pull/push成功；注册路由前拍平为模块-页面两层，keep-alive重新命中页面组件，侧栏三层与URL不变。未type-check/构建/回归；无组件名等次因未改。

## 2026-10-26 | minerals-admin | ssh | feature-v1.8.5 | 列表缓存名称对齐

728aa1d已提交、再次pull/push成功；toList刷新名与列表组件名对齐5处（车辆、提货、仓库、场地、内贸销售），其余不一致待后端路由名确认。未type-check/浏览器验证。

## 2026-10-26 | minerals-admin | ssh | feature-v1.8.5 | 保存后回列表走toList

9a2f001已提交、再次pull/push成功；授信集中器、帮助中心、仓库管理保存成功经toList刷新列表，授信集中器列表名对齐。未type-check/浏览器验证。

## 2026-10-26 | taiqian-front/qianrong | ssh | master | 角色配置权限页UI

264cd15已提交、再次pull/push成功；配置权限页改详情头卡+白底区块卡。未构建/浏览器验证。

## 2026-10-26 | taiqian-front/qianrong | ssh | master | 系统中心点列表不再调详情

61b359c已提交、再次pull/push成功；9个系统中心页面改为只在本页激活时按本页参数加载，新增公共逻辑与回归用例。测试未运行。

## 2026-10-26 | minerals-admin | ssh | feature-v1.8.5 | 附件上传框文字重叠

9ea735a已提交、再次pull/push成功；仓储附件上传框提示改入拖放区排版，修复与上传文字重叠（四个仓储表单共用）。未构建/浏览器验证。

## 2026-10-26 | minerals-admin | ssh | feature-v1.8.5 | 出库单日期时间戳+附件提示

a2d0779已提交、再次pull/push成功；出库单提交日期字段转毫秒时间戳，出库附件必填改中文提示。未构建/联调。

## 2026-10-26 | taiqian-front/qianrong | ssh | master | 角色配置权限页行级/列级/预览接口化

3063971已提交、再次pull/push成功；行级/列级复用列表“数据权限”“列字段配置”同一组件与接口（行级去本企业），预览按previewRoleId调所选列表接口取最全3条。未运行测试/构建/浏览器。

## 2026-10-26 | album-miniapp | ssh | main-wifi | WiFi版STEP0联调基础+STEP1搜索

bb1596f已提交、再次pull/push成功；IoT 客户端（错误码/HTTP/WS）、搜索区分WiFi版/蓝牙版并查规格拦截未知设备、新增WiFi配置与配网状态静态页。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | WiFi搜索sizeModel显示与未知设备拦截补强

6a6e669已提交、再次pull/push成功；WiFi行尺寸读sizeModel（没配--寸），IJ_+12位一律按WiFi版、空壳记录算查不到、点未知设备行直接弹窗。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 配网状态页步骤加序号

已提交并 pull/push；配网状态页四个步骤前加序号 1~4。未在开发者工具/真机查看。

## 2026-10-26 | album-miniapp | ssh | main-wifi | WiFi问题确认修正 + STEP2配网

cc27c6e（规格查询去缓存、返回形状兼容与日志、白圈序号）、e484452（BluFi 下发 WiFi、老服务绑定、since 轮询在线，配置页接当前 WiFi 与 2.4G 列表）已提交、再次 pull/push 成功。mqtt_config 暂不下发、BluFi 未加密。未运行测试，未真机/固件联调。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 未知设备提示复用弹层样式

已提交、再次 pull/push 成功；未知设备提示改用首页同款底部提示弹层。未运行测试，未真机查看。

## 2026-10-26 | album-miniapp | ssh | main-wifi | WiFi配置页5G不回填、iOS列表入口

8f6770f已提交、再次pull/push成功；只有确认2.4G才回填，5G/频段未知弹列表，去掉partialInfo，iOS补当前网络与获取附近入口。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | WiFi配置页统一先弹列表

已提交、再次pull/push成功；进页面统一先弹WiFi列表、不自动回填，当前连接的网络标注排第一。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 配网先进WiFi列表、尺寸loading与蓝牙尺寸

b04efc7已提交、再次pull/push成功；新增WiFi列表页（选中后进账号密码页，界面回到e484452版式），规格查询改小圆圈loading，蓝牙版尺寸同口径显示--寸并打产品列表日志。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | WiFi列表改由设备扫描

4aaac95已提交、再次pull/push成功；蓝牙连设备后经BluFi让设备扫描附近WiFi（名称+信号强度），会话保留给配网复用。依赖固件支持；未运行测试，未真机/固件联调。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 设备WiFi列表字段打印

已提交、再次pull/push成功；非正式版WiFi列表页每条打出设备回包字段与原始字节；标准BluFi无信道/频率，无法按频段过滤。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 配网先连设备、扫描报错可见与联调日志

已提交、再次pull/push成功；搜索页先蓝牙连设备再进列表，扫描前切STA、设备报错即时提示，非正式版列表页联调日志。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 设备扫描等待放宽到60秒

已提交、再次pull/push成功；WiFi列表等设备回包上限12秒→60秒。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 设备WiFi列表真实格式与2.4G过滤

已提交、再次pull/push成功；按真机日志解析自定义数据文本行（ssid/rssi/ch），按信道只留2.4G，边收边显示、最后一批后等5秒结束。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 信号格与隐藏网络过滤

已提交、再次pull/push成功；信号强弱改仿iPhone信号格（搜索列表与WiFi列表共用），WiFi列表名称为空的不列。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 选择WiFi页按线上处理

已提交、再次pull/push成功；去掉页面调试内容，提示语下加手动输入灰字入口，标题改设备附近的2.4G WiFi。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | WiFi密码小眼睛

已提交、再次pull/push成功；密码框加小眼睛切换明文/****（默认明文）。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 信号格与文字对齐

已提交、再次pull/push成功；信号格组件外层改为不占行高的居中inline-flex。未运行测试，未真机确认。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 信号格改绿色

已提交、再次pull/push成功；信号格点亮改为绿色（与WiFi图标同色）。未真机确认。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 信号格分色与提示文案

已提交、再次pull/push成功；信号格蓝牙版蓝色、WiFi版绿色，手动输入提示改「请点击此处手动输入」。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 手动输入提示改回

已提交、再次pull/push成功；灰字改回「若列表搜索不到您的wifi，请手动输入」，信号格分色不变。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 选择WiFi页样式优化

已提交、再次pull/push成功；手动输入改为底部居中次按钮，列表卡片样式优化。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 配网日志

已提交、再次pull/push成功；配网全程日志（密码打码），状态页开发/体验版显示可复制。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 选WiFi两步、密码默认加密、配网日志写清接口

已提交、再次pull/push成功；选中+连接两步、手动输入文字居中、密码默认加密、配网日志逐接口记名称/地址/参数/返回。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 配网第4步先在线后绑定

已提交、再次pull/push成功；第4步改为在线查询成功后再老服务绑定。与文档推荐顺序相反待后端确认；未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 点行只选中、设备ID两种写法、未知设备原因

已提交、再次pull/push成功；点搜索列表只选中，规格查询带/不带冒号都查，未知设备提示在开发/体验版写出原因。未运行测试，未真机。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 选择WiFi改回一步

已提交、再次pull/push成功；点一行即进账号密码页，去掉连接按钮。未运行测试。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 配网日志按全流程①~⑯标注

已提交、再次pull/push成功；只改日志加流程标签与参数，流程不变。opmode 0x00/0x01 不一致待确认；未运行测试。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 配网日志只留真实参数

已提交、再次pull/push成功；去掉流程文档示例数据，只保留App运行时拿到的参数与③④⑤⑦⑭⑮标签。未运行测试。

## 2026-10-26 | album-miniapp | ssh | main-wifi | 下发mqtt_config

8a324eb已提交、再次pull/push成功；config写入EMQX设备账号（mqtt.boltfox.cn:11883），配网第2步下发mqtt_config，日志打码凭据。未运行测试，未真机。

## 2026-10-27 | minerals-admin | ssh | feature-v1.8.5 | 出库单已出库货物信息去掉出库单号、新增页不显示查看详情

4b54a20已提交、再次pull/push成功；共用模板删「出库单号」列（新增/编辑/详情），操作列「查看出库单详情」新增页不渲染。未构建、未浏览器验证。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 配网按设备入网流程补齐

100aaff已提交、再次pull/push成功；第2步补国家码01（pending优先、失败换msgid重试一次、不阻塞），连接WiFi后释放蓝牙；改回先绑定后轮询在线；msgid 16位、回执5秒；绑定deviceId改12位不带冒号。未运行测试，未真机。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 设备ID冒号口径

d9546b8已提交、再次pull/push成功；绑定deviceId改回带冒号、搜索列表显示带冒号；getProductByDevice与IoT在线/信息查询只传不带冒号（取消带冒号补查）。未运行测试，未真机。MQTT密码接口待接入。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 配网MQTT参数改调接口

9172aff已提交、再次pull/push成功；配网第2步先调 IoT /api/device/provisioning/mqtt 取参数（失败/不完整/401不动设备），config删除设备账号密码。未运行测试，未真机。密码仍在git历史，轮换待后端定。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 配网密码不记录、响应不缓存

969b99d已提交、再次pull/push成功；带密码的蓝牙帧不出原始字节，MQTT参数请求no-cache/no-store、发完即置空。未运行测试，未真机。git历史8a324eb仍含旧密码，处置待用户定。

## 2026-10-27 | album-miniapp | ssh | main-wifi | WiFi列表页手动输入提示改文案

a991453已提交、再次pull/push成功；灰字改为「若搜索不到您的wifi，请手动输入」，测试断言与文档同步。未运行测试。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 配网状态页失败按钮改上下布局

e93bae2已提交、再次pull/push成功；重新配网整行主按钮在上，取消改橙色文字在下。未运行测试，未真机看效果。

## 2026-10-27 | taiqian-front | ssh | master | 菜单列字段入口收窄、企业用户列表调整

8ee8dd4：菜单管理“列字段设置”只给名称含“列表”的C页面菜单；7ef890f：企业用户列表去掉所属用户组列，企业用户类型按org_type字典显示。均已再次pull/push。未构建/测试。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 我的设备分组、删配网日志、WiFi投屏与设备详情

7f82e1c 我的设备WiFi版/蓝牙版分组（WiFi卡云端状态+投屏/刷新状态）；20b688e 删除配网日志；870ab09 WiFi投屏（上传进度、WS+状态查询兜底、TIMEOUT修正）与WiFi设备详情页。均已再次pull/push。未运行测试，未真机/联调；投屏记录与首页等入口未接。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 首页与图库投屏入口接WiFi版

22375c6已提交、再次pull/push成功；首页设备卡WiFi云端状态、拍照/相册不连蓝牙只确认在线；图库弹层标WiFi版、选中不连蓝牙。未运行测试，未真机；AI对话入口未接。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 搜索列表类型标签合并尺寸、信号格上提

f336637已提交、再次pull/push成功；搜索设备列表「WiFi版/蓝牙版」标签挪到第二行包住尺寸（如WiFi版·5.89寸），信号格上提约3px。未运行测试，未真机。

## 2026-10-27 | album-app | ssh | main-wifi（新建） | WiFi版功能对齐小程序main-wifi

自 main/399e8c7 新建 main-wifi 并推送；cb44b1d 已提交、再次pull/push成功。移植小程序 main-wifi 的 IoT 客户端与推送、BluFi 配网三页、搜索列表标签合并尺寸与信号格、我的设备分组、WiFi 设备详情与 WiFi 投屏、首页/图库入口。main 已与小程序 main 对齐、未改。无 Flutter，未编译未测试未真机；dart format 语法解析通过。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 首页设备卡居中、默认昵称取完整广播名、显示尺寸

5989e93已提交、再次pull/push成功；首页设备卡图文居中（space-around→center+gap）；两类设备绑定默认昵称传完整蓝牙广播名（WiFi版原传产品名）；名称下加「WiFi版/蓝牙版·尺寸」标签。未运行测试，未真机。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 首页WiFi卡状态电量同行、我的设备设备ID前加尺寸

3a6afa1已提交、再次pull/push成功；首页WiFi卡在线状态与电量一行；我的设备设备ID前显示尺寸（不带类型，没配--寸）。未运行测试，未真机。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 首页蓝牙卡连接状态与电量同一行

de12dbf已提交、再次pull/push成功；首页蓝牙卡连接状态与电量排一行，连接蓝牙按钮仍在下一行。未运行测试，未真机。

## 2026-10-27 | album-miniapp | ssh | main-wifi | WiFi投屏日志可复制；预览横竖向反了待定

fcfffed已提交、再次pull/push成功；WiFi投屏结果页加可复制投屏日志（开发/体验版），记设备宽高与旋转、图片尺寸与导出角、接口参数返回、WS推送、状态查询。预览横竖向反了已定位（WiFi产品接口宽>高），待确认旋转方向后改。未运行测试，未真机。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 新增WiFi版删除指定照片方案文档

9c3abcc已提交、再次pull/push成功；docs/wifi/删除指定照片方案.md（无TF卡删图：删云端记录、屏上那张补发play、不能用clean_tf/refresh、待确认项），docs/README索引同步。纯文档。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 选择WiFi页去掉2.4G字样

f049ed4已提交、再次pull/push成功；删顶部「设备仅支持 2.4G WiFi 配网」，标题改「设备附近的WiFi」；过滤逻辑与其他页提示未动。未运行测试，未真机。

## 2026-10-27 | taiqian-front | ssh | dev | 新建dev分支；qianrong登录页背景铺满

987df92已推送（远端无dev，按用户确认从master新建）；背景改img+object-fit cover、外层最小高度不低于视口，根因为后一style块height:auto覆盖100vh。未构建，未浏览器。

## 2026-10-27 | album-miniapp | ssh | main-wifi | WiFi版对接休眠状态

28c6cb4已提交、再次pull/push成功；按休眠状态对接说明接 status：设备卡与详情显示休眠中（缺status按online回退），投屏入口及4041按休眠提示「唤醒后可操作」。未运行测试，未真机。

## 2026-10-27 | flowerpot-app | ssh | main | 核查纪念日/OTA两项+今日简报
- 两项确认已完成并在远端；新增今日改动简报（无代码/技术描述），main/506e876 已推送。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 协议 V1.4 对接 + 全页面联调日志浮窗
- 投屏不等 ack、多张只刷最后一张、写我的上传；新增 WiFi 轮播设置页（imgUrls 选图）；WiFi 照片删除；已关机状态；35 页左下角可复制日志浮窗。main-wifi/4362372 已推送。未运行测试，未真机、未联调。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 首页与列表订阅 WiFi 状态推送
- 新增 wifi-watch：推送只重查那一台、长连接重连成功全部重查、隐藏退订；不做定时轮询。main-wifi/052e015 已推送。未运行测试，未真机。

## 2026-10-27 | album-miniapp | ssh | main-wifi | 按服务端反馈补齐休眠设置 / 消息中心
- WiFi 详情新增休眠设置（关闭 / 周期 / 一次性）与消息中心（角标、分页、已读、推送刷新）；轮播回显全选、不选不让存、保存后立即投第一张；删除按 deviceAction 提示。main-wifi/c53cebd 已推送。未运行测试，未真机、未联调。

## 2026-10-29 | taiqian-front | ssh | dev | 企业用户实控人身份证号 18 位格式校验
- 新增/编辑企业用户「实控人身份证号」选填，填了须为 18 位身份证格式，maxlength 18。dev/80cfcf6 已推送。未构建、未联调。

## 2026-10-29 | album-miniapp | ssh | main-wifi | WiFi配网恢复2.4G提示与频段过滤
- 撤回 10-27/10-28 去掉 2.4G 的改动：选择WiFi页与账号密码页恢复「设备仅支持 2.4G WiFi 配网」提示条，标题「设备附近的2.4G WiFi」，搜不到提示写 2.4G，列表恢复只留 2.4G。main-wifi/5a0be2d 已推送。未运行测试，未真机。

## 2026-10-29 | taiqian-front | ssh | dev | 部门、用户、角色所属企业按账户类型
- 平台账户（00/01）新增部门、用户须选所属企业，按企业取上级部门/归属部门/角色/岗位；非平台（02/03）不选、后端取登录企业；角色非平台按登录企业取用户组，用户组仍必选。dev/4df38d0 已推送。未构建、未联调。

## 2026-10-29 | album-miniapp | ssh | main-wifi | 分享列表成员加入时间取 joinTime
- getShareUserProductList 出参新增 joinTime（Swagger 已核），成员「加入时间」改取 joinTime 原样显示，空则「--」，不再用 createTime 等顶替。main-wifi/d3e14ed 已推送。未运行测试，未联调/真机。

## 2026-10-30 | taiqian-front | ssh | dev | 菜单管理新增全放开 + 部门上级校验误报
- 菜单管理所有行（含按钮）显示「新增」，按钮也可作上级菜单；部门编辑表单先于部门树赋值导致 change 校验误报「上级只能选择一级部门」，改为树就绪后同刻赋值并清校验。dev/7a16416 已推送。未运行测试，未构建/联调。

## 2026-10-30 | taiqian-front | ssh | dev | 角色表单用户组 id=0 视为有效
- 角色新增「用户组」下拉不再滤掉 id=0 的平台运营组（原按 validId 视 0 为空），编辑回显、按组取菜单树同步放行。dev/e8bea29 已推送。未运行测试，未构建/联调。

## 2026-10-30 | taiqian-front | ssh | dev | 角色 id=0 有效，修复配置权限页报错与删除无效
- d2a01cf 漏导入 validId，导致配置权限页报 ReferenceError、角色列表删除/启停无效；按用户口径角色 id=0 有效，新增 validRoleId 统一角色编号校验。dev/2bfdd71 已推送。未运行测试，未构建/联调。

## 2026-10-30 | taiqian-front | ssh | dev | 菜单表单「是否列表」不限制按钮
- 菜单新增/编辑「是否列表」按钮类型也可切为是，不再禁用或强制 0；列表页列表标识同步不排除按钮。dev/09326e9 已推送。未运行测试，未构建。

## 2026-10-30 | taiqian-front | ssh | dev | 列级列表选项按是否列表过滤
- 角色列级（含列字段配置弹窗）下拉只列是否列表=是的「XX列表」占位，选中后按父级页面加载/保存列配置。dev/b07b507 已推送。未运行测试，未构建/联调。

## 2026-10-30 | taiqian-front | ssh | dev | 列字段设置入口按是否列表显示
- 菜单管理「列字段设置」改为开启是否列表即显示，按钮类列表占位编辑父级页面的列字段；角色列级同口径。dev/413c0ff 已推送。未运行测试，未构建。

## 2026-10-30 | taiqian-front | ssh | dev | 列字段设置与角色列级改传自身 menuId
- 菜单管理列字段设置不再把按钮类列表转到父级，传自身 menuId；角色列级同样用列表菜单自身。dev/253d116 已推送。未运行测试，未构建。

## 2026-10-30 | taiqian-front | ssh | dev | 标准列表按接口返回字段渲染列
- 24 个 vxe-grid 标准列表：接口未返回的字段视为权限隐藏，该列不渲染（空值照常展示）；特殊列表与部门树不接入。dev/308a36f 已推送。未运行测试，未构建/联调。

## 2026-10-30 | flowerpot-app | ssh | main | 割草机首页计划卡按 DP121 计划类型切换
- DP121 读计划类型 t（旧固件按 0）；状态后倒计时移到计划卡；倒计时为 0 今日计划、>0 且手动显示手动计划（起止取 DP121、无修边）；今日计划两时段统一样式、去「下一任务」、加未开始/进行中/已结束，修边移到标题后；附简明报告。main/1f85033 已推送。未运行测试，未编译/真机。

## 2026-10-30 | taiqian-front | ssh | dev | 角色编辑列字段放开字段名称
- 角色「编辑列字段」字段名称可编辑（必填、≤30 字）；菜单列字段本就可编辑未改。dev/8d1b2e5 已推送。未运行测试，未构建。

## 2026-10-31 | 全项目同步 | home | 各当前工作分支 | 五个业务项目已同步，两项目按用户要求跳过
- 花盆APP main/1f85033、花盆后台 main/7f53d3a（开发前）、相册APP main/399e8c7、相册后台 main/8e9ddfc、相册小程序 main-wifi/d3e14ed 均完成显式同名 ff-only pull，现有索引同步。泰乾 master/d08dab3、正矿 feature-v1.8.5/f24127b 因 origin 仍为 Codeup，用户明确本轮跳过；未改来源或分支。

## 2026-10-31 | flowerpot-admin | home | main | 公用文件类型下拉、列表与只读详情
- bb847ab 已提交，push前再次显式同名pull成功后推送GitHub，远端SHA一致且工作区干净。三类fileType准确负载、必填回显、列表与详情完成；按授权仅补齐详情权限157，无重复导航或角色绑定。构建20.03秒、真实组件隔离Chrome、只读接口和菜单核验通过；未真实文件写入或部署。细节留在目标仓库文档。

## 2026-10-31 | flowerpot-app | ssh | main | 自定义图片改名、提示两条、DP169 首次校准门禁
- 「定制动画」改称「自定义图片」，提示新增两条；DP169 first_calib 为 true 才从设备列表进花盆设备页（没报过按 false）；SD 卡更新类型 App 不改，写入 10-30 报告第四节。main/08a3908 已推送。未运行测试，未编译。

## 2026-11-05 | album-miniapp | ssh | main-wifi | 轮播服务端化对接、结果页再投一张、双频 2.4G 方案报告
- 按对接文档 20261105：时区、间隔 10 分钟起、结束 24:00、去休眠、下次刷新、高级设置（工作日 / 周末 / 纪念日）与三档提示；基础与启用卡片至少一张照片；保存后不再补投第一张。结果页两个按钮（再投一张 / 重试未成功的 + 返回首页）、CAROUSEL_NOT_SENT、配网等待 120 秒。另出双频合一保持 2.4G 方案报告（未改代码）。main-wifi/bedf781 已推送。测试未运行，未真机、未联调。

## 2026-11-05 | album-miniapp | ssh | main-wifi | 配网再次去掉 2.4G 限制、搜索名称 loading
- 选择 WiFi / 账号密码页去掉 2.4G 提示条与样式、标题与搜不到提示去 2.4G、列表不再按频段过滤；配网上云 120 秒已在 bedf781 改好；搜索页用户名称查回来前名称处 loading（最多 5 秒）。main-wifi/6213648 已推送。测试未运行，未真机。

## 2026-11-06 | taiqian-front | ssh | dev | qianrong 列表接口带 menuPerm
- 23 个动态列列表的列表接口带上与 policyColumns 相同的 menuPerm（resolveListMenuPerm 一次解析共用，getList 用 withMenuPerm 包参数；树形列表与导出不带）。
- 列表接口 Swagger 尚未声明 menuPerm，待联调；无 Node，未运行测试/构建。
- 交付：dev/0b66c9a 已推送。

## 2026-11-06 | album-miniapp | ssh | main-wifi | 选择投屏设备弹层蓝牙版标识
- 图片详情 / AI 对话共用的选择投屏设备弹层，蓝牙版设备名后挂「蓝牙版」角标（蓝牙图标 + 蓝色，同搜索列表），WiFi版角标不变。main-wifi/1e7a874 已推送。测试未运行，未真机。

## 2026-11-06 | album-miniapp | ssh | main-wifi | 轮播默认不选、消息中心红点、投屏固定弹选择框
- 轮播简单模式照片默认不选（保存过的全部相册仍全选）；WiFi 详情消息中心未读改红点；官方图库 / AI 生图点投屏一律弹选择框，按钮「投屏」，行带连接状态，全部已绑定设备列出。main-wifi/dde545f 已推送。测试未运行，未真机。

## 2026-11-06 | album-miniapp | ssh | main-wifi | 我的上传删除去掉「未找到所属设备」拦截
- 共享成员 / 重绑前上传的照片按完整设备 ID、再按当前选中设备归属，删除与再次投屏不再拦下；跨设备按归属后判断。main-wifi/468cf86 已推送。测试未运行，未联调。

## 2026-11-06 | album-miniapp | ssh | main-wifi | WiFi 版我的上传存原图（IJ_101 照片倒置）
- WiFi 结果页写相册记录原先上传按 verticalRotation 转过的投屏图，竖向 180° 的 IJ_101 在我的上传倒置；改为同蓝牙版存原图 _origSrc（云端先下载、长边缩到设备长边），无备份 / 下载失败退回投屏图；投屏与 imgBle 不变。main-wifi/ef0e815 已推送。测试未运行，未真机；旧记录仍倒置。

## 2026-11-06 | album-miniapp | ssh | main-wifi | 我的设备改 Tab 切换 ＋ 空态点击添加
- WiFi版 / 蓝牙版由上下分组改为顶部 Tab（同投屏记录页 record-tabs），添加按钮移到 Tab 右侧常驻，「共 N 台设备」；当前 Tab 无设备显示默认设备图 + 加号，点击进搜索设备页。main-wifi/2fab17f 已推送。测试未运行，未真机。

## 2026-11-06 | album-miniapp | ssh | main-wifi | 投屏结果页逐张状态与文案 ＋ 我的设备 Tab 换行
- 蓝牙图传卡住提示改「电子纸设备忙或处理不过来，请重新尝试」；蓝牙版批量投屏加逐张列表（等待投屏 / 处理中 / 已发送 / 传输中 / 投屏完成，失败 / 未投屏），单张不变；WiFi 版列表文案跟阶段（上传中 / 处理中）；两边缩略图用原图（与我的上传同方位）；我的设备 Tab 放到加号下一行。main-wifi/dfa87bd 已推送。测试未运行，未真机。

## 2026-11-06 | album-miniapp | ssh | main-wifi | 投屏结果页列表限高 ＋ 继续投屏
- WiFi 版 / 蓝牙版投屏结果页逐张列表最多显示 4 行，多出的框内上下滑动，当前那张自动滚到；WiFi 版「再投一张」改「继续投屏」。main-wifi/a51ef15 已推送。测试未运行，未真机。

## 2026-11-11 | album-miniapp ＋ album-app | ssh | main | main-wifi 合并到 main 并删除 main-wifi
- 两端 main-wifi 快进合并到 main 并 push（小程序 main/eb3a660、APP main/aa5d247，无合并提交），远端与本地 main-wifi 已删除，现只保留 main。无代码改动，未运行测试。

## 2026-11-11 | album-miniapp ＋ album-app | ssh | main | 两端功能同步核对（只读）
- 小程序 10-29~11-11 提交逐条对照 APP 同步记录并抽查代码：用户可见功能已同步至 eb3a660；差异仅开发版调试工具与平台差异。无代码改动；APP 11-10 起改动仍待本地 analyze / test。

## 2026-11-13 | album-miniapp ＋ album-app ＋ album-admin | ssh | main | 去掉强制升级，只保留强提醒；小程序加升级调试日志
- 小程序 main/0754703、APP main/ba1964b、后台 main/049aadc 均已 push。
- 两端撤掉强制升级，包括按钮判断、首页 / 列表页的 loading 现查和本地缓存；强提醒只在进入设备详情页时弹，取消后本次启动不再弹，存量 1 按强提醒。
- 小程序加 `[固件升级]` 日志，包含接口返回的整套升级参数；后台隐藏强制升级选项。
- 本机无工具链，测试 / analyze / build 均未跑。

## 2026-11-13 | flowerpot-app | ssh | main | 隐藏语言切换、iOS 包名改 com.common.yikaltdtext
- main/8123f6a 已 push：隐藏「语种设置」与花盆「设备语言」，App 界面固定中文；iOS Bundle ID 改为 com.common.yikaltdtext（Android 不变）；补了无日志 Ad Hoc 包的打包步骤。
- 待用户：涂鸦 iOS 安全组件和 AppKey 要按新 Bundle ID 准备，Apple App ID 与 Ad Hoc 描述文件也要配好。未编译、未打包。

## 2026-11-14 | album-app ＋ album-miniapp | ssh | main | 优雅刷新入口即时显示与样式；APP 升级问题排查
- APP main/189ed8d：设备信息页用详情页已解析的渲染模式，进页即显示「优雅刷新升级」，文字与标签同样式。小程序 main/2f2ac4c：入口文字改灰色。
- 升级问题只读排查：没有发现改动影响红点或检测升级，等测试提供设备类型、测试包版本和接口返回。未跑测试。

## 2026-11-14 | album-app ＋ album-miniapp | ssh | main | WiFi 详情一键清空随页面显示
- APP main/a23f800、小程序 main/aa34750 已 push：一键清空不再按所有者隐藏，接收者点击无反应。删除设备未动。未跑测试。

## 2026-11-14 | album-app | ssh | main | App 新版本红点
- 「我的 → 设置」「设置 → 检查更新」在有新版本时亮红点（不提示升级除外），强制升级弹窗规则不变。未跑测试。

## 2026-11-14 | album-app ＋ album-miniapp | ssh | main | 优雅刷新不做红点
- 两端去掉「设备信息」行与「优雅刷新升级」入口红点及看过版本号缓存；APP 详情页仍预先解析渲染模式。未跑测试。

## 2026-11-14 | album-miniapp ＋ album-app | ssh | main | WiFi 版点击入口要在线
- 小程序 main/eb93d3e、APP main/8c5861e 已 push：WiFi 版的投屏、轮播设置、固件升级、优雅刷新升级点击前判断在线，不在线不能进；TF卡切换原本就判断；一键清空 / 删除 / 解绑不判断；蓝牙版不动。未跑测试。

## 2026-11-14 | album-miniapp ＋ album-app | ssh | main | 优雅刷新升级页去掉顶部图标
- 小程序 main/e974cb5、APP main/7055ee3 已 push；普通固件升级页不变。未跑测试。

## 2026-11-14 | album-miniapp ＋ album-app | ssh | main | 加载转圈颜色核对
- 小程序 main/da15372：WiFi「查询中」转圈由青绿改为主题橙。APP 核对后全部已是橙，没有改动。

## 2026-11-14 | album-app | ssh | main | 设备信息页取值在安卓被截断
- 信息行取值改为占满标签右侧的全部宽度，修复安卓上最后上线 / 最后心跳显示「...」。未真机。

## 2026-11-14 | album-miniapp ＋ album-app | ssh | main | 优雅刷新暂无可用版本内容居中
- 两端「暂无可用的优雅刷新版本」及提示在页面里上下居中，其它状态不变。未真机。

## 2026-11-14 | album-app | ssh | main | 轮播设置表单取值改橙色
- WifiFormRow 取值改为主题橙，与小程序一致（轮播设置各行、休眠设置）。未真机。

## 2026-11-14 | album-miniapp ＋ album-app | ssh | main | WiFi 详情首次进页接口都回来再渲染
- 两端首次进页时，身份和各状态接口都回来后才关 loading、整页渲染，删除设备不再在页面显示后才补出来（APP 的身份查询没有等待上限）。未真机。

## 2026-11-14 | album-app | ssh | main | 投屏后不再全局重拉投屏记录
- 首页、我的设备、蓝牙详情三处投屏后会默认按 100 条重拉、覆盖「我的上传」的列表，已去掉。「我的上传」照常每页 21。未真机。

## 2026-11-14 | album-app ＋ album-miniapp | ssh | main | 撤回「我的上传 100 分页」相关改动
- 按用户要求还原：APP 用 0d29025 回退了 bd9b36f；小程序丢弃了未提交的 100→21 改动。两端代码都回到这个问题之前的状态。

## 2026-11-14 | album-app ＋ album-miniapp | ssh | main | 投屏记录按需加载
- 「我的」页张数统计与 APP 投屏返回后的刷新改为一次只取 21 条，其余列表原本已按页加载。未跑测试。

## 2026-11-14 | album-miniapp | ssh | main | 首页设备卡上下居中
- 去掉文字块的固定最小高度，让它和设备图一起上下居中；设备图改为完整显示、不再裁切，同 APP。未在真机核对。

## 2026-11-14 | album-miniapp ＋ album-app | ssh | main | 优雅刷新检测中也居中
- 小程序 main/1e676bb、APP main/ee24330 已 push：「正在检查固件版本，请稍候…」与「暂无可用版本」一样上下居中；APP 首帧即按优雅刷新排版。未跑测试，未真机。

## 2026-11-14 | album-miniapp | ssh | main | 产品列表存本地，WiFi 设备不再先显示成蓝牙版
- main/bf1e50a 已 push：设备类型靠产品列表认，之前冷启动最多等 3 秒、超时兜底成蓝牙版；现在产品列表与详情补机型结果存本地，首页 / 我的设备不再等接口。未跑测试，未真机。

## 2026-11-14 | album-miniapp | ssh | main | 按接口 versionType 认 WiFi 版
- main/9763c86 已 push：设备列表 / 详情接口下发 versionType（1 蓝牙 / 2 wifi），isWifiDevice 先认它，我的设备列表也改走它；更正上一轮「接口不带类型」的误判。未跑测试，未真机。

## 2026-11-14 | album-miniapp | ssh | main | WiFi版 / 蓝牙版只按 versionType
- main/3cbc6a2 已 push：isWifiDevice 只认接口 versionType；补上首页 normalizeDevice 漏传 versionType（上一版首页未生效）。未跑测试，未真机。

## 2026-11-14 | album-app | ssh | main | WiFi版 / 蓝牙版只按 versionType
- main/ecdbe9a 已 push：DeviceItem 读接口 versionType，isWifi 只认它（同小程序 3cbc6a2）。未跑测试，未真机。

## 2026-11-14 | album-miniapp ＋ album-app | ssh | main | 设备列表直接用接口 productId / broadcastId
- 小程序 c3974e7、APP d9f91fd 已 push：设备列表只调列表接口，去掉等产品列表与逐台调详情补机型；小程序撤掉同日本地缓存。未跑测试，未真机。

## 2026-11-16 | flowerpot-app | ssh | main | iOS 补蓝牙扫描与双模配网桥接
- main/8cb3c28 已 push：iOS 原生补 bleProbe / startBleScan / pairBleDevice 等 8 个蓝牙方法（涂鸦 ThingSmartBLEManager / ThingSmartBLEWifiActivator），修复「探测蓝牙失败：原生涂鸦SDK尚未接入」。未编译，未真机。

## 2026-11-24 | path-of-solitude | ssh | main | 怪物序列帧离线渲染脚本与公告板接入
- main/e18454d 已 push：`tools/render_25d.py`（Blender 报告 / 渲染，缺 A2 贴图拒绝正式出图，A1 预览进 `_preview/`）、`tools/pack_sprites.py`（图集 + 帧表）、`view/monster-sprites.ts` 公告板（灰犬 4 动作、灰鬃静态方向图），缺图退回骨骼模型；帧表当前为空。未跑 Blender，未运行 Cocos；图标包不在仓库，未接入。

## 2026-11-24 | path-of-solitude | ssh | main | 调试台联调无敌与难度、灰犬放大 1.5 倍
- main/2715a64 本地已提交、**未推送**：远端新增 711e876（编辑器设置与 bundle meta）导致分叉，待用户处理。无敌拦在 damagePlayer，难度乘怪物生命与对玩家伤害并即时换算场上怪物；灰犬 MODEL_SCALE 1.5（只放大显示）。未运行。

## 2026-11-25 | taiqian-front | ssh | dev | 额度账本总授信移到「额度总览」标题右侧
- dev/d061a1e 已推送：总授信从项目胶囊行移到页标题右侧（按原型头部），ListPageHeader 新增可选 title-extra 插槽。未构建、未看浏览器效果。

## 2026-11-25 | taiqian-front | ssh | dev | 菜单管理新增企业端H5菜单树
- dev/9b64539 已推送：H5 菜单补齐脚本 + 回归测试；dev 后端新建 2552–2578（隐藏根目录、4 Tab、22 个二级页），校验通过。未在浏览器看页面。

## 2026-11-25 | taiqian-h5 | ssh | master | 我的页认证状态改取企业详情
- master/215c471 已推送：认证状态由 system/orgAuth/list 推断改为 common/orgDetail 的 esignAuthStatus。未 analyze / test，用户本地打包。


## 2026-11-25 | path-of-solitude | ssh | main | 合入联调无敌、首领放到起点、灰鬃按技能播放动作
- rebase 后推送 d2eccf1 + e1108aa：联调无敌 / 难度、「首领放到起点」开关、序列帧按技能播放、Giang_99 渲染预设。新模型未出图，游戏内未运行。

## 2026-11-25 | path-of-solitude | ssh | main | 渲染脚本原地渲染修复灰鬃过小
- fb6bcff 已推送：in_place 镜头跟随骨盆、逐动作位移诊断。待用户重新试渲染。

## 2026-11-25 | path-of-solitude | ssh | main | 灰鬃改用 3D 骨骼模型
- 2110ecd 恢复误删的灰犬图集；4ca1e03 加载 GLB 模型、原地播放、转向玩家、Blender 导出脚本。待用户导出 GLB 并在 Cocos 预览。

## 2026-11-25 | path-of-solitude | ssh | main | 灰犬改 3D、删灰鬃序列帧
- b36ac4d 导出按 NLA 轨道；7a46b2f 灰犬 3D 配置与减面导出、删灰鬃图集 2.2MB。待用户导出灰犬 GLB。

## 2026-11-25 | taiqian-h5 | ssh | master | 新增h5登录用户对接新增用户接口
- 已推送：逐行 POST system/user（企业用户、当前企业），失败行留原因。未 analyze / test。

## 2026-11-25 | path-of-solitude | ssh | main | 装备手动拾取、物品卡、铭牌修正、登录页重做
- b4ce468 物品卡 / 手动拾取 / 投影修正；随后登录页重做（代码绘制）。未运行。

## 2026-11-26 | path-of-solitude | ssh | main | 登录页改用美术切图
- 4db0d7c 已推送：title_ui 资源包（约 370KB）与美术版登录页、图标弹窗。未运行。

## 2026-11-26 | path-of-solitude | ssh | main | 登录页按钮切图与源图清理
- 0ec64f3 已推送：开始 / 继续游戏美术按钮、覆盖存档确认弹窗；删除已用完的源图 9.4MB。

## 2026-11-26 | path-of-solitude | ssh | main | 顶部功能按钮换圆形图标、生图指南与色板
- 44b84d4 生图指南；e9e1212 放开图片英文；4e6b96d 虚空紫点缀色；b3836f8 Lv 角标改「X级」；f589196 HUD 圆形功能图标。未运行。

## 2026-11-26 | path-of-solitude | ssh | main | 暗红战士模型接入游戏
- 43c7d37 已推送：hero_models 设为分包，战士路线主角改用 GLB（巨锤挂点、六段动作）。未运行。

## 2026-11-26 | path-of-solitude | ssh | main | 法师与游侠模型接入
- 350b019 已推送：GLB 贴图压缩（37MB→3.7MB），主角模型按路线配置、缺动作兜底。未运行。

## 2026-11-26 | path-of-solitude | ssh | main | 主角动作：步幅匹配、Mixamo 流程、法师映射
- d92c939 步频匹配与整体姿态；898b6c4/7099a4b/252ff3f/0abe69e Mixamo 清单与整理 / 合并脚本；ae4223e 法师 Mixamo 动作映射。未运行。

## 2026-11-26 | path-of-solitude | ssh | main | 画面光照可调与场景画质文档
- 0765f43 已推送：光照默认值提亮、调试台画面光照、场景画质提升文档。未运行。

