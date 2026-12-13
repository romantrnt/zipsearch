[English](README.md) | [Русский](README.ru.md) | [**简体中文**](README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-6B7280?style=flat-square)](LICENSE)

<div align="center">


# ZipSearch

**无需批量解压，即可在 ZIP 归档中搜索和检查文本与结构化记录。**

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/romantrnt/zipsearch/blob/main/pyproject.toml) [![Install from source](https://img.shields.io/badge/install-from%20source-238636?style=flat-square&logo=github)](https://github.com/romantrnt/zipsearch#install) [![CI](https://github.com/romantrnt/zipsearch/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/romantrnt/zipsearch/actions/workflows/ci.yml)

<img src="docs/assets/tui.png" alt="ZipSearch terminal: archive, search results and record details" width="900">

[界面截图](docs/assets/tui.png)

</div>

## 快速安装

```sh
python -m pip install "zipsearch @ git+https://github.com/romantrnt/zipsearch.git@v6.0.0"
zipsearch search ./archives "invoice"
```

该命令直接检索 ZIP 内的内容，无需批量解包。PyPI 上名为 `zipsearch` 的包与本项目无关，请从 GitHub 安装。


ZipSearch 是本地终端工具，用于检索 ZIP 文件中保存的异构数据：导出文件、日志、电子表格、SQLite 数据库和嵌套归档。它直接读取归档成员，以受控的资源使用方式提供命令行与 curses TUI 两种检查界面，而不要求先建立长期保留的解压目录树。

键盘优先的 TUI 在一个视图中呈现归档、成员、结果和记录详情，便于快速检查。

## 四项法则

这是 ZipSearch 的核心工程规则。

### 1. 归档是事实来源

原始归档集合始终具有权威性。索引、元数据、分组和缓存只用于加速访问；它们不会替代或重新定义原始数据。

### 2. 索引是优化，而不是准入条件

索引是可选的加速手段。搜索正确性绝不依赖它：索引缺失、过期、损坏或不可用时，ZipSearch 会安全地回退到扫描源归档。

### 3. Python 已足够

ZipSearch 有意不使用运行时第三方依赖或外部服务。依靠 Python 标准库，它保持可移植、离线可用且易于理解。

### 4. 在数据存放处搜索

ZipSearch 直接处理归档成员，不要求完整解压语料库，也不要求长期保留复制出的工作树。

## 为什么需要它

大批量归档并不适合手工检查。为了查找一个值而解压全部归档，会重复占用存储、增加 I/O，并留下清理工作。ZipSearch 会发现 ZIP、读取符合条件的成员，并通过 CLI 和 TUI 展示结果。

> ZipSearch 在读取时仍会解压数据。“无需批量解压”指不会把归档集合展开为持久目录树。部分处理器会使用自动清理的临时存储，详见[存储行为](#存储行为)。

## 概览

| 方面 | ZipSearch 提供的能力 |
| --- | --- |
| 搜索 | LITERAL、正则表达式与归一化、按 token 感知的 SMART 搜索 |
| 实体 | 确定性的电话、邮箱/域名、URL、IP 地址、UUID 和哈希；可在 TUI 中跳转到相关出现位置 |
| 数据 | 文本类成员、SQLite/XLSX 行、DOCX/PPTX/ODT 文本、嵌套 ZIP |
| 检查 | 归档 → 成员 → 结果树、DETAIL 面板、中央目录检查 |
| 操作 | include/exclude glob、扩展名过滤、上下文、切换根目录、导出、取消 |
| 控制 | 成员数、大小、展开后总大小、压缩比、嵌套深度限制；可恢复问题报告 |

## 安装

需要 Python **3.10 或更高版本**。ZipSearch 没有运行时第三方依赖。

```console
python -m pip install .
zipsearch --version
```

在源码检出目录中进行开发：

```console
python -m pip install -e . pytest ruff
```

不带参数运行 `zipsearch` 时，只有标准输入和输出均为终端才会打开 TUI。在脚本中请显式使用子命令。

可从源码检出目录构建离线单文件 Python 应用：

```console
python tools/build_zipapp.py zipsearch.pyz
python zipsearch.pyz search ./archives needle
```

该 zipapp 只打包 ZipSearch；运行时仍需要 Python 3.10+。

## 快速开始

```console
# 交互式 TUI；根目录可以是目录或单个 ZIP
zipsearch tui ./archives

# 普通 LITERAL 搜索（默认忽略大小写）
zipsearch search ./archives 'customer@example.com'

# SMART：适合人员/电话等查询，感知标点、大小写和词序
zipsearch search ./archives 'Глеб Скрепкин +79087562342' --smart

# 正则、上下文行和 JSON Lines 输出
zipsearch search ./archives 'INV-[0-9]{8}' --regex -C 2 --jsonl > matches.jsonl

# 限定成员路径与扩展名
zipsearch search ./archives needle --extension csv --extension json \
  --include 'exports/**' --exclude '*backup*'

# 仅读取归档中央目录，不解压成员
zipsearch inspect evidence.zip --json
```

完整 CLI 参数请运行 `zipsearch search --help`。

## 可选本地索引

始终可以直接扫描；对全新语料库这仍是默认行为。索引是可删除的 SQLite 候选映射，而不是
导入档案内容：它只保存规范化词项、电话号码 postings 和紧凑的 archive-local unit/line 定位信息，
不保存记录文本。posting 段采用带 checksum 的 versioned delta-varint 封装；singleton 值会内联，
直到在另一档案中出现。输出前，候选记录会从原始 ZIP 重新读取，并由同一套 LITERAL 或 SMART 匹配器验证。
验证器只打开已索引的档案和选中的成员路径；不会虚称 deflated 成员可随机访问，恢复记录时
该成员仍必须解压。

```console
zipsearch index build ./archives
zipsearch index status ./archives
zipsearch search ./archives needle --no-index
zipsearch search ./archives 'Глеб Скрепкин +79087562342' --smart --explain
zipsearch index update ./archives
zipsearch index verify ./archives
zipsearch index clean ./archives
```

默认索引为语料库目录旁的 `.zipsearch.sqlite`（单个档案则位于其旁）。通过 `--index-path PATH`
指定其它位置，也适用于只读语料库。缺失、架构不兼容或损坏的索引绝不会被信任；搜索会退回直接扫描。
对于过期或 BUILDING 索引，已验证的干净档案覆盖会与新增/变更档案的直接扫描组合（`HYBRID`）；
不完整的生成状态绝不会隐藏源数据结果。`index update` 可在 archive transaction 边界恢复。Fingerprint 使用
stat 与 ZIP 中央目录元数据，避免对完整 archive payload 进行批量哈希。

即使索引 READY，可解释的 planner 仍可能选择直接扫描。它使用候选档案/成员覆盖率而非不透明
score：选择性词项和规范化电话使用 `INDEX`；会重开几乎所有成员的宽泛 SMART 使用 `SCAN`；
混合新鲜度使用 `HYBRID`。
`--explain` 会显示原因以及候选/总档案和成员数量。

## 搜索语义

| 模式 | 命中规则 | 排序 |
| --- | --- | --- |
| **LITERAL** | 每个 pattern 会转义后执行连续正则搜索；多词顺序有意义。 | 归档/成员/行扫描顺序，受全局上限约束。 |
| **REGEX** | 每个 pattern 按 Python 正则表达式编译。 | 归档/成员/行扫描顺序，受全局上限约束。 |
| **SMART** | 对每个查询 pattern 考虑归一化短语、token、前缀和电话证据。 | 证据更强的结果在全局范围靠前。 |

CLI 默认 LITERAL；TUI 默认 SMART。`--smart` 与 `--regex` 不能同时使用。除非使用 `--case-sensitive`，搜索默认忽略大小写；`--ignore-case` 可显式指定默认行为。

### SMART 匹配

SMART 采用 NFKC 归一化；在忽略大小写时会折叠大小写，并将俄语 `ё` 视为 `е`；标点会作为分隔符，连续空白会合并。它不使用编辑距离，也不会猜测拼写。

对于多 token 查询，SMART 依次优先：归一化短语命中、任意词序的全 token 命中、安全的 token 前缀命中，以及有用的部分 token 命中。因此，多词查询中只有一部分命中时，记录仍可能保留。电话号码形态的查询组件若至少含七位数字，会忽略分隔符；俄罗斯 `8xxxxxxxxxx` 会归一化为 `7xxxxxxxxxx`。

例如，`Глеб Скрепкин +79087562342` 可以命中 `Игорь Скрепкин; +7 (908) 756-23-42`。其中的命中证据是 `Скрепкин` 和电话号码；`Глеб` 仍显示在查询中，但不被当作证据。

`match_type` 和 `score` 会出现在 JSONL 输出及结果详情中。score 仅是内部排序信号，不是百分比，也不能跨查询比较相关性。

### 高级查询与分组

`--advanced` 接受一个布尔查询，支持引号、`AND`/`OR`/`NOT`、括号、前缀及 `archive:`、`member:`、`format:`、`table:`、`sheet:`、`fields:`、`phone:`、`email:` 选择器。它始终在源数据上验证，并刻意采用直接扫描：复杂布尔逻辑和记录元数据不会由候选索引近似。

默认输出原始出现位置。`--group-by exact|phone|email|entity` 仅改变展示：人类输出仍打印每个出现位置；JSONL 输出稳定的 `group` 对象，其中含有完整 raw match 对象及 archive、member、locator、provenance 和 execution path。

## TUI

`zipsearch tui [PATH]` 打开键盘优先的界面，其中包含可编辑查询行、RESULTS 面板、DETAIL 面板以及紧凑的状态/底部区域。

- **RESULTS** 是树：归档 → 成员 → 命中记录。折叠归档或成员不会改变已加载的结果、排名或搜索本身。
- **DETAIL** 显示所选记录，包括完整原始 `matched` 查询，以及实际促成该结果的查询组件；选中树节点时还显示已有的归档/成员元数据。
- 命中证据会加下划线；curses 支持颜色时可使用一种克制的强调色。单色终端仍使用属性高亮，选中行保持反显。
- 状态行显示归档/成员计数、命中数、问题数、worker 数、嵌套深度、**S**（当前或上次搜索时长）和 **U**（持续增长的 TUI 运行时间）。

### 键盘参考

| 按键 | 操作 |
| --- | --- |
| <kbd>/</kbd> | 聚焦/编辑查询 |
| <kbd>Enter</kbd> | 执行查询；浏览时检查所选树节点或结果 |
| <kbd>↑</kbd>/<kbd>↓</kbd>、<kbd>j</kbd>/<kbd>k</kbd> | 浏览结果；编辑时浏览查询历史 |
| <kbd>PgUp</kbd>/<kbd>PgDn</kbd>、<kbd>Home</kbd>/<kbd>End</kbd> | 浏览结果 |
| <kbd>Space</kbd> | 切换所选归档/成员节点的展开状态 |
| <kbd>←</kbd> / <kbd>→</kbd> | 折叠 / 展开所选归档/成员节点 |
| <kbd>r</kbd> | 更改根目录（目录或 `.zip`） |
| <kbd>m</kbd> | SMART → LITERAL → REGEX |
| <kbd>c</kbd> | 切换大小写敏感 |
| <kbd>f</kbd> | 打开过滤器和限制设置 |
| <kbd>g</kbd> | 切换 raw/exact/phone/email/entity 分组 |
| <kbd>x</kbd> | 查看可恢复问题 |
| <kbd>e</kbd> | 将当前结果导出为 JSONL、CSV 和文本文件 |
| <kbd>Ctrl-C</kbd> | 取消活动搜索 |
| <kbd>?</kbd> / <kbd>q</kbd> | 帮助 / 退出 |

TUI 中以逗号分隔的查询组件会成为独立 pattern。切换根目录会保留查询和设置，但清除过期结果。查询历史在会话中累积；浏览到最新条目之后会恢复当前正在编辑的草稿。除非使用 `--no-state`，历史和最近根目录会保存在小型、受限的本地 JSON 文件中；损坏、缺失、只读或不可用的状态会被忽略，绝不会影响搜索，也不会复制语料记录。

## 数据与归档支持

| 类别 | 支持的输入 | 处理方式 |
| --- | --- | --- |
| 容器 | `.zip` | 可直接指定归档，或递归发现目录中的 ZIP；支持配置深度内的嵌套 ZIP |
| 文本类成员 | `.txt`, `.csv`, `.tsv`, `.log`, `.json`, `.jsonl`, `.xml`, `.html`, `.htm`, `.md`, `.rst`, `.yaml`, `.yml`, `.ini`, `.cfg`, `.conf`, `.dat`, `.tad`, `.cpy` | 按行解码和搜索 |
| SQLite | `.db`, `.sqlite`, `.sqlite3` | 只读表行转为可搜索记录 |
| XLSX | `.xlsx` | 工作表 XML 行和 shared strings 转为可搜索记录 |
| Office 文本 | `.docx`, `.pptx`, `.odt` | 将主要文档、幻灯片、备注、页眉/页脚或 content XML 文本呈现为记录 |

默认会跳过上述扩展名之外的成员。`--extension EXT` 可显式选择扩展名；扩展名、include 和 exclude 过滤都针对成员路径。文本解码 `auto` 先尝试 UTF-8，失败后使用 CP1251；已知编码时请传入 `--encoding CODEC`。文本初始探测中出现 NUL 字节时，成员会按二进制跳过。

CLI 中嵌套 ZIP 路径用 `!` 表示，例如 `outer.zip:inner.zip!records.txt:42`。

## CLI 选项与限制

### 常用搜索控制

| 选项 | 默认值 | 含义 |
| --- | ---: | --- |
| `--max-matches` | `1000` | 全局输出/结果上限 |
| `-C`, `--context` | `0` | 文本记录命中前后显示的行数 |
| `--encoding` | `auto` | `auto` 或任意 Python codec 名称 |
| `-j`, `--workers` | `4` | 归档 worker 线程数 |
| `--nested-depth` | `2` | 嵌套 ZIP 深度；`0` 禁用嵌套 ZIP 遍历 |
| `--include GLOB` | — | 要求成员路径或 basename 匹配；可重复 |
| `--exclude GLOB` | — | 跳过匹配的成员路径或 basename；可重复 |
| `--extension EXT` | — | 仅扫描选定扩展名；可重复 |
| `--no-recursive` | off | 不进入输入目录的下级目录 |
| `--no-index` | off | 即使索引 READY 也强制直接流式扫描 |
| `--index-path PATH` | — | 从此位置读取可删除索引 |
| `--explain` | off | 在 stderr 报告 INDEX/SCAN 选择与候选计划 |
| `--jsonl` | off | 以 JSON Lines 写出匹配对象和最终摘要 |
| `-q`, `--quiet` | off | 不输出人工摘要和警告 |

### 资源限制

| 选项 | 默认值 | 在解压成员前检查 |
| --- | ---: | --- |
| `--max-member-mib` | `512` MiB | 单个成员声明大小 |
| `--max-total-mib` | `2048` MiB | 一个归档声明的展开后总大小 |
| `--max-members` | `100000` | 单个归档中的条目数 |
| `--max-ratio` | `200.0` | 单个成员声明的压缩比 |

TUI 也提供等价设置：扩展名、include/exclude glob、编码、上下文、嵌套深度、workers、上限及相同的安全限制。

## 输出、导出与错误处理

人工 CLI 输出格式为 `archive:member:line: text`；上下文行使用 `-` 和 `+`。`--jsonl` 对每个命中输出一个 JSON 对象，最后输出一个摘要对象。人工诊断和摘要写入标准错误。TUI 的导出命令会在当前工作目录写入带时间戳的 `.jsonl`、`.csv` 和 `.txt` 文件。

损坏归档、不可读/不支持成员、解码或解析失败、不安全路径、加密成员以及超限情况会在可能时作为可恢复问题报告；其他归档会继续扫描。CLI 退出码：无问题为 `0`，出现可恢复问题为 `1`，配置无效为 `2`，Ctrl-C 后为 `130`。

## 存储行为

ZipSearch 从不调用 `extractall`。普通文本成员直接从归档打开并增量读取。SQLite 需要随机访问，因此仅该成员会复制到自动删除的临时目录并以只读方式打开。XLSX、Office 文档和嵌套 ZIP 使用 spooled 临时文件：前 8 MiB 保留在内存中，之后使用系统临时区域。每次复制都会再次受成员上限约束；嵌入的 XLSX 会独立检查成员数量、大小和压缩比。`inspect` 显示的归档元数据来自中央目录，不会解压成员。

## 工作方式

```text
根路径 → 确定性 ZIP 发现 → 有界归档 workers
      → 中央目录安全检查 → 成员解码器/解析器
      → LITERAL / REGEX / SMART 匹配与证据归因
      → Match 记录 → CLI、JSONL 或 TUI 树/详情/导出
```

目录发现不会跟随目录符号链接。归档扫描使用固定大小线程池，最多保留两个 worker 窗口的待处理任务。SMART 结果通过有界 top-N 过程保留和排序，较晚出现的强命中可以替换较弱命中。

## 性能

速度取决于归档数量、压缩及展开后大小、成员格式、存储延迟、查询模式、过滤器、压缩比和 worker 数量。仓库提供一个可复现的 smoke benchmark；它不是性能宣称：

```console
python benchmarks/benchmark.py
```

它报告冷直接扫描、首次索引构建、热索引查询、索引字节数和结果一致性。任意 REGEX 仍使用
直接扫描：倒排索引通常无法保持 Python 正则表达式的语义。

`python benchmarks/index_benchmark.py` 还会生成罕见、中等、常见、电话号码以及多组件 SMART
负载。它分别报告候选 lookup 与验证、打开的档案、解压成员、验证 declared bytes、大小比例及 parity。

`python benchmarks/index_scaling.py` 测量 12、36 与 72 个档案的确定性语料库，包括 unchanged
update 成本。它刻意同时报告 compressed 与 expanded source 比例：SQLite metadata 在小型高度重复
集合上有明显 fixed 和 posting overhead。

如需通过公开 CLI 运行生成的功能数据集：

```console
python benchmarks/validate_realistic_dataset.py
```

<details>
<summary>运行建议</summary>

使用 extension/include/exclude 过滤器可避免解码无关成员。在合适的存储上，提高 `--workers` 可能有助于处理大量归档，但也会增加并发 I/O 与解压。提高大小或压缩比限制意味着你需要信任输入集合。

</details>

## 架构与源数据验证

每个结果都来自原始归档，并带有归档、成员、嵌套路径、记录定位符、匹配证据、结构化来源和执行路径。

| 路径 | 操作 | 正确性边界 |
| --- | --- | --- |
| **SCAN** | 直接流式读取符合条件的源成员。 | 基线引擎，无需索引。 |
| **INDEX** | 获取紧凑候选定位符，重新打开选定成员路径，用共享匹配器验证。 | 索引不会自行生成结果。 |
| **HYBRID** | 验证新鲜索引覆盖，并直接扫描改变、新增或未覆盖的归档。 | 不完整的生成状态不能隐藏源结果。 |

TUI 中按 **g** 切换 raw、exact、phone、email、entity。分组显示出现次数；Space 或 Enter 展开或折叠原始出现项而不丢弃它们。DETAIL 保留完整原始 `matched` 查询，只把真正参与该结果的组件视为证据；选择树节点时也显示已有归档/成员元数据。状态文件位于 `$XDG_STATE_HOME/zipsearch/state.json` 或平台本地默认目录。

## 安全模型

处理成员前检查条目数、成员及归档声明展开大小、压缩比、不安全路径、加密和嵌套深度。解析失败、损坏成员和不可读归档被隔离，其他归档继续运行。随机访问临时副本自动删除，读取时也独立限制大小。这些措施降低恶意输入风险，不能替代操作系统隔离。

## 限制

- 仅支持 ZIP 容器。
- 加密 ZIP 成员会被跳过；未实现密码输入。
- XLSX 处理读取工作表值，不会像电子表格应用一样处理格式或公式。
- SQLite 和 XLSX 处理会按上述说明创建临时数据。可选索引不是完整文本副本，可用
  `zipsearch index clean` 删除。
- 文本自动检测仅限 UTF-8 后备 CP1251；其他已知编码请使用 `--encoding`。
- 安全检查可降低恶意归档的风险，但不能代替对不可信输入进行操作系统级隔离。

## 历史

ZipSearch 是 `awerpars` 的精神续作；后者是早期的归档搜索实验。其有价值的思想在这里演化为更结构化的工程工具，具有源归档验证、受限处理和刻意保持可选的索引。

## 开发

```console
python -m pip install -e . pytest ruff build
pytest
ruff check .
python -m build
```

提交更改前请运行测试和 Ruff。贡献说明见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 仓库结构

```text
src/zipsearch/        包：引擎、搜索模式、CLI、渲染器、TUI
tests/                引擎、CLI、控制器和 PTY TUI 测试
benchmarks/           可复现 smoke 与生成数据集检查
CONTRIBUTING.md       贡献说明
LICENSE               MIT 许可证
```

## 许可证

采用 [MIT License](LICENSE) 发布。
