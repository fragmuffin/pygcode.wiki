# Supported G-Codes

All GCodes supported by [LinuxCNC](http://linuxcnc.org) can be written, and
parsed by `pygcode`.

However, few GCodes are accurately _interpreted_ by a virtual CNC `Machine` instance.
Supported movements are currently:

- linear movements
- arc movements
- canned drilling cycles

more to come on request, raise an [issue](https://github.com/fragmuffin/pygcode/issues) if you'd like to interpret something not listed above 