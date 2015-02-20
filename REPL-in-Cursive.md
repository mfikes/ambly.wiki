Cursive makes use of nREPL, but doesn't support nREPL's `{:status :need-input}`. (See [cursiveclojure/cursive#358](https://github.com/cursiveclojure/cursive/issues/358).)

Thus, if you start Ambly using 

```clojure
(repl/repl* (jsc/repl-env)
  {:optimizations :none
   :cache-analysis true
   :source-map true})
```

you will see

`ClojureScript:cljs.user> DEBUG: unknown status need-input`.

It is possible to work around this particular issue by using Piggieback. But note, there are other issues when using Piggieback with the latest features in ClosureScript master such as source mapping support that haven't yet been resolved. But, by using the below, you will get a partially functioning REPL:

1. Add `[com.cemerick/piggieback "0.1.6-SNAPSHOT"]` to your project dependencies.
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
  :source-map true
  :print println
  :print-no-newline print
  :flush flush)
```

The above will cause Ambly to connect to the first discovered device. (The menu that allows you to choose a device relies on the ability to call `read-line`, which isn't supported owing to the current lack of support for nREPL `{:status :need-input}`.)