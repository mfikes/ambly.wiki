# Device-Side

## WebDAV

Milton? http://milton.io

## mDNS

mDNS builtin: http://developer.android.com/training/connect-devices-wirelessly/nsd.html
jmDNS appears to work too: http://home.heeere.com/tech-androidjmdns.html

## JavaScript Engine
Use JavaScriptCore. (This is what React Native appears to be doing and makes stacktrace parsing simpler.)

# REPL-Side

## OS X
Should just work.

## Linux
Ubuntu has `mount.davfs`, but permissions need to be sorted. (I manually mounted iOS and authenticated as "Guest" to make it work.) jmDNS verified as working. 

<img src="http://pic.twitter.com/m8xf2sXNIA" width="200px"/>

## Windows
TBD