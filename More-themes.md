## Telegram Theme

### How to Apply

1. Enabled theme generation

   * Open settings (Super+D or from sidebar)

   * Enable telegram generation in **Configs** page

2. Apply theme

   * Go to your telegram client (Can be materialgram, telegram desktop, etc.)

   * Open settings and go to **Chat Settings**

   * Press on three dots (it's next to close button)

   * You will see **Create new theme** there, press it

   * In the opened dialog press on **Import existing theme**

   * Theme usually is located at `~/.cache/hypryou/colors/theme.tdesktop-theme`

---

## Discord Theme

This theme is very simple and can be applied to clients like Vencord, Equibop, BetterDiscord, and similar.

### How to Apply

1. Locate your **quickCss** file for your client:

   * For Equibop, it’s usually at:
     `~/.config/equibop/settings/quickCss.css`
   * For other clients, the location may vary but the process is similar.

2. Link the theme file to your quickCss by running this command in the terminal:

   ```bash
   ln -f ~/.cache/hypryou/colors/compiled/material-discord.css /path/to/quickCss
   ```

   Replace `/path/to/quickCss` with the actual path to your client’s quickCss file.

