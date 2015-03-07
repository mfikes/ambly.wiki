Some quick notes on loading React Native JS dependency. WIP.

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
   :source-map true
   :foreign-libs [{:provides ["react.native"] 
                   :file "/Users/mfikes/Documents/Projects/react-native/Libraries/react-native/react-native.js"}]})
```

# ClojureScript "Packaging"

The React Native packager evidently looks at your application JavaScript and decides what other JavaScript is needed and includes it all in a (topologically sorted?) monolithic bundle.

We've been thinking that we can produce a dump that has everything needed for React Native. (I then suppose we would have this loaded into JavaScriptCore, followed by the application-level code.)

I'm wondering if, instead, we can use a (somewhat complicated, as in the [ClojureScript Wiki](https://github.com/clojure/clojurescript/wiki/Foreign-Dependencies)) `:foreign-libs` to express all of the dependencies to JavaScript files included in the React Native distribution. Then ClojureScript can act as the "packager," and we can have it create either a non-monolithic set of files for dev (via `:none`) or a monolithic set (via `:whitespace` or `:advanced`).

If we have a non-monolithic tree of files, would that cause any issues with React Native? In other words, does React Native want a monolithic file (the `jsCodeLocation` URL)? I'm thinking to solve this we can have such a bundle for shipping apps (`:advanced`), but for dev, we can have `ABYContextManager` bootstrap ClojureScript and the entire tree of files (just like Shrimp for `:none`), and then we can set `jsCodeLocation` to point to a dummy URL that has nothing (or just enough to get React Native to "go").

