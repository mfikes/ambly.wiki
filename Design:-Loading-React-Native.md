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