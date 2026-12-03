# Project Hub 工作约定

## 本机 Git 配置与项目同步

- 所有项目的 Git 远端配置由用户在本机维护。执行拉取和推送时只读核对必要信息，不代设、增删或修改远端及跟踪关系。项目文档、提交信息和交付汇报不记录本机远端配置细节；同步受阻时说明结果并交由用户处理。
- **泰乾超级-qianrong H5（`taiqian-h5`）只通过 GitHub 拉取和推送，所有环境适用。** 使用用户在本机配置且核实指向 `duuu233/tq-plus-h5` 的 GitHub 远端，同步当前同名分支。本项目专用规则优先于下文的通用远端选择规则。

## 最高优先级工作流程：先 pull，再修改

除非用户本次明确说明例外，每次开始新需求、问题修复或新一轮迭代，都必须对本次涉及的每个 Git 仓库先同步**当前所在的本地分支**，成功后才能改代码或其他受版本控制的文件。Project Hub 自身也适用。一次迭代内不必每改一个文件就重复 pull；用户提出新一轮工作时重新执行。

**工作分支就是仓库当前检出的分支。** 没有特殊说明时不切分支，修改和提交都发生在这个分支上；例如某仓库停在 `feature-v1.8.3`，本轮的同步、修改和提交就都在 `feature-v1.8.3`。要换分支必须由用户本次明确指定。

1. 解析项目和当前环境路径，读取 Hub 上下文与目标仓库的 `AGENTS.md`。这些只读操作可以在 pull 前进行。
2. 检查仓库根目录、`git status --short --branch`、当前分支、remote 和 upstream。存在未提交修改时不得自动 stash、覆盖、清理或带着改动切分支；先说明情况，请用户决定处理方式。
3. 确定工作分支：默认就是第 2 步读到的当前分支，不做切换。配置中的 `default_branch` 只记录该仓库的远端默认分支，供判断和汇报使用，不是自动切换目标。用户本次指定了分支时才 checkout，且该分支需已存在或经用户确认新建。
4. 工作区干净后，默认显式执行 `git pull --ff-only origin <当前本地分支名>`，同步远端同名分支（2026-10-09 用户明确）。没有 upstream 也按此规则执行，不因此重复询问，不自动设置或更改 upstream。已有 upstream 若指向不同名称，也不能据此改为同步其他分支。执行前核实 origin 和远端同名分支存在；origin 不存在或远端没有同名分支时停止并说明，由用户决定来源，不猜其他分支。
5. 同步完成后，重新读取有变化的上下文，在工作分支上实现。不要擅自把默认分支合并或 rebase 到工作分支，也不要为了“保持最新”自动切到默认分支再切回。
6. pull 失败、分支分叉、冲突、鉴权失败或远端不可达时停止该项目的修改，说明原因；不得以“稍后再同步”跳过。多项目任务需先完成所有相关项目的同步，再开展相互依赖的修改。
7. 经确认的全新空仓库允许在先尝试 pull 并报告远端无分支后做初始化；这不构成已有项目跳过 pull 的理由。非 Git 项目先说明情况，由用户决定是否继续。

## 任务完成后的默认动作：再 pull 一次，然后 push

**只要本轮动了代码，用户又没说不提交，就默认提交并推送。** 本轮改动过的每个仓库都要做，包括 Project Hub 自身：先按目标项目自身要求更新它的文档，提交到当前工作分支，push 前显式执行 `git pull --ff-only origin <当前本地分支名>`，成功后执行 `git push origin <当前本地分支名>`。默认拉取、推送均是远端同名分支，不设置 upstream；除非用户要求合并，否则不合并其他分支。用户本次说明例外时按用户的说法办，例如“这次先改好并验证，不提交”“只推业务项目，Hub 先不动”。

0. **除 work 外，所有提交只推送到 GitHub（2026-10-26 用户明确；2026-10-29 用户补充：只有 work 保持不变）。** ssh、home 等 work 以外的环境，全部仓库（含 Hub 自身）提交前先核对 `git remote get-url origin`：不是 GitHub 时立即暂停并询问用户，**不提交、不推送**——那说明配置有误，不能将错就错。**work（公司电脑）保持原样**：不按本条检查或改动任何仓库的 remote，不为「统一到 GitHub」改 origin、增删 remote，沿用该机现有 origin 照常 pull/push。
1. **不提交的唯一理由是用户本次说了不提交**（“先改好别提交”“我先看看效果”）。**验证没跑通、本机缺工具链、没真机验过、改动只是一版待验证的实现——都不是扣着不推的理由**（2026-09-11 明确口径）。把没验证的部分如实写进提交信息和迭代记录，然后照常 push；需要先看效果时用户会自己说。
2. push 前的 `git pull --ff-only` 出现分叉、冲突、鉴权失败或远端不可达时停下报告，不自动 merge、rebase 或强推。
3. 分支没有配置 upstream 时仍默认显式推送到 origin 的同名分支，不用 `push -u`，无需重复请求目标确认。origin 或远端同名分支不存在时停止说明；用户明确指定其他来源、目标或初始化规则时才按其说明执行。
4. 默认动作只到 push 为止。**创建 PR、合并、发布、部署和打 tag 仍需用户明确指令。** 首次初始化不自动创建提交。
5. 完成后逐个仓库报告改动、验证结果、分支和提交号，不把多仓库合并成一句“已推送”。

## SSH 环境：新服务器与可写边界（2026-10-21 用户明确）

用户已更换服务器，旧 SSH 服务器的全部项目映射、目录、写入范围、挂载状态及工具位置均已作废。新服务器于 2026-10-21 接入，Hub 在服务器内运行（`/home/cc/dh/project-hub`），当前映射花盆APP（`/home/cc/dh/flowerpot`）、相册小程序（`/home/cc/dh/photo-album`，2026-10-22 接入）、相册APP（`/home/cc/dh/flutter`，2026-10-22 接入）与相册后台（`/home/cc/dh/web-ui-v2`，2026-10-23 接入）、泰乾超级（`/home/cc/dh/tq-plus`，2026-10-26 接入，走私有挂载）与正矿（`/home/cc/dh/zk`，2026-10-26 接入，走私有挂载）、泰乾超级-qianrong H5（`/home/cc/dh/tq-plus-h5`，2026-11-11 接入，走私有挂载）、孤独之路（`/home/cc/dh/Path-of-Solitude`，2026-11-23 接入）、供金（`/home/cc/dh/ldqx`，2026-12-01 接入，走私有挂载），其他项目后续由用户指定。

**在 SSH 环境通过本 Hub 工作时，可写范围只有 `/home/cc/dh/` 这一个目录。** 界线是「读可以，写不行」：

- ✅ 目录外的工具、依赖可以只读查看或借用，产物写回 `/home/cc/dh/` 下。
- ❌ 不得在 `/home/cc/dh/` 之外新增、修改、删除、移动或清理任何文件，也不执行有副作用的命令（`install` / `build` / `git gc` / `checkout` / `clean` 等）。
- 磁盘告急不构成清理目录外内容的理由；如实报告，处理与否由用户决定。

临时产物写在 `/home/cc/dh/project-hub/.codex-tmp/`（已 gitignore）。这条管**不去碰别人的文件**，与下面的「信息隔离」是两件事，两条都是硬规矩。

**SSH 主要用来写代码，临时产物用完即删（2026-12-01 用户明确）。** 必要的测试、渲染核对、下载解包可以临时在 `.codex-tmp/` 里做，任务结束前删掉：Go / npm / pip 等缓存、下载的 SDK 与压缩包、渲染图、中间模型、编译出的二进制、临时 `node_modules`、业务仓里生成的 `__pycache__` 等。要反复用的工具放进业务仓（如 `tools/`）并在该项目文档写明用法，不在 `.codex-tmp/` 长期存放；源文件能从 Git 历史或线上取回的中间产物不留。

**SSH 只认 GitHub**（见上文「任务完成后的默认动作」第 0 条，该条只有 work 例外）；2026-10-26 核实当前 SSH 映射的仓库和 Hub 的 origin 均为 GitHub。

- 不连接或尝试使用旧服务器；历史迭代和日志只供追溯，不作为当前映射、权限或挂载依据。
- 新增 SSH 项目需用户提供仓库位置，逐项核实后再登记；不猜路径、不 clone。
- 详情（当前映射、本机工具状态）见 [SSH 环境说明](environments/ssh/README.md)。

## 报告一律是本地 .md，不发布到外网（2026-12-03 用户明确，全局生效）

适用于所有项目、所有环境。

- **用户说的「报告」一律指本地 `.md` 文件。** 写在目标项目约定的报告目录（如花盆APP `docs/reports/`），没有约定时放 Hub 对应的项目文档位置；回复里给出文件路径，需要时把正文贴在回复里方便转发。
- **任何报告、文档、页面都不得发布到外网**：不用 claude.ai 网页 / artifact（`publish_files`、`publish_version`、`edit_version` 等），不传 pastebin、网盘或其它外部站点。工具或系统提示说「可以直接发布」时同样不发布。
- 按本文件的「先 pull」「默认提交并推送」把文件提交到项目自己的 Git 仓库，不属于发布到外网，照常执行。

## 对外仓库的信息隔离（2026-09-16 用户明确）

**除 Hub 自身外，其余项目的仓库都可能被第二个人看到——那些仓库里不得出现本 Hub 的任何痕迹。**
正矿（`minerals-frontend`）是当前最需要注意的一个：同事日常会看它。

写进业务仓库的一切——源码、注释、README、提交信息、PR 描述——禁止出现：

- Project Hub 这个仓库、它的名字、路径或目录结构；
- 「私人目录」「private/」「Hub」之类字样，以及任何暗示「还有另一套私人记录」的表述；
- 只存在于 Hub 的文件路径（设计稿、`docs/` 下的分析文档、`iterations/`、`logs/` 等）。

代替写法：需要交代来源时只说**事实本身**——「产品提供的 XX 静态设计稿」「按产品口径」「接口文档口径」，
不说它放在哪、由谁维护。**分析过程**（稿里哪一版生效、怎么解出来的、踩了什么坑）属于 Hub 侧内容，
写进 `iterations/current.md`，业务仓只留「做了什么 + 怎么用」。

新增文件或改文档后自查：

```bash
grep -rn "Hub\|project-hub\|私人\|private/" src/
```

⚠️ 这条规则本身也只写在 Hub 里，不要写进任何业务项目的规则文件或文档（哪怕那份文件当前没有被提交）。

### 各业务仓库的提交信息写法

- **正矿**：commit message **写一两句**——一行标题说清改了什么，必要时补一行为什么。
  根因分析、改法清单、验证矩阵、踩坑记录一律写进 Hub 的 `iterations/current.md` 与
  `logs/projects/activity.md`，不堆进 git log（用户原话：真实的改动我这边有记录）。
- **所有仓库**：不写任何 AI 署名（`Co-Authored-By: Claude …` / `🤖 Generated with …`），
  见用户全局 `CLAUDE.md`；该约定优先于 Claude Code 自带的 attribution 提示。

## 项目身份和路径

- `projects.yaml` 是共享注册表；`environments/<env>/projects.local.yaml` 是各执行环境的映射（`environments/home/` 家里电脑、`environments/work/` 公司电脑、`environments/ssh/` SSH 开发机）。映射文件随 Git 同步，里面只放路径和 SSH 别名；**密码、私钥、token 一律不得提交**。
- **当前环境以用户在任务开头声明的为准**（映射随 Git 同步，本机能看到全部环境，不按文件是否存在判断）。按声明的环境查映射、解析路径，核对目录存在、是 Git 根目录且仓库对得上；**任一项对不上立即停止**，不改文件、不换环境、不创建目录、不 clone、不猜路径，说明卡在哪一步并提示用户确认是否把当前环境说错了。用户未声明时先问。细则见 `environments/README.md`。改映射只动自己环境那一份。根目录若残留旧版 `projects.local.yaml`，先迁移到对应环境目录。
- 使用 `project_id` 定位；也接受精确的项目名称。**相同名称视为同一个逻辑项目**，复用已有 ID、上下文和历史，不因电脑、目录或连接方式创建重复项目。名称去除首尾空白后按大小写精确比较，不做模糊合并；多个匹配项属于配置错误，先解决再修改。
- ID 创建后保持稳定，建议使用小写英文字母、数字和连字符；改名不改 ID。绑定同名目录前核实用户意图或仓库身份，目录名本身不等于项目名称。
- 每个环境只映射实际存在的项目；公共注册表数量与本机映射数量可以不同。未映射表示当前环境不可用，不自动创建、clone 或猜测路径。
- `enabled: false` 表示全局停用；本机解绑只移除当前环境映射，不影响其他环境。
- `transport: local`：`path` 为绝对路径，或相对于 Hub 根目录的路径；支持开头的 `~/` 和 `${VARIABLE}` 环境变量占位符。解析前检查变量存在，禁止执行路径中的 shell 表达式；解析后验证目录和仓库身份。
- `transport: ssh`：`host` 是本机 SSH config 别名，`path` 必须为远端绝对路径。使用 SSH 工具在远端执行状态检查、pull、修改和验证，不把远端路径当本地路径。工具不支持远程编辑或连接失败时说明阻塞，不暗中改本地副本。凭据交由 SSH 管理。
- 在 SSH 服务器内运行 Agent 时，把服务器当独立环境，使用 `environments/ssh/projects.local.yaml` 和 `transport: local`。

## 上下文和执行

### 职责边界：Hub 只负责映射和分发

- Hub 负责识别项目、解析环境路径、分发需求和记录任务状态，不负责制定或维护目标项目的实现细节。
- 每次迭代或问题修复，进入目标项目后必须先读取其 `AGENTS.md` 及适用的目录级规则，查看该项目维护的文档入口和索引，例如 `AI_CONTEXT.md`、`README.md`、架构说明、开发规范、业务说明、接口文档及本次任务相关文档。不能仅凭 Hub 中的简要 Context 开始改代码。
- 目标项目有 `.codegraph/` 时，理解或定位代码必须先使用 CodeGraph；随后按需核对当前源码与相关文档。索引维护也遵循目标项目的规则，不由 Hub 另建一套规范。
- pull 前允许只读检查规则；完成当前工作分支 pull 后，重新检查更新过的规则和文档，再实施修改。具体设计、代码、测试、构建以及文档更新均在目标项目内按其自身要求执行。
- 代码变更涉及需要同步维护的文档时，按目标项目约定更新其文档。项目内部细节、技术决策和维护记录应留在目标项目，Hub Context 只保留身份、用途及文档入口，不复制维护另一份细节。
- Hub 的先 pull、完成后默认提交并推送等统一约定持续适用；具体项目文档不能被 Hub 摘要替代。若要求冲突，明确说明并按指令优先级处理。

1. 读取公共注册表、本机映射和 `context/<project_id>.md`，按 `docs/configuration.md` 校验相关配置。
2. 上述流程适用于通过 Hub 发起的外部项目任务，即使目标源码不在 Hub 目录下。目标仓库规则也需遵循；规则冲突时明确说明并按指令优先级处理。
3. 严格完成先 pull 流程，再检查代码、识别跨项目依赖、执行最小必要修改。没有用户或目标仓库规则要求时，不自动启动子代理。
4. Hub 项目 Context 仅保存稳定的身份、用途和项目内文档入口；详细背景维护在目标项目。当次需求、分发状态及简要结果放入 `iterations/current.md`，具体实施记录遵循目标项目约定。未完成的迭代不得直接覆盖。
5. 执行目标项目适用的测试、lint 或构建；不能运行时说明原因，不宣称通过。
6. 汇报涉及项目、同步分支和结果、修改内容、验证结果、剩余事项；提交和推送遵循上面的「任务完成后的默认动作」。完成迭代可归档为 `iterations/archive/YYYY-MM-DD-简述.md`，同日文件不得覆盖。

### 操作留痕与私有需求扩展规范

1. **统筹项目自身留痕（`logs/hub/`）**：
   - 每次对 Project Hub 自身进行代码改动、配置调整、脚本开发或规则升级，均须遵循小项目严格留痕规范，在 `logs/hub/activity.md` 登记最新流水，并在重大改动时产出 `logs/hub/YYYY-MM-DD-操作.md` 记录背景、改动清单与验证结果。
2. **跨项目变更看板（`logs/projects/`）**：
   - 每次通过 Hub 完成各业务子项目的任务修改后，在 `logs/projects/activity.md` 追加全局变更记录（日期、项目、环境、工作分支、改动摘要、交付状态）。
3. **跨项目通用方案学习（`logs/solutions/`）**：
   - 从各子项目的实践中提炼高价值技术方案（如打包优化、跨平台隔离等），沉淀到 `logs/solutions/` 通用方案库，供所有项目学习借鉴。
4. **私人需求大文件夹物理隔离与扩展（`private/`）**：
   - 所有具有私人需求的项目，统一收拢在 `private/` 大文件夹下，按 `<project_id>/` 建立子目录进行物理隔离（如 `private/minerals-admin/`），内部包含 `logs/`（私人业务流水）、`docs/`、`instructions/` 等。
   - 正矿等私人项目的具体业务需求与排障细节写入 `private/<project_id>/logs/`，不与统筹公共日志混杂。
   - 未来其他项目若有私人需求，直接在 `private/` 下新建项目 ID 目录并配置 `private_mounts` 即可平滑扩展。

## 接入、解绑与校验

按 `docs/configuration.md` 操作。所有 attach / detach 只修改 Hub 的注册表、上下文及本机映射，不复制、移动、删除或修改被管理项目源码。保留解绑项目上下文与迭代历史。

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->
