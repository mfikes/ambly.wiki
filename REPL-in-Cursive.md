Cursive makes use of nREPL, but doesn't support nREPL's `{:status :need-input}`. (See [cursiveclojure/cursive#358](https://github.com/cursiveclojure/cursive/issues/358).)

Thus, if you start Ambly using 

```clojure
(repl/repl (jsc/repl-env))
```

you will see

`Choice: DEBUG: unknown status need-input`.

It is possible to work around this particular issue by using Piggieback:

1. Add `[com.cemerick/piggieback "0.2.0"]` to your project dependencies.
2. Ensure you explicitly pin a later nREPL implementation by including the following in your `project.cl` (workaround for a [Leiningen issue](https://github.com/technomancy/leiningen/issues/1771)): `:profiles {:dev {:dependencies [[org.clojure/tools.nrepl "0.2.10"]]}}`
3. Mix in the Piggyback middleware by adding `:repl-options {:nrepl-middleware [cemerick.piggieback/wrap-cljs-repl]}` to your `project.clj`.
4. Issue the following two forms in the Cursive REPL

```clojure
(require
  '[cljs.repl :as repl]
  '[cemerick.piggieback]
  '[ambly.repl.jsc :as jsc])

(cemerick.piggieback/cljs-repl
  (jsc/repl-env :choose-first-discovered true))
```

The above will cause Ambly to connect to the first discovered device. (The menu that allows you to choose a device relies on the ability to call `read-line`, which isn't supported owing to the current lack of support for nREPL `{:status :need-input}`.)