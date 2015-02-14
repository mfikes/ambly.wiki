CursiveClojure makes use of nREPL and thus you need to use something like Piggyback, otherwise you will encounter:

`ClojureScript:cljs.user> DEBUG: unknown status need-input`

You can run Ambly in CursiveClojure by doing the following:

1. Add `[com.cemerick/piggieback "0.1.5"]` to your project dependencies.
2. Mix in the Piggyback middleware by adding `:repl-options {:nrepl-middleware [cemerick.piggieback/wrap-cljs-repl]}` to your `project.clj`.
3. Issue the following two forms in the CursiveClojure REPL

```clojure
(require
  '[cljs.repl :as repl]
  '[cemerick.piggieback]
  '[ambly.repl.jsc :as jsc])

(cemerick.piggieback/cljs-repl
  :repl-env (jsc/repl-env)
  :output-dir "out"
  :optimizations :none
  :cache-analysis true
  :source-map true)
```

Note that you can also establish a REPL to your device by composing in [the appropriate bits](https://github.com/omcljs/ambly/wiki/On-Device-REPL) into that last form.

```clojure
(cemerick.piggieback/cljs-repl
  :repl-env (jsc/repl-env :host "10.0.1.6")
  :output-dir "/Volumes/10.0.1.6"
  :optimizations :none
  :cache-analysis true
  :source-map true)
```

Note that CursiveClojure "Load file in REPL" and "Sync files in REPL" will work by sending forms to the device across the TCP connection. Instead, you can consider `(require ... :reload)` and `(require ... :reload-all)` as alternatives which rely on the compiler infrastructure to instead have the simulator/device side automatically load JS files from the compiler output directory.