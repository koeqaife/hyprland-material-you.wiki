You can check ready-made templates on our discord server!!

# Directories

* **Original templates** -> /usr/share/hypryou/templates
* **Custom templates** -> ~/.config/hypryou/templates
* **Generated templates** -> ~/.cache/hypryou/colors

> [!TIP]
> You can copy templates from **original** to **custom** with the same file name and it will replace the original template  
> But be careful with that, if you skip any `<post:...>` tag from original template you can break something

# Tags
> If <tag> doesn't correspond to any of these, it will be skipped and not deleted/replaced (means you can use it in HTML/XML)

* **Color** -> `<colorName>`, change colorName to the one you can see in `~/.cache/hypryou/colors/colors.json`
  > There are three variants, current theme one (without any suffixes), dark theme one (-Dark) and light theme one (-Light)

* **Variable** -> `<var:variableName>`, change variableName to one of these:
  * `outputFolder` -> directory with all generated templates (doesn't end with /)
  * `colorScheme` -> "dark" or "light"
  * `wallpaper` -> Path to wallpapers

* **Post action** -> `<post:actionName>`, does action **after** template was generetaed, change actionName to one of these:
  * `compile_scss` -> compile scss to css, use `<post:compile_scss.fileName>` and change fileName to whatever you want (normal filename please). Compiled result will be in `~/.cache/hypryou/colors/compiled`
  * `mark` -> Marks file for automatic post actions, use `<post:mark.markName>` and change markName to one existing, there's a list of what every does (now only one thing, but maybe later more will be added):
    * `telegram`: Generated file will be used to generate telegram theme on path `~/.cache/hypryou/colors/theme.tdesktop-theme`

* **If setting** -> `<setting.setting_name>`, change setting_name to the one you can see in `/usr/lib/hypryou/config.py`, only the on with "False" or "True". Will skip the file if setting is "False" (used for optimization)

# Color tag transformations

* **Lighten** -> `<colorName.lighten(value)>`, makes color lighter, `value` **MUST** to be a number from 1 to 100, without floating point.
* **Darken** -> `<colorName.darken(value)>`, makes color darker, same as with `.lighten`.
* **Mix** -> `<colorName.mix(otherColorName, value)>`, will mix the color with other color, value **MUST** to be a floating number from 0.0 to 1.0. `otherColorName` is the color from the same palette as `colorName`. 
* **Strip** -> `<colorName.strip>`, will remove `#` from final result
* **Rgb** -> `<colorName.rgb>`, will give result as `r,g,b`.

> [!NOTE]
> `.strip` and `.rgb` are always moved to the end of transformations.  
> It doesn't matter if you write `<colorName.darken(50).rgb` or `<colorName.rgb.darken(50)`, it will always give the same result