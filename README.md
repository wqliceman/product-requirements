# product-requirements

**产品需求分析与研发决策** · 中文 Codex Skill · [v1.1.0](https://github.com/wqliceman/product-requirements/releases/tag/v1.1.0) · [下载离线包](https://github.com/wqliceman/product-requirements/releases/download/v1.1.0/product-requirements-v1.1.0.zip) · [查看技能](skills/product-requirements/SKILL.md)

客户说“断线后把温度显示成零”，产品团队真正要解决的，可能是值班人员把过期读数当成了当前值。这个技能帮助团队查清现场问题，核实已有能力和竞品做法，决定哪些值得进入标准产品，再把决定写成研发、测试和运维能共同验收的场景。

可独立使用，也可以配合 [code-review-perf](https://github.com/wqliceman/code-review-perf)。两个技能通过需求编号、验收场景和证据交接，无需共享聊天记录或个人记忆。

## 三条原则

| 原则 | 实际决定什么 |
| --- | --- |
| 抓大放小 | 优先防止低频但不可逆的损失。小问题能局部解决就收尾，新增状态、开关和依赖要说明收益。 |
| 面向长期运行的产品 | 区分标准能力、交付配置和一次性服务。上线前想清楚老客户如何升级、失败后谁能发现和恢复、长期由谁维护。 |
| 用现场和竞品证据校正设计 | 查同一用户任务下的默认值、异常行为与恢复边界。关键事实带来源，资料不足时明确缺口，让对照结果真正影响方案。 |

**真实对照示例**　[配置保存成功，能否直接显示设备已生效？](skills/product-requirements/references/comparison.md) 用 AWS IoT Core 和 Azure IoT Hub 的官方文档拆解一条需求，给出四个验收反例和不适用条件。

## 安装

在 Codex 中粘贴下方请求。只需要产品分析时，保留第一项即可。两个仓库各自维护版本。

```text
使用 $skill-installer 安装以下两个用户级技能，按链接固定版本。
先检查已有同名技能，已安装的保留并报告版本，不要重复安装或覆盖本地改动。

https://github.com/wqliceman/product-requirements/tree/v1.1.0/skills/product-requirements
https://github.com/wqliceman/code-review-perf/tree/v1.0.1/skills/code-review-perf
```

在新对话中输入 `$product-requirements`，应看到“产品需求分析与研发决策”。如尚未刷新，重新打开 Codex。第一次可以直接试下面的例子。

```text
$product-requirements 操作员说断线后要把温度清零。现在接口保留原读数、
采样时间和失效标记，列表只显示数字。0 也可能是真实读数。
先只读分析，说明最小方案、不能破坏的行为和重连后的验收条件。
```

预期先识别旧值误读风险，区分真实零值、失效、连接恢复与数据恢复。见[完整示范](skills/product-requirements/references/example.md)。

## v1.1.0 · 让专项技能参与具体决定

**单装就能用。** 本版提供 [11 种专项协作方法](skills/product-requirements/references/collaboration.md)。主技能按问题读取当前环境可用的专项指引，没有配套技能时使用内置方法。没有后台调度器，也无需额外安装整套技能。对同一需求只交付一份结论。

| 你要解决的问题 | 按需使用的能力 |
| --- | --- |
| 客户是否真的需要，怎样验证 | 需求探索、用户研究、试验设计 |
| 现有能力能否解决，同类产品怎样处理 | 源码反推、竞品拆解 |
| 先做哪项，哪些留到以后 | 需求优先级、产品战略 |
| 怎样交付、验收、复评 | 操作流程、故事拆分、规格提取、代码评审 |

```text
$product-requirements 只读评估下版范围。R-12 已要求升级失败后原配置可用，
现在有一例疑似丢失。另有 60 位用户希望批量导入，尚无投入和收益估算。
请结合已有证据和可用专项技能，给出优先级、还需验证什么、哪种证据会改变排序。
```

先核实 R-12 的后果与已有保护。把批量导入列为独立候选，缺数时不填默认分。若要交给测试，使用[验收场景映射](skills/product-requirements/assets/requirements.md)保留原编号和反例。仅需快评时无需走完全部步骤。

**从 v1.0.0 升级**　已安装的同事用本版离线包完成校验和解压，在解压目录执行 `.\install.ps1 -Update` 即可。配套的 `code-review-perf` 无需重装。原有调用方式、需求编号、竞品取证和长稳原则继续适用。

## 日常使用

**需求快评**　一次只回答一个决策，证据充分时允许保持现状。

```text
$product-requirements 客户要求给每个站点增加独立重试开关。
结合当前工作树、既有配置和历史决策，判断真实问题、影响面和最小办法。
按相同工况核对可比产品的官方资料，附来源，说明哪些做法值得沿用。
只给结论和改变结论所需的证据，先不改文件。
```

**从零立项**　先找值得验证的问题，避免把单个客户的办法固化进通用产品。

```text
$product-requirements 我们准备做跨站点告警通知。请先梳理值班人员的真实任务、
现有替代办法和同类产品的失败处理，提出最小可验证范围。
明确什么结果支持继续，什么结果应该停止，哪些指标还要实测。
```

**从代码补需求**　已有文档优先沿用编号。在没有原规则时保留草案状态。

```text
$product-requirements 根据当前代码和测试补一份配置导入的增量 PRD 草案。
分别列出现状、已确认的规则和待决事项。覆盖旧配置、导入中断、重启恢复、
权限与回退。按可独立验收的任务分期，先在对话中给出评审交接单。
```

## 与 code-review-perf 怎么配合

| 阶段 | 谁来处理 | 团队拿到什么 |
| --- | --- | --- |
| 立项与方案 | `$product-requirements` | 调研证据、决定与理由、范围外事项、重评条件 |
| 开发前 | `$product-requirements` | 原需求号、成功和失败场景、长稳与兼容约束、未决项 |
| 开发后 | `$code-review-perf` | 对照同一编号检查实现、测试、性能证据和未覆盖风险 |
| 评审回流 | `$product-requirements` | 区分实现偏差、需求遗漏与新选择，保留原决策历史 |

例如团队已经确认“导入失败后旧配置仍可用”，可以交给同事下面这段请求。实际使用时补充版本、比较基准和材料位置。

```text
$code-review-perf 只读评审当前工作区的配置导入实现。按 R6 检查解析失败、
写入中断及重启后的行为。验证原配置是否仍可读取并实际生效，检查部分写入、
重复提交与资源占用。列出路径、反证、未验条件及最小回归建议。不连现场。
```

评审发现失败时保留 R6，沿原号记录偏差。需要放宽规则时，另行说明产品代价和批准状态。

## Windows 离线安装

从[发行页](https://github.com/wqliceman/product-requirements/releases/tag/v1.1.0)下载 ZIP 和同版本的 `SHA256SUMS`。进入下载目录后运行以下命令。已有解压目录时换一个空目录。

```powershell
$zip = 'product-requirements-v1.1.0.zip'
$line = Get-Content -LiteralPath .\SHA256SUMS | Where-Object { $_.EndsWith("  $zip") }
if (!$line -or (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne ($line -split '\s+')[0]) {
    throw '校验失败，请检查下载的文件和版本。'
}
Expand-Archive -LiteralPath $zip -DestinationPath .\product-requirements-v1.1.0
Set-Location .\product-requirements-v1.1.0
.\install.ps1
```

[安装脚本](install.ps1)只处理此技能，不联网。首次安装到 `~/.agents/skills/product-requirements`。遇到已有入口会停止。确认升级或回退时在目标版本解压目录内运行 `.\install.ps1 -Update`，脚本沿用原位置并把旧版存入相应的 `skill-backups`。支持识别 `$CODEX_HOME/skills`，默认是 `~/.codex/skills`。发现两个同名入口时先核实本地差异。

其他平台或无法运行脚本时，可将整个 [skills/product-requirements](skills/product-requirements/) 复制到用户目录 `~/.agents/skills/`，或复制到项目根目录的 `.agents/skills/`。二选一。卸载时将该文件夹移至扫描目录之外。离线包只包含本技能，搭档可从[单独的发行页](https://github.com/wqliceman/code-review-perf/releases/tag/v1.0.1)获取。

## 维护与复验

- [竞品对照与取舍](skills/product-requirements/references/decisions.md) · [长稳与存量兼容](skills/product-requirements/references/operations.md)
- [需求与验收模板](skills/product-requirements/assets/requirements.md) · [评审交接单](skills/product-requirements/assets/review-handoff.md)
- [20 个行为场景](skills/product-requirements/evals/requirements-scenarios.json)可用于版本复验。在独立对话中只给技能和 prompt，再用 check 评估结果。场景清单本身不代表测试通过。

团队复盘时同时记录技能版本、产品提交号和验证环境。默认只分析，明确要求才写文件或实施。没有外部资料时标注未核实，未授权时不连接真实设备。
