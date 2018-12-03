Vmail mappings are bound to `<Plug>` functions. Lets take the example of the **next message** mapping.

https://github.com/danchoi/vmail/blob/9ccbb5989bdb91d108bf974186935da5b863fa23/lib/vmail.vim#L864-L879

```viml
 if !hasmapto('<Plug>VmailMessageWindow_ShowNext')
    nmap <buffer> <C-j> <Plug>VmailMessageWindow_ShowNext
    nmap <buffer> <leader>j <Plug>VmailMessageWindow_ShowNext
  endif
  nnoremap <buffer> <unique> <script> <Plug>VmailMessageWindow_ShowNext :call <SID>show_next_message()<CR>
```

If one wants vmail to skip the `c-j` mapping, they would need to add a mapping for the corresponding `<Plug>...` function in their `.vimrc` like so:

```viml
  nmap <buffer> <leader>j <Plug>VmailMessageWindow_ShowNext
```
