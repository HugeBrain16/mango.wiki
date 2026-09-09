## Setting up the system

Run `./build disk` to create and bootstrap *disk.img*, then boot mango with it. This is the **recommended** and the **fastest** way.

However, you can setup an empty disk image manually by running the following commands:
```
formatdisk
newfolder /system
newfolder /system/assets
newfolder /system/config
newfolder /system/scripts
```

Optionally, create init script files:
```
newfile /system/init.sc
newfile /system/shell.sc
```
*init.sc* is executed once after boot finishes. *shell.sc* is executed on shell init.

You may need to manually import image files to `/system/assets` for desktop feature to properly function.

the files names are:
- `/system/assets/cursor.png`
- `/system/assets/wallpaper.png`
- `/system/assets/editor.png`
- `/system/assets/terminal.png`