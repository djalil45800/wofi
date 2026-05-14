# Wofi Configuration

Application launcher styled to match the Tokyo Night Ghostty terminal.

## Behaviour

- **Mode:** Desktop application launcher (`drun`)
- **Position:** Centered, 450×400 px
- **Matching:** Fuzzy search, case-insensitive
- **Filter rate:** 100 ms debounce
- **Scrollbar:** Hidden
- **Icons:** 32×32 px, markup allowed
- **Terminal:** Ghostty
- **Line wrap:** Word

## Keybindings

| Key | Action |
|---|---|
| `Up/Down` | Navigate |
| `Left/Right` | Navigate |
| `Return` | Launch |
| `Escape` | Close |

## Styling

Tokyo Night palette throughout:

- **Window:** transparent background with `#1a1b26` at 95% opacity, `#3b4261` border
- **Input:** `#24283b` background, `#c0caf5` text, `#565f89` border
- **Entry:** transparent, selected entry gets a subtle `#7aa2f7` blue highlight at 20% opacity
- **Text:** `#a9b1d6`, turns bold `#7aa2f7` when selected
- **Font:** Iosevka Nerd Font 14px
