# qianrong Web 登录与身份授权

> 状态：Active；2026-10-20 work 核验。

2026-10-22登录展示更新：系统列表成功后直接选中并显示第一个具体系统名称，不再提供“自动选择可用系统”选项；用户仍可切换具体系统。刷新列表保留仍有效的已选系统，失效时切到最新首项，保留0和int64字符串ID。没有可用系统时不编造名称，继续保留后台可选systemId的既有管理员语义；请求失败仍禁止提交并可重试。点击登录后，认证/默认授权及进入页面期间按钮统一显示“登录中”，不显示“正在认证并授权”。接口步骤与授权校验不变，本轮按默认规则提交推送。
> 依据：产品提供的《登录管理.md》与同日开发环境 Swagger。本文替代旧企业类型、登录前企业/角色选择及首页项目权限缓存的 Web 口径；不改 qianlian 或后端保留的 SSO/H5 接口。
> 本轮按用户要求仅本地交付，不 push；真实账号及各类管理员/用户数据范围尚待联调。

> 最新交互口径：用户追加明确登录页只使用1→2→3，成功后直接进入系统，不增加“选择登录身份”中间页。4/5用于登录后的系统/身份切换，个人中心与顶部两个入口都保留。

接口来源：本轮只读核验 [work 本地后端 Swagger JSON](http://192.168.1.114:8081/api-qianrong/v2/api-docs)，替代本轮之前的开发环境响应快照。编号以登录管理摘要1–5为准，实际请求以paths内URL为准。用户最新要求先接本地后端并恢复正常登录，暂不实施02角色必填等新增角色规则；既有身份树选择及roleId传递保持原样。

## 五个接口与调用时序

| 编号 | 接口 | 客户端处理 |
| --- | --- | --- |
| 1 | GET `/api-qianrong/loginSystemList` | 匿名查询启用系统，读 `data` 数组，使用 SysSystem.id/systemName/systemLogo；有可选项时默认选中具体首项，不展示自动选项；空列表仍按后台可选systemId契约处理 |
| 2 | POST `/api-qianrong/defaultLogin` | 匿名，只传 username/password；username 去首尾空格，password 按原 Web 规则对 `username_原密码` Base64 编码，不裁剪密码、不发送 orgId/roleId/loginType。读取 `data.token` 和 `data.userType`（00/01/02/03） |
| 3 | POST `/api-qianrong/defaultAuthorize` | 携带第2步Token，只传可选 systemId；未选择时 body 为 `{}`。读取 `data.contextSelected/context`，不传企业、部门或管理员标记；00按本地后端契约允许授权结果的systemId/userGroupId为空 |
| 4 | GET `/api-qianrong/loginIdentityTree` | 登录后打开顶部或个人中心“切换系统”弹窗时才查询；不改变会话，不作为登录页默认授权失败的兜底步骤 |
| 5 | POST `/api-qianrong/changeLogin` | 携带当前Token，提交身份树所选完整身份；成功从 `data` 取新Token，再重建资料、权限和路由 |

默认登录为1→2→3→getInfo→getRouters，成功即进入第一个可访问菜单。第3步更新原Token，不替换Token；第3步无身份或失败时只在登录页显示错误，保留认证状态供用户更换系统重试第3步，或点击“更换账号”清本地认证后重新走第2步；不查询身份树、不调用第5步，也不进入过渡页。

第2接口现在返回 `R<默认登录认证结果>`，从 `data.token/userType` 读取；不再把整个data对象当Token。第5接口仍是 `R<string>`，继续从data字符串读新Token，不混用两种结构、不兼容顶层token。缺失Token或非法userType时不安装认证会话。getInfo/getRouters沿用原格式，资料读顶层user/roles/permissions，菜单读data。请求前缀、Authorization注入及统一code处理沿用现有request；两个匿名接口显式关闭Token。认证POST关闭公共重复提交缓存，页面分别做在途按钮保护，不把编码密码存入sessionObj。

## 组件和状态职责

- `views/login.vue`：通用登录入口和标题，不再按domainType/loginType切换旧模板。
- `components/Login/GeneralLogin.vue`：保留原品牌图与色彩，展示系统名称/Logo、账号和密码；表单交互交给useWebLogin。
- `useWebLogin.js`：系统查询/失败重试、默认认证授权、加载与错误、成功后直接导航；密码仅在表单内存，账号认证成功后清空。尚待默认授权时，登录页允许只重试第3步或更换账号。
- `IdentityPicker.vue`：顶部及个人中心弹窗共用的身份树、搜索、刷新、节点选择、管理员提示、空态和错误；对外接收busy/submitError并发出confirm(node)。唯一键使用后端key，不以可能重复的业务id为节点键。
- `IdentitySwitcher.vue`：顶部与个人中心“切换系统”的共用弹窗与提交、成功后全页重载。原`views/identity.vue`及其路由已删除；个人中心在原资料/密码功能之外增加切换系统卡片。
- `identity-model.js`：ID归一、泛型Token读取、系统/身份树校验、同层级身份参数、站内登录回跳及首个可访问菜单。
- user Store：认证、默认授权、身份轮换、真实getInfo和会话清理；权限Store只转换后端菜单并返回动态路由，由守卫统一登记/撤销。

## 身份选择规则

系统、企业及部门节点仅作结构/展示，不可确认。角色节点必须得到同一分支orgId/systemId/userGroupId/roleId；用户组仅在adminLoginAllowed严格为true时可直接确认，提交不含roleId。页面明确提示“无角色登录就是管理员登录”；不会根据userId=1、角色列表为空或来源账户类型推断管理员，也不会在角色校验失败后重试成无角色登录。

deptId可选，本轮不提供任意部门选择，不提交部门字段，由后端自动选择目标账户的有效所属部门。不能把树中企业旁的部门展示节点当成用户组/角色或凭它授权。

节点层级继承仅补齐当前分支上下文，发现父子显式ID矛盾、重复key或非法结构即报错，不拼接其它分支；不同类型/分支的业务ID重复不影响选择。0是有效ID；不接受已失真的非安全数字；int64字符串保精度，超安全范围使用字符串序列化。后者仍需真实服务绑定验收，不声称隔离测试证明后端已接受超大ID。

## 待授权、刷新与权限清理

- 认证成功即清除旧用户资料/权限，把待授权UI状态写入sessionStorage的qianrong-authorization-pending，仅保存布尔状态，不另存Token或密码。这只用于刷新后留在登录页重试授权，不新增服务端来源标记、会话版本或权限判断。后端仍独立检查Token、身份及接口权限。
- 账号类型保留在Store及sessionStorage的qianrong-user-type中，仅用于UI响应校验和待授权刷新重试；只接收00/01/02/03，退出/更换账号及成功切换身份时清除，getInfo返回后以当前user.userType更新。该值不授予角色、菜单或接口权限，也不发送为管理员标识；真实授权仍取后端结果。
- 本地Swagger明确00默认授权保留企业信息，不要求系统和用户组：contextSelected=true时仍校验orgId及存在的ID字段，但允许00的systemId/userGroupId为null或缺省。01/02/03仍校验完整企业/系统/用户组上下文。新增角色必填规则本轮暂停，未新增角色选择或调用4/5作为登录兜底。
- 默认授权失败、contextSelected=false或结果格式错误时保留认证状态，在登录页内提示更换系统重试第3步。未授权Token不得因为已存在Cookie而进入旧菜单；刷新或直达业务地址仍回登录页。不用4/5绕开默认授权失败。
- 登录态加载以infoLoaded标记资料是否读过，不以roles.length作哨兵；无角色管理员不伪造ROLE_DEFAULT。每次会话启动getInfo从后端取，不用本地旧资料缓存恢复权限；空角色及空权限必须替换旧数组，不残留上次身份。
- changeLogin失败保留原Token、资料和权限；成功先校验新Token并清资料缓存，然后整页进入根路径，重新getInfo/getRouters；不继承旧菜单、标签页或KeepAlive视图，不强行跳回新身份无权访问的旧业务地址。
- 同一SPA退出/重新登录也会按Token变化撤销之前登记的业务与隐藏动态路由、重置菜单和标签；已授权但无可访问业务菜单时进入原个人中心，可在那里切换系统，不设置新的过渡页。资料/菜单加载失败会提示并清本地会话回登录，避免有Token时登录与根路径循环跳转。
- getInfo响应到达时核对当前Token，认证/切换也做本地在途请求失效检查，退出后不接纳迟到请求。此为内存异步取消保护，不向接口增加会话版本参数。
- 退出服务失败仍清本地凭据与状态并回登录；不宣称网络失败时服务端Token已撤销。旧Cookie键和SSO解析、外部系统切换、嵌入模式保持原入口，未真实验收外部SSO。

## 移除与保留边界

移除qianrong的TypeLogin旧模板、旧登录前企业/角色辅助包装及调用、域名推导loginType的启动写入、ProjectSelect及setCache/getDataSelectList包装。源码中不再使用loginType/loginOrgList/loginRoleList/setCache。没有读取或清除旧首页数据权限缓存；旧localStorage历史项不批量清理。

保留注册/验证码、登出、资料、菜单接口，认证工具原Cookie键、SSO工具/外部系统下拉以及嵌入模式；不修改qianlian、共享包、业务菜单配置、角色权限配置或后端数据范围实现。00/01/02/03及selectedRole的数据范围都由后端执行，不在前端模拟。

## 本地验收

在apps/qianrong启动现有开发命令，确认直接显示具体可用系统并可切换，使用真实账号验证1→2→3后直接进入系统。默认授权失败时只在原登录页更换系统重试或更换账号；确认此过程不调用4/5。登录后分别从顶部及个人中心“切换系统”打开身份树，测试角色/管理员选择、成功轮换及失败保留原身份。覆盖刷新、退出后换用户、不同系统下同企业/同ID节点、角色拒绝、部门展示、空身份/空菜单及接口过期。

初版验证及交互变更原因见[首次实施记录](history/2026-10-20-work-web-login-refactor.md)，登录直达/双入口口径见[入口修正记录](history/2026-10-20-work-web-login-entry-correction.md)，本轮本地后端与新响应适配及76项隔离/17浏览器验证见[本地联调准备记录](history/2026-10-20-work-local-login-response.md)。仅Swagger及匿名系统列表GET使用真实本地服务；测试账号、Token、认证/授权/切换响应全为合成值，无真实登录/授权/切换或业务写入，不能据此认定真实账号已登录或权限及数据范围已验收。工具链和依赖不升级。

## 2026-10-27 ssh 登录背景铺满（dev 分支）

- 根因：GeneralLogin.vue 第二个 style 块的 `.auth-wrapper { min-height: 720px; height: auto }` 覆盖了第一块的 `height: 100vh`，外层高度只等于内容高度（约 720px）；视口更高时下方露出空白，背景没铺满。
- 改法参照正矿登录页：背景改为 `import` 图片 + 绝对定位 `<img class="auth-bg">`（`inset: 0`、`object-fit: cover`），外层 `min-height: max(720px, 100vh)`，兜底底色 `#edf4ff`；卡片与页脚加 `z-index: 1` 压在背景上。窄屏（≤600px）原 `min-height: 100vh` 不变。正矿超宽屏（>2:1）限宽与两侧渐隐未搬，避免改变卡片靠右的布局。
- 验证：无 Node，未构建、未浏览器看效果。

## 切换系统处显示当前身份（2026-11-03 ssh dev/3b01b30，用户明确）

- 需求（用户）：改一下切换系统的显示，假如选了角色需要展示出来。身份弹窗里原本就有「已选：路径」，理解为顶部（及个人中心）「切换系统」按钮处要显示当前身份。
- 改动：IdentitySwitcher 在按钮左侧显示系统名（加粗、省略号），当前身份有 roleId 时加 el-tag「角色：XX」，管理员身份（用户组无角色）不显示角色；title 为 系统 / 企业 / 用户组 / 角色；≤768px 隐藏文字只留按钮。
- 数据：此前 changeIdentity 后整页重载、context 只在内存，刷新即丢，所以新增 sessionStorage `qianrong-login-identity`（auth.js get/setLoginIdentity，与 login-org-id 同类，只作展示）。写入点：authorize 用 contextSummary(context, 登录页 selectedSystem.systemName)（context 若带 systemName/orgName/userGroupName/roleName 优先用）；changeIdentity 用 identitySummary(所选节点)（normalizeIdentityTree 新增 node.names 累积各层 label）；login 开始与 clearSession 清空。缺名称（有 systemId 无 systemName，或有 roleId 无 roleName）时 store.fillIdentityNames 调 loginIdentityTree，按 系统 + 企业 + 用户组 + 角色 编号找节点补名（同 Token 只请求一次，失败下次再试）。
- 未覆盖：SSO 入口不经 authorize，不显示当前身份（只剩按钮）；默认授权 context 是否带名称未核实；loginIdentityTree 失败会弹通用错误。
- 测试 tests/identity-display.test.mjs；login-presentation 现有断言兼容（login 仍带 systemId、authorize 首参仍为 systemId）。无 Node，未运行、未构建 / 浏览器。
- 同日后续 dev/2e66dd1（用户口径）：「没有角色的就不管，按现在的展示，有角色才需要展示角色」。去掉系统名显示：无角色时只有原「切换系统」按钮；有 roleId 时按钮左侧 el-tag「角色：XX」（title 仍为完整身份，≤768px 隐藏）。identityNeedsNames 改为只在有 roleId 且缺角色名 / 系统名时才查身份树，无角色不再请求。
- 同日后续 dev/6cbf64b（用户口径）：「登录不选角色会有一个默认角色，也展示出来」，defaultAuthorize 返回 `data.context` 含 orgName / userGroupName / systemName / roleName / adminLoginAllowed / deptName（用户给的样例 orgId="0"、其余 id 与 roleName 均为 null）。identityDisplay 改为 roleName 有值就显示，不再要求 roleId；contextSummary 原本就存 context.roleName。样例 roleName=null 时不显示，保持原样。
- 同日后续 dev/698140c（用户）：顶部有角色时角色内容太长展示不完整。原因：el-tag 设 max-width 200px + overflow hidden，el-tag 内层文字没有省略，直接被截断。改为自定义角色标签（「角色」品牌色小标 + 角色名，浅蓝底圆角 28px 高），最宽 min(420px, 32vw)，角色名层 nowrap + ellipsis；外包 el-tooltip 显示完整「系统 / 企业 / 用户组 / 角色」；≤768px 仍隐藏。identity-display 测试同步（Python 核过）。无 Node，未运行、未浏览器目检。
- 2026-11-11 ssh test/244f3bc（用户口径）：「登录后系统右上角可以展示出来当前登录了哪个系统」——推翻 2e66dd1 的不显示系统名，改为系统、角色两个标签依次显示；缺系统名时也按身份树补。详见 qianrong-industry-optional-system-docx-preview.md。

## 登录页系统下拉过滤「H5系统」（2026-12-11 ssh dev/2d56283，用户明确）

- 需求（用户）：qianrong 登录页过滤掉「H5系统」。
- 现状：匿名 `loginSystemList` 在 test、dev 都返回 `{"id":"1","systemName":"H5系统"}`（test 排第一，原来登录页默认选中它；dev 排第二）。该系统是企业端 H5 用的，PC 不应选。
- 改动：`identity-model.js` 的 `normalizeSystems` 先按系统名（去首尾空格）精确过滤 `LOGIN_HIDDEN_SYSTEM_NAMES = ['H5系统']`，再做 ID 归一；只有登录页用这个函数，默认选中改为过滤后的首项（test：用户管理系统；dev：运营系统）。按名称不按 id=1 过滤，与用户口径一致；后台改名会失效，需同步改常量。
- 未动：登录后「切换系统」身份树（loginIdentityTree）、系统管理 / 用户组 / 角色里的系统列表照常显示 H5系统；只剩 H5系统 时列表为空，按既有空列表语义不传 systemId（后端如何选系统未核实）。
- 测试：login-presentation 新增一条（混入 H5系统 / 带空格的 H5系统，默认选剩下首项；只有 H5系统 时为空）。借用服务器只读 Node v22 + `.codex-tmp` 临时 vue 桩跑 login-presentation、identity-display 10/10 通过；用 test、dev 真实匿名返回核过过滤结果。未构建、未在浏览器看登录页。临时桩已删。
