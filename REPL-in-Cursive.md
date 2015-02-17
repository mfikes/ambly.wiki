*NOTE*: Cursive REPL support is currently [not fully functional](https://github.com/omcljs/ambly/issues/28). If you want to use it, you can use [this fork](https://github.com/mfikes/piggieback) of Piggieback.

Cursive makes use of nREPL and thus you need to use something like Piggieback, otherwise you will encounter:

`ClojureScript:cljs.user> DEBUG: unknown status need-input`

You can run Ambly in Cursive by doing the following:

1. Add `[com.cemerick/piggieback "0.1.5"]` to your project dependencies.
2. Mix in the Piggyback middleware by adding `:repl-options {:nrepl-middleware [cemerick.piggieback/wrap-cljs-repl]}` to your `project.clj`.
3. Issue the following two forms in the Cursive REPL

```clojure
(require
  '[cljs.repl :as repl]
  '[cemerick.piggieback]
  '[ambly.repl.jsc :as jsc])

(cemerick.piggieback/cljs-repl
  :repl-env (jsc/repl-env :choose-first-discovered true)
  :optimizations :none
  :cache-analysis true
  :source-map true)
```

Note that Cursive "Load file in REPL" and "Sync files in REPL" will work by sending forms to the device across the TCP connection. Instead, you can consider `(require ... :reload)` and `(require ... :reload-all)` as alternatives which rely on the compiler infrastructure to instead have the simulator/device side automatically load JS files from the compiler output directory.