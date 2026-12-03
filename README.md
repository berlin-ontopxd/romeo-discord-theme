# ✦ Romeo — BetterDiscord theme ♡

Neon green + hot pink, high-contrast, VS Code-style cyberpunk theme for Discord.
Matches the **romeo macbook** live wallpaper.

- pitch-black high-contrast surfaces with neon green borders
- channel header styled like a VS Code tab (pink top line)
- selected channel gets a dashed high-contrast outline
- user panel at the bottom is a pink VS Code status bar
- glowing message box (green, turns pink when you type)
- code blocks use the same syntax colours as the wallpaper
- monospace font everywhere, optional wallpaper + CRT scanlines

## Install

1. Install BetterDiscord: https://betterdiscord.app
2. Copy `src/romeo.theme.css` into the themes folder:
   - Mac: `~/Library/Application Support/BetterDiscord/themes/`
   - or in Discord: **User Settings → BetterDiscord → Themes → Open Themes Folder**
3. Turn **Romeo** on in the Themes list.

## Use it in Chrome (discord.com)

BetterDiscord only works in the Discord desktop app. In Chrome, use **Stylus** instead:

1. Install the Stylus extension from the Chrome Web Store.
2. Open `src/romeo.user.css` on GitHub and click **Raw**; Stylus offers to install it.
   (Or: Stylus → Manage → Write new style → paste the file → Save.)
3. Open https://discord.com/app. Click the Stylus icon → gear next to **Romeo** to pick colours,
   font, glow, roundness, wallpaper and scanlines with a settings panel.

## Customise

Open `romeo.theme.css` and edit the `:root { ... }` block at the top. Save, and Discord updates live.

| variable | what it does |
|---|---|
| `--romeo-green`, `--romeo-pink`, `--romeo-cyan`, `--romeo-yellow` | the four neon colours |
| `--romeo-bg`, `--romeo-bg-2`, `--romeo-bg-3`, `--romeo-bg-float` | chat / channel list / server list / popup backgrounds |
| `--romeo-text`, `--romeo-muted` | normal and muted text |
| `--romeo-font` | font (any installed font) |
| `--romeo-radius` | roundness, `0px` for sharp corners |
| `--romeo-border` | high-contrast border width, `0px` to turn off |
| `--romeo-glow` | neon glow size, `0 0 0` to turn off |
| `--romeo-bg-image` | wallpaper, e.g. `url("https://i.imgur.com/xxxx.png")` |
| `--romeo-bg-opacity` | how solid panels are over the wallpaper (0–1) |
| `--romeo-scanlines` | `1` for faint CRT lines, `0` off |

Example, sakura pink + white:

```css
:root {
  --romeo-green: #ffb3d9;
  --romeo-pink: #ff5fa2;
}
```

## Submitting

Both stores pull from this public GitHub repo.

**BetterDiscord store** (desktop app users)
1. Install the theme in BetterDiscord and take a screenshot of Discord with it on → save as `screenshots/preview.png`, push.
2. Go to https://betterdiscord.app, log in, open your developer dashboard and submit a new theme.
3. Point it at `src/romeo.theme.css` in this repo and upload the screenshot. Review takes a few days.

**UserStyles.world** (Chrome / Stylus users)
1. Go to https://userstyles.world, log in with GitHub.
2. Add a style → **Import** → paste the raw URL of `src/romeo.user.css`.
3. Add the screenshot and publish.

> Note: Discord changes its class names now and then. Most of this theme uses Discord's own colour
> variables, so colours keep working; a few layout touches may need a tweak after big Discord updates.
