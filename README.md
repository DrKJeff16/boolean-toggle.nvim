# boolean-toggle.nvim

Toggle `true` and `false` values under your cursor.

https://github.com/user-attachments/assets/b3f7124a-736e-425c-9c08-f3e0504c238f

---

## Table of Contents

- [Installation](#installation)
- [Configuration](#configuration)
  - [Defaults](#defaults)
- [Usage](#usage)
  - [Keymaps](#keymaps)
- [License](#license)

---

## Installation

Requires Neovim >= `v0.11`

If you want to add instructions for your plugin manager of preference
please raise a [**_BLANK ISSUE_**](https://github.com/DrKJeff16/boolean-toggle.nvim/issues/new?template=BLANK_ISSUE).

Use any plugin manager of your choosing.

<details>
<summary>vim-plug</summary>

```vim
if has('nvim-0.11')
  Plug 'DrKJeff16/boolean-toggle.nvim'

  lua << EOF
  require('boolean-toggle').setup()
  EOF
endif
```

</details>
<details>
<summary>lazy.nvim</summary>

```lua
{
  'DrKJeff16/boolean-toggle.nvim',
  opts = {},
}
```

If you wish to lazy-load this plugin:

```lua
{
  'DrKJeff16/boolean-toggle.nvim',
  cmd = { 'Bool', 'BoolToFalse', 'BoolToTrue' }, -- Lazy-load by commands
  opts = {},
}
```

</details>
<details>
<summary>pckr.nvim</summary>

```lua
require('pckr').add({
  {
    'DrKJeff16/boolean-toggle.nvim',
    config = function()
      require('boolean-toggle').setup()
    end,
  }
})
```

</details>
<details>
<summary>nvim-plug</summary>

```lua
require('plug').add({
  {
    'DrKJeff16/boolean-toggle.nvim',
    config = function()
      require('boolean-toggle').setup()
    end,
  },
})
```

</details>
<details>
<summary>paq-nvim</summary>

```lua
require('paq')({ 'DrKJeff16/boolean-toggle.nvim' })
```

</details>
<details>
<summary>vim.pack</summary>

```lua
vim.pack.add({
  { src = 'https://github.com/DrKJeff16/boolean-toggle.nvim', name = 'boolean-toggle.nvim' },
})
```

</details>
<details>
<summary>LuaRocks</summary>

The package can be found [in the LuaRocks webpage](https://luarocks.org/modules/drkjeff16/boolean-toggle.nvim).

```bash
luarocks install boolean-toggle.nvim # Global install
luarocks install --local boolean-toggle.nvim # Local install
```

</details>

---

## Configuration

To enable the plugin you must call `setup()`:

```lua
require('boolean-toggle').setup()
```

### Defaults

You can find these in [`config.lua`](https://github.com/DrKJeff16/boolean-toggle.nvim/blob/main/lua/boolean-toggle/config.lua).

By default, `setup()` loads with the following options:

```lua
require('boolean-toggle').setup({
  -- Whether to automatically save the file when a boolean is changed
  auto_write = true,

  -- A list of strings with the filetypes for which this plugin will be deactivated
  ignore_ft = {},

  custom_spec = {}, -- Read the Custom Spec section below

  -- Normal mode keymaps
  --
  -- Each option can be either 'nil' or a keymap of your liking.
  -- MAKE SURE THEY DON'T OVERLAP!
  keymaps = {
    to_false = nil,  -- Sets boolean under cursor to `false`
    to_true = nil,   -- Sets boolean under cursor to `true`
    toggle = nil,    -- Toggles booleans under the cursor

    -- Or, if you wish to use them:
    --
    -- to_false = '<KEYMAP>',
    -- to_true = '<KEYMAP>',
    -- toggle = '<KEYMAP>',
  },
})
```

### Custom Spec

You can set your own custom boolean pairs with the `custom_spec` option. For example:

```lua
require('boolean-toggle').setup({
  custom_spec = {
    {
      yes = 'foo',
      no = 'bar',
      ft = { '*' }, -- Setting a `*` means all filetypes will be able to be operated on
    },
    {
      yes = 'Foo',
      no = 'Bar',
      ft = nil, -- Setting a `nil` is the same as above
    },
    {
      yes = '1',
      no = '0',
      ft = { 'c', 'cpp' }, -- Only works for C/C++ filetypes
    },
  },
})
```

---

## Usage

You must place your cursor at any character of the boolean value. Supported boolean words are:

- `true` / `false`
- `True` / `False`
- `TRUE` / `FALSE`

### Keymaps

You can use a Normal mode keymap, either created in `setup()` or manually (read below).

<details>
<summary>Through setup</summary>

```lua
-- THIS IS JUST AN EXAMPLE, MODIFY AT WILL.
-- TO DISABLE ONE OF THE KEYMAPS, SET THEM TO `nil`
require('boolean-toggle').setup({
  keymaps = {
    toggle = '<CR>', -- Toggle on ENTER
    to_false = '<BS>', -- Set to `false` by pressing Backspace
    to_true = '<C-BS>', -- Set to `false` by pressing CTRL + Backspace
  },
})
```

</details>
<details>
<summary>Manually</summary>

| Function                                            | Description                     | `setup()` Option  |
|-----------------------------------------------------|---------------------------------|-------------------|
| `require('boolean-toggle').cursor_toggle_boolean()` | Toggles between boolean values. | `keymap.toggle`   |
| `require('boolean-toggle').cursor_set_to_true()`    | Sets boolean to `true`.         | `keymap.to_false` |
| `require('boolean-toggle').cursor_set_to_false()`   | Sets boolean to `false`.        | `keymap.to_true`  |

</details>

---

## License

[GPLv2](https://github.com/DrKJeff16/boolean-toggle.nvim/blob/main/LICENSE)

<!-- vim: set ts=2 sts=2 sw=2 et ai si sta: -->
