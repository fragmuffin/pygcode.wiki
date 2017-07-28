# Supported G-Codes

## Parsing / Writing

All GCodes supported by [LinuxCNC](http://linuxcnc.org) ([listed here](http://linuxcnc.org/docs/2.6/html/gcode.html)) can be written, and
parsed by `pygcode`.

## Interpreting

However, few GCodes are accurately _interpreted_ by a virtual CNC `Machine` instance.
Supported movements are currently:

- linear movements: `G00`,`G01`
- arc movements: `G02`,`G03`
- canned drilling cycles: `G81`,`G82`,`G83`,`G73`

more to come on request, raise an [issue](https://github.com/fragmuffin/pygcode/issues) if you'd like to interpret something not listed above 