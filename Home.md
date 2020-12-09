メモ
=====

## Vim Tips

**簡易的な電卓**

挿入モードで `<C-r> =` すると Expression レジスタ入力ができる。

```vim
<C-r> =
1+1<CR>
```

put コマンドでも可。

```vim
:put =1+1<CR>
```

**タグファイルからの補完**

```vim
C-x C-]
```

**read(2)の方のmanを見たい**

```vim
2K
```

**バッファの内容をシェルスクリプトに流す**

```vim
:w !bash
```

**無名レジスタのデータをクリップボードにも**

```vim
set clipboard+=unnamed
```

**矩形選択で仮想編集**

```vim
set virtualedit=block
```

**毎回 `:set paste` がめんどくさい**

catさせて流し込む。

```vim
:r!cat
```

上記の状態で貼り付け → Ctrl-Dで終了。

**ビジュアルモードでインデント変更後も選択状態を継続しておく**

```vim
vnoremap < <gv
vnoremap > >gv
```
