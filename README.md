# WezExplain

Highlight a command, error, or log in WezTerm on macOS. Press **Cmd+E** to review the selection, then confirm to get a plain-English explanation from Perplexity in a pane below your shell. WezExplain does not run the selected command or apply suggested fixes.

## Demo

Watch WezExplain diagnose a Python `TypeError`, then explain what “Anonymous pages” means in the output of `vm_stat`.

[Watch the full-resolution video (MP4, 42 seconds)](https://raw.githubusercontent.com/johnmuchow/WezExplain/main/media/wezexplain.mp4)

![WezExplain opens a pane below the selected terminal text, explains a Python error, and interprets a macOS memory statistic.](./media/wezexplain.gif)

## Setup

1. Install [WezTerm](https://wezterm.org/install/macos.html) and the [Perplexity CLI](https://github.com/perplexityai/perplexity). Run `perplexity login` if you haven't signed in. Check that `perplexity computer exec --help` lists `--incognito`, `--device`, and `--output-last-message`.
2. Open [wezexplain.lua](./wezexplain.lua) in this repository and click **Download raw file**. If your browser saved it to Downloads, copy it to your home folder:

   ```sh
   cp -i ~/Downloads/wezexplain.lua ~/wezexplain.lua
   ```

3. Back up your [active WezTerm configuration](https://wezterm.org/config/files.html). If it already uses a table named `config`, add just this line **before** `return config` and after your other key bindings:

   ```lua
   dofile(wezterm.home_dir .. '/wezexplain.lua').apply_to_config(config)
   ```

   This assumes the file imports WezTerm as `local wezterm = require 'wezterm'`. If yours uses different variable names, match them. If you have **no configuration yet**, create `~/.wezterm.lua` with these four lines:

   ```lua
   local wezterm = require 'wezterm'
   local config = wezterm.config_builder()
   dofile(wezterm.home_dir .. '/wezexplain.lua').apply_to_config(config)
   return config
   ```

4. Save the configuration and reopen WezTerm. No special launch command is needed.

## Try it in 30 seconds

1. Run `ls -lh` in WezTerm. **Highlight the text** `ls -lh`, excluding the shell prompt. Don't copy it.
2. Press **Cmd+E**. The bottom pane shows your selection. Nothing has been sent yet.
3. Type **y** and press **Return** to send it, or just press **Return** to cancel.
4. Read what `-l` and `-h` mean. Press **Esc** or **Return** to dismiss the answer.

For a second example, run `vm_stat` and highlight a few lines of its **output** instead. Keep selections under 4,097 bytes.

## Privacy and cost

The helper sends the selected text and an explanation prompt to Perplexity's cloud using your own account and credits. It uses [incognito mode](https://github.com/perplexityai/perplexity/blob/main/docs/automation/headless-exec.md), not local processing or immediate deletion. Do not select passwords, tokens, private logs, or confidential data. Selected text is passed as a local process argument, and the answer and diagnostics are temporarily written to disk. Review any advice before acting on it.

## Customizing or removing it

- **Shortcut conflict?** Replace `.apply_to_config(config)` with `.apply_to_config(config, 'e', 'CTRL|SHIFT')`. Do not install both snippets.
- **No answer?** Check `perplexity computer status`. If the CLI isn't found, check `which perplexity` and adjust the PATH near the top of the Lua file.
- **Remove it:** Delete the `dofile(...)` line from your config first, then remove `~/wezexplain.lua`.

The module adds one shortcut. It does not set your colors, window size, or status bar.
