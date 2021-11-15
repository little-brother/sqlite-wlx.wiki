# Filters
* Use ABC as a column filter to find rows containing "ABC"
* Use =ABC to find rows with column values equal to "ABC"
* Use !ABC to find rows without "ABC"
* Use >N or <N to find rows with more or less N

# Hot keys
| Key | Description |
|-----|----------------|
|Ctrl + Mouse wheel| Change font size |
|Tab | Switch focus to the next control | 
|Ctrl + Tab | Switch focus to the previous control |
|F1|Open Wiki 
|F11|Toggle full screen mode

# Settings
Check `sqlite-wlx`-section in `c:\Users\%User%\AppData\Roaming\GHISLER\lsplugin.ini`.<br>
If the plugin folder contains `sqlite-wlx.ini` then settings will be read from it.
| Key | Default|
|-----|--------|
|font|Arial|
|font-size|16|
|splitter-width|200|
|max-column-width|300|
|cache-size|2000 (rows)|
|delete-journal|0|
|filter-row|1|
|filter-align|0 (-1 - left, 0 - center, 1 - right)|
|dark-theme|0|
|text-color|RGB(0, 0, 0)|
|back-color|RGB(255, 255, 255)|
|filter-text-color|RGB(0, 0, 0)|
|filter-back-color|RGB(240, 240, 240)|
|splitter-color|as button (system)|
|text-color-dark|RGB(220, 220, 220)|
|back-color-dark|RGB(32, 32, 32)|
|filter-text-color-dark|RGB(255, 255, 255)|
|filter-back-color-dark|RGB(60, 60, 60)|
|splitter-color-dark|as button (system)|

> RGB colors are integer values. You can use [Get Color Picker](https://board.flatassembler.net/topic.php?t=19899) or [pixie](http://www.nattyware.com/pixie.php) utilities to get the integer by a color.  

# How to build
```
set "dir=%cd%"
echo %dir%

rem 32bit, mingw64
pushd c:\mingw64\mingw32\bin
c:\mingw64\mingw32\bin\i686-w64-mingw32-gcc.exe -Wl,--kill-at -shared -static %dir%/main.c %dir%/include/sqlite3.c -o %dir%/sqlite-wlx.wlx -m32 -s -Os -lgdi32 -lcomctl32 -DSQLITE_OMIT_DEPRECATED -DSQLITE_OMIT_SHARED_CACHE -DSQLITE_ENABLE_JSON1

rem 64bit, mingw64
pushd c:\mingw64\mingw64\bin
c:\mingw64\mingw64\bin\x86_64-w64-mingw32-gcc.exe -shared -static %dir%/main.c %dir%/include/sqlite3.c -o %dir%/sqlite-wlx.wlx64 -m64 -s -Os -lgdi32 -lcomctl32 -DSQLITE_OMIT_DEPRECATED -DSQLITE_OMIT_SHARED_CACHE -DSQLITE_ENABLE_JSON1
```