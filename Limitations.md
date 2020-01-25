## Unsupported SGR parameters
All other SGR parameters are unsupported and will produce no HTML code.
### Examples
Ideogram attributes are not supported:
```
\x1b[62m\x1b[65m
```
Will produce two run-time warnings 
```
Warning: unsupported SGR: 62
Warning: unsupported SGR: 65
```

## Parameters close order
For now library can correctly disable SGR parameters only in reverse order they where enabled. Terminal emulators can disable them in any order.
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
</span>      <!--SPAN was closed while B is still opened-->
EvErYtHiNg but background
</b>
</font>
```
This is not correct HTML code. Despite some browsers still render this example correct, users should not rely on this.