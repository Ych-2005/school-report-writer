# 学校报告撰写与排版

`school-report-writer` 是一个中文 Agent Skill，帮助你根据学校的 Word 模板、教师批注和项目资料，撰写或整理可编辑的实验报告、课程设计报告和实训报告。

[下载技能包](https://github.com/Ych-2005/school-report-writer/releases/latest/download/school-report-writer.zip) · [查看技能说明](skills/school-report-writer/SKILL.md) · [MIT 许可证](LICENSE)

## 在 Codex 中安装

如果你的 GitHub CLI 支持 `gh skill`，在目标项目的 Git 仓库中运行以下命令。

```sh
gh skill install Ych-2005/school-report-writer school-report-writer --agent codex --scope project
```

也可以手动下载上方的技能包，解压后将整个 `school-report-writer` 文件夹放进项目的 `.agents/skills/` 目录。确认 `.agents/skills/school-report-writer/SKILL.md` 存在，然后在项目中开启新的 Codex 会话。

## 使用示例

把模板、任务书和实验记录放进项目，按实际文件名修改下面的请求。

> $school-report-writer 请用《实验报告模板.docx》的副本整理《全加器实验记录.xlsx》。根据真值表写出理论预期，把实测结果单独列在表里。没有测到的数据标成“待补测”。保留教师评语和签字栏，检查图表题注与分页，交付可编辑的 Word 文档。

如果已经写好正文，可以只做排版。

> $school-report-writer 请按教师批注调整《课程设计报告.docx》的标题、行距和题注，更新目录与页码。保留正文措辞、封面和评分表，另存为新文件。

## 使用前准备

- **有学校模板时**，提供原始 Word 文件和教师批注。没有模板时，技能会参考[中文 Word 排版规则](skills/school-report-writer/references/word-layout.md)。
- **涉及实验数据时**，提供对应版本的代码、日志、截图或测量记录。技能会区分理论值、仿真结果和实测数据，并标出缺失项。可参阅[内容证据与案例](skills/school-report-writer/references/report-cases.md)。
- **需要交付文档时**，运行环境需具备相应的 Word 文档编辑和渲染工具。技能包只包含写作指引、界面配置和参考资料。目录刷新、分页预览和 PDF 导出取决于本机工具与字体。
