# 泰乾超级维护文档

- [qianrong-enterprise-contract-audit.md](qianrong-enterprise-contract-audit.md)末节：2026-12-22 ssh dev/a2b82ca 企业用户企业类型支持多选，orgType 英文逗号拼接。
- [qianrong-stock-manage-integration.md](qianrong-stock-manage-integration.md)：2026-12-21 ssh dev/2338c60 库存管理 7 个列表、4 个新增页、3 个详情页改调「业务管理」分组接口（/stock/inPlan|in|outPlan|out|pickup|inoutLedger、/ledger/pledgeRelease/list），删静态数据；列表走列字段配置（7 个列表占位待配列字段，编码见文中）、查询改关键字、出入库台账加批次库位明细弹窗；末节：同日 dev/07c0911 dev 只读联调结果（6 个库存列表无数据、解质押台账 keyword 不生效、7 个列表占位 policyColumns 为空），列字段脚本加 7 个库存列表并 dry-run，用户决定暂不写入；再末节：dev/7cbdc25「为什么看不到」核对（dev 都在、详情是隐藏页且列表无数据、test 没有）与权限标识改为后端定稿。
- [qianrong-stock-manage-static.md](qianrong-stock-manage-static.md)：2026-12-16 ssh dev/1032abd 按 O03 原型新增「库存管理」静态页面（计划 / 实际入库、计划 / 实际出库、H5提货、出入库台账、解质押台账，含 4 个新增页、3 个详情页），dev 新建菜单 2595–2616；菜单脚本加 `--only`（脚本声明「监管仓」与 dev「监管仓管理」名称不一致，避免重复新建）。
- [qianrong-v091-prototype-updates.md](qianrong-v091-prototype-updates.md)：2026-12-16 ssh dev/7919aeb 按 V0.91 原型：企业用户法人手机号、产业配置（核心企业 / 多金融场景 + 数字监管 / H5域名 / 关联用户组 / 三个开关）、项目制金融方案核心企业随产业项目带出（后端未返回时过渡手选）、银行与政策部分还款是否恢复额度与金融场景下拉；产业配置新字段待后端。
- [qianrong-h5-menus.md](qianrong-h5-menus.md)末节：2026-12-16 ssh dev 新增 H5 菜单 2590–2594（企业信息补充、准入管理 / 详情、授信管理 / 详情），资产详情权限声明对齐服务端 asset:info:detail:H5。
- [qianrong-web-login.md](qianrong-web-login.md)末节：2026-12-11 ssh dev/2d56283 登录页系统下拉按名称过滤「H5系统」（normalizeSystems），默认选中过滤后的首项；切换系统身份树未动。
- [qianrong-asset-integration.md](qianrong-asset-integration.md)末节：2026-12-09 ssh dev/056adf5 资产详情「申请金融产品」改为「可申请金融产品」（只改详情）；H5 master/2286938 资产融资状态颜色跟后台字典 asset_financing_status 的回显样式 listClass。
- [qianrong-date-label-asset-status.md](qianrong-date-label-asset-status.md)：2026-12-09 ssh dev/84e5d9c 名称为「XX日期」的字段只显示年月日（动态列按接口列名统一处理、资产放款日期、融资还款 / 交易日期、预警日期、个人中心创建日期；操作日志兜底列名改操作时间）；资产融资状态 partially_released 显示「部分解质押」（字典没有也补上，资产列表 / 详情、融资详情共用）。
- [qianrong-certification-integration.md](qianrong-certification-integration.md)末节：2026-12-04 ssh dev/c88b61e 认证管理权限字符改为 system:orgAuth:list / system:orgAuth:detail（详情按钮、菜单声明脚本与测试）。
- [qianrong-certification-integration.md](qianrong-certification-integration.md)：2026-12-04 ssh dev/cfbb9b7 认证管理对接 /system/orgAuth/list、detail/{id}（列表改走动态列 + menuPerm，删 static-data，类型 / 状态显示接口名称，个人 / 企业按名称再按企业字段判断）；待联调列字段配置与取值。
- [qianrong-asset-integration.md](qianrong-asset-integration.md)末节：2026-12-04 ssh dev/cfbb9b7 申请金融产品授信期限只显示年月日；资产编号不再重复（列表只显示编号，详情标签只用单据类型对应的一个词）。
- [qianrong-h5-menus.md](qianrong-h5-menus.md)末节：2026-12-03 ssh dev/52e49ac test 环境「企业端H5」补权限标识 XX:XX:XX:H5（26 个）与每个 Tab 的列表占位（2586–2589），脚本支持改 perms。
- [qianrong-h5-menus.md](qianrong-h5-menus.md)：2026-11-25 ssh dev/9b64539 菜单管理新增「企业端H5」隐藏根目录（menuId 2552–2578）：4 个 Tab + 22 个二级页面，脚本 add-qianrong-h5-menus.mjs 与测试 h5-menu-script.test.mjs。
- [qianrong-quota-ledger-integration.md](qianrong-quota-ledger-integration.md)：2026-11-20 ssh dev/6de9a29 额度账本对接额度总览统计、资金维度、企业维度及明细分页（额度按万展示、明细按元；字典 mater_status / quota_change_type）；同日 test 合并到 dev（a98015a，页签 / listGrid 冲突处理）。2026-12-09 dev/666a833：资金 / 企业维度 Tab 不再贴左（el-tabs 去外框，表头单独白条左右 20px）。2026-12-11 dev/b5917b8 企业卡片展开 / 收起各自独立；dev/4c4d7d1 冻结释放金额标签「解冻金额」。
- [qianrong-tab-title.md](qianrong-tab-title.md)：2026-11-20 ssh test/60c062f 浏览器页签固定显示「乾融系统」（index.html、三个 env、dynamicTitle 不再拼页面名），刷新不再先显示「泰乾德邦…」再跳变。
- [qianrong-list-style.md](qianrong-list-style.md)末节补充：2026-11-19 ssh test/25fc12b 部分列表高度很小：外框计算在左右分栏页形成正反馈缩到 360，改为只算底内边距、边框和表格后面的元素；菜单管理去掉写死的 innerHeight − 280。
- [qianrong-list-style.md](qianrong-list-style.md)末节补充：2026-11-19 ssh test/79954e4 页面底部留白被裁掉的根因：AppMain 高度沿用若依 50 / 84，实际顶栏 60 + 标签栏 48，已改为 60 / 108（所有页面受益）。
- [qianrong-list-style.md](qianrong-list-style.md)末节补充：2026-11-19 ssh test/c3cde54 首屏固定表头扣除表格外层容器底部（bottomFrame），日志页 log-workspace 卡片底部不再贴边。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-19 ssh test/ec7119f 列表超出首屏固定表头：v-list-grid 按 .app-main 剩余高度给 vxe-grid 设置 maxHeight（最小 360，页面自带高度的不接管），25 个列表绑定传 options。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-19 ssh test/fc6570b 字典数据页已选条件里的字典名称被清空（标签 × 或下拉清空后搜索）时，关闭当前页并返回字典管理 /config-audit/dict。
- [qianrong-asset-integration.md](qianrong-asset-integration.md)：2026-11-13 ssh dev 菜单调整后核对新增模块（文件不用挪；认证管理写死旧路径已改为按路由名称跳转）；资产管理对接列表 / 详情 / 新增接口（下拉来源、时间戳、多选产品）；2026-11-18 单据类型改为 assetBillType / 字典 asset_bill_type。2026-11-23 新增校验提示写明未完善的具体字段（含商品明细行号）；人民币新增被后端要求外币价值的原因与待定方案。
- [qianrong-org-empty-cell.md](qianrong-org-empty-cell.md)：2026-11-12 ssh test/d1a49dc（dev/d5960b3）组织与权限（企业用户、账户、部门、角色）列表与详情空值统一显示「-」（列表 emptyCell 选项 + 插槽列、详情头卡 emptyText 与只读 placeholder）。
- [qianrong-role-logs.md](qianrong-role-logs.md)末节：2026-11-12 ssh test/2987018（dev/af9f98f）操作日志详细改调 GET /monitor/logOper/{operId}，不再用受列字段控制的列表行。
- [qianrong-menu-route-lifecycle.md](qianrong-menu-route-lifecycle.md)末节：2026-11-12 ssh test/4847276（dev/8268c1d）菜单列表新增菜单类型、是否显示两列。
- [qianrong-user-paging-role-notice.md](qianrong-user-paging-role-notice.md)：2026-11-12 ssh dev/95a30a5 账户管理翻页一直传第 1 页（getList 没带分页器页码）已修，其余列表核对无同类问题；角色列表新增越界标记列（unreadNoticeCount）与「查看越界」弹窗（notice/list 加载后 notice/read 标已读）。
- [qianrong-prototype-trim-2026-11-12.md](qianrong-prototype-trim-2026-11-12.md)：2026-11-12 ssh test/7d409c2（合并 dev/1bb7c16）账户列表去分配角色；账号（S06）、企业（S04）表单按原型收字段（账号去昵称 / 密码 / 性别 / 状态 / 岗位 / 地区，新建初始密码 = 手机号后 6 位；企业去银行类型 / 简称 / 币种 / 法人电话 / 实控人电话与身份证号，新增法人信息区块）；角色列表去列字段配置、数据权限、分配用户。
- [qianrong-role-logs.md](qianrong-role-logs.md)末节：2026-11-11 ssh test/174b694 操作日志详细改版（摘要头 + 信息格 + 请求 / 返回参数字段视图 / JSON 切换 / 复制，长整型 ID 保精度）。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-11 ssh test/9bfa240 列表面板（ListTablePanel）分页被全局 ruoyi 分页样式（限高 25px + 绝对定位）挤成一列并被裁掉，弹窗里与底部按钮重叠；改回文档流。
- [qianrong-industry-optional-system-docx-preview.md](qianrong-industry-optional-system-docx-preview.md)：2026-11-11 ssh test/244f3bc 产业配置融资H5 / PC登录配置非必填（空 PC 块不提交）；右上角显示当前系统（口径改为系统 + 角色）；合同模板详情内嵌 docx 预览（docx-preview，新页面 /file-preview、下载）。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-11 ssh test/7f55b3b 字典数据页（固定路由）匹配不到列表菜单 2506，页面直接指定 menuPerm=system:dict:query；菜单本来就有，未改。
- [qianrong-new-modules-static.md](qianrong-new-modules-static.md)：2026-11-11 ssh dev/c0beb06 按 V0.9 原型新增额度账本、认证管理、资产管理静态页面；接口新增菜单 2507–2517（含新顶级目录数字监管）；test 分支指向改动前 ba4b6dc。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-06 ssh dev/0b66c9a 23 个动态列列表的列表接口带上与 policyColumns 相同的 menuPerm（resolveListMenuPerm 一次解析共用、withMenuPerm 包参数；列表接口 Swagger 尚未声明，待联调）。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-05 ssh dev/8efe678 多个字段拼成一列（页面列 responseKey 数组）至少一个字段可见就显示、只出一次、内容不含隐藏字段。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-04 ssh dev/c8e5279 发新版后页面文件 404 自动刷新一次（chunkReload）；列表数据列最小宽度适配小屏、操作列默认固定右侧。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-04 ssh dev/1fd9b8a 列表省 / 市 / 区编码合成一列「地区」显示名称，有哪级显示哪级（mergePolicyColumns 统一处理）。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-04 ssh dev/a1959a1 准入列表动态列按当前类型的列表权限查询（withListGridStyle menuPerm，如融资企业 access:financeOrg:list），根因是四个类型共用一个路由。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-04 ssh dev/3662e27 右上角公告信息改用 system:notice:headertopright。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-04 ssh dev/02e32d8 账户管理改走动态列字段（列表数据不是树形就走）；系统启停改调 system/changeStatus（POST，Swagger 未收录待确认）。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-04 ssh dev/4aa6f70 按钮权限按第二版菜单数据再核对（角色配置权限 configPerm、数据权限 permission、分配用户 user 含页内，企业用户启停 org:status，币种修改 currency:edit）。
- [qianrong-list-style.md](qianrong-list-style.md)「401 无权限页面重写」小节：2026-11-04 ssh dev/b5fe1ce 401 页去掉返回上一页按钮。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-04 ssh dev/b498bf3 角色列表按新菜单数据改按钮权限（详情 / 配置权限 system:role:query，列字段配置 system:roleColumn:edit）。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-03 ssh dev/9361aa7 树形结构列表（菜单、部门、账户）不走生效列字段配置，treeConfig 默认关闭。
- [qianrong-web-login.md](qianrong-web-login.md)末节：2026-11-03 ssh dev/698140c 顶部角色标签放宽到 min(420px, 32vw) 完整显示，过长省略 + 悬停完整身份。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-03 ssh dev/9b7592a 401 无权限页重写（无权限原因、访问地址、当前身份、返回 / 切换系统）。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-03 ssh dev/3644e86 列表按钮权限字符按菜单数据核对（7 处修正、6 处菜单缺权限待后端确认）。
- [qianrong-list-style.md](qianrong-list-style.md)末两节：2026-11-03 ssh dev/866b4f5 列表只按接口渲染（strict，屏蔽写死兜底列）；页面切换留白与正矿对比分析（AppMain out-in 过渡为主因，未改）。
- [qianrong-menu-route-lifecycle.md](qianrong-menu-route-lifecycle.md)末节：2026-11-03 ssh dev/004d44f 菜单管理改 vxe 树形（transform、虚拟滚动、setAllTreeExpand、只允许同级拖拽且先保存后换位）；同提交系统启用 / 停用开关改用 system:system:status。
- [qianrong-org-scope-forms.md](qianrong-org-scope-forms.md)末节：2026-11-03 ssh dev/2f37850 系统管理列表启用 / 停用开关（同账户管理交互，二次确认后 system/update 传 id + status）。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-03 ssh dev/e1d81b2 动态纯文本列遇 HTML（公告内容）显示成去标签文字（htmlToText）。
- [qianrong-role-permission-workspace.md](qianrong-role-permission-workspace.md)末节、[qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-03 ssh dev/e61d620 角色列字段弹框去掉导入 / 编辑 / 删除 / 详情，策略与脱敏方式列表内直接改；列表起止日期拆成开始、结束两列（融资方案、授信、银行政策快照）。
- [qianrong-web-login.md](qianrong-web-login.md)末节：2026-11-03 ssh dev/3b01b30 切换系统按钮旁显示当前系统，选了角色时显示角色（sessionStorage qianrong-login-identity，缺名按身份树补）。
- [qianrong-list-style.md](qianrong-list-style.md)「列表列按生效列字段配置」小节：2026-11-03 ssh dev/25efecc 用户没看到 policyColumns 调用——放宽列表菜单匹配（B 类按钮、占位、路径前缀、标题），失败不缓存，开发环境控制台提示原因。
- [qianrong-list-style.md](qianrong-list-style.md)末两节：2026-11-03 ssh dev/5439e32 列表列按 policyColumns 动态渲染（菜单 isList → 路由匹配 menuPerm → 接口定列复用页面渲染，先列后数据）；未匹配路由的已知页面进 401；公告信息按 system:notice:list 显示。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-11-03 ssh dev/1b09a7c 标准列表列设置用 vxe 原生面板控制显隐 / 拖拽排序，表头整格拖拽，按 `qr-list:<页面>@<用户>` 存 localStorage（显隐、顺序、固定、列宽）。
- [qianrong-role-permission-workspace.md](qianrong-role-permission-workspace.md)末节：2026-11-02 ssh dev 配置权限「功能权限」接真实数据：按角色 userGroupId 取 menuTreeList 范围、roleSystems 回显、updateRole 保存（同编辑页），删除示例模型。
- [qianrong-role-permission-workspace.md](qianrong-role-permission-workspace.md)末节：2026-10-30 ssh dev/8d1b2e5 角色「编辑列字段」放开字段名称（必填、≤30 字）；菜单列字段本就可编辑未改。
- [qianrong-list-style.md](qianrong-list-style.md)末节：2026-10-30 ssh dev/308a36f 标准列表按接口返回字段渲染列（未返回 = 权限隐藏不渲染，空值照常展示）；特殊列表与部门树不接入。
- [qianrong-menu-column-entry.md](qianrong-menu-column-entry.md)末节：2026-10-30 ssh dev/253d116 列字段设置与角色列级都改为传列表菜单自身 menuId，「按钮类传父级」作废。
- [qianrong-menu-column-entry.md](qianrong-menu-column-entry.md)：2026-10-30 ssh dev/413c0ff 列字段设置入口改为开启是否列表即显示，按钮类列表作用在父级页面，角色列级同口径。
- [qianrong-role-permission-workspace.md](qianrong-role-permission-workspace.md)末节：2026-10-30 ssh dev/b07b507 列级「列表」选项改为是否列表=是的「XX列表」占位，配置作用在父级页面；菜单管理列字段设置入口口径待确认。
- [qianrong-menu-route-lifecycle.md](qianrong-menu-route-lifecycle.md)末节：2026-10-30 ssh dev/09326e9 菜单表单「是否列表」不限制菜单类型，按钮也可切为是；列表页列表标识不再排除按钮。
- [qianrong-org-scope-forms.md](qianrong-org-scope-forms.md)末节：2026-10-30 ssh dev/2bfdd71 角色 id=0 视为有效（validRoleId）；修复 d2a01cf 漏导入 validId 导致配置权限页报错、列表删除/启停无效。
- [qianrong-menu-route-lifecycle.md](qianrong-menu-route-lifecycle.md)末节：2026-10-30 ssh dev 菜单管理所有行（含按钮）都显示「新增」，按钮也可作上级菜单。
- [qianrong-org-scope-forms.md](qianrong-org-scope-forms.md)末节：2026-10-30 ssh dev/e8bea29 角色表单用户组 id=0（平台运营组）视为有效（validGroupId），下拉、回显、菜单树不再过滤。
- [qianrong-org-scope-forms.md](qianrong-org-scope-forms.md)末节：2026-10-30 ssh dev 部门编辑误报「上级只能选择一级部门」——表单先于部门树赋值触发 change 校验，改为树就绪后同刻赋值并 clearValidate。
- [qianrong-org-scope-forms.md](qianrong-org-scope-forms.md)末节：2026-10-29 ssh dev/9613bb3 账户类型平台大于企业（企业账户只能选 02/03）；打包失败根因为同事合并 ea81b0f 解坏账户表单模板（标签未闭合、丢四个字段），DEP0169 只是依赖触发的警告。
- [qianrong-org-scope-forms.md](qianrong-org-scope-forms.md)末节：2026-10-29 ssh dev 企业 id=0 视为有效（validOrgId），角色 / 部门 / 用户所属企业下拉不再滤掉 0，登录企业 0 可存；所属企业下拉从未按 esignAuthStatus 过滤。
- [qianrong-group-menu-inheritance.md](qianrong-group-menu-inheritance.md)末节：2026-10-29 ssh dev 用户组「关联系统与菜单授权不一致」放行（按关联系统对齐，缺授权置空待勾选、多出的不保留）；用户组「详情未返回菜单授权」「系统授权菜单暂不可读取」两处阻断改为放行（缺授权按默认勾选并提示，读不到的编号原样保留）；角色新增/编辑「上级用户组菜单暂不可读取」同样放行（原授权原样带回），角色「管理关联系统」所有系统可选；角色新增/编辑加「用户组」下拉（按企业 getUserGroupsListByOrgId），菜单树改按所选用户组 menuTreeList?userGroupsId 读取。

- [qianrong-user-password-base64.md](qianrong-user-password-base64.md)：2026-10-28 ssh dev 账户新增/编辑加用户密码，password 按 Base64 提交、回填解码供眼睛切明文，编辑留空不传。

- [qianrong-org-scope-forms.md](qianrong-org-scope-forms.md)：2026-10-29 ssh dev 部门、用户、角色所属企业按账户类型（平台必选、非平台取登录企业），loginOrgId 来源与待联调项。

- [qianrong-enterprise-contract-audit.md](qianrong-enterprise-contract-audit.md)末节：2026-10-29 ssh dev 实控人身份证号 18 位格式校验（选填，填了才校验，未算校验位）。

- [qianrong-enterprise-contract-audit.md](qianrong-enterprise-contract-audit.md)末节：2026-10-28 ssh dev 企业银行信息 bankList（sys_bank 字典、bankCode 待接口补、编辑保留/清除口径）。

- [qianrong-enterprise-contract-audit.md](qianrong-enterprise-contract-audit.md)末节：2026-10-28 ssh dev 企业成立日期≤当天、注册资本两位小数、列表恢复所属用户组（userGroupNames、分隔）。

- [qianrong-four-fixes-2026-10-28.md](qianrong-four-fixes-2026-10-28.md)：2026-10-28 ssh dev 企业用户监管仓库去银行类型、操作/登录日志改 vxe-grid 补分页、角色所属企业进页加载企业下拉（主键 id 根因）、账号加账户类型 userType。

- [qianrong-date-timestamp.md](qianrong-date-timestamp.md)：2026-10-28 ssh dev 负责模块日期统一传时间戳；含菜单结构调整后 13 模块新路径对照。

- [qianrong-web-login.md](qianrong-web-login.md)末节：2026-10-27 ssh dev 分支登录背景铺满（覆盖规则根因、仿正矿 img+cover 改法）。

- [qianrong-menu-column-entry.md](qianrong-menu-column-entry.md)：2026-10-27 ssh 菜单管理“列字段设置”只给名称含“列表”的页面菜单显示，覆盖10-16全部C页面口径。

- [qianrong-role-permission-workspace.md](qianrong-role-permission-workspace.md)：末节 2026-10-29 列级标签页输入框无限变宽的原因（grid auto 列被内容撑宽）与修复；角色配置权限页；2026-10-26 ssh 起行级/列级复用列表“数据权限”“列字段配置”同一接口（行级去本企业），预览按 previewRoleId 调列表接口取最全3条；功能权限仍为前端模型。下方 work 静态版为历史。
- [history/2026-10-26-work-role-permission-workspace.md](history/2026-10-26-work-role-permission-workspace.md)：work七项目同步、最新原型及接口核查、静态交付与55项回归/浏览器/构建验证。

- [qianrong-menu-route-lifecycle.md](qianrong-menu-route-lifecycle.md)：菜单表单仅响应所属活动路由、ID校验、缓存草稿和在途响应失效。
- [history/2026-10-23-work-menu-route-lifecycle.md](history/2026-10-23-work-menu-route-lifecycle.md)：跨列表 undefined 请求根因、修复及50项回归/隔离浏览器/构建验证。

- [qianrong-menu-permission-tree.md](qianrong-menu-permission-tree.md)：2026-10-22 home按截图更正为正矿独立页面两列权限表，节点联动/半选/批量操作和原权限模型适配；覆盖同日早先纵向树方案。
- [history/2026-10-22-home-permission-table-alignment.md](history/2026-10-22-home-permission-table-alignment.md)：本轮来源纠正、40项回归、27组隔离浏览器/13张四尺寸截图及构建记录。
- [history/2026-10-22-work-menu-tree-unification.md](history/2026-10-22-work-menu-tree-unification.md)：本轮参考版本、实施与32项测试/25组浏览器/三尺寸构建记录。

- [history/2026-10-22-work-login-presentation.md](history/2026-10-22-work-login-presentation.md)：登录系统默认显示具体名称、处理按钮统一“登录中”，及本轮授权合并统筹记录。

- [qianrong-group-menu-inheritance.md](qianrong-group-menu-inheritance.md)：2026-10-22系统→用户组→角色菜单继承；恢复用户组menuList、逐系统交互、失败保护与角色上限校验，覆盖10-15“用户组仅关联系统”旧结论。
- [history/2026-10-22-work-group-menu-inheritance.md](history/2026-10-22-work-group-menu-inheritance.md)：本轮同步、20项契约/17组浏览器/构建验证及真实联调边界。

- [qianrong-role-logs.md](qianrong-role-logs.md)：2026-10-21角色基础/六个角色字段接口，三类日志、动态留存参数和分类清理记录；真实接口边界及已授权第三方菜单。
- [history/2026-10-21-home-role-logs.md](history/2026-10-21-home-role-logs.md)：本轮home同步、12项契约/32项浏览器验证、菜单注册与直接推送记录。

- [history/2026-10-20-work-local-login-response.md](history/2026-10-20-work-local-login-response.md)：开发代理切换work局域网后端，适配认证data.token/userType及00空系统/用户组结果；新增角色规则按用户要求暂停，76项隔离/17浏览器及真实匿名代理读取通过，仅本地不push。

- [history/2026-10-20-work-web-login-entry-correction.md](history/2026-10-20-work-web-login-entry-correction.md)：用户追加口径，登录1–3直达，无身份过渡页；4/5在登录后由顶部与个人中心双入口发起，本轮不push。

- [qianrong-web-login.md](qianrong-web-login.md)：2026-10-20新版Web认证/默认授权/身份树/切换五接口、角色与管理员边界、刷新及权限重载；本轮仅本地不push。
- [history/2026-10-20-work-web-login-refactor.md](history/2026-10-20-work-web-login-refactor.md)：新版登录实施、59项隔离/15浏览器场景、构建与真实联调待办。

- [history/2026-10-19-work-enterprise-group-contract.md](history/2026-10-19-work-enterprise-group-contract.md)：企业用户组多选契约、回填/编辑保护、证件类型及49项/7场景/构建验证。
- [qianrong-enterprise-contract-audit.md](qianrong-enterprise-contract-audit.md)：2026-10-19企业新增/编辑最新契约、已修复范围及未真实联调边界；银行未新增CRUD。

- [history/2026-10-16-work-menu-columns-style.md](history/2026-10-16-work-menu-columns-style.md)：列字段列表样式统一、公共窄屏搜索对齐修正及本地验证；本轮不push。

- [history/2026-10-16-work-menu-columns.md](history/2026-10-16-work-menu-columns.md)：列字段独立页、全部页面菜单入口、真实路由注册与本地验证；本轮不push。

- 根目录 AGENTS.md：执行规则与 Monorepo 边界。
- 根目录 AI_CONTEXT.md：项目身份、应用与维护入口。
- [qianrong-v08-contract-matrix.md](qianrong-v08-contract-matrix.md)：当前Swagger八个请求模型字段及原型差异裁决。
- [history/2026-10-15-work-qianrong-v08-local.md](history/2026-10-15-work-qianrong-v08-local.md)：本轮源码交付、实际验收、预留边界及本地自测顺序。
- [qianrong-v08-integration-tasks.md](qianrong-v08-integration-tasks.md)：2026-10-15本地交付/自测待办、角色排除、接口优先及本轮不push安排。
- [history/2026-10-14-work-qianrong-merge.md](history/2026-10-14-work-qianrong-merge.md)：公司现有合并、dh/同事模块保留、锁文件冲突与验收。
- [qianrong-static-modules.md](qianrong-static-modules.md)：2026-10-14 恢复开发、13 模块静态入口、新接口修正及原型访问边界。
- [history/2026-10-14-qianrong-static-modules.md](history/2026-10-14-qianrong-static-modules.md)：37 场景、登录/资料交互与隔离接口验证记录。
- [history/2026-10-13-home-root-lockfile-sync.md](history/2026-10-13-home-root-lockfile-sync.md)：home 根工具锁文件同步、提交与原输入保护记录。
- [workspace-association.md](workspace-association.md)：home/work 关联、五项私人挂载、本机索引和范围边界。
- [history/2026-10-12-work-association.md](history/2026-10-12-work-association.md)：公司环境恢复关联与同步验收记录。
- [qianrong-list-style.md](qianrong-list-style.md)：qianrong 列表、搜索与固定底栏约定。
- [qianrong-design-standard.md](qianrong-design-standard.md)：全局列表/详情规范、dh 改动来源及负责模块与正矿的逐项对照。
- [history/2026-10-12-qianrong-design-standard.md](history/2026-10-12-qianrong-design-standard.md)：统一规范、详情及相近模块交互的实施与验收记录。
- [qianrong-owned-modules.md](qianrong-owned-modules.md)：历史13模块职责；本轮菜单权限已迁移、角色排除，以最新任务清单为准。
- [history/2026-10-11-qianrong-owned-module-ui.md](history/2026-10-11-qianrong-owned-module-ui.md)：负责模块的特殊列表、树形展示和个人中心补齐记录。
- [qianrong-api-alignment.md](qianrong-api-alignment.md)：新服务接口对照、已实施修正及旧端点/权限 DTO 待确认项。
- [history/2026-10-13-qianrong-api-audit-paused.md](history/2026-10-13-qianrong-api-audit-paused.md)：用户暂停时的同步、锁文件恢复及核查边界。
- [qianrong-local-proxy.md](qianrong-local-proxy.md)：qianrong 本地测试接口与代理配置。
- [history/2026-10-11-qianrong-local-proxy.md](history/2026-10-11-qianrong-local-proxy.md)：本地代理配置、验证及交付记录。
- [history/2026-10-11-qianrong-list-style.md](history/2026-10-11-qianrong-list-style.md)：改造决策、验证和交付记录。
- 旧公开规范和示例已由a61445b清理；不再将其或旧demo命令作为当前维护入口。

文档与日志是私人资料，索引是本机派生物；团队源码、应用 README 与实际命令结果是事实来源。部署和真实业务写入需明确授权。
