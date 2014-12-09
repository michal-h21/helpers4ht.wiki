
`tex4ht` is a system for LaTeX to various output formats conversion. Among these output format are `html`, `odt`, `docbook` or `tei`. Note that not every format is covered in the same depth, best supported are `html` and `odt`, as these formats are most popular conversion target.

## System description

 What we call `tex4ht`  consists of three basic building
blocks and various scripts which tie these blocks together.

1. `tex4ht.sty` - this is a TeX package responsible for inserting configured
output codes (ie. html tags) into the output `.dvi` file. You don't have to 
insert it directly to your document, it is inserted automatically by calling
scripts.

2. `tex4ht` command - this command extracts information stored in the `.dvi`
file, text, output codes, prepares special file for image conversion and other
tasks. Note that although whole system is named `tex4ht`, this command cannot
be executed on `.tex` file, it works only with `.dvi` file 

3. `t4ht` command - converts images, generates `css` file, run various commands
requested in the `.tex` file

You don't need to call all of these manually, various helper scripts exists. 
Most famous script is `htlatex`, which converts LaTeX to `html`, but using 
various options you can convert to any output format supported by `tex4ht`.
(In practice, you can convert to any format using `tex4ht`, even to formats
not based on `xml`, everything you have to do is to provide some configurations.Yes, it means a lot of configurations)

Basic usage of `htlatex` is as follows:

     htlatex filename "options for tex4ht.sty" " options for tex4ht" "options for t4ht" "LaTeX options"

as you can see, you can pass five options to `htlatex`, but only first one,
the filename is mandatory. Also note that options must be enclosed in quotes
as they are passed literary into underlying commands.

Other calling command is `mk4ht`, which is similar to `htlatex`, but new 
parameter is used - calling command. Possible calling commands are for example
`oolatex` for open document format conversion, `dblatex` for docbook, 
or `teilatex` for TEI. For other possible values, see [calling commands](http://www.tug.org/applications/tex4ht/mn-commands.html#QQ1-9-33) on `tex4ht` website.

If you want to compile to open document format, you may try this command for
example:

    mk4ht oolatex sample.tex

New option is to use [make4ht](https://github.com/michal-h21/make4ht) simple
build system for `tex4ht`. Its benefits are possibility to call various commands
during compilation, like `bibtex`, `biber` or `xindy`, to postprocess output
files with `Lua` scripts or various commands such as `tidy` or `xslt` processors
and possibility to specify which command should be used for image conversion.

In this tutorial, we will show usage of both `htlatex` and `make4ht`.

## Simple example 

Lets start with conversion of simple LaTeX file to html. Let's say we have
following multilingual LaTeX file:


    \documentclass{article}
    \usepackage[english,czech]{babel}
    \usepackage[T1]{fontenc}
    \usepackage[utf8]{inputenc}
    \begin{document}
    Příliš žluťoučký kůň úpěl \textit{ďábelské} ódy.
    \begin{otherlanguage}{english}
    	Some text in English
    \end{otherlanguage}
    \end{document}

things to notice are use of two languages, Czech is the main document language,
English is secondary. Note usage of `otherlanguage` environment. It is provided
by `babel` package and locally switches document languages, so correct 
hyphenation and other language dependent stuff are used. We could use
`\selectlanguage` command, but I would like to discourage usage of switching
commands such is this one or font switching commands like `\bfseries`, for one
reason: it is impossible to configure them correctly for end element insertion.
For font switching commands, situation is saved by `tex4ht` command, which 
inserts formatting instructions for each font change. 
