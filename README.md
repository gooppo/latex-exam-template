# 期末考试试卷 LaTeX 模板

自用的高校期末考试试卷模板，基于 `ctexart` + `exam-zh` 组装，XeLaTeX 编译输出 A4 打印版试卷，用于日常出卷与学生版/教师版（含答案）发布。

Chinese final-exam paper LaTeX template built on ctexart and exam-zh: automatic score totals, choice / fill-in / short-answer / calculation questions, and one-switch student & teacher versions.

## 特性

- 页面外框、试卷抬头、统分表、页脚“第 x 页/共 x 页”自动排版
- 分值自动统计：每题 `points` 自动累加为大题总分与卷面总分，两遍编译后写入统分表
- 题型齐备：选择题（`choices`）、填空题（`\fillin`）、简答/计算（`problem` + `solution`）
- 大题模式与无大题模式自动切换（`\examsection` 有无均可）
- 学生版 / 教师版一键切换，答案、解答随之显隐

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `exam-template.tex` | 模板源文件（学生版），出卷母版 |
| `exam-template.pdf` | 编译结果预览 |
| `exam-template-guide.md` | 使用说明：结构、配置项、示例与常见问题 |


## 学生版 / 教师版

在 `exam-template.tex` 的答案开关块中切换：

- `\showanswersfalse`：学生版，隐藏答案与解答
- `\showanswerstrue`：教师版，显示选择题括号答案、填空答案与参考解答

## 文档

详细的结构说明、配置项含义与使用示例见 [exam-template-guide.md](exam-template-guide.md)。

## AI 生成说明

本仓库的 LaTeX 模板代码、示例题目与使用文档由 AI 辅助生成，并经人工检查与 XeLaTeX 实际编译验证。

- 模板本身可直接用于日常出卷，欢迎按需修改；
- 示例题目、参考答案与给分描述仅为排版与功能演示，不对应真实考试内容；
- 正式使用前请自行审校题目、分值配置与版面效果，并替换为实际试题。

## 依赖

TeX Live 2025/2026，需包含 `ctex`、`exam-zh-question`、`exam-zh-choices`、`exam-zh-math`、`geometry`、`fancyhdr`、`lastpage`、`tikz`、`tikzpagenodes` 等宏包。
