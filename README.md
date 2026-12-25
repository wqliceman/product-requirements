# product-requirements

**产品需求分析与研发决策** · Product Requirements · 当前源码 v1.1.4 · [最新发行版](https://github.com/wqliceman/product-requirements/releases/latest) · [查看技能](skills/product-requirements/SKILL.md)

客户说“断线后把温度显示成零”，产品团队真正要解决的，可能是值班人员把过期读数当成了当前值。这个技能帮助团队查清现场问题，核实已有能力和竞品做法，决定哪些值得进入标准产品，再把决定写成研发、测试和运维能共同验收的场景。

可独立使用，也可以配合 [code-review-perf](https://github.com/wqliceman/code-review-perf)。两个技能通过需求编号、验收场景和证据交接，无需共享聊天记录或个人记忆。

[安装](#安装) · [验证安装](#验证安装) · [升级和回退](#升级和回退) · [日常使用](#日常使用) · [双技能配合](#与-code-review-perf-怎么配合)

## 三条原则

| 原则 | 实际决定什么 |
| --- | --- |
| 抓大放小 | 优先防止低频但不可逆的损失。小问题能局部解决就收尾，新增状态、开关和依赖要说明收益。 |
| 面向长期运行的产品 | 区分标准能力、交付配置和一次性服务。上线前想清楚老客户如何升级、失败后谁能发现和恢复、长期由谁维护。 |
| 用现场和竞品证据校正设计 | 查同一用户任务下的默认值、异常行为与恢复边界。关键事实带来源，资料不足时明确缺口，让对照结果真正影响方案。 |

**真实对照示例**　[配置保存成功，能否直接显示设备已生效？](skills/product-requirements/references/comparison.md) 用 AWS IoT Core 和 Azure IoT Hub 的官方文档拆解一条需求，给出四个验收反例和不适用条件。

沿用周报和历史记录的原编号，分清原约定修复、补充验收和新增承诺。交接时写清确认终点、目标制品和仍受限的交付范围。

## 安装

### WorkBuddy 和其他客户端

同一个客户端只装一份。先在「已安装」中查找 `product-requirements` 或「产品需求分析与研发决策」，已有个人修改时先备份。两个包使用相同的参考文档、模板和复验场景，无需运行安装脚本。

| 客户端 | 下载最新版 | 安装步骤 |
| --- | --- | --- |
| WorkBuddy 桌面端 | [product-requirements-workbuddy.zip](https://github.com/wqliceman/product-requirements/releases/latest/download/product-requirements-workbuddy.zip) | 在「专家·技能·连接器」→「技能」→「添加技能」→「上传技能」选择 ZIP，在「已安装」中确认已启用。 |
| Codex 及其他支持 Agent Skills 的客户端 | [product-requirements.zip](https://github.com/wqliceman/product-requirements/releases/latest/download/product-requirements.zip) | 解压后将 `product-requirements` 整个文件夹放入客户端的用户技能目录。Codex 可用 `~/.agents/skills/`。 |

Windows 上也可手动安装 WorkBuddy 专用包。解压到 `%USERPROFILE%\.workbuddy\skills\`，确认入口为 `product-requirements\SKILL.md`，打开已安装列表核对。界面导入和手动解压任选其一。

新建对话，选择技能或直接发送下面的问题。下文示例中的 `$` 前缀是 Codex 的调用方式，其他客户端可直接点名技能。

```text
请用 product-requirements，参考 references/operations.md。任务已关闭，收货人却说没收到。先给我两条只读核实办法，别改文件。
```

应区分任务关闭与实际签收，说明怎样用同一笔业务记录核对凭证。 若资料无法读取，请检查目录是否多套了一层。可从[同一发行页](https://github.com/wqliceman/product-requirements/releases/latest)下载 `SHA256SUMS`，用 `Get-FileHash 文件名 -Algorithm SHA256` 核对对应行。不要把源码包或带版本号的脚本安装包上传到 WorkBuddy。

[WorkBuddy 安装说明](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) · [Agent Skills 规范](https://agentskills.io/specification)

### Codex 双技能固定版本安装

下列固定版本命令和校验值对应已发布的安装包。使用本地源码时，以 `skills/product-requirements/SKILL.md` 中的版本为准，核对本地修改后从仓库根目录执行 `.\install.ps1 -Update`。

两个技能独立发布，只装一个也能使用。以下方式任选一种，每台电脑执行一次。已在项目里安装过时，先检查项目目录，避免与用户级入口重复。已有旧版请看[升级和回退](#升级和回退)，无需先卸载。

| 使用场景 | 安装方法 |
| --- | --- |
| 直接把提示词发给同事 | [在 Codex 中安装](#在-codex-中安装) |
| 已有 Node.js 和 Git | [用 npx 安装](#用-npx-安装) |
| Windows 电脑，无需 Node.js 或 Git | [PowerShell 在线安装](#powershell-在线安装) |
| macOS 或 Linux，已有 Git | [用 Git 安装](#用-git-安装) |
| 内网或离线电脑 | [下载离线包](#下载离线包) |
| 只想在某个项目启用 | [手动复制](#手动复制) |

### 在 Codex 中安装

复制下面整段到新电脑的 Codex 对话框。只装一个时，保留对应的链接。

```text
使用 $skill-installer 从下面的 GitHub 链接安装用户级技能，按链接固定版本。
先检查用户目录和当前项目，已有同名技能就跳过并报告版本，不覆盖个人修改。
安装完整目录，完成后核对技能名称、版本、路径和加载状态，不修改业务项目。

https://github.com/wqliceman/product-requirements/tree/v1.1.3/skills/product-requirements
https://github.com/wqliceman/code-review-perf/tree/v1.0.4/skills/code-review-perf
```

### 用 npx 安装

适合首次安装。在终端运行需要的那一行，两行都执行就装齐。命令使用 [Skills CLI](https://github.com/vercel-labs/skills)，`-g` 安装到当前用户，`-a codex` 指定 Codex，`-y` 自动确认。**已有同名目录或个人修改时请跳过该行。** Windows 若限制 `npx.ps1`，可将行首改成 `npx.cmd`。

```sh
npx -y skills@1.11.0 add https://github.com/wqliceman/product-requirements/tree/v1.1.3/skills/product-requirements -g -a codex -y
npx -y skills@1.11.0 add https://github.com/wqliceman/code-review-perf/tree/v1.0.4/skills/code-review-perf -g -a codex -y
```

### PowerShell 在线安装

在 Windows PowerShell 5.1 或 PowerShell 7 中粘贴整段。按固定版本从本页列出的两个公开仓库下载 ZIP，校验通过后调用各自的安装脚本。已存在的用户级目录会跳过。只装一个时，删除另一个技能的 `@{ Name = ... }` 行。

```powershell
$packages = @(
    @{ Name = 'product-requirements'; Tag = 'v1.1.3'; SHA256 = '4e5aaeea0a70c2729296cc0a3af071cdf3bc7e8ecc434446b2d8dd2cce1a03ab' }
    @{ Name = 'code-review-perf'; Tag = 'v1.0.4'; SHA256 = '4eadbde091d66c0117e2c049784b7066faab40502a2603c91f0b2cd6b899d44a' }
)
$work = New-Item -ItemType Directory -Path (Join-Path $env:TEMP ([guid]::NewGuid().ToString()))
$codexDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$HOME\.codex" }
foreach ($pkg in $packages) {
    $name = $pkg.Name
    $tag = $pkg.Tag
    if ((Test-Path -LiteralPath "$HOME\.agents\skills\$name") -or (Test-Path -LiteralPath "$codexDir\skills\$name")) {
        Write-Output "已有 $name，跳过"
        continue
    }
    $zip = "$work\$name-$tag.zip"
    $url = "https://github.com/wqliceman/$name/releases/download/$tag/$name-$tag.zip"
    Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile $zip -ErrorAction Stop
    if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne $pkg.SHA256) { throw "$name 校验失败" }
    Expand-Archive -LiteralPath $zip -DestinationPath "$work\$name" -ErrorAction Stop
    & "$work\$name\install.ps1"
}
```

### 用 Git 安装

在 macOS 或 Linux 的 Bash、Zsh 中粘贴整段。只装一个时，在 `for item in` 后保留对应的 `名称:版本`。脚本检出指定标签，只复制技能目录，跳过已有入口。

```sh
(
  set -eu
  dest="$HOME/.agents/skills"
  tmp=$(mktemp -d)
  for item in product-requirements:v1.1.3 code-review-perf:v1.0.4; do
    name=${item%:*}
    tag=${item#*:}
    if [ -e "$dest/$name" ] || [ -L "$dest/$name" ] || [ -e "${CODEX_HOME:-$HOME/.codex}/skills/$name" ]; then
      echo "已有 $name，跳过"
      continue
    fi
    git clone --quiet --depth 1 --branch "$tag" "https://github.com/wqliceman/$name.git" "$tmp/$name"
    test -f "$tmp/$name/skills/$name/SKILL.md"
    mkdir -p "$dest"
    cp -R "$tmp/$name/skills/$name" "$dest/"
    echo "已安装 $name $tag"
  done
)
```

### 下载离线包

在能访问 GitHub 的电脑上按行下载，再把每行的两个文件放在各自的文件夹内带到目标电脑。**两个校验文件都叫 `SHA256SUMS`，请分开保存。**

| 技能 | 发行包 | 校验文件 |
| --- | --- | --- |
| 需求分析 | [product-requirements-v1.1.3.zip](https://github.com/wqliceman/product-requirements/releases/download/v1.1.3/product-requirements-v1.1.3.zip) | [SHA256SUMS](https://github.com/wqliceman/product-requirements/releases/download/v1.1.3/SHA256SUMS) |
| 代码评审 | [code-review-perf-v1.0.4.zip](https://github.com/wqliceman/code-review-perf/releases/download/v1.0.4/code-review-perf-v1.0.4.zip) | [SHA256SUMS](https://github.com/wqliceman/code-review-perf/releases/download/v1.0.4/SHA256SUMS) |

在 Windows 上进入对应文件夹，运行以下命令。每个文件夹内只放一个发行包和它的校验文件。升级时将最后一行改为 `& "$folder\install.ps1" -Update`。

```powershell
$zip = @(Get-ChildItem -File -Filter '*.zip')
if ($zip.Count -ne 1) { throw '请在只含一个发行包的文件夹内运行' }
$zip = $zip[0]
$line = Get-Content -LiteralPath .\SHA256SUMS | Where-Object { $_.EndsWith("  $($zip.Name)") }
if (!$line -or (Get-FileHash -LiteralPath $zip.FullName -Algorithm SHA256).Hash -ne ($line -split '\s+')[0]) {
    throw '校验失败，请检查技能名和版本'
}
$folder = Join-Path $PWD $zip.BaseName
if (Test-Path -LiteralPath $folder) { throw '解压目录已存在，请使用新目录' }
Expand-Archive -LiteralPath $zip.FullName -DestinationPath $folder -ErrorAction Stop
& "$folder\install.ps1"
```

### 手动复制

如果电脑不允许运行安装脚本，解压后把 `skills/` 下的整个技能文件夹复制到下表中的一个位置。保留内部的 `SKILL.md`、`agents/`、`references/` 等文件。不要把整个仓库放进扫描目录。

| 范围 | 放置技能文件夹的位置 |
| --- | --- |
| Windows 当前用户 | `%USERPROFILE%\.agents\skills` |
| macOS / Linux 当前用户 | `~/.agents/skills/` |
| 仅当前项目 | `<项目根目录>/.agents/skills/` |

例如用户级安装后的入口应是 `~/.agents/skills/product-requirements/SKILL.md` 或 `~/.agents/skills/code-review-perf/SKILL.md`。已有同名文件夹时先移出扫描目录备份。无需复制其他电脑的登录信息或整个 Codex 配置。详见 [Codex 技能目录说明](https://developers.openai.com/codex/skills/)。

## 验证安装

打开新对话输入 `$`，确认每个已装技能只出现一次。也可以直接粘贴下面的请求。列表未刷新时重新打开 Codex。

```text
只读检查 product-requirements 和 code-review-perf 的实际加载路径、是否重复和 SKILL.md 中的 metadata.version。
使用本页固定发行包时，期望版本分别为 1.1.3 和 1.0.4。使用源码时按各自的 metadata.version 核对。只装了一个就只核对该项，不安装、不更新、不修改文件。
```

第一次使用可以试试下面的例子。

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

## 日常使用

```text
$product-requirements 沿用原需求编号，只读核对本轮交付计划。哪些已达到阶段目标，
哪些还要补证或等产品决定？把下一轮试点和本轮必交项分开，给出评审交接内容。
```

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

## 升级和回退

已安装旧版的电脑先核对个人修改。按[离线包说明](#下载离线包)校验目标版本并解压，在解压目录执行以下命令。只升级本技能时无需重新安装 `code-review-perf`。

```powershell
.\install.ps1 -Update
```

[安装脚本](install.ps1) 首次安装到 `~/.agents/skills/product-requirements`，升级时也识别 `$CODEX_HOME/skills`（默认 `~/.codex/skills`）。它会把原目录移入对应的 `skill-backups`，再整目录替换。脚本只更新用户级普通目录，项目安装或链接目录请按原方式维护。需要回退时，使用旧版解压目录执行同一命令，或将当前技能移出扫描目录后把备份恢复到原位置。

## 维护与复验

当 `main` 上的 `skills/product-requirements/SKILL.md` 中 `metadata.version` 递增时，[发布工作流](.github/workflows/release.yml)会创建对应的 `vX.Y.Z` 标签和 [GitHub Release](https://github.com/wqliceman/product-requirements/releases/latest)，附原有带版本号的离线包、通用包、WorkBuddy 专用包和 `SHA256SUMS`。同版本跳过，降级或标签指向其他提交时停止。本页的双技能安装示例固定到已核验的版本，后续可从 Release 选择新版。

- [竞品对照与取舍](skills/product-requirements/references/decisions.md) · [长稳与存量兼容](skills/product-requirements/references/operations.md)
- [需求与验收模板](skills/product-requirements/assets/requirements.md) · [评审交接单](skills/product-requirements/assets/review-handoff.md)
- [31 个行为场景](skills/product-requirements/evals/requirements-scenarios.json)可用于版本复验。在独立对话中只给技能和 prompt，再用 check 评估结果。场景清单本身不代表测试通过。

团队复盘时同时记录技能版本、产品提交号和验证环境。默认只分析，明确要求才写文件或实施。没有外部资料时标注未核实，未授权时不连接真实设备。
