> If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#math


It is possible to have math written with the LaTeX syntax rendered using [KaTeX](https://github.com/Khan/KaTeX).   
Math written inside` $``$` will be rendered inline with the text.   
Math written inside triple back quotes, with the language declared as `math`, will be rendered on a separate line.   
Example:

````
This math is inline $`a^2+b^2=c^2`$.

This is on a separate line
```math
a^2+b^2=c^2
```
````

Becomes:   
This math is inline $`a^2+b^2=c^2`$.   
This is on a separate line   


```
a^2+b^2=c^2
```
_Be advised that KaTeX only supports a [subset](https://github.com/Khan/KaTeX/wiki/Function-Support-in-KaTeX) of LaTeX._


> **Note:** This also works for the asciidoctor `:stem: latexmath`. For details see the [asciidoctor user manual](https://asciidoctor.org/docs/user-manual/#activating-stem-support).

