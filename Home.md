# Markdown
# GitLab Flavored Markdown (GFM) 
>  **Note:** Not all of the GitLab-specific extensions to Markdown that are described in this document currently work on our documentation website.
>
> For the best result, we encourage you to check this document out as rendered by GitLab: [markdown.md](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md)

_GitLab uses (as of 11.1) the [CommonMark Ruby Library](https://github.com/gjtorikian/commonmarker) for Markdown processing of all new issues, merge requests, comments, and other Markdown content in the GitLab system. Previous content, wiki pages and Markdown files (`.md`) in the repositories are still processed using the [Redcarpet Ruby library](https://github.com/vmg/redcarpet)._

_Where there are significant differences, we will try to call them out in this document._

GitLab uses "GitLab Flavored Markdown" (GFM). It extends the standard Markdown in a few significant ways to add some useful functionality. It was inspired by [GitHub Flavored Markdown](https://help.github.com/articles/basic-writing-and-formatting-syntax/).

You can use GFM in the following areas:


* comments
* issues
* merge requests
* milestones
* snippets (the snippet must be named with a `.md` extension)
* wiki pages (currently only rendered by Redcarpet)
* markdown documents inside the repository (currently only rendered by Redcarpet)
* epics

You can also use other rich text files in GitLab. You might have to install a dependency to do so. Please see the [github-markup gem readme](https://github.com/gitlabhq/markup#markups) for more information.

# Newlines

>If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#newlines

GFM honors the markdown specification in how [paragraphs and line breaks are handled](https://daringfireball.net/projects/markdown/syntax#p).
A paragraph is simply one or more consecutive lines of text, separated by one or more blank lines. Line-breaks, or soft returns, are rendered if you end a line with two or more spaces:


```
Roses are red [followed by two or more spaces]  
Violets are blue

Sugar is sweet
```

Roses are red           
Violets are blue

Sugar is sweet

# Multiple underscores in words

>If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#multiple-underscores-in-words


It is not reasonable to italicize just _part_ of a word, especially when you're dealing with code and names that often appear with multiple underscores. Therefore, GFM ignores multiple underscores in words:

```
perform_complicated_task

do_this_and_do_that_and_another_thing
```

perform_complicated_task      
do_this_and_do_that_and_another_thing

# URL auto-linking

>If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#url-auto-linking

GFM will autolink almost any URL you copy and paste into your text:

```
* https://www.google.com
* https://google.com/
* ftp://ftp.us.debian.org/debian/
* smb://foo/bar/baz
* irc://irc.freenode.net/gitlab
* http://localhost:3000
```

* https://www.google.com
* https://google.com/
* ftp://ftp.us.debian.org/debian/
* smb://foo/bar/baz
* irc://irc.freenode.net/gitlab
* http://localhost:3000

# Multiline Blockquote

>If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#multiline-blockquote

On top of standard Markdown blockquotes, which require prepending `>` to quoted lines, GFM supports multiline blockquotes fenced by `>>>`:

```
>>>
If you paste a message from somewhere else

that

spans

multiple lines,

you can quote that without having to manually prepend `>` to every line!
>
```


>  :sparkles: :camel: :boom: If you paste a message from somewhere else
>  > >  > > > 

If you paste a message from somewhere else

that

spans

multiple lines,

you can quote that without having to manually prepend `>` to every line!


> > >  
> > > > 

# Code and Syntax Highlighting
> If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#code-and-syntax-highlighting

_GitLab uses the [Rouge Ruby library](http://rouge.jneen.net/) for syntax highlighting. For a list of supported languages visit the Rouge website._

Blocks of code are either fenced by lines with three back-ticks` ``` `, or are indented with four spaces. Only the fenced code blocks support syntax highlighting:


```
Inline `code` has `back-ticks around` it.
```

Inline `code` has `back-ticks` around it.

Example:
````
```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```

```python
def function():
    #indenting works just fine in the fenced code block
    s = "Python syntax highlighting"
    print s
```

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

```
No language indicated, so no syntax highlighting.
s = "There is no highlighting for this."
But let's throw in a <b>tag</b>.
```
````

becomes:

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```

```python
def function():
    #indenting works just fine in the fenced code block
    s = "Python syntax highlighting"
    print s
```

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

```
No language indicated, so no syntax highlighting.
s = "There is no highlighting for this."
But let's throw in a <b>tag</b>.
```

# Inline Diff 
> If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#inline-diff

With inline diffs tags you can display {+ additions +} or [- deletions -].    
The wrapping tags can be either curly braces or square brackets: [+ additions +] or {- deletions -}.    
Examples:

```
- {+ additions +}
- [+ additions +]
- {- deletions -}
- [- deletions -]
```
However the wrapping tags cannot be mixed as such:

```
- {+ additions +]
- [+ additions +}
- {- deletions -]
- [- deletions -}
```

# Emoji
> If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#emoji

```
Sometimes you want to :monkey: around a bit and add some :star2: to your :speech_balloon:. Well we have a gift for you:

:zap: You can use emoji anywhere GFM is supported. :v:

You can use it to point out a :bug: or warn about :speak_no_evil: patches. And if someone improves your really :snail: code, send them some :birthday:. People will :heart: you for that.

If you are new to this, don't be :fearful:. You can easily join the emoji :family:. All you need to do is to look up one of the supported codes.

Consult the [Emoji Cheat Sheet](https://www.emojicopy.com) for a list of all supported emoji codes. :thumbsup:
```

Sometimes you want to :monkey: around a bit and add some :star2: to your :speech_balloon:. Well we have a gift for you:
:zap: You can use emoji anywhere GFM is supported. :v:
You can use it to point out a :bug: or warn about :speak_no_evil: patches. And if someone improves your really :snail: code, send them some :birthday:. People will :heart: you for that.
If you are new to this, don't be :fearful:. You can easily join the emoji :family:. All you need to do is to look up one of the supported codes.
Consult the [Emoji Cheat Sheet](https://www.emojicopy.com/) for a list of all supported emoji codes. :thumbsup:

# Special GitLab References 

GFM recognizes special references.

You can easily reference e.g. an issue, a commit, a team member or even the whole team within a project.  
GFM will turn that reference into a link so you can navigate between them easily.  
GFM will recognize the following:

input|references
------------ | -------------
`@user_name`|specific user
`@group_name` | specific group
`@all`| entire team
`#12345`| issue
`!123`| merge request
`$123`| snippet
`&123`| epic
`~123`| label by ID
`~bug`| one-word label by name
`~"feature request"`| multi-word label by name
`%123`| project milestone by ID
`%v1.23`| one-word milestone by name
`%"release candidate"`| multi-word milestone by name
`9ba12248`| specific commit
`9ba12248...b19a04f5`| commit range comparison
`[README](doc/README)`| repository file references
`[README](doc/README#L13)`| repository file line references

GFM also recognizes certain cross-project references:

input | references
------------ | -------------
`namespace/project#123`| issue
`namespace/project!123` | merge request
`namespace/project%123`| project milestone
`namespace/project$123`| snippet
`namespace/project@9ba12248`| specific commit
`group1/subgroup&123`| epic
`namespace/project@9ba12248...b19a04f5`| commit range comparison
`namespace/project~"Some label"`| issues with given label

It also has a shorthand version to reference other projects from the same namespace:

input | references
------------ | -------------
`project#123`| issue
`project!123` | merge request
`project%123`| project milestone
`project$123`| snippet
`project@9ba12248`| specific commit
`group1/subgroup&123`| epic
`project@9ba12248...b19a04f5`| commit range comparison
`project~"Some label"`| issues with given label

# Task Lists

> If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#task-lists

You can add task lists to issues, merge requests and comments. To create a task list, add a specially-formatted Markdown list, like so:

```
- [x] Completed task
- [ ] Incomplete task
    - [ ] Sub-task 1
    - [x] Sub-task 2
    - [ ] Sub-task 3
```

- [x] Completed task
- [ ] Incomplete task
    - [ ] Sub-task 1
    - [x] Sub-task 2
    - [ ] Sub-task 3


Tasks formatted as ordered lists are supported as well:

```
1. [x] Completed task
1. [ ] Incomplete task
    1. [ ] Sub-task 1
    1. [x] Sub-task 2
```

1. [x] Completed task
1. [ ] Incomplete task
    1. [ ] Sub-task 1
    1. [x] Sub-task 2

Task lists can only be created in descriptions, not in titles. Task item state can be managed by editing the description's Markdown or by toggling the rendered check boxes.

# Videos
> If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#videos

Image tags with a video extension are automatically converted to a video player.
The valid video extensions are `.mp4`, `.m4v`, `.mov`, `.webm`, and `.ogv`.

```
Here's a sample video:

![Sample Video](img/markdown_video.mp4)
```

Here's a sample video:

![Sample Video](img/markdown_video.mp4)

# Math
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

# Colors 
> If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#colors

It is possible to have color written in HEX, RGB or HSL format rendered with a color indicator.   
Color written inside backticks will be followed by a color "chip".   
Examples:   

```
`#F00`  
`#F00A`  
`#FF0000`  
`#FF0000AA`  
`RGB(0,255,0)`  
`RGB(0%,100%,0%)`  
`RGBA(0,255,0,0.7)`  
`HSL(540,70%,50%)`  
`HSLA(540,70%,50%,0.7)`
```
Become:

`#F00`     
`#F00A`    
`#FF0000`    
`#FF0000AA`    
`RGB(0,255,0)`    
`RGB(0%,100%,0%)`    
`RGBA(0,255,0,0.7)`    
`HSL(540,70%,50%)`   
`HSLA(540,70%,50%,0.7)`

# Supported formats: 

* HEX: ``#RGB[A]`` or ``#RRGGBB[AA]`` 
* RGB: ``RGB[A](R, G, B[, A])`` 
* HSL: ``HSL[A](H, S, L[, A])`` 


# Mermaid 
> Introduced in GitLab 10.3.

> If this is not rendered correctly, see https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md#mermaid

It is possible to generate diagrams and flowcharts from text using Mermaid.   
In order to generate a diagram or flowchart, you should write your text inside the mermaid block.   
Example:

````
```mermaid
graph TD;
  A-->B;
  A-->C;
  B-->D;
  C-->D;
```
````
Becomes:

```
graph TD;
  A-->B;
  A-->C;
  B-->D;
  C-->D;
```

For details see the [Mermaid official page](https://mermaidjs.github.io/).

# Standard Markdown

## Headers 

```
# H1
## H2
### H3
#### H4
##### H5
###### H6

Alternatively, for H1 and H2, an underline-ish style:

Alt-H1
======

Alt-H2
------
```

# Header IDs and links 
 
All Markdown-rendered headers automatically get IDs, except in comments.   
On hover, a link to those IDs becomes visible to make it easier to copy the link to the header to give it to someone else.    
The IDs are generated from the content of the header according to the following rules:  


1. All text is converted to lowercase.
2. All non-word text (e.g., punctuation, HTML) is removed.
3. All spaces are converted to hyphens.
4. Two or more hyphens in a row are converted to one.
5. If a header with the same ID has already been generated, a unique incrementing number is appended, starting at 1. 

For example:

```
# This header has spaces in it
## This header has a :thumbsup: in it
# This header has Unicode in it: 한글
## This header has spaces in it
### This header has spaces in it
## This header has 3.5 in it (and parentheses)
```
Would generate the following link IDs:

1. `this-header-has-spaces-in-it`
2. `this-header-has-a-in-it`
3. `this-header-has-unicode-in-it-한글`
4. `this-header-has-spaces-in-it`
5. `this-header-has-spaces-in-it-1`
6. `this-header-has-3-5-in-it-and-parentheses`

Note that the Emoji processing happens before the header IDs are generated, so the Emoji is converted to an image which then gets removed from the ID.


