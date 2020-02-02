## Unsupported SGR parameters
All other SGR parameters are unsupported and will produce no HTML code.
### Examples
Ideogram attributes are not supported:
```
\x1b[62m\x1b[65m
```
Unsupported parameters will be silently ignored.

## Parameters close order
For now library can correctly disable SGR parameters only in reverse order they where enabled. Terminal emulators can disable them in any order. Library will always close tags in the order they are opened.
### Examples
```
\x1b[38;5;208;48;5;141;1m EvErYtHiNg \x1b[49m EvErYtHiNg but background
```
Tags opened in order: FG, BG, BOLD. Instead of closing them in reverse order we closed BG first.
This will produce code like this:
```html
<font color="#ff8700">
<span style="background-color:#af87ff">
<b> EvErYtHiNg
</b>      <!-- b (BOLD) closed instead of span (BG) -->
EvErYtHiNg but background
</span>
</font>
```
This is correct HTML code but with output tags closing order not matching input

**NOTE:** prior version 1.1.0 library produced incorrect HTML but with output tags closing order matching input.