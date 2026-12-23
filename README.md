# 学校报告撰写与排版

`school-report-writer` 是一个中文 Agent Skill，适合写实验报告、课程设计报告和实训报告。把学校的 Word 模板、教师批注和项目资料交给 Agent，它会在模板副本上撰写或排版，保留封面、评分表和签字栏。

已有正文时，可以只改格式。实验记录不全时，技能会把理论预期、仿真结果和实测数据分开写，标出还需要补测的项目。

[下载技能包](https://github.com/Ych-2005/school-report-writer/releases/latest/download/school-report-writer.zip) · [所需依赖](#所需依赖) · [使用示例](#使用示例) · [技能说明](skills/school-report-writer/SKILL.md) · [MIT 许可证](LICENSE)

## 在 Codex 中安装

三种安装方式任选一种。只在一门课里用，可以装到课程项目里。想在多个项目中复用，可以装到个人目录。

### 让 Agent 安装

在课程项目里打开 Agent，确认它可以访问 GitHub 并写入项目文件，然后发给它这段话。

```text
请把 school-report-writer v1.0.1 安装到当前 Codex 项目。
从 https://github.com/Ych-2005/school-report-writer/releases/download/v1.0.1/school-report-writer.zip 下载技能包。
解压后把整个 school-report-writer 文件夹放进项目根目录的 .agents/skills/ 下。
如果已经有同名目录，先告诉我，不要覆盖。
安装后检查 SKILL.md、LICENSE、agents/openai.yaml 和 references/ 下的两份文档，告诉我安装路径。
```

如果 Codex 提供了 [`$skill-installer`](https://github.com/openai/skills/blob/main/skills/.system/skill-installer/SKILL.md)，也可以让它从 GitHub 安装到个人技能目录。这个安装器使用 Python 3。

```text
$skill-installer 请将这个技能安装到我的个人技能目录，供各个项目使用。
https://github.com/Ych-2005/school-report-writer/tree/v1.0.1/skills/school-report-writer
```

### 用 GitHub CLI 安装

先用 `gh skill install --help` 确认本机的 [GitHub CLI](https://cli.github.com/manual/gh_skill_install) 支持该命令。需要登录时运行 `gh auth login`。在课程项目的 Git 仓库中执行以下命令。

```sh
gh skill install Ych-2005/school-report-writer school-report-writer --agent codex --scope project
```

这条命令默认安装最新发布版。要安装到个人目录，把 `--scope project` 换成 `--scope user`。要指定版本，把仓库名后面的 `school-report-writer` 换成 `school-report-writer@v1.0.1`。

### 手动解压安装

1. 下载 [school-report-writer.zip](https://github.com/Ych-2005/school-report-writer/releases/latest/download/school-report-writer.zip)。如果从发布页下载，请在 Assets 中选这个文件，跳过 `Source code`。
2. 解压后，找到直接包含 `SKILL.md` 和 `LICENSE` 的 `school-report-writer` 文件夹。
3. 把整个文件夹复制到项目根目录下的 `.agents/skills/`，或个人主目录下的 `~/.agents/skills/`。如果目标目录不存在，先创建它。

### 检查安装结果

在项目中打开新的 Codex 会话，在 CLI 或 IDE 扩展里输入 `$` 查找 `school-report-writer`。如果找不到，先核对[技能目录](https://learn.chatgpt.com/docs/build-skills)，再重启 Codex。以项目安装为例，入口文件应位于 `.agents/skills/school-report-writer/SKILL.md`，解压时容易多套一层同名文件夹。

## 所需依赖

技能包包含写作指引、参考资料、界面配置和 MIT 许可证。手动安装只需解压，使用时需要支持 Agent Skills 的客户端。技能本身没有可执行脚本，也不要求安装 Python 或 Node.js。

处理文件时，优先使用 Agent 已有的工具。缺少某项功能时，再按任务选择相应的工具。

| 任务 | 可用工具 |
| --- | --- |
| 根据文字材料整理提纲、撰写正文 | Agent 能读取你提供的材料即可 |
| 编辑 Word 模板，另存为可编辑的 `.docx` | Word 文档工具，或 Python 3 搭配 [python-docx](https://python-docx.readthedocs.io/en/latest/) |
| 从 `.xlsx` 读取实验数据 | 电子表格工具，或 Python 3 搭配 [openpyxl](https://openpyxl.readthedocs.io/en/stable/) |
| 刷新目录、页码和交叉引用 | 用桌面版 Word [更新域](https://support.microsoft.com/en-us/word/update-fields)。Windows 上也可以通过 Word COM 自动处理 |
| 逐页检查版式或导出 PDF | 桌面版 Word 或 [LibreOffice Writer](https://help.libreoffice.org/latest/en-US/text/shared/guide/convertfilters.html)，以及模板指定的字体 |

如果学校用 Word 验收，建议最后在 Word 里打开成品，核对目录页码、跨页表格和图题。缺少宋体、黑体等模板字体时，替换字体可能改变换行和分页。

## 使用前准备

- 有学校模板时，提供原始 Word 文件和教师批注。没有模板时，技能会参考[中文 Word 排版规则](skills/school-report-writer/references/word-layout.md)。
- 写实验或课程设计报告时，尽量提供同一版本的代码、日志、截图和测量记录。资料来自不同版本时，注明每份记录对应的版本，便于核对结论。可参阅[内容证据与案例](skills/school-report-writer/references/report-cases.md)。

## 使用示例

把模板、任务书和实验记录放进项目，按实际文件名修改下面的请求。

> $school-report-writer 请用《实验报告模板.docx》的副本整理《全加器实验记录.xlsx》。根据真值表写出理论预期，把实测结果单独列在表里。没有测到的数据标成“待补测”。保留教师评语和签字栏，检查图表题注与分页，交付可编辑的 Word 文档。

如果只需要调整排版，可以限定修改范围。

> $school-report-writer 请按教师批注调整《课程设计报告.docx》的标题、行距和题注，更新目录与页码。保留正文措辞、封面和评分表，另存为新文件。
