This refers to the system wide configurations located in `/system/config/`  
the config is written in `key = value` format for each field  
some config requires only the key like `disable_welcome_message`  

## `shell.cfg`

### `show_path`
Show path before the prompt symbol
### `prompt`
Value: `arrow`, `tag`, `hashtag`, `dollar`
### `max_history`
Cap the terminal history by specified max amount

Value: number value

## `system.cfg`

### `disable_user_scripts`
Disables executing any scripts in `/system/scripts/` if shell tries to fall back to it.

## `screen.cfg`

### `scale`
Value: number value

## `time.cfg`

### `offset`
Value: number value  
`offset = 7` for +7  
`offset = -7` for -7  
  
defaults to 0 if unset  

## `terminal.cfg`
[valid colors](https://github.com/HugeBrain16/mango/blob/master/src/color.c)

### `color_fg`
Value: color name

### `color_bg`
Value: color name

## `desktop.cfg`

### `wallpaper`
Value: path  

custom wallpaper path. **png** only

### `cursor`
Value: path  

custom 16x16 cursor png