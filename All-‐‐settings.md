The program has the following argument structure:
```
python3 main.py path/to/input
                [--moodle] [--learn] [--file EXT [EXT ...]]   <-- at least one required
                [--output path/to/output/directory]
                [--debug] [--no_colour] [--quiet]
                [--add_nums | --remove_nums]
                [--log-to-file] [--basic]
```

For more information on the arguments:
- [`path/to/input`](#input-path)
- [`--moodle`, `--learn`, `--file`](#output-formats)
- [`--output`](#output-path)
- [`--debug`](#debug-mode)
- [`--no_colour`](#no-colour-mode)
- [`--quiet`](#quiet-mode)
- [`--add_nums`, `--remove_nums`](#addremove-nums)
- [`--log-to-file`](#log-to-file)
- [`--basic`](#basic)

## Input Path

|required|
|---|

The absolute or relative filepath to the input file or input directory. If a directory is provided, all top-level files in the directory are taken as input. Folders are ignored and not recursed through.

## Output Formats
|at least one requried|
|---|

The format of output created. `--moodle` or `--learn` will create a file which can be imported into the VLE, `--file EXT` will create a file of extension `EXT`. 

The following files can be created:  asciidoc, asciidoc_legacy, asciidoctor, beamer, biblatex, bibtex, chunkedhtml, commonmark, commonmark_x, context, csljson, djot, docbook, docbook4, docbook5, docx, dokuwiki, dzslides, epub, epub2, epub3, fb2, gfm, haddock, html, html4, html5, icml, ipynb, jats, jats_archiving, jats_articleauthoring, jats_publishing, jira, json, latex, man, markdown, markdown_github, markdown_mmd, markdown_phpextra, markdown_strict, markua, mediawiki, ms, muse, native, odt, opendocument, opml, org, pdf, plain, pptx, revealjs, rst, rtf, s5, slideous, slidy, tei, texinfo, textile, typst, xwiki, zimwiki.

## Output Path
|optional|
|---|

A path to a directory to write files to. Default is `/output`, can not be `/program`.
Files will be overwritten is necessary in provided directory.
If provided directory doesn't exist, a new one will be created.

## Debug Mode
|optional|
|---|

Shows full error with an unknown error occurs:
![](https://github.com/lewisforbes/Quiz-Whiz/blob/main/assets/images/debug_example.png)

## No Colour Mode
|optional|
|---|

Prevents colour from being outputted to the terminal.

## Quiet Mode
|optional|
|---|

Supresses all of the program's outputs apart from the last 'success' message:
![example of program running with and without the quiet flag](https://github.com/lewisforbes/Quiz-Whiz/blob/main/assets/images/quiet_example.png)

## Add/Remove Nums
|optional, mutually exclusive|
|---|

`--add_nums` adds comments containing question numbers as understood by the program. Can be helpful when identifying errors. \
`--remove_nums` removes these comments.

See [`add_nums_example.md`](https://github.com/lewisforbes/Quiz-Whiz/blob/main/assets/add_nums_example.md) for an example of these comments.

## Log to File
|optional|
|---|

Write terminal output to HTML file with headings. Two files store the log: `console_recent.html` contains the most recent execution and `console_full.html` contains full execution history. [Here is an example of `console_recent.html`](https://github.com/lewisforbes/Quiz-Whiz/blob/main/assets/console_recent.html).

## Basic
|optional|
|---|

Writes all terminal output in plaintext with no formatting. Example:
![](https://github.com/lewisforbes/Quiz-Whiz/blob/main/assets/images/basic_example.png)