# Programming Lab

面向课堂的 Python / IGCSE Pseudocode / AS Pseudocode 三模式编辑器。

**在线使用：<https://nic98.github.io/programming-lab/>**

直接进入：[IGCSE 0478](https://nic98.github.io/programming-lab/?mode=igcse) · [AS 9618](https://nic98.github.io/programming-lab/?mode=as) · [Python](https://nic98.github.io/programming-lab/?mode=python)

## 使用

- 在编辑器标题栏选择 Python、IGCSE Pseudocode 或 AS Pseudocode，再点击 **Run**。
- 点击标题栏 **+** 新增空白代码标签页；每种语言的标签页分别保存。单击标签切换，再次单击当前标签改名；双击任意标签也可改名。标签名就是 **Save** 使用的文件名，多个标签可左右滚动。
- 程序执行到输入语句时，在 **Console** 中输入并提交。
- **Ctrl / ⌘ S** 保存到当前浏览器；工具栏 **Save** 下载代码文件：伪代码为 `.txt`，Python 为 `.py`。
- 三个工作区分别保存源码、虚拟文件和测试。浏览器存储请配合文件备份使用。
- **Examples** 提供 16 组三种写法的核心示例、6 个 Python 扩展示例及 3 个 IGCSE 专题示例。
- 支持追踪、变量查看、虚拟文本文件、自动测试、全屏及拖动分栏。
- 光标位于行首缩进中时，**Backspace** 按四空格缩进级回退。**Full screen** 在小窗口中仅充满当前窗口；窗口已最大化时保留浏览器全屏。

## 编辑与工作区管理

- 点击代码左侧箭头折叠／展开代码块；底部 **Collapse all / Expand all** 一次折叠／展开全部。Python、IGCSE、AS 均支持，折叠后仍可编辑其他行。折叠仅改变显示：Check、Run、Save、Save All 和备份始终使用完整源码；查找、错误和 Trace 定位会展开对应内容。各标签的折叠状态在当前页面会话中分别保留，刷新后展开。
- 标题栏 **+** 创建空白标签，工具栏 **New** 和标签的 **⋯** 操作菜单已移除。**Open** 可一次选择多个 `.py`、`.txt`、`.pseudo` 文件，或选择 **Save All** 导出的 ZIP；每份代码进入新标签，已有内容保留，同名自动编号。
- 标签上的 **×** 关闭标签，拖动可排序。标签超过一行时，右侧箭头可展开为多行或折叠回单行；展开区有限高，可滚动，当前标签保持可见。每种语言保留最近 20 个关闭标签的数据，运行结果和撤销记录仅在本次页面会话中保留。
- **Save** 下载当前标签；**Save All** 将三种语言中所有打开标签的源码打包为一个 ZIP，保留标签名、课程和顺序，也可直接用系统解压读取。最多 1,000 个标签、每份源码 1 MB、源码合计 20 MiB。虚拟文件与测试请使用 **Workspace** 完整备份。
- **Find** 或代码区 **Ctrl / ⌘ F** 打开查找，**Replace** 展开替换。支持大小写、整词、打开查找时的选区范围、前后匹配；Replace all 显示数量，并能在代码区一次 Undo。按 **Escape** 收起工具栏。
- 编辑器底部 **Find / View** 在全屏中同样可用；可开关缩进辅助线、空白字符及伪代码块配对高亮，偏好自动保存。显示辅助不会修正或改变源码。
- 编辑停止约 0.6 秒后自动检查语法：错误位置显示**红色波浪线**，修正后自动消失。悬停红线显示小预览，自动避开错误行与光标行；点击、拖选或输入时收起。点击底部 **1 issue** 或在代码区按 **F8**，在编辑区底部展开完整说明，不遮挡代码，长说明可滚动。按 **Escape** 关闭说明并继续编辑。支持 Python、IGCSE 和 AS；当前先显示检查器发现的第一个问题，修复后继续检查。
- 自动检查不执行代码、不改变 Console 和运行结果；中文输入法组词及运行期间暂停。Python 首次准备需要稍候，之后复用后台检查环境。**Check** 仍可手动检查；检查或运行产生的错误卡和 Console 详情保留。
- **Workspace → Export backup** 下载 `.programming-lab.json`，包含三个语言的所有打开标签、源码、虚拟文件、测试、编辑位置和显示偏好，不包含运行结果或撤销记录。
- **Workspace → Import backup** 校验文件后展示预览，再点 **Add documents** 追加。已有内容保留，重名自动加编号；导入保持本机的主题、字号、分栏和显示偏好。备份文件上限 20 MiB，损坏或不支持的内容会报错，不会静默忽略。

## 旧作业与源码文件

新版使用 `cambridge.programming.lab.v3` 保存多个代码标签页。没有 v3 数据时，优先只读迁移同一浏览器、同一站点保存的 v2；没有 v2 时读取 v1。旧工作区代码恢复为对应语言的首个标签页，v2 / v1 旧键原值均保留，不涉及独立旧版 `pseudocode_editor.html` 的数据。切换语言或标签页不会转换代码。

新建伪代码文件分别命名为 `.igcse.txt` 和 `.as.txt`，Open 会自动选择课程；旧的 `.igcse.pseudo`、`.as.pseudo` 仍可导入。从 Python 打开普通 `.pseudo` 文件时可选择课程，未标注课程的普通 `.txt` 沿用当前语言。

Save 的伪代码文件是 UTF-8 纯文本，兼容 Mac TextEdit 和 Windows 记事本，保留中文、赋值箭头与多行代码。下载副本带编码标记和 Windows 换行，重新导入时自动处理；不会改写编辑区内容。

## 伪代码教学检查

IGCSE、AS 的 Check source、Run、Tests 统一要求关键字大写、四空格块缩进，以及每个执行块有执行语句。变量名、字符串和注释不强制大写；不提供 ELIF，请使用嵌套 IF。

两套伪代码的全部用户标识符均区分大小写：`num`、`Num`、`NUM` 是三个不同名称。变量、常量、参数、过程、函数，以及 AS 记录类型与字段，声明和使用时须保持相同拼写；NEXT 也须与 FOR 计数器名称完全一致。

递减循环须明确写负 STEP，其他非 +1 的等差步长也须写出；零步长或方向背离会报错。FOR 计数器在循环中不可直接或间接修改。需要自行更新时请使用 WHILE。

Format 可修复关键字大小写与缩进，不会改变用户标识符的大小写、补代码或猜步长。已有保存代码原样保留；名称大小写不一致时需自行修正。这些是本编辑器的课堂规范，不代表 Cambridge 只接受这一种排版。

## 离线使用与浏览器

下载本仓库的 `index.html`，即可在支持的桌面浏览器中本地打开。Python 运行环境、格式化器、示例和参考内容均已内嵌，无需 CDN。文件约 19 MB，首次打开在线版时请等待下载完成。

实时 Python 输入需要浏览器支持 JSPI，并通过页面实际的暂停/恢复检测。当前桌面 Chromium 已验证。Zen / Firefox 的兼容说明见页面 **Reference**；GitHub Pages 本身不会改变浏览器能力。不支持实时输入时，不调用 `input()` 的程序仍可运行。未完成真实 iPad / Safari 设备验收。

IGCSE 模式采用 0478 2026–2028 语法；AS 模式保留 9618 2027–2029 语法。Python 模式使用真实 CPython。课程差异、兼容写法与文件教学扩展见 Reference 和 [详细对比](pseudocode_comparison.md)。

## 内嵌依赖

Pyodide 314.0.7 / CPython 3.14.2、autopep8 2.3.2、pycodestyle 2.14.0。许可证与依赖说明见页面 **Reference**。

## 长语句续写

伪代码可在参数／数组括号内、逗号后或运算符后按 Enter 继续写。续行比该语句的起始行多四个空格，连续续行不会逐行加深。在已有长行中拆行会整理分隔空格，避免多出一格；Format、自动语法检查和 Run 使用一致规则。Python 继续遵循原生 Python 的换行规定。

## 数组整体赋值

IGCSE 与 AS 均支持先声明数组，再用方括号一次赋值。例如：

```text
DECLARE Marks : ARRAY[1:2, 1:3] OF INTEGER
Marks <- [[1, 2, 3], [1, 2, 3]]
OUTPUT Marks
OUTPUT Marks[2, 3]
```

第一行输出 `[[1, 2, 3], [1, 2, 3]]`，第二行输出 `3`。每个内层方括号表示一行。Variables 可按行展开查看各元素的下标，未赋值的位置显示 `UNINITIALISED`。大数组的预览会标出省略部分，Console 和 Tests 在输出限额内保留所有行。

行列数必须符合声明，元素须符合声明类型（INTEGER 可以赋给 REAL 元素）。声明的下界保持原样，数据按位置填入；不会变成 Python 的零基列表或共享行引用。一维数组也可用 `[70, 80, 90]` 整体赋值。

这是本工具的教学扩展，方括号初始化用于已声明数组的赋值右侧。Check、Run、Tests 和自动红线检查使用相同规则；Format 和 Enter 续行也支持此写法。仍可逐个元素赋值。


## AS 试卷附页函数

AS 模式支持 [9618/21 试卷附页第 2–4 页](https://www.cambridgeinternational.org/Images/673618-june-2024-insert-paper-21.pdf#page=2) 的 20 个函数。输入函数名前几个字母后按 **Ctrl / ⌘ Space** 查看补全，用 ↑ ↓ 选择，Enter 或 Tab 插入，Esc 关闭。详细用法见 **Reference → AS Pseudocode**。

- **字符串**　`LENGTH` 取长度，`LEFT`、`RIGHT`、`MID` 取子串。例如 `LEFT("Cambridge", 3)` 返回 `"Cam"`。LEFT 的第二个参数为 0 到字符串长度之间的整数，0 返回空字符串。IGCSE 模式保留 LEFT 作为教学扩展，对应的考纲写法是 `SUBSTRING("Cambridge", 1, 3)`。
- **字符与编码**　`TO_UPPER`、`TO_LOWER` 对 CHAR 或 STRING 转换大小写并保留类型。旧写法 `UCASE`、`LCASE` 在 AS 中仅处理 CHAR。`ASC` 和 `CHR` 在字符与 ASCII 码（0–127）间转换。CHAR 可赋给 STRING，长度为 1 的 STRING 也可赋给 CHAR。
- **数值与文本**　先用 `IS_NUM` 验证文本，再用 `STR_TO_NUM` 转为 INTEGER 或 REAL。支持带正负号的整数和小数，不接受指数写法。`NUM_TO_STR` 将数值转为文本。
- **日期**　`SETDATE(Day, Month, Year)` 创建日期，格式为 DD/MM/YYYY。`TODAY()` 取设备本地日期。`DAY`、`MONTH`、`YEAR` 分别取日、月、年。`DAYINDEX` 返回星期序号，周日为 1，周一为 2。
- **数值与文件**　`INT` 取整数部分，`RAND` 返回含 0 且不含上限的随机实数，`EOF` 判断以 READ 模式打开的文件是否已无下一行。
- **乘方**　AS 教学扩展 `^` 与 IGCSE 使用相同的运算顺序。`2 ^ 3` 得 8，`2 ^ -2` 得 0.25。连续乘方从右向左计算，乘方先于一元负号计算。底数为负数时建议加括号，如 `(-2) ^ 2` 得 4。使用变量作为指数时用 REAL 接收结果。
- **舍入**　AS 模式另提供教学扩展 `ROUND(Number, Places)`，与 IGCSE 模式使用同一规则。第一项接受 INTEGER 或 REAL，第二项为 INTEGER，结果为 REAL。`ROUND(3.746, 2)` 得 3.75。正好一半时向远离零的方向舍入，`ROUND(-2.5, 0)` 得 -3.0。需要 INTEGER 时可用 `INT(ROUND(Number, 0))`。

另按 2023 年夏季 9618/22 第 5 题提供 `SQRT(Number)`，接收非负 INTEGER 或 REAL，返回 REAL。考试时请以题目和随卷附页为准。

## AS 函数参数扩展

AS 模式的 **FUNCTION** 现在可以显式声明 **BYREF**，默认及显式 **BYVAL** 保持按值传参。BYREF 会引用调用方的可修改变量，类型和 FOR 计数器保护继续生效。此功能标为本工具教学扩展：Cambridge 9618 指南要求函数参数按值传递。IGCSE 的普通值参数规则保持不变。
