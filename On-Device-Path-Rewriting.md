On the Mac, output directory can really be configured to be anywhere. It is often 'out', interpreted to be relative to the project root. But, recently with playing around with WebDAV, we found it useful to set to a fully qualified path like

`/Volumes/Mikes-iPod-touch.local`

an example file written in there might be 

`/Volumes/Mikes-iPod-touch.local/cljs/core.js`

When a `require` is issued, the above fully-qualified path comes into play. This is clearly caused by `setup` using `output-dir` / `root-path`, in all of the expressions that involve `require`, especially in the definition of `CLOSURE_IMPORT_SCRIPT`. But, it is not clear to me if this is the _only_ place where these fully-qualified paths are formed and funneled into `require`.

On the device, we must store files somewhere in the application sandbox. Currently the Ambly code is stashing stuff in `NSDocumentDirectory`. (As an aside, we will probably want to make this configurable, as this directory is the one that you see in iTunes if file sharing is enabled for an app. One recommended place by Apple is a `"Private Documents"` directory under `NSLibraryDirectory`, so Ambly could write into a special subdirectory of that one.)

Ambly currently gets the fully-qualified path to the `NSDocumentDirectory`, an example of this being:

`/private/var/mobile/Containers/Data/Application/A3C9B969-ADB6-435A-967E-EB79E858CF23/Documents/` (not sure about trailing slash)

This directory is passed to `GCDWebDAVServer`.

So, when the compiler writes to `:output-dir`, in our example,

`/Volumes/Mikes-iPod-touch.local/cljs/core.js` 

actually gets written as the following file on the device

`/private/var/mobile/Containers/Data/Application/A3C9B969-ADB6-435A-967E-EB79E858CF23/Documents/cljs/core.js`

When processing `require('/Volumes/Mikes-iPod-touch.local/cljs/core.js')`, the code goes ahead and tells to JSC that the file URL is `file:///Volumes/Mikes-iPod-touch.local/cljs/core.js`. This is great for exception stack trace mapping.

But, Ambly needs to actually read the JS source text from `/private/var/mobile/Containers/Data/Application/A3C9B969-ADB6-435A-967E-EB79E858CF23/Documents/cljs/core.js` and pass the resulting `NSString` to JSC.

So, the current hack is to strip `/Volumes/Mikes-iPod-touch.local` off the front of the required path and to prefix the result with `/private/var/mobile/Containers/Data/Application/A3C9B969-ADB6-435A-967E-EB79E858CF23/Documents`.

In symbolic terms, we strip off the original `:output-dir` and replace it with `NSDocumentDirectory`, with the challenge being that Ambly doesn't currently know what `:output-dir` is.

In the future, with CLJS-910, perhaps `:output-dir` would become a WebDAV URL or some other non-simple representation (Bonjour device ID even?)