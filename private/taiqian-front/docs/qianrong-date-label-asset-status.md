# qianrong 日期 / 时间显示口径；资产融资状态「部分解质押」

2026-12-09 ssh dev/84e5d9c（用户：在 dev 上改）。同轮 H5 改动见 H5 私人日志（master/85a72e3）。

## 需求（用户原话要点）

1. 资产列表融资状态 `financingStatus = partially_released` 显示「部分解质押」。
2. 检查详情和列表页面（含 H5）：label 是「XX日期」的不要时分秒，只有「XX时间」才显示时分秒，例如放款日期。
3. H5 两个业务数据列表的关键字段旁加小图标，点击复制（H5 部分见 H5 日志）。

## 现状核对

- 资产页 STATUS_TONES 只有 7 个值，没有 partially_released；字典 asset_financing_status 是否有该值未核（无登录 token，没调字典接口）。dict-tag 遇到字典没有的值会原样显示编码。
- 「XX日期」带时分秒的位置：资产详情「放款日期」（原样显示 loanDate）；融资详情解押记录「还款日期」（format datetime）；流水「交易入账日期 / 交易自然日期」（text 原样）；预警 Tab「预警日期 / 处理日期」（datetimeText）；个人中心「创建日期」（createTime 原样）；操作日志列「操作日期」（parseTime 带时分秒）。
- 已经只显示日期的：融资列表放款日期（dateText）、开户日期 / 止贷日 / 保证金缴纳日期 / 质押登记日期（date）、授信 / 融资方案 / 银行政策快照的开始结束日期（toDateText）、准入成立日期与历史缴纳日期（model 里 toDateText）。
- 「XX时间」显示成只有日期的：没有。同事 c8acdad 让 datetimeText 遇到 00:00:00 只显示日期，保留未动。
- 动态列列表的列名来自接口列字段配置（fieldName），页面列的格式化被复用：配置成「XX日期」而页面列显示时分秒时会对不上，只能按列名统一处理。

## 改法

- `utils/dateLabel.js`：isDateLabel（名称以「日期」结尾，允许带冒号）、dateOnlyText（年月日字符串截取、带时区的 ISO 按本地日期、13 位毫秒时间戳转本地日期，认不出原样）、textForLabel、dateLabelFormatter。
- `mergePolicyColumns` 合并结果按列名套 byDateLabel：列名「XX日期」且是函数 formatter（或没有 formatter、或兜底 policyCell）时在原显示结果上去掉时分秒；插槽列、字符串 formatter 不动（date-range-columns 测试用字符串 formatter 判断原样传递）。
- 页面：资产详情放款日期 dateOnly；fields.js 还款日期改 date、交易入账 / 自然日期改 date；WarningTab 改 dateText；个人中心创建日期 dateOnlyText；操作日志插槽按列名 textForLabel，页面兜底列名「操作日期」改为「操作时间」（与同页筛选项「操作时间」一致，日志需要时分秒）。
- `utils/assetFinancingStatus.js`：withAssetFinancingStatusLabels——字典有 partially_released 就改名「部分解质押」，没有就补一项（样式抄 partially_pledged，没有则 primary）。资产列表状态列 + 筛选下拉、资产详情头卡、融资详情资产页签「资产融资状态」（同事模块 useFinancingDetail 一行）共用；资产 STATUS_TONES 加 partially_released: blue。
- README 加「日期与时间的显示口径」与 partially_released 说明；新增 tests/date-label.test.mjs。

## 自行决定（可改）

- 「部分解质押」对字典已有的同值也强制改名（用户口径优先于字典名称）。
- 融资详情里的资产融资状态一并改（用户只说资产列表，同一个状态值）。
- 操作日志兜底列名改「操作时间」而不是去掉时分秒；接口列字段若配成「操作日期」则按口径只显示日期。

## 验证

- 无 Node，构建与测试未运行；新测试的期望按源码人工推演；git diff --check、信息隔离 grep 通过。未登录，字典与接口列名未核。
