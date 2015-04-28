# Device-Side

WebDAV

mDNS builtin: http://developer.android.com/training/connect-devices-wirelessly/nsd.html
jmDNS appears to work too: http://home.heeere.com/tech-androidjmdns.html

JavaScript engine: Use JavaScriptCore. (This is what React Native appears to be doing and makes stacktrace parsing simpler.)

# REPL-Side

On OS X, should just work.

Ubuntu has `mount.davfs`, but permissions need to be sorted. (I manually mounted iOS and authenticated as "Guest" to make it work.) jmDNS verified as working.

Windows?