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

# Thoughts/Notes on Require
 
I've been wondering about React Native's use of `require`. In `Components/ListView/ListView.js` for example, you can see code like this:

```
var ScrollResponder = require('ScrollResponder');
```

If you look at what the React Native packager produces as concatenated source---one simple way is to browse to `http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle` with the packager running---you can see that it will provide a `require` impl:

```
  * The require function conforming to CommonJS spec:
  * http://wiki.commonjs.org/wiki/Modules/1.1.1
```

This `require` returns `module.exports`. The currently Ambly-installed require only loads a file and doesn't attempt to deal with the return value (returning undefined instead).

Ideally all of this would go away in a single concatenated React Native JavaScript foreign lib, but this is new territory for me (Mike), so it is not clear where this goes.