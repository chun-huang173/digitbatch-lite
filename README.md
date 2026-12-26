# DigitBatch Lite · 编号去重

把一列订单号、库存编号或流水号粘贴进去，按首次出现的顺序去重，可同时过滤排除名单。`00123` 和 `123` 会分别保留。界面支持中英文。

**[下载免费试用版 ZIP](https://github.com/chun-huang173/digitbatch-lite/archive/refs/heads/main.zip)** · [查看单文件源码](index.html) · [咨询 Excel 批量定制](https://github.com/chun-huang173/digitbatch-lite/issues/new)

解压后用 Edge 或 Chrome 打开 `index.html`，点击“试用示例”。试用版可离线使用，无需账号。输入在浏览器内处理。点击咨询链接才会访问 GitHub。

### 用 9 行数据检查效果

输入每行一个纯数字编号，不需要表头。示例的排除名单只有 `123`。

| 输入 | 结果 | 原因 |
|---|---|---|
| 00123 | 保留 | 保留前导零 |
| 123 | 排除 | 命中名单 |
| 00123 | 重复 | 之前已保留 |
| 00678 | 保留 | 首次出现 |
| 123 | 排除 | 先检查排除名单 |
| A82 | 无效 | 含字母 |
| 900 | 保留 | 首次出现 |
| 900 | 重复 | 之前已保留 |
| 0 | 保留 | 单个零也是有效编号 |

下载的 CSV 有 4 行。导入 Excel 时把列类型选为文本。Excel 已经抹去的前导零或长编号末位无法恢复。空白行、空格和非 0–9 的字符都算无效。不要粘贴多列数据。

### 定制批量流程

需要跨多个工作簿去重、按指定行数拆分 CSV，或生成带来源行号的异常报告时，可[提交定制咨询](https://github.com/chun-huang173/digitbatch-lite/issues/new)。请写明文件格式、行数、筛选规则和期望输出。**留言公开，只用虚构样例，请勿上传真实名单、客户文件或联系方式。**

独立 Windows 批处理原型在合成 CSV 上完成一次测试。105 万行输入，排除 1 万行、去重 5 万行，输出 99 万行并逐条核对了顺序和编号。按每份 10 万行上限生成 10 份文件。此结果只适用于该次桌面版测试。仓库提供浏览器单列试用版。

### English

[Download the free ZIP](https://github.com/chun-huang173/digitbatch-lite/archive/refs/heads/main.zip), extract it and open **index.html** locally. Try the example, then paste one ID per line with no header. The tool keeps the first occurrence, preserves leading zeros, filters exact matches on the exclusion list and exports CSV. Only ASCII digits are accepted. Import the output as text in Excel.

For a custom Excel or CSV batch workflow, [open a public issue](https://github.com/chun-huang173/digitbatch-lite/issues/new) with approximate volume, rules and fictional examples. Never post actual customer data. The separate Windows prototype processed 1,050,000 synthetic CSV records in a local test. All 990,000 output IDs were checked in order. This repository contains the browser edition only.
