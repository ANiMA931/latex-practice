# 中文 LaTeX 示例文档设计

## 概述

一个使用 `ctexart` 文档类的中文 LaTeX 示例文档，覆盖最常用的排版功能，作为学习参考。

## 技术选型

| 项 | 选择 | 理由 |
|---|---|---|
| 文档类 | `ctexart` | 自动处理中文，最简洁 |
| 引擎 | XeLaTeX | ctex 推荐，Unicode 支持好 |
| 编码 | UTF-8 | 现代标准 |

## 使用宏包

| 宏包 | 用途 |
|---|---|
| `geometry` | 设置页边距 |
| `fancyhdr` | 自定义页眉页脚 |
| `hyperref` | 超链接、PDF 书签 |
| `booktabs` | 美观表格 |
| `graphicx` | 插入图片 |
| `listings` | 代码展示 |
| `amsmath`, `amssymb` | 数学公式 |

## 文档结构

### 导言区
- 加载 `ctexart` 及所有宏包
- 用 `geometry` 设置页边距（上下 2.5cm，左右 3cm）
- 用 `fancyhdr` 设置页眉（左侧文档名，右侧日期）和页脚（居中页码）
- 用 `\lstset` 配置代码样式（支持中英文）
- 配置 `hyperref`（中文书签、彩色链接）

### 正文

1. **标题/作者/日期** — 使用 `\title` / `\author` / `\date`，中文内容
2. **目录** — `\tableofcontents`
3. **Section 1：文本排版**
   - `\section` / `\subsection` 层级
   - `itemize` 和 `enumerate` 列表
   - 粗体、斜体、下划线
4. **Section 2：数学公式**
   - 行内公式 `$...$`
   - 行间公式 `\[...\]`
   - `equation` 和 `align` 环境
5. **Section 3：表格与图片**
   - 使用 `booktabs` 的表格
   - 插入图片（`example-image` 占位）
6. **Section 4：引用与代码**
   - `\label` / `\ref` 交叉引用
   - `\footnote` 脚注
   - `lstlisting` 代码展示（一段 Python 或 C 示例）
7. **附录** — `\appendix`
   - 附录中的 section 如其它公式推导
8. **参考文献** — 使用 `thebibliography` 环境（简单引用）

## 文件输出

- 输出单个 `.tex` 文件，放在项目根目录
- 文件命名：`example.tex`
- 编译命令：`xelatex example.tex`（两次得目录）

## 成功标准

- [ ] 用 XeLaTeX 成功编译
- [ ] 目录正确生成
- [ ] 中文正常显示
- [ ] 页眉页脚正常
- [ ] 页边距符合设置
- [ ] 数学公式显示正确
- [ ] 表格和图片正常
- [ ] 附录和参考文献正确
