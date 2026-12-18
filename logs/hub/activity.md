# Project Hub 自身操作总流水

记录 Project Hub 自身架构、脚本工具、工作规则与配置维护的每一次操作。

## 2026-12-18｜ssh｜新增 Figma MCP 配置（.mcp.json）

Hub `main` 同名 pull 已最新（b697b87）。按用户要求为相册小程序新版 UI 接入 Figma：Hub 根目录新增 project 作用域的 `.mcp.json`（`figma` → `https://mcp.figma.com/mcp`，HTTP，无凭据），文件随 Git 同步，各环境启动 Claude Code 时都会提示批准。授权走 Figma OAuth，token 由 Claude Code 自己保存，不进仓库。本轮会话加载不了新 MCP，需要用户重启并授权，`claude mcp list` 当前显示待批准。

## 2026-12-11｜ssh｜新增 docs/相册功能版本/

用户要求相册小程序 / APP 的功能版本文档统一输出到 Hub 一个文件夹（.md），不分别放各业务仓。新增四份：小程序正式版、小程序开发体验版、APP 正式版、APP 开发内测版。

## 2026-12-03｜ssh｜新增「报告一律是本地 .md，不发布到外网」

Hub `main` 同名 pull 已最新。用户明确（全局生效）：说的「报告」一律指本地 `.md` 文件，写在项目约定的报告目录，回复给路径；任何报告、文档、页面不发布到外网（不用 claude.ai 网页 / artifact、pastebin、网盘等），按规则提交到项目自己的 Git 仓库不受影响。起因：花盆APP「割草机时间同步方案确认」报告被发布成 claude.ai 网页，已删除，只保留 flowerpot `docs/reports/` 下的 .md。写入 AGENTS.md 新增一节。

## 2026-12-01｜ssh｜供金接入 ssh

Hub `main` 同名 pull 快进至 `eb4baf7`。复用 `gongjin`，ssh 映射新增 `/home/cc/dh/ldqx`（origin 为 GitHub；本地空 main 经用户确认改为从 origin/master 建 master，不设 upstream，8ee0bf5 与远端一致），按共享 `private_mounts` 手动建立 `AGENTS.local.md`、`logs` 两项挂载与本地忽略。同步 ssh README、AGENTS、environments README、configuration 与项目上下文。

## 2026-12-01｜work｜供金接入与私人留痕

Hub `main` 同名快进至 `e7d4080`。新增供金（`gongjin`）注册记录与 Work 映射，登记项目文档入口和专用规则，按项目独立维护后续修改流水。

## 2026-12-01｜ssh｜清理 /home/cc/dh 并新增「临时产物用完即删」

Hub `main` 同名 pull 已最新（2a55c5b）。删 `.codex-tmp` 中 Go 缓存、涂鸦 SDK 压缩包、孤独之路中间模型与渲染图、Go 工具二进制（281M → 8.7M），7 个仓库 `git repack -a -d -k` 无损打包，`/home/cc/dh` 1.2G → 803M。按用户要求在 AGENTS.md 与 ssh README 写明 SSH 临时产物用完即删；剩余快照与 Git 完整历史按用户决定保留。

## 2026-11-23｜ssh｜孤独之路接入 ssh

Hub `main` 同名 pull 已最新（1c89116）。复用已有 `path-of-solitude`，ssh 映射新增 `/home/cc/dh/Path-of-Solitude`（main/33800fa，origin 为 GitHub，与远端一致）；远端 main 已存在，共享注册表补 `default_branch: main`；项目上下文补文档入口；同步 ssh README、environments README、configuration 与 AGENTS.md 中的 SSH 映射列表（顺带补上漏记的 taiqian-h5）。未写入目标仓库。

## 2026-11-20｜work｜同步现有项目并接入孤独之路

Hub `main` 快进至 `e4f398d` 后，将微信小游戏「孤独之路」登记为 `path-of-solitude`，添加 work 映射、项目上下文与 README 条目。已核对 Git 根目录并通过注册表、work 映射和差异检查。分支同步结果见 [当前迭代](../../iterations/current.md)。

## 2026-11-11｜ssh｜泰乾超级-qianrong H5 接入 ssh

main 同名 pull 快进至 39a653f。ssh 映射新增 taiqian-h5（/home/cc/dh/tq-plus-h5，按项目规则只通过 GitHub 同步），手动建立五项挂载；同步 ssh README、项目上下文、Hub README 与 configuration 中的环境说明。

## 2026-11-11｜work｜明确 qianrong H5 仅对接 GitHub

记录用户维护各项目本机 Git 配置的约定。`taiqian-h5` 在所有环境仅通过 GitHub 拉取和推送，项目明文规则同步更新。

## 2026-11-11｜work｜更正 qianrong H5 仓库映射

用户更正目标为 `qianrong/h5` Flutter Web 仓库，复用 `taiqian-h5`。Hub `main` 先同步至 `57ff6b5`，更正 work 映射和项目资料，五项私人挂载验证通过。配置更正提交 `b26f25b` 已推送。经用户授权，GitHub `master` 已更新至正确仓库的 `2fcdb27`。

## 2026-11-11｜work｜接入泰乾超级-qianrong H5

Hub `main` 先快进到 `8f0adea`。注册独立项目 `taiqian-h5`，只新增 work 映射，建立五项私人挂载与本机忽略。H5 从 Codeup 同步 `master`，保留 `origin/master` 跟踪关系，通过新增 `mygithub` 将 `a6ef127` 首次推送到指定 GitHub 仓库并核对远端提交。拉取结果见当次迭代和项目总日志。

## 2026-10-29｜ssh｜「只推GitHub」规则改为work例外

main干净先显式同名pull已最新。用户明确：ssh只管GitHub，work保持原样不改，只有work例外。AGENTS.md第0条与SSH段、ssh README远端节、泰乾/正矿context的远端口径同步改为「work以外只推GitHub，work沿用该机原有remote、不检查不改」。未改任何环境映射与业务仓库；同日work会话已按旧规则把泰乾、正矿origin改为GitHub，是否恢复由用户在work机决定。按main提交，push前再次显式同名pull。

## 2026-10-29｜work｜七项目拉取与远端来源统一留痕

统筹main干净先显式pull，从c726a02快进到5023fa4。按映射核对七业务仓身份、当前分支、工作区及来源；用户确认将泰乾与正矿origin改为已配置GitHub地址，并确认保留小程序本地配置、验证远端未改后再拉取。七仓pull与索引成功，记录正矿领先12项及小程序配置哈希不变边界。仅追加迭代和两类流水，保留全部历史，不改映射或业务源码。按main提交，核实GitHub来源并再次同名pull后push。

---

## 2026-10-28｜ssh｜登记qianrong负责模块日期转时间戳

main干净先显式同名pull已最新。登记tq-plus dev/ffeb87b，私人 qianrong-date-timestamp 文档（含13模块新路径）、owned-modules、AI_CONTEXT 与日志随本次提交。按main提交，push前再次显式同名pull。

## 2026-10-28｜ssh｜泰乾超级默认开发分支改为 dev

main干净先显式同名pull已最新。用户明确泰乾超级默认在 dev 开发：context/taiqian-front.md 执行约定、私人 AGENTS.md / AI_CONTEXT.md / 日志与 ssh README 登记 dev 为开发分支，master 仍只记作远端默认分支，projects.yaml 与映射的 default_branch 不改。按main提交，push前再次显式同名pull。

## 2026-10-27｜ssh｜相册APP登记双长期分支并留痕WiFi版对齐

context/album-app.md 增加双长期分支约定（main 线上蓝牙版对齐小程序 main，main-wifi 对齐小程序 main-wifi，开工先合 origin/main）。登记 flutter main-wifi/cb44b1d。.codex-tmp 下载 Dart / Flutter SDK 做语法检查，首次运行 dart 在家目录生成 ~/.dart-tool（越界），经用户同意已删除，SDK 与副本一并清出 .codex-tmp。main 提交后再次显式同名 pull/push。

## 2026-10-27｜work｜全项目同步与登记相册后台IoT交付

统筹main先从309dd1f快进至9651350；work六个可同步业务仓库均从既有GitHub远端pull当前同名分支，泰乾test无GitHub同名分支，停止并报告，不改用其他来源。登记相册后台main/9f03b48及验证摘要，保留此前迭代。统筹main提交后再次显式同名pull/push；不保存鉴权参数。

## 2026-10-26｜work｜登记相册后台产品设备交付

起始main/3a75387干净且显式GitHub同名pull成功。追加相册后台main/348bcc3的完成状态与跨项目流水，保留此前迭代；详细实现留在业务仓库。统筹main提交后再次显式同名pull/push，不记录鉴权参数。

## 2026-10-26｜ssh｜登记qianrong系统中心路由加载修复

main干净先显式同名pull已最新。登记tq-plus 61b359c，私人 route-lifecycle 文档与日志随本次提交。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜登记正矿列表缓存名称对齐

main干净先显式同名pull已最新。登记正矿728aa1d及待确认项，私人maintenance与日志随本次提交。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜登记正矿路由拍平修复缓存

main干净先显式同名pull已最新。登记正矿357085c的迭代与跨项目流水，私人architecture/maintenance与日志随本次提交。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜登记正矿提单Tab条修复与缓存排查

main干净先显式同名pull已最新。登记正矿55ea33a与缓存失效分析的迭代与跨项目流水，私人维护文档、日志随本次提交。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜接入正矿（zk）并恢复私有挂载

main干净先显式同名pull已最新。用户引入/home/cc/dh/zk即正矿：核实Git根目录、GitHub origin、远端唯一分支feature-v1.8.5及提交号与私人日志一致后登记ssh映射（default_branch本机覆盖）；ssh README、environments README、configuration、AGENTS、context、私人日志同步；YAML与ID校验通过。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜登记花盆APP倒计时规则与OTA调试日志

main干净先显式同名pull已最新。登记花盆APP倒计时隐藏/转圈、OTA提醒门禁与OTA调试日志文件的迭代与跨项目流水。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜登记花盆APP倒计时改用DP121

main干净先显式同名pull已最新。登记花盆APP割草机倒计时改以DP121当前计划为准的迭代与跨项目流水。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜登记qianrong角色配置权限独立页面

main干净先显式同名pull已最新。登记qianrong配置权限弹窗改独立页面、去静态标识的迭代与跨项目流水，泰乾超级私人role-logs与日志随本次提交。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜登记qianrong超级管理员信息移除与花盆APP时段间隔

main干净先显式同名pull已最新（cec2f72）。登记泰乾超级536f662、花盆APP c7ccdc1的迭代与跨项目流水，泰乾超级私人契约文档与日志随本次提交；含系统编辑权限提示排查结论。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜去掉正矿Codeup说法

main干净先显式同名pull已最新（5028e8f）。用户确认正矿也推GitHub：context/minerals-admin.md远端改为GitHub，AGENTS信息隔离段去掉「公司Codeup团队仓」，正矿邮箱说明与旧归档里的Codeup改为中性表述；Hub现仅剩泰乾超级更正说明中引用的Codeup字样。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜去掉泰乾超级「企业团队仓库」说法并规定SSH一律推送GitHub

main干净先显式同名pull已最新（f72123b）。按用户要求去掉泰乾超级「企业团队仓库」口径（README、configuration、ssh README、私人关联文档及两处旧流水），私有化理由改为用户要求；README私有化段同步补泰乾超级。AGENTS「任务完成后的默认动作」新增第0条全局规则：所有环境、所有仓库的提交只推送GitHub，提交前核对origin，不是GitHub即暂停询问、不提交不推送；ssh README引用该条。核实五个业务仓与Hub的origin均为GitHub。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜更正泰乾超级远端为GitHub

main干净先显式同名pull已最新（27fbf1b）。用户确认泰乾超级远端一直是GitHub，去掉Context、ssh README、迭代记录与私人资料里的「企业Codeup仓库」错误口径。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜接入泰乾超级（超级泰乾-qianrong）并恢复私有挂载

main干净先显式同名pull已最新（d087782）。用户引入/home/cc/dh/tq-plus称「超级泰乾-qianrong」：核实即已有taiqian-front的front仓库（qianrong为子应用），复用ID与私人目录，登记environments/ssh/projects.local.yaml；ssh README、environments README、configuration、AGENTS当前映射与context同步，context写明私人配置为硬要求。本机无node，按setup-links规则手动建五项软链接与本地忽略，核验通过；无codegraph未建索引。按main提交，push前再次显式同名pull。

## 2026-10-26｜ssh｜登记相册小程序双分支约定与WiFi版评审迭代

main干净先显式同名pull已最新（68d49e3）。用户确立相册小程序双长期分支：main修旧问题、main-wifi开发WiFi版并及时合并main，写入context/album-miniapp.md执行约定。登记分支清理、main-wifi创建与对接文档评审建议的迭代与跨项目流水。按main提交，push前再次显式同名pull。

## 2026-10-23｜ssh｜登记相册两端搜索列表sizeModel与抖动type口径

main干净先显式同名pull已最新。登记相册两端搜索列表按广播名显示sizeModel、抖动type按原定义保持（后端对齐）的迭代与跨项目流水。按main提交，push前再次显式同名pull。

## 2026-10-23｜ssh｜接入相册后台并登记sizeModel与抖动迁移

main干净先显式同名pull已最新（2d0f8bd）。用户引入/home/cc/dh/web-ui-v2即相册后台：核实Git根目录、origin、远端HEAD main与home/work同名映射一致后登记environments/ssh/projects.local.yaml（album-admin，transport local），ssh README、configuration、AGENTS当前映射同步；YAML解析与注册表ID校验通过。登记三端sizeModel与相册两端抖动出帧迁后端的迭代与跨项目流水。按main提交，push前再次显式同名pull。

## 2026-10-23｜ssh｜合并分叉并登记相册设备容量

main与origin分叉（本地a198cb5未推送、远端cac19de），pull --ff-only失败后暂停统筹修改；经用户同意merge origin/main，iterations/current.md与logs/projects/activity.md冲突为两侧各自新增条目，全部保留。登记相册两端设备容量按规格书v1.6机型区分（小程序40ce6da、APP 72c365a）的迭代与跨项目流水。按main提交，push前再次显式同名pull。

## 2026-10-23｜work｜正矿入库单货物列调整留痕

main干净先显式同名pull至1d5f19a。维护正矿新增、编辑、详情统一移除批次号列的私人页面契约、业务流水与统筹迭代，保留原历史；登记业务1ff0bd45已推送、模板编译通过及类型检查无新增错误。按main提交，push前再次显式同名pull。

## 2026-10-23｜work｜正矿仓储搜索与统计调整留痕

推送前本地4539c7f与远端17959d1分叉；用户明确允许合并并推送，正矿记录与相册APP支付提示记录均保留，不rebase、不强推。此前留痕补丁因自动审批担心改动旧标题被拒，核实未执行后已改成纯追加，所有旧历史保留。

main干净先显式同名pull至322c499。维护正矿仓储搜索当前契约、统计/页面边界、上下文与私人日志，保留原迭代；登记156项隔离断言、112项浏览器检查/9张两尺寸截图、快速构建成功，以及类型检查前后同24项既有错误。仅追加统筹摘要与两类流水，未真实业务写入或部署；按main提交，push前再次显式同名pull后push。

## 2026-10-23｜work｜菜单表单跨页请求修复留痕

推送前main出现本地685b7b6与远端c5afb7a分叉；用户明确允许合并并推送，保留双方迭代和业务流水（泰乾修复及相册APP入口/密码提示记录），不rebase或强推。

main干净先显式同名pull至7d53f50。维护泰乾菜单表单活动路由/缓存/ID/旧响应规则、上下文、history和实施日志，记录50项回归、真实组件隔离浏览器两尺寸与生产构建通过，未真实业务写入或部署；保留所有旧迭代。按main提交，push前再次显式同名pull后push。

## 2026-10-23｜work｜全部项目代码同步留痕

用户确认 work 环境，main 干净先显式同名 pull，从 384237f 快进至 d368c29。七个映射业务仓库按当前分支全部 pull 成功，逐仓核验干净且真实远端 SHA 一致；七个已有 CodeGraph 索引 sync 成功，泰乾与正矿共十项挂载 dry-run 通过。仅追加本轮迭代与两类流水，不改映射或业务实现，不构建测试；统筹按 main 提交，push 前再次显式同名 pull，成功后 push。

## 2026-10-22｜home｜全部项目同步与菜单权限表更正留痕

main干净先显式同名pull快进f275fb3，重读更新规则；本机仅home七仓完整匹配，按环境说明例外执行，不改映射。七业务仓同名pull和六已有索引同步完成，泰乾master/d08dab3按截图更正两列表格后再次pull/push且干净。维护目标当前规范、上下文、索引和本轮history/流水，记录40项回归、27组隔离场景/13张截图和构建通过；零真实授权写入。保留旧迭代及history；统筹main独立提交、再次同名pull后push。完整同步清单见2026-10-22-home-project-sync-permission-table.md。

## 2026-10-22｜work｜菜单目录树统一留痕

main干净先快进3233b7b，补记录前再次快进185e39b，保留相册及花盆并发记录。维护泰乾qianrong目录树规范、上下文、索引、旧角色/用户组/设计说明的当前口径及实施history，登记32项测试、25组隔离浏览器和构建通过；参考正矿只读，不复制业务实现到统筹上下文。按main提交、再次同名pull后push，不自动合并或强推。

## 2026-10-22｜work｜授权合并记录与登录展示交付留痕

用户明确允许合并此前main分叉，e65c47b保留c121391的泰乾菜单记录与dd6cfca的相册记录，随后显式同名pull成功，未强推。维护登录具体系统/统一“登录中”长期说明、上下文、索引、history及两类流水；登记24项测试、18组隔离浏览器及构建通过，未真实写入。按main提交，再次同名pull后push。

## 2026-10-22｜work｜泰乾qianrong菜单层级更正留痕

main先显式快进至336b47a。按本次明确口径更新项目当前上下文、菜单继承规则、旧矩阵/任务与职责顶部更正、角色说明、索引和实施记录：系统→用户组→角色，20项契约/17组隔离浏览器/构建通过，未真实授权写入或验证后端缓存。保留旧历史，不改环境映射；按main提交，push前再显式同名pull。

## 2026-10-22｜work｜正矿1.8.5冲突与预警卡片交付留痕

本轮main先显式快进至e383d88。维护正矿提单合并规则、统计三卡口径、设计资料说明、上下文与实施记录，登记用户授权合并远端feature-v1.8.5及业务5d50fdf2已推送；11组提单回归、统计组件SSR及快速构建通过，类型检查基线同24项错误，未真实写入。统筹保留既有历史，按main提交并在push前再显式同名pull，不调整映射。

## 2026-10-22｜ssh｜花盆APP报告定稿留痕

两仓先同名pull均已最新；登记花盆APP main/ce70c41报告按产品定稿补充说明。统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜相册APP隐藏诊断面板留痕

两仓先同名pull均已最新；登记相册APP main/d845231正式包隐藏支付诊断面板已推送。统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜相册APP圆屏预览留痕

两仓先同名pull均已最新；登记相册APP main/17bd6fd圆屏预览已推送及未运行测试边界。统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜相册APP同步小程序留痕

三仓先同名pull均已最新；登记相册APP main/515fc3e同步小程序新设备相关改动已推送及未运行测试边界。统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜花盆APP报告补充留痕

两仓先同名pull均已最新；登记花盆APP main/ebf5ef2检查报告补充已推送。统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜相册APP诊断台调整留痕

两仓先同名pull均已最新；登记相册APP main/db07c36（诊断台最新置顶、复制限量）已推送及未运行测试边界。统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜相册APP支付分析与查单诊断留痕

两仓先同名pull均已最新；登记相册APP iOS支付“确认中”日志分析（只读）与main/3c945fd查单诊断已推送及未运行测试边界。统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜花盆APP检查报告留痕

两仓先同名pull均已最新；登记花盆APP main/a638d89（雨停置灰、导航重建、两份报告）已推送及测试未运行边界。统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜花盆APP割草机V3.0对接留痕

两仓先同名pull；首次拉取缺新文档时停下请用户推送，再拉取后实施。登记花盆APP main/374c329已推送及测试未运行边界；统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜相册小程序绑定匹配跟进留痕

两仓先同名pull均已最新；登记相册小程序main/809ad72绑定匹配产品按broadcastId加权已推送及测试未运行边界。统筹仅追加迭代与两类流水，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜相册小程序设备图跟进留痕

两仓先同名pull均已最新；登记相册小程序main/a7b081a（改用列表下发broadcastId、去掉productImg猜测）已推送及测试未运行边界。统筹仅追加迭代与两类流水，不改映射或Context，按main提交、再次同名pull后push。

---

## 2026-10-22｜ssh｜接入相册APP与相册小程序交付留痕

Hub main先同名pull快进至02e9881。只读核实 `/home/cc/dh/flutter` 为相册APP（flutter.git，main/78b8537最新、干净、无索引），复用album-app与原Context登记为ssh第三项映射，相关环境说明与规则文档同步；注册表、Context、work/home映射未动，YAML解析与diff检查通过，详见[本轮详情](2026-10-22-ssh-album-app-attach.md)。同轮登记相册小程序main备份分支、快进合并main-test及设备图按机型区分交付。按main提交，push前再次显式同名pull。

---

## 2026-10-22｜work｜相册APP支付诊断交付与授权文档合并

本轮main分叉经用户明确允许合并，a2c8cea完整保留本地正矿与远端相册小程序迭代/流水，再显式同名pull成功后开展任务。统筹仅追加相册APP支付诊断开关的简要交付记录、115项测试及iOS真机未验证边界，业务main/99ebf37已推送；不改变映射，不复制维护实现细节，保留全部未完成历史。按main提交，push前再次显式同名pull。

---

## 2026-10-22｜work｜正矿清报关附件规则留痕

本轮 main 已先显式同步至 5073398。维护项目附件可见性规则、文档索引、快速上下文、实施记录与两类流水；保留既有任务历史，不改变映射。记录业务从最新 master 创建无 codex/ 前缀的独立分支、72 组模板回归通过和基线 28 项类型错误；按 main 提交，推送前再显式同名 pull。

---

## 2026-10-22｜ssh｜相册小程序main-test设备ID交付留痕

两仓先同名pull均已最新；登记业务新分支main-test/997afef已推送、搜索列表设备ID改为本次广播6字节原序及测试未运行边界。统筹仅追加迭代与两类流水，不改映射或Context，按main提交、再次同名pull后push。

## 2026-10-22｜ssh｜相册小程序设备ID读取方式只读对比留痕

两仓先同名pull均已最新（Hub 6127229、业务e04198d）。按项目文档与源码对比搜索列表（广播厂商数据Device_ID）与连接后（0x01 GET_INFO前6字节）两种来源并给出结论，业务仓未改动、未跑测试或真机。统筹仅追加迭代与本流水，按main提交、再次同名pull后push。

## 2026-10-22｜ssh｜相册小程序搜索ID改动撤回留痕

登记相册小程序main/e04198d（revert 70d4660）已再次显式同名pull后push，树与86a6611一致，本机无node未跑测试。两仓本轮先pull均已最新；统筹仅追加迭代与两类流水，保留10-21的核查与交付记录，不改映射或Context，按main提交、再次同名pull后push。

## 2026-10-22｜ssh｜新服务器接入相册小程序

Hub main 先同名pull由f870623快进至3a64f28并重读变化文档。只读核实 `/home/cc/dh/photo-album` 为相册小程序（origin photo-album.git，main/70d4660 与远端一致、干净、无索引），复用 album-miniapp 与原 Context 登记为 ssh 第二项映射；ssh 环境说明、AGENTS、README、环境目录说明、配置手册与私有方案中的「只映射花盆APP」同步更新。注册表、Context、work/home 映射未动；本机仍无 node，小程序 node 测试暂不能跑。YAML 解析、路径身份与 diff 检查通过。详见[本轮详情](2026-10-22-ssh-album-miniapp-attach.md)。

## 2026-10-22｜work｜保留原改名并合并维护记录分叉

用户明确允许先单独提交README与审核文档改名，再按“较新内容优先、双方新增保留”合并main并推送。原改名独立提交5a02948；原本地3提交与远端10提交通过保留双方历史的合并续接，仅三份迭代/流水追加区冲突，逐块保留两侧全文。远端非冲突配置与新增文件保留原版本，未连接服务器或操作业务仓库。冲突两侧完整性、原文档/入口、差异、链接与标记检查通过；新增本轮合并说明，提交后再次同名pull再push，不强推。七业务仓本轮先前已完成快进拉取及索引刷新，全部干净。

## 2026-10-21｜ssh｜新服务器接入花盆APP

Hub main 先同名pull由c42c867快进至80a6d09并重读规则。只读核实 `/home/cc/dh/flowerpot` 为花盆APP（origin flowerpot.git，main/2cbf14a 与远端一致、干净、无索引），复用 flowerpot-app 登记为 ssh 唯一映射；用户确认可写范围限 `/home/cc/dh/`，写入规则与环境说明，SSH 等待接入表述同步更新。注册表、Context、work/home 映射未动；本机无 flutter/dart/node/codegraph。YAML 解析、路径身份与 diff 检查通过。详见[本轮详情](2026-10-21-ssh-flowerpot-attach.md)。

## 2026-10-21｜work｜相册后台产品版本类型留痕

登记相册后台main/7ea5e56已推送、版本类型字段与保存刷新交付及15项浏览器/7项自动回归和构建结果。两仓先pull，统筹仅追加迭代及双流水，不改映射或稳定Context，保留其它任务与历史，沿用暂不推送约束仅本地提交。


## 2026-10-21｜work｜花盆APP构建缓存清理留痕

登记本机可再生构建目录清理、约1.18 GiB释放、输出25文件哈希一致和业务main/2cbf14a文档推送结果；未改源码或完整打包。只追加当前迭代与双流水，不改映射，保留已有提交和其它任务，沿用暂不推送约束仅本地提交。


## 2026-10-21｜work｜相册后台 FPGA 模块交付留痕

登记相册后台 main/8b40a8e 同名 pull 后 push 成功、六项接口与授权菜单自动新增结果，记录 3 项定向回归、模拟浏览器及构建验证和未真实业务写入/部署边界。统筹开始先 pull，期间其他任务的 SSH 作废和花盆交付提交原样保留，再次干净同步后仅追加当前迭代与两类流水；不改映射或项目 Context，沿用本会话暂不推送约束仅本地提交。

## 2026-10-21｜work｜花盆APP纪念日与实时DP交付留痕

登记花盆APP main/81ca3d5已再次同名pull后push，166项专项、Android原生编译及索引/差异/隔离通过。纪念日最新回填、SDK当前值读取与迟到响应保护、OTA工单核对由项目文档维护；旧测试问题、未真机和未iOS编译等边界如实登记。两仓本轮先pull；统筹仅追加迭代与双流水，保留其它任务，不改映射，按当前main提交、再次同名pull后push。

## 2026-10-21｜work｜七项目同步与统筹文档分叉合并

七个业务仓当前同名分支pull成功、干净，七个现有索引最新；正矿用户处理本地删除后继续。统筹ff-only因5/3分叉停止，获用户明确授权后合并保留双方六处文档冲突和全部历史，并记录同步结果。仅本地提交、不push；详见2026-10-21-work-project-sync.md，未构建或业务测试。


## 2026-10-20｜相册APP沙盒清理交付留痕

更新iterations/current.md与跨项目流水，记录相册APP main/b311383推送结果、72项支付回归及iOS真机边界。先pull当前main成功，保留全部既有迭代和暂停事项；仅提交本轮三份记录，统筹其他任务暂不push提交保持原样，不夹带推送。


## 操作流水（最新在最前）

## 2026-10-22｜work｜正矿仓储详情卡片对接交付留痕

按用户选择等原合并任务完成后先pull当前main，未覆盖其冲突处理。维护正矿详情接口/设计记录、上下文及项目流水，追加统筹任务与看板；业务feature-v1.8.5/dd99028c已push且干净，65项针对验证、浏览器与构建通过，类型检查24项既有错误无新增，真实会话及明确缺项留待验收。统筹按main本轮单独提交，再显式同名pull后push，不覆盖其他迭代。


## 2026-10-21｜home｜维护记录分叉同步

按用户要求在main先pull再push，合并本地ddcff83与远端6500940、7b57152。仅iterations/current.md有一处顶部追加冲突，完整保留相册小程序及花盆APP双方记录；跨项目流水自动合并。校验两侧原有内容完整、无冲突标记及差异格式问题；合并提交后再次显式同名pull再push，不强推、不改业务仓库。

## 2026-10-21｜home｜相册小程序搜索真实ID交付留痕

登记用户从只读分析转为明确修改，并确认未核实显示--。业务main/70d4660已再次显式同名pull后push，项目文档与测试同步；9组定向通过，全量66通过/1项图传断言在原始HEAD复现，未真机或发布。统筹只追加当前迭代与两类流水，保留历史，不改映射；按main提交，再次同名pull/push。

## 2026-10-21｜home｜相册小程序设备ID只读核查留痕

两仓干净main先同名pull成功，记录相册小程序86a6611搜索/连接身份来源核查、6种隔离复现与66文件全量回归通过；现场根因未拿到原始报文，不作确定归因。用户明确本轮不改业务代码，源码和测试均无修改；只追加当前迭代和本流水，保留旧任务，不改映射。

## 2026-10-21｜home｜全部项目同步留痕

统筹main先pull快进至d0fe5f1，重读SSH及配置变更，home映射保持。七业务仓当前同名分支均pull成功，四仓快进、三仓最新，远端一致且干净；花盆APP由用户删除未跟踪文件后继续。六个已有CodeGraph同步成功，不初始化花盆后台索引。只新增logs/hub/2026-10-21-home-project-sync.md及追加迭代/两类流水，不改映射、不恢复旧任务；按main提交，再次同名pull/push。

## 2026-10-21｜work｜清空旧SSH映射并等待新服务器接入

main/5a38250干净先同名pull成功；删除SSH旧服务器全部6项映射并保留空paths，撤销旧目录权限、挂载和工具位置的当前结论，规则、模板、环境说明及相关方案同步标为等待接入。work/home各7项及公共注册表无改动；未连接服务器、修改密钥或业务源码。配置解析、空映射及指定项目拒绝dry-run、旧路径/链接与差异检查通过。记录见[本轮详情](2026-10-21-ssh-waiting-for-connection.md)；保留上一轮明确暂不push的分支提交，本轮亦仅本地提交。


## 2026-10-21｜home｜花盆显示交互修复留痕

登记花盆APP main/89b3c1d用户确认PDF删除及db84e71显示亮度回跳/开关闪动修复均已再次同名pull后push、远端一致且干净。显示18项通过、扩展两项既有失败均原版复现，静态分析及索引等检查通过，未真机。另一任务未提交改动未动，待其提交后统筹main先pull成功，仅追加当前迭代与两类流水，不改映射；提交后再次同名pull/push。


## 2026-10-21｜home｜qianrong角色及日志交付留痕

两仓干净main/master先显式同名pull成功，登记业务master/f21cff3已提交、再次同名pull后push。更新目标项目当前说明、任务/契约索引、上下文及history，登记12项契约/32项隔离浏览器、多尺寸与构建通过及后端联调边界；记录用户授权补菜单，不存凭据。统筹只追加当前迭代和两类流水，保留旧任务、不改映射，按main提交并再次同名pull/push。

## 2026-10-20｜home｜全部项目同步及花盆APP交付留痕

按用户指定home映射核实八仓，显式pull当前同名分支全部成功；六个已有CodeGraph索引同步，花盆后台无索引按规则跳过。登记花盆APP main/ced33a7已再次同名pull后push，满电OTA、纪念日单选/保存互斥及全日简短.md说明交付；核心54项通过，扩展5项失败均在原始HEAD复现，既有分析/自检问题与未真机边界由项目文档维护。只追加当前迭代、两类流水和logs/hub/2026-10-20-home-project-sync.md，保留旧任务，不改映射；统筹按main提交、再次同名pull/push。

## 2026-10-20｜work｜花盆APP OTA诊断和对外说明交付留痕

登记业务main/ad2b124已push且干净，以及一页PDF已视觉核对；记录115项相关回归、用户包专项1项、静态分析及真机待验边界。只追加本轮状态与流水，不改映射或既有任务。为保留qianrong任务不push的本地提交，本轮统筹记录仅本地提交。


## 2026-10-20｜work｜花盆APP OTA结果核验交付留痕

登记业务main/70f2039已push且干净，相关回归173通过、2项水位校准失败基线复现；无新增分析诊断、索引最新。统筹仅追加本轮交付与验证边界，不改映射；保留其它qianrong任务不push的本地提交，本轮记录亦仅本地提交，不夹带推送。

## 2026-10-20｜work｜花盆APP连续调光与实时DP交付留痕

登记业务main/a539381已推送并保持干净，180项相关回归和Android Kotlin编译通过；静态分析无新增、索引最新。追加本轮迭代与双流水，保留其它任务历史，不修改映射。统筹期间出现另一qianrong任务明确仅本地的ab09b2e，本轮仅本地提交记录，避免将其一并push。

## 2026-10-20｜work｜qianrong本地后端登录续接留痕

登记业务master/c3bba2d仅本地提交5文件，用户最终口径为先连接本地后端并适配认证响应、角色新规则暂停；两仓先同名pull成功，本轮继续不push。76项隔离、17浏览器、生产构建与索引/差异/隔离通过，真实代理匿名读取成功，无真实认证授权或部署。项目文档更新当前口径与本轮历史，统筹追加迭代及双流水，保留其它任务，不改映射，仅本地提交。


## 2026-10-20｜work｜相册APP iOS验单日志明文输出留痕

登记相册APP main/e1f347e已再次同名pull后push成功。按用户指令在APP内购页底部诊断日志中对`verify.request`输出`receiptData`完整明文、对`verify.response`输出`responseData`与`exceptionMsg`完整明文，用于向后端提供完整自测参数排查“非本平台的凭据”问题。57项全量测试通过，analyze 0告警，CodeGraph同步。统筹追加本轮迭代与跨项目/自身流水，提交后再次同名pull/push main。
## 2026-10-20｜work｜qianrong登录入口口径修正留痕

两仓先同名pull并保留原本地提交，登记业务master/16013c9已删除身份过渡页、登录1–3直达，4/5在顶部及个人中心双入口；用户本轮仍不push。59项隔离、12项本轮浏览器、构建与索引/差异/隔离通过，无真实授权或部署。修正项目Active/上下文和索引，新增本轮历史并给初版标注替代，仅追加统筹状态与流水，保留其它任务。仅本地提交，不改映射或推送。

## 2026-10-20｜work｜qianrong新版登录本地交付留痕

先pull当前main/master成功，登记业务master/1de3f62新版Web登录与身份流程18文件本地提交；用户明确不push，业务及维护资料均不推送、不部署。59项隔离/15浏览器/最终构建/索引与隔离检查通过，真实账号权限和SSO联调仍未验收。更新项目当前契约、索引/上下文/实施记录与本轮看板、两处流水，不复制业务细节到Context，不改映射或其它任务。统筹仅本地提交本轮文档。

## 2026-10-20｜work｜花盆差分OTA复核留痕

登记花盆APP main/05c8323仅文档核查已再次同名pull后push，App侧监控事实与设备差分未知状态分开说明。两仓先pull，文档链接/差异/隔离检查通过，未变SDK或源码、未真机；统筹只追加当前迭代与跨项目/自身流水，不改环境映射和其他任务，提交后再次pull/push main。


## 2026-10-20｜work｜相册iOS验单日志诊断留痕

Hub与相册APP干净main均先显式pull成功，登记购买成功回调/验单响应已到而交易明细不可用的诊断；字段缺失或解析问题未获原始脱敏响应，实际发币未知。项目只更新三份维护文档并提交8f609f7，再次同名pull后push；63项隔离/回归通过，不改支付条件或清理交易。统筹仅追加当前迭代及两处流水，保留历史，不含真实订单/收据/凭证；提交后再次显式pull/push main。

## 2026-10-20｜work｜全部项目拉取留痕

Hub干净main显式pull从e335492快进至d88172e，重读最新work映射及上下文；七个业务仓同名分支pull全部成功，三仓快进、四仓已最新，全部索引sync成功且工作区干净。仅追加本轮当前迭代与两处流水，保留其它任务历史，不改注册表、映射或业务代码；统筹记录提交后再次显式pull/push main，业务仓不push、不测试/构建或部署。

## 2026-10-19｜work｜花盆OTA与DP核查交付留痕

登记业务main/9770867 OTA修复及965f86f仅审计文档均已再次同名pull后push。原21处改动与暂存删除保留；精确候选127项/47原生断言/Android编译与未真机边界、追加DP1–6主流程及缺口、14探针/既有38过6失败由项目文档承担。统筹只更新当前迭代、跨项目与自身流水和本次交付记录，保留其他未完任务，未改映射/规则；提交后再次显式pull/push main。


## 2026-10-19｜work｜qianrong企业用户组修复交付留痕

用户核对后明确改代码，两仓重新先pull；登记业务master/4c5f6f2三文件已再次同名pull后push、远端一致且干净。项目维护当前契约、新旧回填/编辑保护及证件类型，原银行/附件等保护边界保留。49项、7浏览器场景、双尺寸及构建通过，未真实业务写入；统筹只同步维护资料、当前迭代与交付流水，不改映射/其它任务。提交后再次显式pull/push main。

## 2026-10-19｜work｜qianrong企业契约核对留痕

两仓干净先pull，登记qianrong新增/编辑文档与旧表单用户组请求不一致，业务master/b3c1c73保持不改；具体字段、错误解释和待修复范围留在项目维护资料。更新过时企业契约及索引、上下文和本轮看板，保留旧迭代历史，不改映射或其它任务状态；仅核对维护记录提交后再次pull/push main。

## 2026-10-19｜work｜相册依赖基线核验交付留痕

先pull两仓，登记相册APP main/94a9b0d已再次同名pull后push、远端一致且干净；用户本轮授权有意恢复已核验SDK锁基线并忽略报告，不再将其视为未经核实的本机副作用。记录127包约束、三ABI构建和95专项通过，同时保留全量5失败、静态1/10/57及未iOS/真机限制。更新原审查处置进展但不覆盖旧历史，不改映射/其它任务；统筹提交后再次pull/push。

## 2026-10-19｜work｜后台产物忽略续办

先pull干净main，登记相册后台27c1238保留本地ZIP并忽略、花盆后台7f53d3a经冲突停问及删除产物许可后快进并移除ZIP跟踪；两仓再次pull后push且真实远端一致。更新审查补充与看板，原初次扫描计数按历史保留；相册APP锁文件/报告仍待处置，不擅自提交。新增完整续办记录，只改统筹文档，不改映射/其它任务；提交后再次pull/push main。

## 2026-10-19｜work｜全项目同步与文档使用审查

按本轮授权保留正矿旧文档先pull main，审查后纳入提交并更新当前状态，旧未验收记录保留。登记4个干净项目同名pull/push及远端核验，另3个项目因已有产物/锁文件改动等待本轮决定。新增Claude Code文档审查报告，765文件扫描、98语境复核，区分正常业务词、账号限制、工具权限与资料保护；不修改业务、映射、模型设置或其它任务状态。详见同日完整记录；提交后再次显式pull/push main。

## 2026-10-16｜work｜qianrong列字段样式续改留痕

登记业务master/b3c1c73列表样式统一与公共窄屏对齐修正，构建及交互验证通过；具体实现和筛选待核查项留在项目文档。两仓先同名pull成功，仅本地提交本轮泰乾文档和统筹新增片段，原正矿改动保留，继续不push，不改映射或其它任务。

## 2026-10-16｜work｜qianrong列字段独立页本地留痕

两仓显式同名pull成功，按授权保留原正矿待验收文件。登记菜单独立页、七接口复用、授权路由注册与真实只读/隔离验证；项目详细约定留在对应维护文档。仅提交本轮泰乾文档及三份统筹新增片段，保留原未提交内容；用户本轮明确不push，不更改映射或其它任务状态。

## 2026-10-16｜work｜相册APP重验与新下单交付留痕

两仓按许可保留已有改动并先快进pull当前main。登记相册APP main/`2e3a72b`已再次同名pull后push，98项支付回归通过，静态检查仅1既有info及未iOS编译/真机边界。仅追加本轮迭代、项目和自身流水；按精确新增片段暂存，原正矿未提交文档及看板记录保持本地、不纳入本次提交。记录提交后再同名pull/push，不改稳定映射、Context或其它任务状态。

## 2026-10-16｜work｜正矿仓储统计本地验收留痕

两仓干净并先pull，按用户指定业务切feature-v1.8.5并同步，保留原领先提交09e4d1d2。登记七列表统计对接、59项验证、快速构建成功及24项旧类型错误不变，详细映射与缺项由项目挂载文档维护。更新本轮迭代、项目流水、自身日志，不动映射/稳定Context或其它任务状态。按用户要求，本轮业务和Hub都未暂存、提交或push，待用户本地验收。

## 2026-10-16｜work｜割草机离线交互弹窗交付留痕

登记花盆APP main/`b13ee84`交付，业务已再次同名pull后push并核验。记录用户最新离线弹窗口径及DP117文案结果，最终285项与双尺寸通过，保留旧失败和未真机边界。只追加本轮迭代、项目流水和自身日志，不改映射、稳定Context或其它任务状态；既有文档字节保留，提交后再pull main并push。

## 2026-10-16｜work｜相册小程序独立预览Demo交付留痕

两仓开始前干净并显式pull当前main成功。登记小程序 `75b10ab` 独立截图Demo与圆屏方向禁用交付，业务已再次pull后push并核验真实远端。全量65测试文件64通过、唯一既有失败不变；微信原生模板/样式编译及专项验证通过，未模拟器/真机视觉验收。仅追加本轮统筹三份记录，不动稳定映射、Context或其它任务状态；记录提交后再次显式pull main并push。

## 2026-10-16｜work｜花盆APP修边与纪念日交付留痕

登记花盆APP main/`4984a05`交付，业务已再次同名pull后push并核验真实远端一致。相关回归及两个视口通过，滚动断言与全量失败完成起始版本复现；全量等待与未真机边界由业务文档记录。仅追加本轮迭代、项目看板及自身流水，保留其它任务记录，不动映射、稳定Context或暂停状态；记录提交后再次显式pull main并push。

## 2026-10-16｜work｜正矿提单移交需求交付留痕

两仓干净并先pull当前main/master成功。按用户确认从正矿最新master创建 `master-bill-lading-transfer-refresh` 并首次推送 `2698487f`，随后显式同名pull/push，不合并master。业务10组验证及快速构建通过，类型基线28项不变；未真实业务写入或部署。更新正矿挂载文档/私人实施流水，并仅追加本轮统筹记录，保留其它任务、映射和稳定Context；记录提交后再次显式pull main并push。

## 2026-10-16｜work｜相册小程序圆形预览恢复留痕

用户先处理原分叉及未提交记录，两仓重新确认干净并显式 pull 当前main成功。登记相册小程序 `ba27ed0` 恢复圆形预览交付，业务已再次pull后push且真实远端一致；全量64测试文件63通过、唯一旧失败在修改前已存在，未真机。仅追加本轮迭代、项目看板及本流水，不改配置、稳定Context或原任务状态；记录提交后再次显式pull main并push。

## 2026-10-16｜home｜安卓用户包交付留痕

登记花盆 APP main/`673526c` 安卓用户包交付，业务已再次 pull 后 push 并核验真实远端。正式签名双ARM产物、257项核心双模式验证及旧失败/未真机边界由业务文档记录。仅追加本轮迭代、跨项目流水与本日志，保留所有已有迭代/暂停状态，不改映射或稳定Context；记录提交后再次显式 pull main 并 push。

## 2026-10-15｜home｜DP117状态文案交付留痕

两仓本轮开始前干净并显式 pull 当前 main 成功。登记花盆APP `1c0f44c` 的DP117文案与返回兼容交付，业务已再次 pull 并 push；233项相关回归通过，六个Dart无静态诊断，未真机、实际设备操作、打包或部署。仅追加迭代、跨项目看板及自身流水，不改映射、稳定 Context 或暂停任务；记录提交后再次显式 pull main 并 push。

## 2026-10-15｜home｜割草机消息标题分类交付留痕

两仓本轮开始前干净并显式 pull 当前 main 成功。登记花盆APP `4039cd0` 的割草机标题分类交付：业务已再次 pull 并 push，97项相关回归通过，无新增静态诊断；未真实云端、真机、打包或部署。仅追加迭代、跨项目看板及自身流水，不改映射、稳定 Context 或暂停任务；记录提交后再次显式 pull main 并 push。

## 2026-10-15｜home｜花盆 APP 涂鸦历史消息恢复留痕

两仓本轮开始前干净并显式 pull 当前 main 成功；业务按用户最新要求恢复涂鸦历史三类消息，`409b0e8` 已提交、再次 pull 并 push，真实远端一致。登记100项通过/1项旧失败、无新增静态诊断和模拟页面截图验证，真实10月15日云端数据未直接查询。仅追加迭代、跨项目看板及自身流水，不修改注册映射、稳定 Context 或既有暂停任务；本轮统筹记录提交后再次显式 pull main 并 push。

## 2026-10-15｜home｜花盆 APP 首页与消息交付留痕

登记花盆 APP main / `2a7096f` 的首页居中、无底部导航消息页及中文日期弹窗交付。两仓开始前干净并已显式同步当前 main；业务已提交、再次 pull 并 push，远端一致。189 项核心回归与四尺寸渲染通过，无新增静态诊断，两项旧失败已对照起始版本确认；未真机、真实云端、打包或部署。整周问题用户确认网络恢复后要求忽略，不再排查或修改协议。本轮仅追加迭代、跨项目看板和自身流水，保留所有既有需求及暂停状态；记录提交后再次显式 pull main 并 push。

## 2026-10-15｜home｜七项目代码同步留痕

按用户声明的home核实七仓路径、身份、工作区和当前分支，全部显式pull origin同名分支成功；泰乾快进4提交到a61445b，花盆APP快进7提交到a14ccaf，其余五仓已为最新。七仓实际远端HEAD一致且干净，六个现有CodeGraph索引最新，泰乾/正矿十项挂载dry-run通过。没有stash、切分支、改映射或手工修改业务源码；未构建、业务测试、真机或部署。仅追加统筹四份记录，保留所有此前迭代；记录提交后再次pull main并push。详细记录见2026-10-15-home-project-sync.md。



## 2026-10-15｜work｜割草机多项修复交付留痕

登记花盆APP main/a14ccaf的计划协议、消息交互与首页修复交付；按用户本轮例外，统筹保留未跟踪gemini目录原样直接快进pull成功，不暂存/提交其内容。本轮仅追加迭代、跨项目看板和自身流水，不改映射/稳定Context或其它暂停需求。业务已提交、再次pull并push；143核心回归与两尺寸渲染通过，可比全库失败与原始HEAD一致，未真机/打包/部署。统筹记录提交后再次显式pull main并push；业务细节仍在目标项目维护文档。

## 2026-10-15｜work｜qianrong对接任务清单与暂停现场

先pull统筹main/7686944，按授权精确保护/恢复3个原有XML并保留不提交；业务master同步至a61445b，原角色/用户组6文件恢复。用户要求任务清单后明确暂停，保存目标维护清单、更新已确认的权限迁移口径与最新268路径Swagger事实，追加迭代/两类流水；不继续业务实现，不提交用户原业务修改，不创建自动化。文档/差异核验后统筹单独提交main，再按同名分支pull/push，原XML继续原样保留。

## 2026-10-14｜work｜qianrong 合并处理留痕

统筹先pull当前main至852a1f9，读取home最新职责/静态模块文档后，记录公司已在进行的业务合并和用户按作者职责保留的原则。更新项目当前文档、历史、职责、日志及跨项目看板，追加迭代摘要；不改注册表、环境映射或稳定身份Context。业务master/9473440已经提交、再次pull并push，生产构建与37静态场景通过；文档链接和diff核验后统筹单独提交main，再pull/push。保留此前未完成事项，私有实施记录不进入业务仓库。

### 2026-10-14：home qianrong静态开发续接留痕
- **环境 / 分支**：home / main；业务master，复用taiqian-front和现有映射。
- **操作**：登记用户恢复前一天任务的交付；更新项目当前说明、接口切换状态、原型访问边界与历史验收，追加迭代和跨项目流水，保留未完成事项。未改注册表或环境映射。
- **验证**：业务3904c7a已提交、再次pull并push，最终构建及37静态场景等检查通过；未真实业务联调/部署，飞书原型未重新读取，权限/DTO缺口继续记录。统筹diff和相对文档链接核对后提交，再次pull main并push。

### 2026-10-13：home 七项目同步与本地改动提交留痕
- **环境 / 分支**：home / main。
- **操作**：核实七仓映射与身份，全部显式pull当前同名分支；按用户追加授权合并提交原本三个脏仓库的资料、锁文件和构建包。登记迭代、项目流水与泰乾私人记录，未改配置或项目身份。
- **验证**：泰乾79878c2、花盆APP aaf3f2b、花盆后台9de6aa9已push；七仓与真实远端同名分支一致且干净。10项输入状态/SHA256保持，三个专有stash清理；六索引最新，后台构建通过，ZIP/XLSX结构、diff/信息隔离通过。缺失参考文档与未移动端/真机/部署验证如实记录。记录提交后再次pull main并push，详见2026-10-13-home-project-sync.md。



### 2026-10-13：work 相册 APP 真机页面诊断留痕
- **环境 / 分支**：work / main。
- **操作**：登记相册 APP main / e96eb30 的普通包页内商品查询详情交付，追加本轮迭代与跨项目流水，未改身份或路径映射。
- **验证**：业务提交后显式 pull main 并 push，HEAD 与 origin/main 一致；76项相关回归通过，修改Dart无error/warning或新增info，1条既有PayPal context info如实保留。原有两文件按授权暂存恢复、哈希不变未提交；文档、差异、信息隔离与CodeGraph最新检查通过。未iOS打包、真机或真实支付；统筹记录提交后再次pull main并push。

### 2026-10-13：work 相册 APP 苹果商品诊断日志留痕
- **环境 / 分支**：work / main。
- **操作**：登记相册 APP main / 35ffb1e 商品预检日志交付；追加迭代和跨项目流水，未改注册表或路径映射。
- **验证**：业务提交后显式 pull main 并 push，HEAD 与 origin/main 一致；70项相关回归和修改Dart analyze通过，文档、差异、信息隔离与CodeGraph最新检查通过。原有锁文件/Android报告按授权暂存恢复、哈希不变未提交。未Swift/iOS编译、真机或真实支付，需重编debug包后核对实际原因；统筹记录提交后再次pull main并push。

### 2026-10-13：work 花盆 APP OTA 充电条件与故障提示留痕
- **环境 / 分支**：work / main。
- **操作**：登记花盆 APP main / b7dfb72 的 OTA 充电门禁、手动确认后回桩提示与 code26 协议附加建议交付；追加本轮迭代和跨项目流水，未改身份或路径映射。
- **验证**：业务提交后显式 pull main 并 push，HEAD 与 origin/main 一致；245 项相关回归通过，修改文件无新增静态诊断，1 项既有 unused_element 警告如实保留。输入两文档按授权暂存恢复、SHA256 一致且未提交；文档、差异、隔离与 CodeGraph 检查通过。未安装包构建、真机或真实 OTA；统筹记录提交后再次 pull main 并 push。

### 2026-10-13：work 花盆 APP 固件弹框切换修复留痕
- **环境 / 分支**：work / main。
- **操作**：登记花盆 APP main / b716cde 的弹框顺序修复交付，追加迭代及跨项目流水；未改注册表或路径映射。
- **验证**：业务提交后显式 pull 同名 main 并 push，工作区干净且 HEAD 与 origin/main 一致；95 项回归和修改文件 analyze 通过，文档、差异、信息隔离与 CodeGraph 状态检查通过。未安装包构建、真机或真实 OTA；统筹记录提交后再次 pull main 并 push。

### 2026-10-13：work 七项目代码同步留痕
- **环境 / 分支**：work / main。
- **操作**：核实七业务仓库身份与当前分支，逐仓显式 pull origin 同名分支；花盆APP、相册APP快进，其余已为最新。登记同步结果，未修改注册表、路径映射或业务源码。
- **验证**：七仓 HEAD 与 origin 同名分支一致，七个已有 CodeGraph 索引最新。授权暂存的四仓五文件均已恢复；四文件操作前后 SHA256 一致，泰乾锁文件修复 autocrlf 后与 stash 原始 LF blob 一致，Git 状态保持原样。此次临时 stash 清理、相册APP旧 stash 保留。未构建、业务测试或调用真实接口；记录提交后再次 pull main 并 push。详见 `2026-10-13-work-project-sync.md`。

### 2026-10-12：花盆 APP 反馈与机器日志初版交付留痕
- **环境 / 分支**：home / main。
- **操作**：七项目同步完成后续接花盆 APP 五项需求，登记业务 main / f36be8c 的交付、真机待逐项核对及原三份输入文档保留不提交；未改身份、路径或映射。
- **验证**：业务提交后再次显式 pull 同名 main 并 push，253项相关回归通过；现有两项analyze诊断和网络探测基线失败已单列。输入三文档再次暂存恢复后字节哈希一致，CodeGraph及文档/差异/隔离检查通过。未真实业务POST、真机、安装包构建或平台配置；统筹记录提交后再pull/push。

### 2026-10-12：home 七项目同步留痕
- **环境 / 分支**：home / main。
- **操作**：按当前本地同名分支同步七业务仓库，三仓快进、四仓已为最新；登记授权暂存恢复及已有锁文件保留，未修改映射或项目身份。
- **验证**：七仓 HEAD 与拉取后的 origin 同名分支一致，五暂存文件内容哈希和状态一致；十项已有挂载正常，六个已有索引同步成功，花盆后台缺索引未初始化。未构建或调用业务接口，随后继续本聊天追加的花盆 APP 需求。详细记录见 `2026-10-12-home-project-sync.md`。

### 2026-10-12：相册 APP 苹果收据文档复核与真机日志留痕
- **环境 / 分支**：work / main。
- **操作**：登记相册 APP main / 2f3a67c 的安全调试日志与当前文档复核结论；记录用户按最新参数准备真机测试，以及原 ios 定时复核已按用户指令删除。保留此前迭代，不调整映射或规则。
- **验证**：两仓修改前显式 pull 当前同名 main；业务提交后再次 pull 并已 push，61 项相关回归通过，修改 Dart 文件 analyze 无问题。原有两文件内容哈希一致未提交，差异/信息隔离和 CodeGraph 检查通过；未编译 iOS、未真实支付或部署。统筹记录 diff 检查后提交，再 pull 当前 main 后 push。

### 2026-10-12：相册 APP iOS 内购交付与发布后复核留痕
- **环境 / 分支**：work / main。
- **操作**：登记相册 APP main / 6a8e2b0、bfce1a1 的内购前端和后端三个新参数交付；记录新返回契约/沙盒待复核及本聊天只读后续检查，保留此前迭代，不修改项目映射或规则。
- **验证**：业务开始与推送前显式 pull 当前 main，已 push；61 项相关回归通过，新增参数静态分析无问题，完整分析保留 5 条既有 info。用户两处旧改动原样保留未提交，文档/差异/信息隔离和 CodeGraph 检查通过；未编译 iOS、未真实支付或部署。统筹记录 diff 检查后提交，再次 pull 当前 main 后 push。

### 2026-10-11：qianrong 负责模块与特殊列表交付留痕
- **环境 / 分支**：home / main。
- **操作**：记录 13 个负责模块的 PRD 阅读结论、登录权限沿用及菜单权限迁移等待后端的实际安排；更新泰乾超级文档入口、背景和特殊列表维护约定，登记业务 master / 97f1e31 的交付，保留此前迭代。
- **验证**：三仓库开始前均 pull 当前同名分支成功；业务提交后再次 pull 并已 push。构建、16 个隔离页面/组件及原 demo 八种尺寸回归、原函数/按钮绑定核对通过；无 POST/真实业务请求或部署。正矿保持 feature-v1.8.5 / f152a42，锁文件保留且未提交。统筹文档差异/链接检查后提交，再次 pull 当前 main 后 push。

### 2026-10-11：qianrong 测试接口代理交付留痕
- **环境 / 分支**：home / main。
- **操作**：登记泰乾超级 master / dbe5853 的本地测试接口代理配置与使用说明；保留此前迭代，项目当前代理口径及详细验证放入该项目维护文档，未调整映射或规则。
- **验证**：业务配置加载、路径改写及生产构建通过，提交后再次 pull 并已 push；用户确认保留 pnpm-lock.yaml，未提交或改动。按用户要求未启动开发服务/代理。统筹 diff 检查后提交，再次 pull 当前 main 后 push。

### 2026-10-11：泰乾超级身份、私人挂载与 qianrong 交付留痕
- **环境 / 分支**：home / main。
- **操作**：taiqian-front 改名泰乾超级，保留 ID 和 home 映射；登记子应用泰乾超级-qianrong，配置五项私人维护挂载与文档入口；记录业务 7e1a00a 的列表、搜索、固定底栏及公开示例交付，保留此前迭代。
- **验证**：五项挂载目标及本地忽略有效，注册表/Context/home 身份一致；业务构建、八种桌面尺寸及隔离交互验收通过，业务提交后再次 pull 并已 push；正矿仅参照且干净。Hub diff 检查后提交，提交后再次 pull 当前 main 并 push。

### 2026-10-11：home 接入泰乾前端与正矿
- **环境 / 分支**：home / main。
- **操作**：新增 taiqian-front 公共身份、Context、home 映射及 README 入口；复用 minerals-admin 增加 home 映射，更新实际挂载状态；登记正矿切换同步结果，保留此前迭代，其他环境未改。
- **验证**：配置及两仓库身份校验通过；正矿五项挂载目标/忽略有效，feature-v1.8.5 已拉取至 f152a42，CodeGraph 重建后最新；两业务仓库干净、无源码改动。Hub diff 检查后提交，提交后再次 pull 同名 main 并 push。

### 2026-10-10：花盆后台原始文件名上传交付留痕
- **环境 / 分支**：home / main。
- **操作**：登记花盆后台 e653396 的上传原名参数、名称只读回填、操作期间保护与业务文档更新，保留此前迭代，未修改映射或规则。
- **验证**：业务最终生产构建 13.91 秒、语法及隔离浏览器验收通过，业务再次 pull 后 push，工作区干净；未真实上传或部署。统筹补丁检查后提交，再次 pull 当前 main 后 push。

### 2026-10-10：花盆APP DP115异常弹窗交付留痕
- **环境 / 分支**：home / main。
- **操作**：登记花盆APP d15eef0 的DP115回执关联、低优先级异常框、协议纳入、迟到回执与小屏适配；用户确认保留新增协议先pull并一并提交。未改映射或规则，保留此前迭代。
- **验证**：业务111项割草机回归及核心analyze通过，CodeGraph最新，diff与信息隔离检查通过；业务提交后再次pull并已push，未真机或打包。统筹记录提交后再次pull同名main再push。

### 2026-10-10：花盆后台文件管理交付留痕
- **环境 / 分支**：work / main。
- **操作**：登记业务 5f0684a 的文件管理、实际菜单同步、验证与未部署边界；记录用户授权保护 dist.zip，保留此前迭代，未改映射或规则。
- **验证**：业务最终生产构建、隔离交互、真实只读列表和菜单复查通过；统筹记录 diff 检查，提交后再次 pull 同名 main 并 push。

### 2026-10-09：花盆割草机首页两项 UI 修复留痕
- **环境 / 分支**：work / main。
- **操作**：登记花盆APP 8ce4749 的按钮 loading 与离线 Wi-Fi 展示修复、实际验证和未完成事项；保留此前迭代记录，未调整项目映射或规则。
- **验证**：记录 diff 检查；花盆修复提交后 pull --ff-only 再 push，Hub 本轮同步后提交记录并再次 pull、push。

### 2026-10-09：正矿分支切换同步后续留痕
- **环境 / 分支**：work / main。
- **操作**：登记用户授权的正矿 feature-v1.8.5 切换和同步结果，保留原分支；登记本机索引缺失重建及相册APP尚待决定的分叉。未改注册表、环境映射或规则。
- **验证**：正矿工作区干净、当前提交 b0f8e3c0、CodeGraph status 最新；记录文件 diff 检查，Hub 提交后 pull --ff-only 再 push。

### 2026-10-09：work 批量同步与花盆删除确认交付留痕
- **环境 / 分支**：work / main。
- **操作**：按当前环境映射核对六个业务仓库，登记本轮同步结果、用户授权的 dist.zip 暂存恢复、两项同步阻塞及花盆 `18dbe2a` 修复交付；保留此前迭代原文。未修改注册表、映射或工作规则。
- **验证**：花盆 9 条专项回归通过，扩大回归与静态分析限制如实记录；记录文件 diff 检查，Hub 提交后 pull --ff-only 再 push。


### 2026-09-09：ssh 安装 CodeGraph CLI，索引库改为本机生成不再进 Git
- **环境**：ssh（SSH 开发机）
- **分支**：main
- **操作类型**：工具链 + 版本控制策略调整
- **背景**：ssh 补建挂载后 `.codegraph/` 软链接已存在，但本机没有 `codegraph` 命令，后续 session 会按规则去调 `codegraph explore` 然后失败。排查发现这台机器 2026-07-29 装过 1.5.0（`~/.codegraph/telemetry.json`、`daemons/*.json` 记录 root 为已废弃的 `/home/pg/dh/photo-album`），随 node 版本更替丢失（现只剩 v24.16.0，全局包只有 corepack + npm）。
- **实施**：
  - 安装 `npm i -g @colbymchenry/codegraph`（1.6.0，self-contained，bin 为 `codegraph`）。
  - `git rm --cached private/minerals-admin/.codegraph/codegraph.db`，并在 `private/minerals-admin/.codegraph/.gitignore` 增加 `codegraph.db`：索引库改为每台机器本地生成，Hub 在该目录下只跟踪人工维护的 `task-cache/`。理由是两台机器都 sync 会在 33MB 二进制上产生不可合并冲突，且每次提交都往 Hub 里再压一份（`.git` 目前 11MB）；其余 5 个项目的 `.gitignore` 本来就整体忽略 `.codegraph/`，本次是拉齐口径。
  - `codegraph sync` 在本机重建索引：608 个文件重解析，16.2s，10,121 节点 / 32,214 边，DB 32.5MB。
  - 口径同步进 `README.md`、`docs/configuration.md`（补 CLI 安装命令与索引库策略）、正矿 `instructions/AGENTS.md`（第 1、3 节：索引库不提交、CLI 每机各装一次、没装就退回源码检索）。
- **验证**：`codegraph --version` = 1.6.0；`codegraph status` 读到 629 文件；`codegraph explore` 实测可用（正确列出 `stockInfoList` 的 14 个调用方）；sync 后 Hub `git status` 不再出现 DB 改动。
- **顺带核实**：正矿团队仓库自己的 `.gitignore`（`db6b7cc`，2026-07-30）第 26、29~31 行已忽略 `.codegraph/`、`/AGENTS.md`、`/AI_CONTEXT.md`、`/docs/`，脚本写入 `.git/info/exclude` 的条目属双保险，真正只靠 exclude 的是 `logs/`。

---

### 2026-09-09：ssh 环境补建正矿私有挂载，补写各环境挂载状态与冲突处理
- **环境**：ssh（SSH 开发机）
- **分支**：main
- **操作类型**：环境挂载 + 文档维护
- **背景**：本轮正矿任务发现 ssh 机器上 `minerals-frontend` 根本没有 private_mounts 软链接（`docs/` 还是本机遗留实体目录，`.git/info/exclude` 无忽略行），任务只能直接读写 Hub 原文件。用户确认：私有文档与 CodeGraph 只有正矿有这个需求，三端软链接都指向 Hub 里的同一份，统一在 Hub 维护，缺的补上。
- **实施**：
  - 用 `scripts/setup-links.mjs --env ssh --project minerals-admin` 建立 5 个软链接并写入 `.git/info/exclude`；冲突的 `docs/build-opt/`（2026-08-25 打包优化原始产物，24 文件 / 601894 字节）先 `cp -a` 并入 `private/minerals-admin/docs/build-opt/`、`diff -r` 校验一致后再删除仓库内原件。
  - `docs/configuration.md` 私有挂载章节新增「各环境挂载状态与冲突处理」：三端挂载状态表（work 2026-09-08 已挂载 / ssh 2026-09-09 已挂载 / home 未映射）、`Real source exists` 的正确处理顺序（`--migrate` 只适用于私有目标不存在的首次迁移）、以及挂载后 CodeGraph 索引仍是上次 sync 机器快照的提醒。
  - 修正正矿 `instructions/AGENTS.md` 里指向不存在的 `docs/private-mounts.md` 的引用，改为 `docs/configuration.md` 的私有挂载章节。
  - 按用户澄清补写「归属口径」：所有项目都是文档 + CodeGraph 长期维护，但 5 个个人自有仓库的 `AGENTS.md`/`AI_CONTEXT.md`/`docs/` 就提交在各自仓库、`.codegraph/` 各自 `.gitignore` 忽略并本机生成，一律不进 Hub；只有正矿因为是企业团队仓库不能放私人内容才做私有化，三端各自配路径、共用同一份挂载定义指向 Hub 同一份资料。写入 `README.md` 私有目录章节与 `docs/configuration.md`。核实依据：5 个仓库均实有 `AGENTS.md`/`AI_CONTEXT.md`/`docs/`（`git ls-files` 计数 22~132 个文件）且 `.gitignore` 均含 `.codegraph/`。
- **验证范围**：`--dry-run` 先行；挂载后 5 个链接 `readlink -f` 指向正确并可读，`git check-ignore -v` 全部命中，`minerals-frontend` 的 `git status` 干净。
- **交付状态**：与本轮正矿代码提交分开，Hub 单独提交推送；`private/minerals-admin/logs/2026-09-09-ssh私有挂载补建.md` 留详细记录。

---

### 2026-09-09：工作约定改为「完成并验证后默认 pull + push」
- **环境**：ssh（SSH 开发机）
- **分支**：main
- **操作类型**：工作规则维护
- **背景**：用户指出「每次完成任务，没有特殊要求的情况下，给对应的项目、包括 Hub 自身，先 pull 再 push」这条约定文档里没有，而且本轮 flowerpot-admin 的改动确实既没先 pull、也没提交推送。核对确认原文档写的是相反口径（`AGENTS.md` 原第 17 行「commit 和 push 均由用户决定」）。
- **实施**：`AGENTS.md` 用新章节「任务完成后的默认动作：再 pull 一次，然后 push」替换原约定，保留四条边界——验证未过或半成品不提交、push 前 pull 出现分叉冲突即停不自动 merge/rebase/强推、无 upstream 时先问、PR / 合并 / 发布 / 部署仍需单独指令，并要求逐仓库报告提交号；`README.md` 首段口径、文件用途表与「提交迭代需求」说明同步；6 份项目 Context 与 `context/_template.md` 的「commit 和 push 均等待用户明确指令」全部改写，minerals-admin 保留功能分支无 upstream 时用显式 `<remote> <branch>` 的例外。
- **验证范围**：`grep` 复查仓内不再残留旧口径；Hub 与 flowerpot-admin 均在 push 前 `git pull --ff-only` 确认最新。
- **交付状态**：本条规则变更与 flowerpot-admin `61f8e76` 同批推送，详见 `iterations/current.md` 本轮记录。

---

### 2026-09-08：家里环境项目映射与当前分支同步
- **环境**：home（家里电脑）
- **分支**：main
- **操作类型**：环境接入与仓库同步
- **实施**：新增 `environments/home/projects.local.yaml`，按项目文档与仓库身份复用花盆、相册系列 5 个既有项目 ID；正矿本机不存在，不添加映射。Hub 自身先完成 `git pull --ff-only`，当前为 `2d9633d`。
- **同步结果**：花盆 APP、相册 APP、相册后台、相册小程序均在当前 `main` 分支拉取成功，并完成已有 CodeGraph 索引同步；花盆后台因 `dist.zip` 未提交修改，等待用户决定处理方式。
- **验证范围**：核对目录、Git 根目录、项目身份、当前分支和 `origin/main` upstream；本轮仅接入与同步，不执行业务构建或测试。
- **交付状态**：映射与记录保留在工作区，未提交、未推送；详见 `iterations/current.md` 本轮记录。此前迭代原文保留。

---

### 2026-09-08：多维度日志留痕体系与跨项目方案库建设
- **环境**：work（公司电脑）
- **分支**：main
- **操作类型**：架构与日志体系增强
- **需求与实施**：
  - 建立统筹层全局日志目录 logs/：
    - logs/hub/：Project Hub 自身操作的每一次留痕（遵循子项目留痕规则）；
    - logs/projects/：记录通过 Hub 统筹修改各业务项目的全局变更看板；
    - logs/solutions/：从各业务子项目中提炼、学习并沉淀的跨项目通用方案库。
  - 规范私有大文件夹 private/：所有具有私人需求的项目统一收拢在 private/<project_id>/ 下，通过项目 ID 物理隔离，支持未来无限扩展。
  - 正矿项目专用私人日志沉淀于 private/minerals-admin/logs/，并作为 private_mounts 挂载到正矿本地。
- **验证**：软链接挂载测试通过、业务仓库 Git 干净，单元测试 6/6 全过。
- **详见记录**：[2026-09-08-多维度日志留痕体系与跨项目方案库建设.md](2026-09-08-多维度日志留痕体系与跨项目方案库建设.md)

---

### 2026-09-08：私有目录 Symlink 管理方案与自动化脚本落地
- **环境**：work（公司电脑）
- **分支**：main
- **操作类型**：核心能力建设
- **需求与实施**：
  - 根据《Project Hub 私有目录 Symlink 方案.md》，实现 scripts/setup-links.mjs 和 scripts/setup-links.sh，支持单项目/批量恢复、安全迁移（--migrate）与解绑（--detach）。
  - 在 projects.yaml 增加 private_mounts 规范；调整根级 .gitignore 放行 private/ 内的项目级 .codegraph。
  - 编写并运行原生测试套件 scripts/setup-links.test.mjs，包含 6 组自动化测试。
  - 将正矿（minerals-admin）已有私有文档与 CodeGraph 安全迁移至 private/minerals-admin/，业务项目原物理实体彻底删除并替换为 NTFS 链接。
- **验证**：
ode --test 6 项全过，git diff --check 通过，正矿工作区干净。
- **详见记录**：[2026-09-08-私有目录Symlink管理方案落地.md](2026-09-08-私有目录Symlink管理方案落地.md)

---

### 2026-09-17：SSH 开发机磁盘清理（仅 /pgdata/pg/dh）
- **环境**：ssh（SSH 开发机）
- **分支**：main
- **操作类型**：执行环境维护（未改 Hub 代码与规则）
- **背景**：`/pgdata`（20GB，独立盘）只剩 426MB，正矿本轮字体子集化差点没地方落盘。
- **实施**（动手前逐仓确认工作区干净、无 stash）：
  - 删 `dist/`：minerals-frontend 35M、flowerpot-web 4.5M、web-ui-v2 4.7M。
  - 删全部 `node_modules`：minerals-frontend 555M、flowerpot-web 295M、web-ui-v2 295M，外加 `node_modules/.vite`。
  - 7 个仓 `git gc`（普通模式，不 aggressive、不 prune=now）：回收 105M，flowerpot `.git` 141M→106M、photo-album 82M→50M。
- **结果**：`/pgdata` 可用 426MB → **1.8GB**（98% → 91%）；`/pgdata/pg/dh` 合计 1.8G → **491M**。
- ⚠️ **本机不再能跑 vite / vue-tsc / Playwright 验证**，改动效果只能靠用户本地拉代码看。
  需要时先 `npm ci` 装回（正矿约 600MB）。用户口径：他在本地拉代码测试就行。
- ⚠️ **`/pgdata` 占用的真正大头不在 dh**：`/pgdata/pg/work/zettlab-product-dev` 占 15GB
  （其中 `.wt-batch0805` 1.9G、`.wt-pg907` 1.7G、`.wt-pg0915` 1.2G 三个 worktree 合计 4.8GB）。
  **用户明确「只有 /dh 下面的问题就 其它的 不要动」，未做任何处理。**
- ⚠️ 另一条易踩的：`/home/pg` 在 `/`（100GB，剩 27GB）上，不在 `/pgdata` 上——
  `~/.cache`（9.9G，其中 go-build 8G）、`~/.npm`（4G）再大也不占 `/pgdata`，清了对这块没用。

---

### 2026-09-17：给 Hub 会话配上 figma MCP（local scope，不影响其它目录）
- **环境**：ssh（SSH 开发机）
- **操作类型**：执行环境配置（未改 Hub 代码与规则）
- **起因**：本轮做正矿 Figma 还原时，`figma` MCP 在 Hub 会话里拿不到，只能改走 Figma REST API。
- **两件事查清楚了**：
  1. **scope 决定可见范围**：`claude mcp add -s <local|user|project>`。
     `user` 写进 `~/.claude.json` 顶层，**所有目录可见**（现有 `mcp-clickhouse` 就是这种，所以到处都有）；
     `local` 写进 `~/.claude.json` 的 `projects.<目录>.mcpServers`，只在该目录可见；
     `project` 是仓库里的 `.mcp.json`，随 Git 走、首次需批准。
     MCP 按**会话启动时的 cwd** 解析，与「我正在改哪个仓」无关——所以正矿仓里的 `.mcp.json`
     在 Hub 会话里永远不会加载。
  2. **用户那份正矿 `.mcp.json` 本身是坏的**，两处都不对，等于从来没连上过：
     - 缺 `--stdio`：不带这个参数进程按 HTTP 模式跑，stdio 连接立刻关闭（`CONNECTION_CLOSED`）；
     - 环境变量名写成 `FIGMA_ACCESS_TOKEN`，实际要 **`FIGMA_API_KEY`**
       （实测报 "Either FIGMA_API_KEY or FIGMA_OAUTH_TOKEN is required"）。
- **实施**：`claude mcp add -s local figma -e FIGMA_API_KEY=… -e FRAMELINK_TELEMETRY=off
  -e DO_NOT_TRACK=1 -e IMAGE_DIR=…/.codex-tmp/figma-images -- npx -y figma-developer-mcp --stdio`。
  按用户「不上传任何内容到外部服务」的口径关掉该包默认开启的 usage telemetry；
  `npx -y` 首次下载会超过 30s 健康检查超时，先 `npx -y figma-developer-mcp --help` 预热。
- **验证**：Hub 目录 `claude mcp list` → figma ✔ Connected；
  逐个抽查 flowerpot / web-ui-v2 / photo-album / `~` → **0 个 figma 条目**，未受影响；
  zettlab 仍是它自己那份官方 HTTP 版，未动。
- ⚠️ **新增 MCP 对正在运行的会话无效**：工具集在会话启动时固定，实测加完后本会话仍搜不到 figma 工具，
  必须重启 `claude` 才能用。
- **遗留**：正矿仓那份坏掉的 `.mcp.json`（已 gitignore，含同一个 token）未动，待用户决定是修还是删。

---

### 2026-09-17：删掉正矿那份 figma MCP 配置；把「只动 /pgdata/pg/dh」写成硬规矩
- **环境**：ssh（SSH 开发机）
- **操作类型**：规则升级 + 执行环境配置
- **实施**：
  1. 删除 `minerals-frontend/.mcp.json`（本就未跟踪且已 gitignore，删除不影响仓库；
     内容备份在 `.codex-tmp/minerals-mcp.json.bak`）。该文件的配置是坏的（缺 `--stdio`、
     环境变量名错写成 `FIGMA_ACCESS_TOKEN`），从来没连上过，且里面存了一份 token。
     删后正矿目录 `claude mcp list` 已无 figma 条目，仓库工作区干净。figma 只保留 Hub 的 local scope 那一份。
  2. `AGENTS.md` 新增「可写边界：SSH 环境下只许动 `/pgdata/pg/dh`」一节，置于「信息隔离」之前。
     两条规矩区分清楚：信息隔离管**不把 Hub 痕迹写进别人能看到的仓库**，
     可写边界管**不去碰别人的文件**。
- **边界的准确口径（同日用户补充）**：**读可以，写绝对不行**——允许只读借用别人目录里的插件 / 工具包 / 依赖
  （此前跑 Playwright 截图引 `/pgdata/pg/work/.../node_modules/playwright-core` 属于合规借用，只 import 未改动），
  但绝对不可在 `dh` 之外新增、修改、删除任何文件，产物一律写回 `dh` 下。

- **figma MCP 端到端验证通过**（同日）：直接对 stdio 发 `initialize` / `tools/list` / `tools/call`，
  拿到工具 `get_figma_data`、`download_figma_images`，并成功取回节点 `2-16209` 的结构数据。
  该 token 属于 Figma 账号 `john125`——**用户确认是本人的另一个号**，不是外借凭据，无需另行处置。
  它对正矿设计文件是 `role: viewer` / `linkAccess: view`，即靠「链接可查看」拿到的权限，
  不是被邀请进文件。所以**光有正确链接不够，文件还必须对该账号开放**；稿子权限收紧时会 403。

- **重启会话后在会话内实测可用**（同日，补上上一条的 ⚠️ 遗留）：重启 `claude` 后 `figma` 的两个工具
  确实进了本会话工具集（`ToolSearch select:` 能取到 schema），不再需要绕 REST API。
  两个工具都走通了：`get_figma_data`（`yIJCGLnUaNKIoQyWIHcnaz` 节点 `2-16209`，`depth=1` 拿到
  文件名「正矿后台设计重构」与三层 GROUP 结构）、`download_figma_images`（节点 `2-16382` 导出
  242×504 PNG）。图片落在 `IMAGE_DIR` = `.codex-tmp/figma-images/`，`git check-ignore` 确认被忽略，
  smoke test 产物已删除、工作区干净。**结论：「加完 MCP 必须重启会话」这条已双向验证**——
  重启前搜不到、重启后可用。

## 2026-10-09｜work｜正矿仓储文档与迭代留痕

新增仓储 Figma 资源映射/接口边界/验证文档，更新文档入口、业务地图、上下文与项目流水，追加迭代而不覆盖历史。文档 diff 与信息隔离待提交前复核。

## 2026-10-09｜work｜提单校验文档与仓储交付记录

仓储文档 40f94c5 已提交并 pull 最新；追加提单校验业务口径与回归矩阵，记录仓储业务提交 0eaf6014，继续保留先前迭代原文。

- 用户明确默认同步规则：显式 pull/push origin 的本地当前同名分支，不设置 upstream，合并须明确要求。更新 AGENTS.md 与 context/minerals-admin.md，修正旧文中默认分支/不自动提交的冲突表述；业务已推送 0eaf6014 / f152a424。文档 diff 检查通过。

## 2026-10-10｜work｜花盆 APP 交付留痕

追加当前迭代与跨项目流水，记录业务 main 提交 f5905d7、76 项回归与 Android 编译结果，以及未真机复现闪退的证据边界。此前未完成事项保留，具体实现与维护记录留在目标项目文档。统筹文档 diff 检查通过。

## 2026-10-10｜work｜相册 APP 入口恢复交付留痕

追加当前迭代和跨项目流水，记录相册 APP main 交付 68e4dee、41 项现有回归通过、仅开启入口供截图的用户范围，以及原有两处本地改动的暂存恢复。此前迭代保留，具体实施文档留在业务仓库。统筹文档 diff 检查通过。

## 2026-10-10｜work｜花盆 APP 提示一致性检查留痕

追加本轮迭代与跨项目流水，记录花盆 APP main 030ed0e、65 项回归和静态分析结果，以及割草机 Wi-Fi 离线可进入连接蓝牙的有意差异。先前迭代保留，完整检查记录在目标项目维护，统筹差异检查通过。

## 2026-10-10｜work｜花盆 APP 启动安全流程交付留痕

追加迭代与跨项目流水，记录花盆APP main交付eb7b10f、每次安全确认与DP119整小时、18点截止，以及88项回归和静态分析结果。保留此前迭代；具体实现及契约在目标项目维护。本轮用户关闭Excel临时锁文件后按同名main再次pull并push，未修改该文件。统筹差异检查通过。


## 2026-10-12｜home｜qianrong 全局规范交付留痕

更新泰乾超级文档索引、当前规范入口与负责模块边界，追加设计来源/逐模块对照、验收记录、私人流水及当前迭代/跨项目看板。记录业务 master / 7d3dd63 已推送，正矿 feature-v1.8.5 / f152a424 只作参照，用户根锁文件保留不提交；此前迭代保留，映射与其他项目未改。统筹文档差异检查通过，按默认流程提交、再 pull main 后 push。


## 2026-10-12｜work｜全部项目同步与泰乾超级公司关联

统筹先 pull 至 ae81f90，七个业务仓库显式 pull 当前同名分支成功。四个用户文件按授权精确暂存、恢复且哈希一致。复用 home 注册，补泰乾超级 work 映射、五项挂载和本机索引；正矿挂载正常，七索引最新。更新关联文档及旧 Context 同步口径，保留此前迭代与 home 映射。详细验收及各仓库提交见 2026-10-12-work-project-sync.md。统筹修改按默认流程提交、再次 pull 后 push。

## 2026-10-12｜work｜花盆 APP OTA 核查留痕

追加本轮迭代与跨项目摘要，记录业务 main / 7ce31b3 文档交付、42 项回归通过和 2 项基线失败、未真机及未确认耗时根因的边界。具体 SDK/设备固件职责与实测步骤由业务项目 OTA 文档维护，不复制到 Context；此前事项及其他项目工作区保留。统筹差异检查后按默认流程提交、再次 pull main 后 push。

## 2026-10-12｜work｜花盆 APP 三项 OTA 优化留痕

统筹与花盆 APP 开始前均 pull 当前同名 main 成功，目标先读自身规则/当前文档并用 CodeGraph 定位。登记业务 61a71b7 三项 OTA 修复及验证边界；只追加本轮摘要与跨项目流水，保留此前未完成内容，未改注册表或路径映射。业务 111 项 Flutter 回归、23 项 SDK 断言和 Kotlin 编译通过，真实耗时未验证；业务再次 pull 后已 push。统筹记录 diff 检查后提交，再次 pull origin main 并 push。


## 2026-10-12｜work｜花盆 Wi-Fi 与后台表情文案交付留痕

统筹及两业务仓库均先同步当前同名 main，业务按自身文档与 CodeGraph 规则实施。记录 APP 2f863f3、后台 db02ba1 的已推送交付和验证结果，保留此前迭代；Android 通道核查与 iOS 原有缺口、后台未写真实数据/菜单/部署、dist.zip 按授权暂存后恢复均如实登记。统筹仅更新迭代及两类流水，未改映射或身份 Context，差异检查后提交、再次 pull main 并 push。


## 2026-10-13｜work｜qianrong 接口对照暂停现场留痕

用户要求暂停并保存当前上下文，停止代码开发；登记负责13模块与新版Swagger的只读对照、尚未实施的地址/方法修正及契约缺口，更新项目维护入口、背景、日志和统筹看板，保留此前迭代。Hub与业务均已先pull同名分支，业务仍master/7d3dd63、源代码无变化；授权锁文件已校验原字节恢复且未提交。文档链接和差异检查后提交main，再显式pull/push；不创建空业务提交，不在暂停期间自动恢复。


## 2026-10-13｜work｜花盆仅406清登录态交付留痕

登记业务main/b37814f的公共会话策略、61项回归和实际静态核验边界，保留已暂停的纪念日与qianrong工作及此前迭代。两仓库均先pull当前同名main；业务提交后再次pull/push，授权两份本地文档原字节恢复、未提交。统筹仅追加迭代及两类流水，差异检查后提交，再pull/main并push；未改映射或Context。


## 2026-10-14｜work｜花盆 APP 弹框滚动交付留痕

追加迭代及跨项目流水，登记花盆APP main/674e0dd 弹框修复、14专项通过、静态检查及已有全量失败边界；保留此前记录及原始文档备份选择。两仓库先pull，业务提交后再pull/push成功；统筹仅更新本轮摘要，按main提交、再pull/push。用户随后新增在线状态检查，完成当前交付后重新执行先pull流程；未改映射、未恢复此前暂停事项。


## 2026-10-14｜work｜花盆 APP 在线状态交付留痕

两仓库先pull当前同名main，登记业务4e31fc5唯一SDK在线来源、120回归/9原生代理检查/Android编译及iOS待验证边界；只追加迭代与两类流水，保留旧记录。业务再次pull/push成功；统筹提交后再pull/push。用户追加真实编辑周X滚动条外观核验，完成在线交付后继续，不恢复其它暂停任务。

## 2026-10-14｜work｜可见滚动条交付留痕

登记业务main/ac528b5滚动条外观及108回归、真实编辑器4场景和测试渲染边界，保留旧记录。统筹仅追加迭代与两类流水，提交后显式pull/push。后续离线与继续按钮需求重新同步实施。

## 2026-10-14｜work｜离线与继续交付留痕

登记业务80d9726的三项修复及119核心回归、203通过/1基线失败边界；更新迭代和跨项目流水，保留旧记录。本轮统筹先pull，提交后再pull/push，随后复制整周修边任务再同步。

## 2026-10-14｜work｜复制整周修边交付留痕

两仓库新一轮先pull当前main，登记业务f594e0a修复与147回归、协议固定帧复现和真机边界；保留此前迭代及暂停项。统筹只追加迭代与两类流水，提交后显式pull/main并push，不改映射或其它项目。

## 2026-10-14｜work｜计划DP来源核查留痕

登记业务main/df47b16及185项回归、静态检查和缺少真机原始DP的边界。两仓库先pull，业务提交后再pull/push；统筹只追加迭代和跨项目记录，保留旧交付/暂停项，提交后显式pull/push main。

## 2026-10-31｜home｜全项目同步与花盆后台文件类型交付留痕

Hub main 已先同名pull至1c91cf4，七项目路径和分支核实，五业务项目同步成功，泰乾/正矿的Codeup来源经用户确认本轮跳过。登记花盆后台main/bb847ab的GitHub交付、隔离浏览器和真实只读验证，以及仅新增详情权限157的授权操作；仅追加iterations和两类流水，保留全部既有内容，不改映射、规则或项目实现说明。默认main提交后再次显式同名pull并push。

## 2026-10-31｜ssh｜花盆APP自定义图片与DP169门禁留痕

用户未声明环境，仅 ssh 映射可解析，按 ssh 执行。Hub main 先同名 pull 至 8396b52，登记 flowerpot main/08a3908 交付；仅追加 iterations 与两类流水，不改映射或规则。提交后再次显式同名 pull 并 push main。

## 2026-11-11｜ssh｜相册两端改为单分支 main

Hub main 同名 pull 已最新。相册小程序、相册APP 的 main-wifi 快进合并到 main 并删除后，context/album-miniapp.md、context/album-app.md 的双长期分支约定改为单分支 main；追加 iterations 与两类流水。提交后再次显式同名 pull 并 push main。

## 2026-12-17｜ssh｜供金开发分支登记为 dev

用户明确供金在 dev 开发提交（GitHub 已有 dev），SSH 环境说明的映射表把供金默认分支备注从「远端只有此分支」改为「远端默认 master；开发分支为 dev」，映射文件 `default_branch` 仍记远端默认 master 不变。同步追加 iterations、跨项目与供金私人流水。提交后再次显式同名 pull 并 push main。
