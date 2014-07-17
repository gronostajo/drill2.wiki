Drill 2 allows for basic text formatting (including inserting links and images) and using math formulas. To enable any of these features, an [[&lt;options&gt; block|options- block]] with appropriate properties enabled is required.

## Text formatting

Drill 2 uses Markdown for text formatting. Markdown parsing is disabled by default. To enable it, `markdown` property in the `<options>` block must be set to `true`.

Markdown uses simple, human-readable markers to apply formatting to text. Basic markers are:

- single asterisks for *italics*
- double asterisks for **bold**
- backticks for `inline code`
- square brackets, then round brackets for links
- exclaimation mark, square brackets and round brackets for images

Example:

    Some text in *italics*, **bold** and some `inline code`. Let's add a [link](http://www.pointerpointer.com/) and ![an image](http://placekitten.com/60/40).

Some text in *italics*, **bold** and some `inline code`. Let's add a [link](http://www.pointerpointer.com/) and ![an image](http://placekitten.com/60/40).

(*"an image"* would appear if the image couldn't be downloaded.)

More Markdown features are described in [this cheat sheet](http://warpedvisions.org/projects/markdown-cheat-sheet.md).

## Formulas

Formula parsing is provided by MathJax with its default configuration, which enables parsing of TeX, LaTeX, MathML and AsciiMath. For MathJax to be enabled `mathjax` property must be set to `true` in the `<options>` block.

Inline formulas should be wrapped with `\(` and `\)` digraphs. Block-style formulas can be designated with either `\[` and `\]` digraphs or `$$` around the formula. For example following text would be parsed as a block-style LaTeX formula:

    $$x = {-b \pm \sqrt{b^2-4ac} \over 2a}$$