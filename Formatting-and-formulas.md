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

Formula parsing is provided by MathJax with its default configuration, which enables parsing of TeX, LaTeX and MathML. For MathJax to be enabled `mathjax` property must be set to `true` in the `<options>` block.

(La)TeX formulas should be wrapped with double carets or double dollar signs to be rendered. Formulas with double carets are rendered inline, while double dollar signs causes them to be displayed in a separate line and centered.

Example:

    This formula will appear next to this sentence: ^^a^2 + b^2 = c^2^^.
    This one, on the other hand, will be displayed in a new line: $$e^{\pi i}+1=0$$

![This example rendered](http://i.imgur.com/5iUNYNV.png)

Support for alternative notation which uses `\\(...\\)` and `\\[...\\]` is available. This notation traditionally features single backslash, but another one is required due to [Markdown bracket escaping](http://daringfireball.net/projects/markdown/syntax#backslash). Actual double-backslash support is added in case user opts out of Markdown parsing.

Using the `\\(`bracket notation`\\)` is discouraged because it's not recognizable and requires workarounds when Markdown is disabled at user's will. Support for this notation may be dropped in future versions.

If you still want to use bracket notation, always use double backslashes, even if you don't plan using Markdown.

    Inline formula: \\(a^2 + b^2 = c^2\\).
    Centered formula: \\[e^{\pi i}+1=0\\]
