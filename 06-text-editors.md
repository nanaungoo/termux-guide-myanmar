# 06 — Text Editors

> **Level:** Beginner | **Termux**

## nano

nano သည် beginner-friendly terminal text editor ဖြစ်ပါတယ်။

### Basic Usage
```bash
nano file.txt              # File ဖွင့်
nano                       # New file
```

### Navigation
| Key | Action |
|-----|--------|
| `Arrow keys` | Move cursor |
| `Ctrl + A` | Line beginning |
| `Ctrl + E` | Line end |
| `Ctrl + Y` | Page up |
| `Ctrl + V` | Page down |
| `Alt + \` | File beginning |
| `Alt + /` | File end |

### Editing
| Key | Action |
|-----|--------|
| `Type` | Insert text |
| `Ctrl + K` | Cut line |
| `Ctrl + U` | Paste |
| `Ctrl + J` | Justify paragraph |
| `Alt + U` | Undo |
| `Alt + E` | Redo |
| `Ctrl + \` | Search & replace |

### File Operations
| Key | Action |
|-----|--------|
| `Ctrl + O` | Save |
| `Ctrl + X` | Exit |
| `Ctrl + W` | Search |
| `Ctrl + \` | Replace |
| `Ctrl + T` | Spell check |

### Configuration
`~/.nanorc` file:
```nanorc
set linenumbers
set mouse
set tabsize 4
set tabstospaces
set autoindent
set smooth
```

## vim

vim သည် powerful modal text editor ဖြစ်ပါတယ်။

### Install
```bash
pkg install vim
```

### Modes
| Mode | Enter | Purpose |
|------|-------|---------|
| Normal | `Esc` | Navigation, commands |
| Insert | `i` | Text input |
| Visual | `v` | Selection |
| Command | `:` | Commands |

### Basic Commands
```bash
vim file.txt              # File ဖွင့်
vimtutor                  # Interactive tutorial
```

### Normal Mode Navigation
| Key | Action |
|-----|--------|
| `h/j/k/l` | Left/Down/Up/Right |
| `w` | Next word |
| `b` | Previous word |
| `0` | Line start |
| `$` | Line end |
| `gg` | File start |
| `G` | File end |
| `Ctrl + f` | Page down |
| `Ctrl + b` | Page up |

### Insert Mode
| Key | Action |
|-----|--------|
| `i` | Insert before cursor |
| `I` | Insert line start |
| `a` | Append after cursor |
| `A` | Append line end |
| `o` | New line below |
| `O` | New line above |
| `Esc` | Back to normal |

### Editing
| Key | Action |
|-----|--------|
| `x` | Delete character |
| `dd` | Delete line |
| `dw` | Delete word |
| `yy` | Copy line |
| `yw` | Copy word |
| `p` | Paste below |
| `P` | Paste above |
| `u` | Undo |
| `Ctrl + r` | Redo |
| `.` | Repeat last command |

### Visual Mode
| Key | Action |
|-----|--------|
| `v` | Character select |
| `V` | Line select |
| `Ctrl + v` | Block select |
| `d` | Delete selection |
| `y` | Copy selection |
| `>` | Indent |
| `<` | Unindent |

### Command Mode
| Command | Action |
|---------|--------|
| `:w` | Save |
| `:q` | Quit |
| `:wq` | Save & quit |
| `:q!` | Quit without save |
| `:e file` | Open file |
| `:set number` | Line numbers |
| `:set relativenumber` | Relative numbers |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `:%s/old/new/g` | Replace all |

### .vimrc Config
```vim
" ~/.vimrc
set number
set relativenumber
set tabstop=4
set shiftwidth=4
set expandtab
set autoindent
set smartindent
set syntax=on
set encoding=utf-8
set mouse=a
set clipboard=unnamed
set ignorecase
set smartcase
set hlsearch
set incsearch
```

### Useful vim Plugins (via vim-plug)
```vim
" Install vim-plug
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
  https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim

" ~/.vimrc ထဲမှာ
call plug#begin()
Plug 'tpope/vim-surround'
Plug 'tpope/vim-commentary'
Plug 'junegunn/fzf.vim'
Plug 'preservim/nerdtree'
call plug#end()
```

## emacs

emacs သည် extensible text editor ဖြစ်ပါတယ်။

### Install
```bash
pkg install emacs
```

### Basic Commands
| Key | Action |
|-----|--------|
| `Ctrl + x Ctrl + f` | Open file |
| `Ctrl + x Ctrl + s` | Save |
| `Ctrl + x Ctrl + c` | Quit |
| `Ctrl + k` | Cut line |
| `Ctrl + y` | Paste |
| `Ctrl + _` | Undo |
| `Ctrl + s` | Search forward |
| `Ctrl + r` | Search backward |
| `Alt + x` | Command execute |

### Navigation
| Key | Action |
|-----|--------|
| `Ctrl + a` | Line start |
| `Ctrl + e` | Line end |
| `Alt + f` | Word forward |
| `Alt + b` | Word backward |
| `Alt + <` | Buffer start |
| `Alt + >` | Buffer end |
| `Ctrl + v` | Page down |
| `Alt + v` | Page up |

## Other Editors

### micro
Modern, easy-to-use terminal editor:
```bash
pkg install micro
micro file.txt
```

Keybindings: Similar to GUI editors (Ctrl+S save, Ctrl+C copy, etc.)

### neovim
Modern vim fork:
```bash
pkg install neovim
nvim file.txt
```

## Editor Comparison

| Feature | nano | vim | emacs | micro |
|---------|------|-----|-------|-------|
| Learning curve | Easy | Hard | Hard | Easy |
| Speed | Fast | Fast | Slow | Fast |
| Extensibility | Low | High | Highest | Medium |
| Mouse support | Yes | Yes | Yes | Yes |
| Syntax highlight | Yes | Yes | Yes | Yes |

## Tips

1. **Beginners** → nano ကနေ စပါ
2. **Intermediate** → vim လေ့လာပါ (vimtutor run ပါ)
3. **Config** → Editor config file ကို customize ပါ
4. **Practice** → Daily tasks အတွက် editor ကို သုံးပါ

## Next
→ [07 — Networking Tools](07-networking-tools.md)
