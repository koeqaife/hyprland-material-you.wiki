> [!WARNING]
> It's not released yet! Wait for v2.2 to release

# How to use

Create `colors.json` in `~/.config/hypryou` and it will override colors before generating color templates.  
It's not dynamically generated! It just overrides colors in `~/.cache/hypryou/colors`  
After changing file use `hypryouctl reload_colors`

# Format

It has to be JSON with two objects with keys: `"dark"` and `"light"` and inside you put colors that you can find in `~/.cache/hypryou/colors`  
Not all colors has to be present, only those that you want to change.  
**IT SUPPORTS ONLY HEX, NO OPACITY OR RGB!**  
Example:
```json
{
  "dark": {
    "background": "#1a1110",
    "onBackground": "#f1dfdb"
  },
  "light" : {
    "background": "#fff8f6",
    "onBackground": "#231918"
  }
}
```