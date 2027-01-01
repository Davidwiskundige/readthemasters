# Notation — euler-1758-aggregata-duorum-quadratorum

Cross-page decisions for this work (HOUSESTYLE R27).

- **Title and headings** keep the printed capitals with V: `\section*{DE NVMERIS QVI SVNT AGGREGATA DVORVM QVADRATORVM.}`. Do not convert to sentence case or to U.
- **Division headings** (PROPOSITIO, THEOREMA, DEMONSTRATIO, COROLL. 2., SCHOLION, EXEMPLVM 6. …) are letterspaced and centred on their own line: `\subsection*{COROLL. 2.}`, with the letterspacing dropped and abbreviation and number exactly as printed. Not `\textbf`, not expanded.
- **Section marks** are `\textbf{§.~24.}` at the start of the paragraph, also directly under a division heading.
- **Italic statements** (propositions, problem texts) are one `\emph{...}` run; mathematics stays in `$...$`, inside or between the `\emph` runs. Do not use `\textit`.
- **Squares** follow the print: `aa`, `nn`, `cc` stay doubled letters; `95^{2}` stays an exponent. Never convert one into the other.
- **Products** written with a point keep a tight point followed by a thin space: `$5.\,13$`. Do not use `\cdot` or `\times`.
- **Curled beta (ϐ)** is `\beta`; only the glyph shape is normalized. Not `\varbeta`, literal ϐ, or `\mathfrak{C}`. Epsilon is `\varepsilon`, not `\epsilon`.
- **Double sign** (a plus with a detached rule below or above, often faintly inked) is `\pm` or `\mp`. Not `\underline{+}` or `\overline{+}`.
- **Run-in THEOR. and DEM.** (p. 8, §. 5) stay plain capitals at the start of the paragraph. `\subsection*` is only for headings centred on their own line.
- **Roman p, q inside italic statements** are `$p$`, `$pq$` within the `\emph` run. Not `\text{p}` or `\mathrm`.
- **Superscript ordinals** are `$1^{\text{mo}}$.`, `$2^{\text{do}}$.`; where the print sets them on the line (p. 14) they are plain `1mo`, `2do`. Do not unify the two.
- **Number lists set as their own block** are one display `\begin{array}{l}` with the printed rows kept; run-in lists are separate `$2$, $5$` items.
- **§. 1**, centred on its own line in the print, is run in as `\textbf{§.~1.}` like the others.
- **Cross-references** are `\emph{...}` only where printed in italic (`\emph{coroll.\ praec.}`); roman ones stay roman.
- **A formula split by a page break** is placed whole on the earlier page, as with broken words.
- **Hooked less-than** (p. 19) is plain `<`. Not `\leq`.
- **Small inline fractions** are `\frac{1}{2}pp`, `4\frac{1}{2}`. Not `\tfrac` or `1/2`.
- **Text continuing after a displayed number list** follows `\]` with no blank line.
- **Centred two-row lists** are `\begin{array}{c}`, single-row lists `{l}`; "etc." in a display is `\text{etc.}`.
- **Numbered resolutions** I., II. (p. 27) are `\begin{array}{rl}` with `\text{I.} &`. Not `\tag`.
- **Printed dot runs** keep their count: `$\ldots.$` (four), `$..$` (two).
- **Number N** is `$N$`, not `\text{N}` or `\mathrm{N}`.
- **Calculation tables** are one array with two columns (`rr`) per printed column. Rules across all columns are `\hline`, rules under one column `\underline{...}`, double rules `\underline{\underline{...}}`. No `\cline`, no `[t]`.
- **Marks in tables**: the asterisk is `*\ ` before the number, the square sign `\square`; dots after labels as printed (`286.`, `978..`, `284`).
- **p. 37 side columns** stay separate outer columns at their printed height; an ednote explains that they continue the columns for 1000 and 995.
- **p. 38 divisor over a bar** is `\overset{\overset{2}{\smile}}{\Big|}`.
