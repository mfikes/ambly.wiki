# Device-Side

## WebDAV Server

Milton? http://milton.io WebDAV level 1 is free. Is that sufficient?

Perhaps Jackrabbit can be made to work. (Example client use http://www.codeitive.com/0NJjVkqWPU/webdav-with-jackrabbit-lib-on-android.html)

## mDNS / Bonjour Advertisement

mDNS builtin: http://developer.android.com/training/connect-devices-wirelessly/nsd.html
jmDNS appears to work too: http://home.heeere.com/tech-androidjmdns.html

## JavaScript Engine
Use JavaScriptCore. (This is what React Native appears to be doing and makes stacktrace parsing simpler.)

How do you actually access it? Use a WebView? http://developer.android.com/guide/webapps/webview.html

# REPL-Side

## OS X
Should just work.

## Linux
Ubuntu has `mount.davfs`, but permissions need to be sorted. (I manually mounted iOS and authenticated as "Guest" to make it work.) jmDNS verified as working. 

<img src="https://pbs.twimg.com/media/CDo4acQWEAA0SPn.png"/>

## Windows
TBD