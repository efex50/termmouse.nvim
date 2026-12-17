# termmouse.nvim

Keyboard-driven mouse for Neovim `:terminal` buffers. Select, click, drag and
scroll inside full-screen TUIs (Claude Code, Codex, htop, lazygit, ...) without
touching the mouse.

It sends SGR (1006) mouse sequences straight to the terminal job, so the app
sees real mouse events: drag-selecting text in Claude Code or Codex copies it
just as a real mouse would.

## Install

lazy.nvim:

```lua
{ 'efex50/termmouse.nvim', opts = {} }
```

Manual:

```lua
require('termmouse').setup()          -- default toggle key <M-m>
require('termmouse').setup({ key = '<leader>m' })
```

## Usage

In a terminal buffer press `<M-m>` (Alt+m) to enter mouse mode. A highlighted
cell shows the virtual mouse cursor and the command line shows `-- MOUSE --`.

| Key | Action |
|---|---|
| arrows | move the cursor (drags while the button is held) |
| `<S-arrows>` | move 5 cells |
| `<C-Up>` / `<C-Down>` | wheel up / down |
| `<C-Left>` / `<C-Right>` | wheel left / right |
| `<CR>` | toggle the left button: press, then release (click, or end a drag) |
| `<Esc>` | leave mouse mode (releases the button if held) |

To select text: move to the start, `<CR>`, move to the end, `<CR>`.

The cursor turns orange while the button is held (`TermMouseHeld`; the idle
cursor is `TermMouseCursor`). Both highlight groups can be overridden.

The events only do something if the app enabled mouse tracking. Otherwise the
escape sequences reach it as plain input.

## API

```lua
local tm = require('termmouse')
tm.enable(buf)   -- buf defaults to the current buffer
tm.disable(buf)
tm.toggle(buf)
```

## Getting copied text into Neovim registers (OSC 52)

TUIs such as Claude Code and Codex copy with OSC 52. Neovim (0.10+) catches
OSC 52 from terminal children and writes it through your clipboard provider,
so `"+p` works. Two common pitfalls:

1. **Running inside tmux.** The child inherits `$TMUX` and wraps OSC 52 in a
   tmux passthrough, which Neovim's terminal does not unwrap; you see a stray
   base64 string instead. Start the app without it:

   ```vim
   :terminal env -u TMUX -u TMUX_PANE claude
   ```

2. **`p` hangs with "waiting for OSC 52 response".** Your clipboard provider
   uses OSC 52 for paste and the outer terminal does not answer read queries.
   Use OSC 52 for copy only and keep the last copy locally for paste:

   ```lua
   local osc52 = require('vim.ui.clipboard.osc52')
   local cache = { ['+'] = { { '' }, 'v' }, ['*'] = { { '' }, 'v' } }
   local function copy(reg)
     local send = osc52.copy(reg)
     return function(lines, regtype)
       cache[reg] = { lines, regtype }
       send(lines, regtype)
     end
   end
   local function paste(reg)
     return function() return cache[reg] end
   end
   vim.g.clipboard = {
     name = 'OSC 52 copy, local paste',
     copy = { ['+'] = copy('+'), ['*'] = copy('*') },
     paste = { ['+'] = paste('+'), ['*'] = paste('*') },
   }
   ```

## Limitations

- Left button only; no right/middle click or modifier keys.
- Apps that take over `<CR>`/`<Esc>` for their own selection shortcuts
  (Codex: `enter copy & follow`, `esc clear`) need you to leave mouse mode
  first.
- Neovim cannot tell whether the app enabled mouse tracking.

## License

MIT
