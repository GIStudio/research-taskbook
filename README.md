# research-taskbook

把模糊的研究问题翻译成 AI 可执行的**任务书**——一个跨学科的 Agent Skill。

## 它解决什么问题

把一句模糊的想法（"绿地能不能缓解压力？""这篇论文能复现吗？"）直接丢给 AI，得到的通常是流畅但不可靠的长文。问题不在模型，在于**任务没有被翻译**。

research-taskbook 强制执行一次翻译：

```
模糊想法 → 追问澄清 → 子问题 → 原子任务（输入 / 输出 / 验收）→ 一次一小步
```

它只产出任务书和追问，**不代写研究内容**：红线直接写在任务书里——不编造数据与文献、不代写可提交的学术正文、不确定处显式标注。

## 适用与不适用

| 适用 | 不适用 |
| --- | --- |
| 模糊想法需要拆成可执行步骤 | 已经清晰的执行任务（直接做） |
| 想把某类任务沉淀成可复用模板 | 选题价值判断（评审问题） |
| 跨学科：实证 / 阐释 / 构建 / 复现 | 论文正文写作（研究者自己的工作） |

## 按交付物选装

| 任务 | 入口 | 交付物 |
|---|---|---|
| 模糊研究问题，需要给执行者一份规格 | `research-taskbook` | 任务书 |
| 给出一篇论文，要求解释内容 | `taskbook-interpret` | 有证据出处的精读笔记 |
| 核对该论文作者 | `taskbook-authors` | 学者档案与书目 |
| 为一篇论文准备复现 | `taskbook-reproduce` | 图表清单、数据方案与代码脚手架 |
| 要在组会讲解该论文 | `taskbook-slides` | 带讲者备注的论文汇报页 |

每个目录可独立使用。已安装 Metis 或其他受管的同名技能时，沿用该环境的规范源。给空缺入口安装本仓库版本，可任选上表一项并执行下面的命令。Qoder 可将目标根目录改为 `~/.qoder/skills`。

```sh
skill=taskbook-interpret
target="$HOME/.agents/skills"
mkdir -p "$target"
if [ ! -e "$target/$skill" ] && [ ! -L "$target/$skill" ]; then
  cp -R "skills/$skill" "$target/"
fi
```

## 文件结构

```
skills/
├── research-taskbook/              # 主技能：写任务书 + 引用预设
│   ├── SKILL.md                    # 工作流：澄清→形态判定→拆解→红线→输出
│   └── references/
│       ├── taskbook-template.md    # 任务书模板 + 验收标准写法对照表
│       ├── examples.md             # 实证/复现/质性 三种形态的最小示例
│       └── presets/                # 内置任务书预设（基础能力）
│           ├── interpret.md        # 解读文献 → 精读笔记.md
│           ├── authors.md          # 学术圈探索 → 学者档案.md + works.bib
│           ├── paper2ppt.md        # 文献 → PPT → 汇报.pptx
│           └── reproduce.md        # 复现数据与代码 → 计划 + 数据方案 + src/
├── taskbook-interpret/             # ↓ 四个可独立触发的执行技能
├── taskbook-authors/
├── taskbook-slides/
└── taskbook-reproduce/
```

## 内置任务书预设

四份高频任务书已内置，拿到论文 PDF 就能直接用，也是改写成自己学科版本的起点：

| 预设 | 产物 | 一句话说明 |
| --- | --- | --- |
| [interpret.md](skills/research-taskbook/references/presets/interpret.md) | 精读笔记.md | 八条结构化精读，含三类参考文献整理（主要引用 / 领域重要 / AI 补充待核实） |
| [authors.md](skills/research-taskbook/references/presets/authors.md) | 学者档案.md + works.bib | 作者机构、方向、代表作；不可得信息标「待核实」 |
| [paper2ppt.md](skills/research-taskbook/references/presets/paper2ppt.md) | 汇报.pptx | 中文组会汇报幻灯片，逐页演讲者备注，数字全部可溯源 |
| [reproduce.md](skills/research-taskbook/references/presets/reproduce.md) | 复现计划 + 数据方案 + src/ | 复现准备任务书；缺失数据逐条标注，禁止编造 |

## 设计原则

1. **追问优先于脑补**：材料不足时先问 ≤5 个会改变结构的问题
2. **模板因学科而异，拆法通用**：如实践行"问题形态判定"，不硬套单一骨架
3. **三要素闸门**：输入、输出、验收有一条不明确就继续拆
4. **一次一小步**：首份任务书只细写前两个原子任务
5. **红线内建**：AI 不做什么、人保留什么，写进每份任务书

## License

[MIT](LICENSE)
