In line with the remote compilation architecture, here is how you can establish an on-device REPL:

In Xcode, launch the app on your device so you can see its Bonjour address (where the WebDAV server is running).

```
[VERBOSE] Bonjour registration complete for GCDWebDAVServer
[INFO] GCDWebDAVServer now reachable at http://Mikes-iPod-touch.local/
```

On your Mac, mount that WebDav server using Finder. Go > Connect to Server &hellip; Put the WebDav endpoint into the Server Address field (in this case `http://Mikes-iPod-touch.local/`). Connect as Guest.

In `ABYContextManager.m` edit `setUpRequire` to set the `outputDir` to match `/Volumes/Mikes-iPod-touch.local` (note the lack of trailing slash), and change the `#if 0` to `#if 1`.

When launching the REPL, add an extra option key-value to tell it your device `:host` address, and specify the mount point as `:output-dir`:

```
rlwrap lein trampoline run -m clojure.main
```

```clojure
(require
  '[cljs.repl :as repl]
  '[ambly.repl.jsc :as jsc])

(repl/repl* (jsc/repl-env :host "Mikes-iPod-touch.local")
    {:output-dir "/Volumes/Mikes-iPod-touch.local"
   :optimizations :none
   :cache-analysis true
   :source-map true})
```