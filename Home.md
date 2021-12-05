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
|Ctrl + C | Copy current value |
|Shift + C | Copy selected row(s)|
|Ctrl + Shift + C | Copy column|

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
|back-color2|RGB(240, 240, 240)|
|filter-text-color|RGB(0, 0, 0)|
|filter-back-color|RGB(240, 240, 240)|
|current-cell-color|RGB(20, 250, 250)|
|splitter-color|as button (system)|
|text-color-dark|RGB(220, 220, 220)|
|back-color-dark|RGB(32, 32, 32)|
|back-color2-dark|RGB(52, 52, 52)|
|filter-text-color-dark|RGB(255, 255, 255)|
|filter-back-color-dark|RGB(60, 60, 60)|
|current-cell-color-dark|RGB(20, 250, 250)|
|splitter-color-dark|as button (system)|

> RGB colors are integer values. You can use [Get Color Picker](https://board.flatassembler.net/topic.php?t=19899).  

# How to build
```
set "dir=%cd%"
echo %dir%

set opts=-DSQLITE_ENABLE_JSON1 -DSQLITE_OMIT_DEPRECATED -DSQLITE_OMIT_SHARED_CACHE -DSQLITE_OMIT_AUTHORIZATION -DSQLITE_OMIT_AUTOINCREMENT -DSQLITE_OMIT_AUTOMATIC_INDEX -DSQLITE_OMIT_AUTORESET -DSQLITE_OMIT_AUTOVACUUM -DSQLITE_OMIT_CAST -DSQLITE_OMIT_CHECK -DSQLITE_OMIT_COMPILEOPTION_DIAGS -DSQLITE_OMIT_COMPLETE -DSQLITE_OMIT_DESERIALIZE -DSQLITE_OMIT_EXPLAIN -DSQLITE_OMIT_FLAG_PRAGMAS -DSQLITE_OMIT_FOREIGN_KEY -DSQLITE_OMIT_GET_TABLE -DSQLITE_OMIT_INTEGRITY_CHECK -DSQLITE_OMIT_MEMORYDB -DSQLITE_OMIT_PROGRESS_CALLBACK -DSQLITE_OMIT_TCL_VARIABLE -DSQLITE_OMIT_TRACE -DSQLITE_OMIT_TRUNCATE_OPTIMIZATION -DSQLITE_UNTESTABLE

rem 32bit, mingw64
pushd c:\mingw\bin
c:\mingw64\mingw32\bin\i686-w64-mingw32-gcc.exe -Wl,--kill-at -shared -static %dir%/main.c %dir%/include/sqlite3.c -o %dir%/sqlite-wlx.wlx -m32 -s -Os -lgdi32 -lcomctl32 -lcomdlg32 -luxtheme %opts%

rem 64bit, mingw64
pushd c:\mingw64\mingw64\bin
c:\mingw64\mingw64\bin\x86_64-w64-mingw32-gcc.exe -Wl,--kill-at -shared -static %dir%/main.c %dir%/include/sqlite3.c -o %dir%/sqlite-wlx.wlx64 -m64 -s -Os -lgdi32 -lcomctl32 -lcomdlg32 -luxtheme %opts%
```