# tex4ht tutorial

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



## Simple example 

Lets start with conversion of simple LaTeX file
