# Clawstly Theme for Open Code

Custom Clawstly themes for the OpenCode TUI.

This repository includes two variants:

- `clawstly_windows.json` - Tuned for Windows.
- `clawstly_apple.json` - Tuned for macOS/Apple terminals.

## Install

Copy the theme file(s) into your OpenCode themes directory.

### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.config\opencode\themes" | Out-Null
Copy-Item .\clawstly_windows.json "$env:USERPROFILE\.config\opencode\themes\clawstly_windows.json" -Force
Copy-Item .\clawstly_apple.json "$env:USERPROFILE\.config\opencode\themes\clawstly_apple.json" -Force
```

### Windows (CMD)

```cmd
if not exist "%USERPROFILE%\.config\opencode\themes" mkdir "%USERPROFILE%\.config\opencode\themes"
copy /Y ".\clawstly_windows.json" "%USERPROFILE%\.config\opencode\themes\clawstly_windows.json"
copy /Y ".\clawstly_apple.json" "%USERPROFILE%\.config\opencode\themes\clawstly_apple.json"
```

**Themes directory:** `%USERPROFILE%\.config\opencode\themes`  
(e.g. `C:\Users\<username>\.config\opencode\themes`)

### macOS

```bash
mkdir -p ~/.config/opencode/themes
cp ./clawstly_apple.json ~/.config/opencode/themes/clawstly_apple.json
cp ./clawstly_windows.json ~/.config/opencode/themes/clawstly_windows.json
```

**Themes directory:** `~/.config/opencode/themes`  
(typically `/Users/<username>/.config/opencode/themes`)

### Linux

```bash
mkdir -p ~/.config/opencode/themes
cp ./clawstly_windows.json ~/.config/opencode/themes/clawstly_windows.json
cp ./clawstly_apple.json ~/.config/opencode/themes/clawstly_apple.json
```

**Themes directory:** `~/.config/opencode/themes`  
(typically `/home/<username>/.config/opencode/themes`, or `$XDG_CONFIG_HOME/opencode/themes` if set)

## Enable the theme

### Option 1: Set it in `cli.json`

Edit your OpenCode config (`cli.json`) and set the theme name:

**Windows example:**
```json
{
  "theme": {
    "name": "clawstly_windows",
    "mode": "system"
  }
}
```

**macOS example:**
```json
{
  "theme": {
    "name": "clawstly_apple",
    "mode": "system"
  }
}
```

Common config locations:
- **Windows:** `%USERPROFILE%\.config\opencode\cli.json`
- **macOS/Linux:** `~/.config/opencode/cli.json`

### Option 2: Select it in OpenCode

1. Start OpenCode
2. Run `/themes`
3. Select `clawstly_windows` or `clawstly_apple`

> After adding or changing theme files, you may need to restart OpenCode or reselect the theme for changes to take effect.

## Files

```
clawstly_oc_theme/
├── clawstly_apple.json
├── clawstly_windows.json
└── README.md
```

## Notes

- Use the variant that looks best in your terminal/environment (`clawstly_windows` on Windows, `clawstly_apple` on macOS are good defaults).
- Theme files must be valid OpenCode V2 theme documents (`$schema: https://opencode.ai/theme.json`). If a theme does not appear in `/themes`, check that the JSON is valid and the file is in the correct themes directory.
