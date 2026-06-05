# Chinese LaTeX Example Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a single `example.tex` file demonstrating common LaTeX features with Chinese support.

**Architecture:** A single `.tex` file using `ctexart` document class with XeLaTeX, including preamble and body sections covering text formatting, math, tables, images, code listings, appendices, and references.

**Tech Stack:** LaTeX, ctexart, XeLaTeX, packages: geometry, fancyhdr, hyperref, booktabs, graphicx, listings, amsmath, amssymb

---

### Task 1: Write the example.tex file

**Files:**
- Create: `example.tex`

- [ ] **Step 1: Write the preamble**

```latex
\documentclass[UTF8]{ctexart}

% 页面设置
\usepackage{geometry}
\geometry{a4paper, top=2.5cm, bottom=2.5cm, left=3cm, right=3cm}

% 页眉页脚
\usepackage{fancyhdr}
\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\leftmark}
\fancyhead[R]{\today}
\fancyfoot[C]{\thepage}
\renewcommand{\headrulewidth}{0.4pt}
\renewcommand{\footrulewidth}{0.4pt}

% 超链接
\usepackage{hyperref}
\hypersetup{
    colorlinks=true,
    linkcolor=blue,
    urlcolor=blue,
    citecolor=blue
}

% 数学公式
\usepackage{amsmath, amssymb}

% 表格
\usepackage{booktabs}

% 图片
\usepackage{graphicx}

% 代码展示
\usepackage{listings}
\usepackage{xcolor}
\lstset{
    basicstyle=\ttfamily\small,
    breaklines=true,
    frame=single,
    numbers=left,
    numberstyle=\tiny,
    language=Python,
    showstringspaces=false
}
```

- [ ] **Step 2: Write title, table of contents, and Section 1 (text)**

```latex
\title{中文 \LaTeX{} 示例文档}
\author{作者姓名}
\date{\today}

\begin{document}

\maketitle

\tableofcontents
\newpage

\section{文本排版}

\subsection{章节层级}

这是一段普通文本。中文 \LaTeX{} 会自动处理首行缩进、标点符号等排版细节。

\subsubsection{子章节}

这是子章节的内容，展示了三级标题。

\subsection{列表环境}

无序列表：
\begin{itemize}
    \item 第一项
    \item 第二项
    \item 第三项
\end{itemize}

有序列表：
\begin{enumerate}
    \item 第一步
    \item 第二步
    \item 第三步
\end{enumerate}

\subsection{字体强调}

\textbf{粗体}、\textit{斜体}、\underline{下划线}。
```

- [ ] **Step 3: Write Section 2 (math)**

```latex
\section{数学公式}

\subsection{行内公式}

勾股定理：$a^2 + b^2 = c^2$。

\subsection{行间公式}

一元二次方程求根公式：
\[
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
\]

\subsection{公式环境}

\begin{equation}
E = mc^2
\label{eq:energy}
\end{equation}

\begin{align}
(a + b)^2 &= a^2 + 2ab + b^2 \label{eq:square} \\
(a - b)^2 &= a^2 - 2ab + b^2 \nonumber
\end{align}
```

- [ ] **Step 4: Write Section 3 (tables and images)**

```latex
\section{表格与图片}

\subsection{表格}

\begin{table}[htbp]
\centering
\caption{学生成绩表}
\label{tab:scores}
\begin{tabular}{lccc}
\toprule
姓名 & 数学 & 语文 & 英语 \\
\midrule
张三 & 95 & 88 & 92 \\
李四 & 87 & 91 & 85 \\
王五 & 93 & 96 & 90 \\
\bottomrule
\end{tabular}
\end{table}

表~\ref{tab:scores} 展示了三位学生的成绩。

\subsection{图片}

\begin{figure}[htbp]
\centering
\includegraphics[width=0.5\textwidth]{example-image}
\caption{示例图片}
\label{fig:example}
\end{figure}

图~\ref{fig:example} 是一张示例图片。
```

- [ ] **Step 5: Write Section 4 (references and code) + Appendix + References**

```latex
\section{引用与代码}

\subsection{交叉引用}

公式~\ref{eq:energy} 是著名的质能方程。

\subsection{脚注}

这是一段带有脚注的文本\footnote{这是脚注内容，用于补充说明。}。

\subsection{代码展示}

\begin{lstlisting}[caption=Hello World 示例]
def greet(name):
    """向用户问好"""
    return f"你好，{name}！"

print(greet("世界"))
\end{lstlisting}

\appendix
\section{附录：更多公式}

傅里叶变换：
\[
\hat{f}(\xi) = \int_{-\infty}^{\infty} f(x) e^{-2\pi i x \xi} \, dx
\]

\begin{thebibliography}{9}
\bibitem{lamport1994}
L. Lamport,
\emph{\LaTeX: A Document Preparation System},
2nd ed., Addison-Wesley, 1994.

\bibitem{ctex}
ctex 宏集文档，
\url{https://ctan.org/pkg/ctex}.
\end{thebibliography}

\end{document}
```

- [ ] **Step 6: Compile and verify**

Run: `xelatex example.tex` (twice for ToC and references)
Expected: No errors, produces `example.pdf` with correct Chinese text, ToC, math, table, image, code listing, appendix, and references.

- [ ] **Step 7: Verify page geometry and headers**

Check that:
- Page margins are correct (top/bottom 2.5cm, left/right 3cm)
- Header shows section name (left) and date (right)
- Footer shows centered page number
- Table of contents is generated correctly
- Hyperlinks are clickable with blue color
