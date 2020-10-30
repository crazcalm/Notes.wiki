```
execute pathogen#infect()
syntax on
filetype plugin indent on

"Rust fmt on save
let g:rustfmt_autosave = 1

" setting flake8 as the linter
let g:syntastic_python_checkers = ['flake8']

set number

" Need to revisit this!
"Python
"info from https://vim.fandom.com/wiki/Converting_tabs_to_spaces
set expandtab
set tabstop=4
set shiftwidth=4


let syntastic_auto_loc_list=1
let syntastic_always_populate_loc=1
let syntastic_aggregate_error=1
```