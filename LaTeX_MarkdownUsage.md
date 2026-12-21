# Overview

How to use LaTeX commands, such as math functions and equations in Markdown, having it display graphically on GitHub and in VS Code's Preview mode.


# Using LaTeX in Markdown

## Mathematical Equations

### Google AI Response

Note: Some reformating from the pasted Google AI results need to be reformatted to display as intended, mostly due to needing to display a text equivalent as part of the explanation, rather than having it translate to LaTex in those informational contexts. This is best viewed either on the web or in VSCode's Preview mode to get the proper intent, using text when appropriate and the LaTeX translation when appropriate

Question: Can LaTeX math formatting commands be used in github markdown?

Yes, GitHub Markdown natively supports LaTeX math formatting commands (including \mathbf, \boldsymbol, \mathbb, and standard equations) by rendering them through MathJax.
To make GitHub render your LaTeX instead of showing raw text, wrap your commands in specific delimiters depending on where you want the math to appear:

1. Inline Math (Inside a Sentence)

Wrap your expression in single dollar signs (\$...\$) or dollar-backtick pairs (\$\`...\`\$):
* You write: The weight matrix $\mathbf{W}$ multiplies the input vector $\mathbf{x}$.
* GitHub renders: The weight matrix \(\mathbf{W}\) multiplies the input vector \(\mathbf{x}\).
(Tip: Use $`\mathbf{x}`$ if your equation contains characters that conflict with Markdown syntax, like underscores _ or asterisks *.)

2. Block Math (Centered on Its Own Line)

Use double dollar signs (\$\$...\$\$) on a new line, or use a fenced math code block:
Using \$\$:

markdown
$$
\mathbf{y} = \mathbf{W}\mathbf{x} + \mathbf{b}
$$

Using a math code block:

markdown
```math
(\mathbf{y} = \mathbf{W}\mathbf{x} + \mathbf{b})
```
Use code with caution.

Practical Caveats to Keep in Mind

* Dollar signs in regular text. If you write a currency amount like \$100 on the same line as an inline math expression, GitHub might accidentally treat the text between them as LaTeX. Escape regular dollar signs with <span>$</span>100 when mixing them with math on the same line.
* Local preview differences. While GitHub uses MathJax, local editors like VS Code use KaTeX for Markdown previews. Both support \mathbf and most common math commands, though complex custom macros might render slightly differently between your local preview and GitHub.
* Where it works. This syntax works across README files, Issues, Pull Requests, Discussions, and Wikis on GitHub (detailed in the GitHub Docs math guide).
