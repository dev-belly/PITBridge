# PITBridge｜按决策时点还原数据

[English](README.md) · [在线试用](https://dev-belly.github.io/PITBridge/try/) · [导入 CSV](docs/CSV_INPUTS.md) · [在线报告](https://dev-belly.github.io/PITBridge/)

**决策时间只差一微秒，同一张发票该取哪个金额？**

这张合成发票的业务日期是 1 月 31 日。4 月 1 日，金额从 10 万元更正为 13.5 万元。系统在 4 月 3 日零点才收到更正。下面两个链接只改变决策时点，时间均为 UTC。

- [入库前一微秒](https://dev-belly.github.io/PITBridge/try/#decision=2026-04-02T23:59:59.999999Z&ingested=2026-04-03T00:00:00Z)选中 **10 万元**（`invoice-v1`）。只按业务日期关联会提前用到更正金额。
- [恰好入库时](https://dev-belly.github.io/PITBridge/try/#decision=2026-04-03T00:00:00Z&ingested=2026-04-03T00:00:00Z)选中 **13.5 万元**（`invoice-v2`）。在决策时刻到达的记录已经可用。

发布和入库两个时间取较晚者作为可用时间。引擎还会检查业务时间、版本顺序和有效期。
[时间边界测试](tests/test_timestamp_precision.py) · [下载这组输入，用 Python 和 SQLite 分别重算](examples/README.md#replay-a-downloaded-browser-scenario)

[本地案例](examples/README.md#a-correction-that-arrives-later) · [Colab 笔记本](https://colab.research.google.com/github/dev-belly/PITBridge/blob/main/examples/decision_time.ipynb) · [工具选型](docs/CHOOSING.md) · [试用反馈](https://github.com/dev-belly/PITBridge/issues/new?template=trial_feedback.md)

Colab 安装固定提交，无需克隆。[规模实测](docs/SCALING.md)覆盖十万行与百万行输入，各运行三次，记录耗时、峰值内存和独立抽样核对结果。

![保存结果的可复现图表](docs/evidence.png)

## 快速运行

需要 Git 和 Python 3.11 或更高版本。下面是 Windows PowerShell 命令，使用独立环境，无需先激活：

这些命令克隆 `main` 以运行源码示例。固定安装可使用下面的 v0.2.3 wheel，
其中包含 `init-csv` 可编辑模板生成、CSV 接入、滚动特征、`benchmark` 及时间精度校验。
较早的 v0.1.0 标签不包含内置 CSV 接入和 benchmark。

```powershell
git clone https://github.com/dev-belly/PITBridge.git
cd PITBridge
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -m pitbridge demo --out outputs
.\.venv\Scripts\python.exe -m pitbridge verify --out outputs
.\.venv\Scripts\python.exe examples/decision_time.py
```

Linux / macOS 用 `python3 -m venv .venv` 创建环境，并将上述 `.\.venv\Scripts\python.exe` 换成 `.venv/bin/python`；完整命令见[英文快速运行](README.md#run-in-one-minute)。

打开 `outputs/report.html` 即可查看离线报告。无第三方运行依赖，安装与示例在 Linux 和 Windows CI 中检查。

报告命令 `demo`、`build`、`rolling-demo`、`aggregate` 使用新的或空的输出目录。
从 v0.2.3 起，非空目录、已有普通文件和目录符号链接会返回退出码 2，保留已有内容。
每次试验换一个输出目录；写入期间出现同名文件时也不会截断它。
仓库用 `.gitattributes` 保留 LF 换行；Windows Git 开启 `core.autocrlf=true` 时，已保存的快照和滚动报告也保持原哈希。

## 安装经过检查的发布版

无需 Git，Windows PowerShell 可直接安装本仓库的 wheel：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install "https://github.com/dev-belly/PITBridge/releases/download/v0.2.3/pitbridge-0.2.3-py3-none-any.whl"
.\.venv\Scripts\python.exe -m pitbridge demo --out outputs
.\.venv\Scripts\python.exe -m pitbridge verify --out outputs
```

[发布页面](https://github.com/dev-belly/PITBridge/releases/tag/v0.2.3)同时提供源码包、
安装核验记录、固定提交号的发布清单和 SHA-256 校验值。wheel 从源码包构建，
在离开源码目录的干净环境中检查四条 JSON/CSV 路径、时间精度及小规模 benchmark；
完整主分支 CI（包括 Windows、pandas 和 Chrome）通过后才发布同一份产物。
[升级与重放边界](docs/releases/v0.2.3.md) · [复现发布检查](docs/RELEASING.md)。

## 可直接复用的 Python 案例

[decision_time.py](examples/decision_time.py) 用两个版本的合成开票记录，展示同一个一月份业务时点在不同决策日的结果：

| 决策日（UTC） | 合成开票收入（元） | 选择的记录 |
| :--- | ---: | :--- |
| 2 月 1 日 | 缺失：尚未可用 | 无 |
| 2 月 15 日 | 100,000 | `invoice-v1` |
| 4 月 15 日 | 135,000 | `invoice-v2` |

原始记录 2 月 6 日才可用，修订记录 4 月 3 日才可用；不能把四月份的修订带回二月份。
脚本直接调用 `build_snapshot`，并用独立 Python 枚举核对结果；替换其中的源记录、决策和字段规则即可试用自己的数据。[完整说明](examples/README.md)。

## 从 CSV 表格试用

只安装 wheel，也能从空目录生成可编辑的完整表格，无需克隆仓库或安装 pandas：

```powershell
.\.venv\Scripts\python.exe -m pitbridge init-csv --out inputs/scalar
.\.venv\Scripts\python.exe -m pitbridge build --csv-dir inputs/scalar --out outputs/csv
.\.venv\Scripts\python.exe -m pitbridge verify --out outputs/csv
```

模板包含 11 条合成观察、15 次决策、3 项特征规则和使用说明。输入目录必须尚不存在，
重复生成会拒绝覆盖。将 `observations.csv` 中 `tax-a-v2` 的入库时间改成
`2026-04-03T00:00:00Z`，再构建到新的输出目录：`SME-A-4` 的税票快照会从
修订 2 / 180,000 回退到当时可见的修订 1 / 100,000。

滚动统计使用独立的模板：

```powershell
.\.venv\Scripts\python.exe -m pitbridge init-csv --rolling --out inputs/rolling
.\.venv\Scripts\python.exe -m pitbridge aggregate --csv-dir inputs/rolling --out outputs/rolling-csv
.\.venv\Scripts\python.exe -m pitbridge verify-rolling --out outputs/rolling-csv
```

滚动模板含 10 条观察、4 次决策与 3 项规则；SME-A 的 30 天加总在 2 月 10/11/12 日
分别为 1,500 / 4,300 / 6,300，可从 `members.csv` 核查成员。以上均为合成教学数据；
CSV 报告的 `user_supplied` 仅表示接入路线，不证明数据真实或完整。
`init-csv` 从 v0.2.2 开始提供；旧版安装包仍保留原有功能。
严格检查表头、行宽、带时区时间、整数修订、撤销标记和显式缺失；不把缺失值填成零。
[字段规则和滚动表格](docs/CSV_INPUTS.md)。需要 DataFrame 时仍可选择
[单独安装 pandas 的示例](examples/README.md#optional-pandascsv-input)。

试用后可[反馈卡住的步骤或实际选择结果](https://github.com/dev-belly/PITBridge/issues/new?template=trial_feedback.md)，帮助补充适配器、文档和反例。

## 已实现的重点

- **防止未来信息泄漏：** 数据发生时间与真正可用时间都必须不晚于申请时间。
- **正确处理修订：** 选择当时已知的最高版本；迟到的旧版本不会覆盖新版本。
- **撤销与过期：** 撤销记录只影响对应观察时点，不能重新使用该记录旧版本；特征可配置有效天数。
- **显式缺失：** 区分没有历史、尚未可用、已撤销和已过期，保留申请行。
- **逐条溯源：** 导出来源、记录 ID、版本、发生时间、公开时间与入库时间。
- **可重放证据：** 修改报告并更新哈希，仍会被语义重放发现。
- **时点滚动统计：** 在选择当时已知版本后，计算指定窗口的加总、观察均值和计数，并保留每条贡献记录；SQL 与 Python 分别重放成员与数值。

[在线滚动特征案例](https://dev-belly.github.io/PITBridge/rolling/) · [窗口合同与手算案例](docs/ROLLING.md)

```powershell
.\.venv\Scripts\python.exe -m pitbridge rolling-demo --out outputs/rolling
.\.venv\Scripts\python.exe -m pitbridge verify-rolling --out outputs/rolling
```

合成示例有 11 条源记录、15 次决策、45 次特征查询。错误的“只按发生时间关联”基线有 11 次使用未来信息；完整规则共改变 16 次选择。后者还包括撤销和过期影响，不能把两个数字混为一谈。

## 已验证的下游集成

独立的 **Installed distribution** CI 会先生成源码包，再由源码包构建 wheel，
在全新虚拟环境中离开源码目录安装；不使用包索引，分别生成和完整核验快照与滚动报告。
检查覆盖 Linux Python 3.11/3.12 和 Windows Python 3.12。
[本机安装包核验命令](CONTRIBUTING.md#verify-the-built-package)与 CI 使用同一个脚本。

PITBridge 现在不仅是独立演示组件，也被
[CreditVintage](https://github.com/dev-belly/CreditVintage) 的真实适配器代码路径调用。
公开的 [PITBridge × CreditVintage 溯源页面](https://dev-belly.github.io/CreditVintage/lineage/)
可以从留出集预测一路追到每个模型特征对应的源记录、修订版本、公开时间、入库时间和决策截止时点；
[完整证据包](https://dev-belly.github.io/CreditVintage/lineage/evidence.zip)
同时包含源事件、导出的模型输入、预测结果和 manifest。

默认合成集成案例包含 **480 个申请、1,440 个已选择特征和 120 个留出集预测**，
其中源数据里有 **192 条记录在对应决策时点尚不可用**。因此下游不能只按业务发生日期直接关联，
而必须保留 PITBridge 的可用性和版本规则。CreditVintage 当前固定使用 PITBridge
`219e58a7c2acc4a3fcd4f7ffdb68ba8eef0564f0`，CI 会先用 SQL 引擎和独立 Python oracle
重放 PITBridge 证据，再重建后续模型证据。

这证明的是一条可重放的“源数据 → 时点特征 → 模型输入 → 预测”研究链路，不代表真实银行生产系统。
历史保存的集成证据仍可保留 `ed19dc6` 引用并完整重放；新增 CSV 模板不改变下游固定版本。
完整单位、UTC 约定和适配边界见
[CreditVintage 的 LINEAGE 文档](https://github.com/dev-belly/CreditVintage/blob/main/docs/LINEAGE.md)。

[方法与规则](docs/METHODOLOGY.md) · [输入字段](docs/DATA_CONTRACT.md)

这是可以核验的金融数据工程研究组件。演示数据全部为合成；没有宣称接入真实银行、降低实际违约率或处理生产规模数据。

## 反馈与贡献

[可直接分享的中英案例介绍](docs/SHARE.md)包含反例结果、运行命令、源码和试用反馈入口。

运行失败或发现选错记录时，欢迎[提交包含最小合成案例的 issue](https://github.com/dev-belly/PITBridge/issues/new/choose)。
[贡献指南](CONTRIBUTING.md)列出实现与回归位置、运行命令和核验要求，欢迎补充反例、可选适配示例和文档。
如果这套方法对你有用，可以点 Star 留作以后查阅。
