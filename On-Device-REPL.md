In line with the remote compilation architecture, here is how you can establish an on-device REPL:

In Xcode, launch the app on your device so you can see its IP address (where the WebDAV server is running).

```
[INFO] GCDWebDAVServer started on port 80 and reachable at http://10.0.1.6/
```

On your Mac, mount that WebDav server using Finder. Go > Connect to Server &hellip; Put the WebDav endpoint into the Server Address field (in this case `http://10.0.1.6/`). Connect as Guest.

Symlink your `out` folder in the project to point to the mount point:

```
$ rm -rf out/
$ ln -s /Volumes/10.0.1.6 out
```

In `ABYContextManager.m` edit `setUpRequire` to set the `outputDir` to match `/Volumes/10.0.1.6`, and change the `#if 0` to `#if 1`.

When launching the REPL, add an extra option key-value to tell it your device IP

```
rlwrap lein trampoline run -m clojure.main
```

```clojure
(require
  '[cljs.repl :as repl]
  '[ambly.repl.jsc :as jsc])

(repl/repl* (jsc/repl-env :host "10.0.1.6")
    {:output-dir "out"
   :cache-analysis true
   :source-map true})
```