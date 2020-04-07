If you want bookmark feature:

Here is my conf:

defx start: `map <F8> :Defx -toggle -auto-cd -split=vertical -winwidth=30 -direction=topleft -session-file=/Abosulty path!/defx_session`

MUST BE A FULL PATH!!!!

denite conf:

```

autocmd FileType denite call s:denite_my_settings()
function! s:denite_my_settings() abort
  nnoremap <silent><buffer><expr> <CR>
  \ denite#do_map('do_action')
  nnoremap <silent><buffer><expr> d
  \ denite#do_map('do_action', 'delete')
  nnoremap <silent><buffer><expr> p
  \ denite#do_map('do_action', 'preview')
  nnoremap <silent><buffer><expr> q
  \ denite#do_map('quit')
  nnoremap <silent><buffer><expr> i
  \ denite#do_map('open_filter_buffer')
  nnoremap <silent><buffer><expr> <Space>
  \ denite#do_map('toggle_select').'j'
endfunction

nnoremap <Leader> B
\ :Denite defx/session<CR>
```


Enter the defx window and press \B then bookmark show!

choose your bookmark and press enter! DONE!

