# 豆派原版教材备课工具包（textbook-lesson-engine）

> 技能内部名：`textbook-lesson-engine`｜仓库：`doupai-textbook-lesson-toolkit`
> GitHub：https://github.com/Dorris-Dai/doupai-textbook-lesson-toolkit ｜ Gitee（国内推荐）：https://gitee.com/dorrisdai/doupai-textbook-lesson-toolkit

把原版教材（Think 0—2、Power Up 0—3）的一个单元拆成讲次，并对齐课标、同步教材与中考，产出可直接上课的讲次教案、课件脚本、学生测评单与教具清单。

- 版本：1.0.0（见 `VERSION`）
- 默认按 **2 小时常规班课（120 分钟）** 排；赛课、公开课、1 对 1 按用户明说的时长另排
- 一讲只解决一件事：学生学完能做什么。所有内容必须能指回教材页，教材没有的句子不写

## 一、安装到哪

Skill 的加载目录按运行环境不同：

| 环境 | 安装路径 |
|---|---|
| macOS（豆包本地客户端） | `~/Library/Application Support/Doubao/Default/.doubao/agent_mode/workspace/.user_skills/textbook-lesson-engine/` |
| Linux 云主机 | `~/.doubao/agent_mode/workspace/.user_skills/textbook-lesson-engine/` |
| Windows | `%LOCALAPPDATA%\Doubao\Default\.doubao\agent_mode\workspace\.user_skills\textbook-lesson-engine\` |

装好后目录里应当直接看到 `SKILL.md`、`references/`，不要多套一层文件夹。

### 方式一：脚本安装（推荐）

```bash
git clone https://gitee.com/dorrisdai/doupai-textbook-lesson-toolkit.git
cd doupai-textbook-lesson-toolkit
bash install.sh
```

`install.sh` 会先备份已有同名目录（加时间戳后缀），再整目录复制过去；换机器时可直接重复执行。

Windows 用 `install.ps1`（右键「使用 PowerShell 运行」，或在 PowerShell 里 `powershell -ExecutionPolicy Bypass -File install.ps1`）。

### 方式二：手动安装

下载本仓库 zip → 解压 → 把整个文件夹放进上表对应路径，确认 `SKILL.md` 在第一层。

## 二、怎么用

装好后用自然语言直接下达任务，例如：

- “PU0 U2 第二讲怎么上？小班，八个孩子。”
- “把 Think 1 的这个单元拆成三次课，出一张讲次地图。”
- “按 40 分钟小班排一讲，出一讲教案和测评单。”
- “这套教材的讲次地图先做出来，再逐讲往下做。”

Skill 会按下列骨架产出：

1. **讲次地图**（Markdown 表：讲次｜教材页｜目标句｜任务｜产出）
2. **教案**（Word）：讲次信息、四维目标（含课标、中考两列对齐）、重点难点、流程表、板书、分层、三种意外应对
3. **课件**：套 `textbook-style-lesson-deck` 版式，一页一问，教材原文整页保留，备注四行
4. **测评单**（Word）：5—8 题全部出自本讲标签，含 1 道迁移题，附答案与错因
5. **教具清单**（Word）：采购／自制两栏，写规格数量、制作工序、用于哪一环、缺件替代

拆讲次默认 3—4 讲：L1 认词开口 → L2 句型问答应答 → L3 真实任务 → L4（可选）复习测评。判断标准是一讲结束学生交得出一个东西。

## 三、目录说明

| 路径 | 内容 |
|---|---|
| `SKILL.md` | 主文件。定位、拆讲次、原子标签、四维目标、120′ 流程、差异化、四件产物、交付自检 |
| `references/lesson-shapes.md` | 四种课型逐段骨架：常规 120′、赛课 20—30′、公开课 40—60′、1 对 1 40—60′、PU0/PU1 单节 40′ |
| `references/curriculum-alignment.md` | 课标语法项目／同步教材单元／中考题型与高中复现点三层对照，四维目标五列模板 |
| `references/power-up-0.md` | PU0 已提取的 U1—U3 单元原子标签、40 分钟单节 SOP、三讲样例 |

## 四、口径要点（速查）

- 拆讲次按教材模块切，不按页数均分；一讲一个落点，交得出东西才算讲完。
- 标签只做减法：一讲只取 6—8 个词、2—3 组句。
- 四维目标每维一句落点＋一条可观测证据，必须补“课标对应”和“中考·高中落点”两列；语法是重点，单列一个语法主项。
- 找不到同步对应就写“对应×年级××功能项，单元待核”，不编单元号。
- 时间相加等于课时；能量曲线“高—中—低—中—高—中—高—低”；每讲至少四种互动模式。
- 分层写 Support / Core / Challenge 各一句，不写“因材施教”这类空话。
- 教具先看活动再定件，一件只服务一个动作；能自制优先自制，采购件给关键词与规格，不编链接与库存。

## 五、运行依赖

本 Skill 只读教材 PDF 与生成 Word 文档，无 Python 依赖；生成 Word 时用平台自带能力或 `word` 技能即可。若项目里已有教材索引脚本（`原版教材PDF/建教材索引.py`），直接运行，无需另装。

## 六、注意

- 本仓库为教研内部资料，版权归豆派素养中心；对外分享前请按实际情况改写 `NOTICE.md` 的授权条款。
- 教材页码与语料未进仓库的册次，Skill 会写占位符（如 `P__`）并注明“页码待补”，不编造课文。
- 仓库只放方法与模板，不放具体讲次成品。

## 七、仓库与更新

两个平台内容自动同步，教师从哪个平台拉都一样：

- **GitHub（主仓库）**：https://github.com/Dorris-Dai/doupai-textbook-lesson-toolkit
- **Gitee（国内，免代理）**：https://gitee.com/dorrisdai/doupai-textbook-lesson-toolkit

每次向 GitHub `main` 分支 push，`.github/workflows/sync-domestic.yml` 会把分支与标签整份镜像到 Gitee。

**教师端更新只做两件事**：

```bash
git pull
bash install.sh
```

首次获取（Gitee，国内免代理）：

```bash
git clone https://gitee.com/dorrisdai/doupai-textbook-lesson-toolkit.git
cd doupai-textbook-lesson-toolkit
bash install.sh
```
