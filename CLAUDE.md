# Neovim config (fork of kickstart.nvim)

Personal Neovim config, forked from [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim).
Neovim 0.11.x on macOS. Plugin manager: lazy.nvim.

- `origin` = user's fork (`emil-aagaard/kickstart.nvim`), `upstream` = nvim-lua/kickstart.nvim.
- Upstream is merged in occasionally, so keep edits close to kickstart's existing structure to minimize merge conflicts.

## Layout

- `init.lua` — almost everything lives here (options, keymaps, and the `require('lazy').setup({...})` plugin list).
  The user's customizations so far are made **in place** in `init.lua`, next to the relevant kickstart section.
- `lua/kickstart/plugins/*.lua` — optional kickstart modules (debug, indent_line, lint, autopairs, neo-tree, gitsigns keymaps).
  Enabled by uncommenting `require 'kickstart.plugins.X'` near the end of the lazy spec in `init.lua`. All currently disabled.
- `lua/custom/plugins/init.lua` — returns a LazySpec; only loaded if `{ import = 'custom.plugins' }` is uncommented in `init.lua` (currently disabled).
- `lazy-lock.json` is gitignored.

## Where to add things

| Want to add...                 | Edit in `init.lua`                                                           |
| ------------------------------ | ---------------------------------------------------------------------------- |
| LSP server                     | `servers` table in the `nvim-lspconfig` config (lspconfig name, e.g. `ts_ls`) — Mason auto-installs it via `ensure_installed = vim.tbl_keys(servers)` |
| Formatter / linter binary      | `vim.list_extend(ensure_installed, {...})` (Mason package name, e.g. `sql-formatter`) |
| Formatter for a filetype       | conform.nvim `formatters_by_ft` (conform formatter name, e.g. `sql_formatter`); custom args under `formatters` |
| Treesitter parser              | `parsers` list in the nvim-treesitter config (`main` branch API: `require('nvim-treesitter').install`) |
| New plugin                     | A new spec entry in the lazy setup list, before the `require 'kickstart.plugins.*'` lines |
| Option / global keymap         | Options section (`vim.o.*`) or keymaps section near the top                  |
| LSP buffer keymap              | `LspAttach` autocmd (`map(...)` helper) or the telescope `LspAttach` block   |

Note: Mason package names (hyphens) differ from conform formatter names (underscores) and from lspconfig names.

## Current customizations vs. upstream kickstart

- LSPs: pyright, rust_analyzer, html (+htmldjango), cssls, ts_ls, texlab (latexmk build on save), lua_ls, stylua.
- Mason tools: prettier, ruff, sql-formatter.
- Formatters: rustfmt, ruff_format, prettier (js/html/css/json), latexindent (`-m -c /tmp/`), sql_formatter, stylua. Format-on-save timeout 3000 ms.
- Snippets: kickstart's `friendly-snippets` LuaSnip dependency enabled (gives LaTeX `begin` → `\begin{env}…\end{env}`, `BEQ`, `BAL`, etc.).
- Treesitter: added rust, python, javascript, css, json.
- Terminal: `<Esc><Esc>` terminal mapping disabled (done in the "Claude Code" commit, presumably so `<Esc>` reaches Claude Code running in a nvim terminal); `<C-h>`/`<C-l>` in terminal mode move between windows.
- `vim.g.have_nerd_font = false`.
- The user tried render-markdown.nvim and removed it — don't re-add unprompted.

## Conventions

- **Keep everything as canonical as possible and conform to kickstart standards.** This is the user's top priority:
  - Prefer kickstart's own mechanisms first (uncomment an optional `kickstart.plugins.*` module, use the existing `servers` / `ensure_installed` / `formatters_by_ft` / `parsers` tables) over new structure.
  - Follow kickstart's patterns for new plugins: lazy.nvim spec with `opts = {}` where possible, `config = function()` only when needed, lazy-loading via `event`/`cmd`/`keys` like the surrounding specs.
  - Use each plugin's documented default/recommended setup; avoid custom wrappers, helper functions, abstractions or clever workarounds.
  - Match kickstart's keymap style (`desc` with `[X]` mnemonics, groups registered in which-key `spec`), and use kickstart's prefixes (`<leader>s` search, `<leader>t` toggle, `<leader>h` git hunk, `gr*` LSP).
  - Use the built-in Neovim APIs kickstart uses (`vim.o`, `vim.keymap.set`, `vim.lsp.config`/`vim.lsp.enable`), not legacy or third-party equivalents.
  - If a request would require deviating from kickstart conventions, say so and propose the most canonical alternative.
- Lua style per `.stylua.toml`: 2 spaces, single quotes, no call parens, 160 cols. Format with `~/.local/share/nvim/mason/bin/stylua <file>` (stylua isn't on PATH).
- Keep kickstart's explanatory comments; don't strip them.
- Commit messages: short, plain (e.g. "sql-formatter", "Format timeout"). Only commit when asked.

## Verifying changes

```sh
nvim --headless "+lua vim.defer_fn(function() vim.cmd('qa!') end, 3000)"   # no output = config loads cleanly
nvim --headless "+Lazy! sync" +qa                                            # install/update plugins
nvim --headless "+checkhealth" ...                                           # deeper checks if needed
```

New Mason tools install asynchronously on next interactive start; external deps (e.g. `latexmk`, `cargo`) must already be on the system.
