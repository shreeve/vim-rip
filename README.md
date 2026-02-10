# vim-rip

Vim syntax highlighting, indentation, and filetype support for the [Rip](https://github.com/shreeve/rip-lang) programming language.

## Features

- Full syntax highlighting (keywords, strings, interpolation, operators, types, and more)
- Function call, method call, and dammit call (`name!`) highlighting
- Object key and assignment variable highlighting
- Nested brace support in string interpolation (`"#{obj.map((x) -> { x })}"`)
- Reactive operators (`:=`, `~=`, `~>`, `<=>`, `=!`)
- Type annotations (`::`, `::=`)
- Auto-indentation for offside-rule blocks
- 2-space soft tabs, fold-by-indent, `gf` navigation

## Install

**vim-plug:**

```vim
Plug 'shreeve/vim-rip'
```

**lazy.nvim (Neovim):**

```lua
{ "shreeve/vim-rip" }
```

**Pathogen:**

```bash
cd ~/.vim/bundle && git clone https://github.com/shreeve/vim-rip.git
```

**Vim packages (no plugin manager):**

```bash
mkdir -p ~/.vim/pack/languages/start
cd ~/.vim/pack/languages/start
git clone https://github.com/shreeve/vim-rip.git
```

## License

MIT
