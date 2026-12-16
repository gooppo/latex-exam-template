# 期末考试试卷 LaTeX 模板 使用说明

## 1 模板概述与适用场景

### 1.1 模板是什么

本模板是一套**单文件**的中文期末考试试卷排版方案，基于 `ctexart` 文档类 + `exam-zh` 系列宏包实现，输出 A4 双面可打印试卷。核心特征：

| 特征 | 说明 |
| --- | --- |
| 页面外框 | 每页自动绘制 1.5pt 边框，位置对应 Word 表格单元格边距 |
| 试卷抬头 | 标题、课程/日期、考生信息、统分表、考生注意事项自动排版 |
| 自动计分 | 每道题 `points` 自动累加为大题总分、卷面总分，写入统分表与大题标题 |
| 双模式 | 有大题（`\examsection`）与无大题两种结构，自动切换计分单元与评分框位置 |
| 题型覆盖 | 选择题（`choices`）、填空题（`\fillin`）、简答题/计算题（`problem` + `solution`） |
| 学生版/教师版 | 一个开关控制答案、解答的显示与隐藏 |
| 自动页码 | 页脚“第 x 页/共 x 页”，总页数自动读取 |

### 1.2 适用场景

**适合**
- 高校期末/期中纸笔考试试卷（A4，中文）
- 需要“得分/评卷人”小表、统分表的正式考试
- 同一份题目需要同时输出学生版与教师版
- 题型混合（选择 + 填空 + 简答 + 计算）

**不适合**
- 需要双栏排版、答题卡分离式试卷
- 超大题量（统分表固定 7 个大题列，无大题模式超过 7 道题需改表结构，见 §3.8）
- 非中文试卷、或必须使用 `exam-zh.cls` 官方类文件的场景（本模板用模块宏包自行组装）

### 1.3 结构约定

模板自上而下分三段，**只应修改第二、三段**：

```
一、样式与版式（% 一、样式与版式 至 \examheader 定义结束）  ← 一般不动
二、试卷信息（% 二、试卷信息 小节）                        ← 改标题/课程/日期
三、正文（\begin{document} 之后至 \end{document}）         ← 写题目
```

## 2 核心功能模块说明

| 模块 | 定义位置 | 作用 | 是否需手动调用 |
| --- | --- | --- | --- |
| 页面外框 | `\AddToHook{shipout/background}`（页面外框代码块） | 每页绘制 1.5pt 边框 | 自动 |
| 页脚页码 | `\fancyfoot[C]`（页脚设置块） | “第 x 页/共 x 页” | 自动 |
| 答案开关 | `\showanswersfalse/true`（答案开关块） | 控制答案/解答显隐 | 手动切换一次 |
| 题目样式 | 导言区的 `\examsetup{...}`（题目样式块） | 分值显示、填空线宽度等 | 一次性配置 |
| 自动计分 | “分值统计与统分表”块（`\ExplSyntaxOn` 至 `\ExplSyntaxOff`） | 累加 `points` → 大题总分 → 卷面总分 | 自动 |
| 统分表 | `\makescoretable` | 题号/题分/得分/累分人 | 由 `\examheader` 调用 |
| 评分框 | `\scorebox` | 每题/每大题的“得分/评卷人”小表 | 大题模式由 `\examsection` 调用；无大题模式自动 |
| 大题标题 | `\examsection{标题}{说明}`（“大题标题与答题空白”块） | 中文序号 + 自动总分 + 评分框 + 题号归 1 | 手动写在正文 |
| 题目环境 | `question`/`problem`/`solution`（exam-zh） | 选择/填空/简答/计算 | 手动写在正文 |
| 选择题环境 | `choices`（exam-zh-choices） | A/B/C/D 四列自适应选项 | 手动写在 `question` 内 |
| 答题空白 | `\answerspace`（“大题标题与答题空白”块） | 学生版留白，教师版隐藏 | 手动，按需 |
| 试卷抬头 | `\examheader` | 标题 + 信息行 + 统分表 + 注意事项 | 在正文开头调用一次 |

**计分数据流**（理解这条链路即可排查绝大多数分值问题）：

```
\begin{question}[points = 3] / \begin{problem}[points = 12]
        ↓ 包装函数读取 points（`\__examzh_question_begin:nn` 重定义处）
当前大题累加器 g__exam_current_section_points_int
        ↓ \examsection 或每题开始/结束时结算
本轮总分列表 g__exam_current_totals_clist
        ↓ 文档结束写入 .aux：\examAllSectionTotals{12,8,8,12}
下一次编译 \AtBeginDocument 读回 → 统分表 + 大题标题
```

---

## 3 配置项详细说明

> “默认值”一列中，**加粗**为模板当前取值；括号内为上游宏包默认值，供对照。

### 3.1 文档类与页面

| 参数 | 含义 | 可选值 | 默认值 | 影响范围 |
| --- | --- | --- | --- | --- |
| `UTF8` | 源文件编码声明 | `UTF8` | **`UTF8`** | 全文中文能否正确识别 |
| `a4paper` | 纸张 | `a4paper`、`a5paper`、`letterpaper` | **`a4paper`** | 所有页面尺寸与外框 |
| `zihao` | 正文字号 | `5`=五号、`-4`=小四、`4`=四号、`-3`=小三、`3`=三号等 | **`-4`（小四，12pt）** | 全文字号；改动会连锁影响行数、页数、分值表高度 |
| `\geometry{left}` | 左边距 | 任意长度 | **`25.2mm`** | 版心宽度、外框位置 |
| `\geometry{right}` | 右边距 | 任意长度 | **`19.3mm`** | 同上（左右不等宽为复刻原卷版式） |
| `\geometry{top}` | 上边距 | 任意长度 | **`23.9mm`** | 抬头起始位置 |
| `\geometry{bottom}` | 下边距 | 任意长度 | **`22mm`** | 页脚与下外框距离 |
| `\geometry{footskip}` | 页脚基线到版心底部距离 | 任意长度 | **`10mm`** | 页码位置 |
| `\geometry{headheight}` | 页眉高度 | 长度 | **`0pt`（不使用页眉）** | 改大需同步 `headsep` |

### 3.2 版式常量

| 参数 | 含义 | 可选值 | 默认值 | 影响范围 |
| --- | --- | --- | --- | --- |
| `\linespread` | 行距倍数 | 任意正数 | **`1.25`** | 全文行距、页数 |
| `\parindent` | 首行缩进 | 任意长度 | **`2em`** | 所有正文段落 |
| `\examtablewidth` | 信息行与统分表宽 | 长度 | **`450pt`** | 抬头两张信息表、统分表；应与外框宽度（约 480pt）留差 |
| 外框偏移 | 外框距版心 | 长度 | **`5.4pt`** | 外框 `\draw` 中的 `xshift`/`yshift` 偏移值 |
| 外框线宽 | 边框粗细 | 长度 | **`1.5pt`** | 打印观感 |
| `\examfont{字号}{行距}` | 局部字号设置 | 两个长度 | 按调用处 | 仅作用于被包裹内容 |
| 抬头标题 | 标题字号 | — | **18pt/22pt 黑体** | `\examheader` 中标题处的 `\examfont{18pt}{22pt}` |
| 抬头信息行 | 信息表字号 | — | **14pt/20pt** | `\examheader` 中课程/日期行与考生信息行的 `\examfont{14pt}{20pt}` |
| 页脚字号 | 页码字号 | — | **`\zihao{5}`（五号）** | `\fancyfoot[C]` 中的 `\zihao{5}` |

### 3.3 答案开关

| 参数 | 含义 | 可选值 | 默认值 | 影响范围 |
| --- | --- | --- | --- | --- |
| `\showanswersfalse` | 学生版：隐藏全部答案 | 二选一 | **学生版使用** | `exam-template.tex` |
| `\showanswerstrue` | 教师版：显示答案与解答 | 二选一 | **按需临时切换** | `exam-template.tex` 的答案开关块 |
| `paren/show-answer` | 选择题括号内答案 | `true`/`false` | 随开关 | 只影响 `\paren[...]` |
| `fillin/show-answer` | 填空横线答案 | `true`/`false` | 随开关 | 只影响 `\fillin[...]` |
| `solution/show-solution` | 解答显示方式 | `show-stay`（原位显示）、`hide`（隐藏） | 随开关 | 只影响 `solution` 环境 |
| `solution/show-qed` | 解答结束符 | `true`/`false` | **`false`** | 解答末尾是否画 QED 符号 |

### 3.4 题目环境通用键值

| 参数 | 含义 | 可选值 | 默认值 | 影响范围 |
| --- | --- | --- | --- | --- |
| `points` | 本题分值 | 正整数 | 无（上游默认 `0`，即不计分） | 自动计分；**只有 >0 才计入总分** |
| `question/show-points` | 选择题/填空题是否在题干前显示分值 | `auto`/`true`/`false` | **`auto`（不显示）** | 仅 `question` 环境 |
| `problem/show-points` | 简答/计算题是否显示分值 | `auto`/`true`/`false` | **`auto`（显示）** | 仅 `problem` 环境 |
| `problem/points-separate-par` | 分值是否单独成段 | `true`/`false` | **`false`** | 仅 `problem`，`true` 时分值单独一行 |
| `fillin/no-answer-type` | 学生版填空线后的标记 | `blacktriangle`、`counter`、`none` | **`none`** | 所有 `\fillin` 的视觉样式 |
| `fillin/width` | 填空线宽度 | 长度 | **`2.8cm`**（上游 `3em`） | 每行可容纳的填空数量、是否 Overfull |

> ⚠ **关键坑位**：`question` 与 `problem` 的 `show-points` 共用同一组内部开关。若把其中一个设为 `true`，另一个的 `auto` 会被覆盖，导致选择题/填空题重新出现“（3 分）”。改显示规则时**两个键必须同时设为 `auto`**（或同时 `true`/`false`）。

### 3.5 选择题（`choices` 环境）

在 `question` 内使用，选项以 `\item` 分隔：

```tex
\begin{question}[points = 3]
  题干内容 \paren[B]
  \begin{choices}
    \item 选项 A 内容
    \item 选项 B 内容
    \item 选项 C 内容
    \item 选项 D 内容
  \end{choices}
\end{question}
```

| 参数 | 含义 | 可选值 | 默认值 | 影响范围 |
| --- | --- | --- | --- | --- |
| `columns` | 选项列数 | `0`=自动、`1`~`4` | **`0`（自动）** | 单行/多行排布；长选项建议设 `1` 或 `2` |
| `label` | 选项标签格式 | 任意计数器格式 | **`\Alph*.`（A. B. C. D.）** | 标签编号样式 |
| `label-sep` | 标签与内容间距 | 长度 | **`.5em`** | 选项内部留白 |
| `label-pos` | 标签位置 | `auto`/`top-left`/`left`/`bottom` | **`auto`** | 多行选项时标签对齐方式 |
| `max-columns` | 自动列数上限 | 整数 | **`4`** | 限制自动排布的最多列 |
| `column-sep` | 列间距 | 长度 | **`1em`** | 选项横向间距 |
| `top-sep` / `bottom-sep` | 选项区上下额外间距 | 长度 | **`0pt`** | 与题干、下一题的间距 |
| `linesep` | 行间距（多行时） | 长度 | **`0pt plus .5ex`** | 多行选项的纵向疏密 |

配置方式（写在导言区 `\examsetup{}` 内或环境可选参数中）：

```tex
\examsetup{ choices/columns = 2 }              % 全局：两列
\begin{choices}[columns = 1] ... \end{choices} % 局部：单列
```

### 3.6 填空题与括号答案

| 命令 | 含义 | 参数 | 学生版表现 | 教师版表现 |
| --- | --- | --- | --- | --- |
| `\fillin[答案]` | 填空线 | 可选答案文本 | 空横线 | 横线上方显示答案 |
| `\fillin*[答案]` | 可断行填空线 | 同上 | 空横线（可换行） | 同上，答案可换行 |
| `\paren[答案]` | 题干括号 | 可选答案文本 | “（ ）” | “（ B ）” |
| `\paren*[答案]` | 宽括号 | 同上 | 更宽的空白括号 | 同上 |

### 3.7 试卷信息

| 参数 | 含义 | 可选值 | 默认值 | 影响范围 |
| --- | --- | --- | --- | --- |
| `\examtitle` | 整行标题（学校/学年/学期/卷别） | 任意文本，可含 `\\` | **“某某大学 20XX～20XX 学年第一学期考试（A 卷）”** | 抬头第一行；过长会换行 |
| `\examcourse` | 课程名称 | 任意文本 | **`XXXX`** | 课程名称下划线内容 |
| `\examdate` | 考试日期 | 任意文本 | **`20XX年XX月XX日`** | 考试日期下划线内容 |
| `\examsectionpointsformat` | 大题分值提示文字 | 带 `#1` 的宏体 | **`共#1分`** | 所有大题标题；可改 `本大题共#1分` |
| 统分表列数 | 固定 7 个大题列 | — | **7** | 见 §3.8 上限说明 |

### 3.8 计分与统分表参数

| 参数 | 含义 | 可选值 | 默认值 | 影响范围 |
| --- | --- | --- | --- | --- |
| `\c__exam_ordinal_clist` | 统分表中文序号序列 | `一`~`七` | **7 个元素** | 增加/减少大题列必须同步修改 |
| 统分表列宽 | 题号列/题分列/累分人列 | 长度 | **56pt / 41pt / 57pt** | 表格总宽，应与 `\examtablewidth` 匹配 |
| `\arraystretch`（表内） | 统分表行高 | 倍数 | **`1.7`** | 表格三行高度 |
| `\arrayrulewidth`（表内） | 统分表线宽 | 长度 | **`0.8pt`** | 表格观感 |
| 评分框尺寸 | “得分/评卷人”单元格宽 | 长度 | **2.4em / 3.6em** | 每题评分框大小 |
| 评分框线宽 | 评分框线宽 | 长度 | **`0.6pt`** | 小表观感 |
| `\examsection` 段前距 | 大题标题与上文间距 | 长度 | **10pt（页首 −11pt）** | 大题标题位置 |
| `\examsection` 段后距 | 标题与评分框/正文间距 | 长度 | **12pt / 18pt** | 大题标题与题目距离 |
| `\questionscore` 间距 | 无大题模式评分框前距 | 长度 | **2pt** | 题目与评分框距离 |
| `\answerspace{8cm}` | 学生版答题留白 | 任意长度 | **8cm（文末）** | 学生版页尾空白；教师版不占位 |

**统分表容量上限（重要）**：统分表固定 7 列。
- 大题模式：最多 7 个大题，多出的不会显示；
- 无大题模式：每题占用一列，**最多 7 道题**；第 8 题起会显示 `??` 或错位。
- 超出时的正确处理见 §5。

### 3.9 常用命令速查

| 命令 | 用途 |
| --- | --- |
| `\examsection{标题}{补充说明}` | 开新大题：中文序号 + 自动总分 + 评分框 + 题号归 1 |
| `\examheader` | 输出整套试卷抬头（正文开头调用一次） |
| `\newpage` | 手动分页（本模板不用“每题一页”的强制分页） |
| `\answerspace{长度}` | 学生版答题留白 |
| `\questionsetup{index = 1}` | 手动重置题号（`\examsection` 已自动做） |
| `\scorebox` | 输出“得分/评卷人”小表（一般无需手写） |

---

## 4 常见使用示例

### 4.1 示例 A：标准大题卷（四道大题，含选择题）

**目标**：选择 12 分 + 填空 8 分 + 简答 8 分 + 计算 12 分，共 40 分，学生版 3 页。

**输入**（正文段，即 `\begin{document}` 后的示例内容）：

```tex
\examsection{选择题}{每题 3 分}
\begin{question}[points = 3]
  若 $a = 2$，$b = 3$，则 $a + b$ 的值为 \paren[B]
  \begin{choices}
    \item 4
    \item 5
    \item 6
    \item 7
  \end{choices}
\end{question}
% …其余 3 道选择题同理，points 均为 3…

\examsection{填空题}{每空 2 分}
\begin{question}[points = 8]
  已知 $x + 2 = 5$，则 $x = $ \fillin[3]，$2x = $ \fillin[6]。\par
  又 $x^{2} = $ \fillin[9]，$x - 1 = $ \fillin[2]。
\end{question}

\newpage
\examsection{简答题}{}
\begin{problem}[points = 8]
  请简述制定一份工作计划时通常需要考虑的主要环节，并说明各环节的作用。
  \begin{solution}
    一般包括明确目标、梳理资源、划分步骤、安排时间与评估反馈等环节。
  \end{solution}
\end{problem}

\newpage
\examsection{计算题}{}
\begin{problem}[points = 12]
  已知数列 $\{a_n\}$ 的通项公式为 $a_n = 2n + 1$，
  求其前 $n$ 项和 $S_n$，并计算 $S_{10}$。
  \begin{solution}
    该数列为等差数列，首项 $a_1 = 3$，公差 $d = 2$，故
    \[ S_n = \frac{n(a_1 + a_n)}{2} = n^{2} + 2n . \]
  \end{solution}
\end{problem}
```

### 4.2 示例 B：无大题模式（每题独立评分框）

**目标**：不写 `\examsection`，3 道题，分值 10/20/30，共 60 分。

**输入**（删除全部 `\examsection` 行，正文改为）：

```tex
\begin{question}[points = 10]
  第一题题干……
\end{question}

\begin{question}[points = 20]
  第二题题干……
\end{question}

\newpage
\begin{problem}[points = 30]
  第三题题干……
  \begin{solution}
    参考解答……
  \end{solution}
\end{problem}
```

> 说明：无大题模式依赖 `\AtEndEnvironment` 自动放置评分框，**不要手动再写 `\scorebox` 或 `\questionscore`**，否则重复。

### 4.3 示例 C：教师版（答案全显示）

**目标**：同一份题目输出含答案的教师版。

**输入**：不改正文，只把 `exam-template.tex` 答案开关块中的 `\showanswersfalse` 改为 `\showanswerstrue`（参数说明见 §3.3）；确认答案无误后再改回 `\showanswersfalse`。

**效果**：编译两遍后，选择题括号显示 `B`/`C`/`C`/`D`，填空横线显示 `3`/`6`/`9`/`2`，简答与计算题下方显示“解答”，`\answerspace` 不再占位。教师版会覆盖 `exam-template.pdf`，需与学生版并存时先另存 PDF 再改回开关。

## 5 统分表超过 7 列时的正确扩展方式

统分表在 `\makescoretable` 中定义，扩展需要三处同步修改：

1. 序号序列（`\c__exam_ordinal_clist` 定义处）：`\clist_const:Nn \c__exam_ordinal_clist { 一, ..., 七 }` 增加“八、九…”；
2. 列格式（`\begin{tabular}` 的列说明）：把 `*{7}{...}` 改为实际大题数；
3. 表头与题分行（`\textbf{题号}` 与 `\textbf{题分}` 两行）：补齐 `\examordinal{8}`、`\examscorecell{8}` 等单元格。

三处数量必须一致，否则出现列错位。改完后连续编译两遍验证。
