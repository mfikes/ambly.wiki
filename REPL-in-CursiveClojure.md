CursiveClojure makes use of nREPL and thus you need to use something like Piggyback, otherwise you will encounter:

`ClojureScript:cljs.user> DEBUG: unknown status need-input`

You can run Ambly in CusriveClojure by doing the following:

1. Add `[com.cemerick/piggieback "0.1.5"]` to your project dependencies.
2. Mix in the Piggyback middleware by adding `:repl-options {:nrepl-middleware [cemerick.piggieback/wrap-cljs-repl]}` to your `project.clj`.