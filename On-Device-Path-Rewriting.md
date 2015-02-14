On the Mac, output directory can really be anywhere. It is often 'out', interpreted to be relative to the project root. But, recently with playing around with WebDAV, we found it useful to set to a fully qualified path like

'/Volumes/Mikes-iPod-touch.local'

an example file written in there might be 

'/Volumes/Mikes-iPod-touch.local/cljs/core.js'

When a `require` is issued, the above fully-qualified path comes into play.

'/private/var/mobile/Containers/Data/Application/A3C9B969-ADB6-435A-967E-EB79E858CF23/Documents/cljs/core.js'