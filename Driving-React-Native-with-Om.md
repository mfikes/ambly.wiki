Using Tic Tac Toe example app as set up in [[Adding Ambly to React Native]], so that the React Native bundler is set up.

Launch Tic Tac Toe example (having it load its JavaScript using the React Native bundler; in the future https://github.com/swannodette/jsx-fun will hopefully lead to us being able to use ClojureScript Closure-based dependency management system.)

Clone [this ClojureScript project](https://github.com/mfikes/clik-clak-joe), `cd` to `clik-clak-joe/ClojureScript` and run `script/jscrepljs` to start the Ambly REPL. (This ClojureScript project currently does nothing more than to host a `project.clj` that sets up the needed dependencies.)

After connecting to the Tic Tac Toe app, execute the following forms in the Ambly REPL:

```clojure
(set! js/React (js/require "react-native/Libraries/react-native/react-native"))

(ns example
  (:require [om.core :as om]
            [om.dom :as dom]))

(defn widget [data owner]
  (reify
    om/IRender
    (render [this]
	  (js/React.createElement js/React.View 
		  (clj->js {:style {:flexDirection "row", 
			                :margin 40 :backgroundColor "#EEFFEE" 
							:justifyContent "center"}})
        (js/React.createElement js/React.Text 
			(clj->js {:style {:flex 1, 
				              :justifyContent "center"}}) 
			(:text data))))))

(om/root widget {:text "Hello from ClojureScript!"} {:target 1})
```

If you then click on the iOS simulator, here is what it looks like:
![](https://pbs.twimg.com/media/CBxa-3qWYAAyldb.png)

Note: This reliably works on my Mac Pro, but I have an older laptop that instead reliably fails with:
```
example=> (om/root widget {:text "Hello from ClojureScript!"} {:target 0})
Error: Invariant Violation: _registerComponent(...): Target container is not a DOM element.
	invariant (react.inc.js:17143:24)
	_registerComponent (react.inc.js:11221:48)
	(react.inc.js:11265:54)
	ReactMount__renderNewRootComponent (react.inc.js:12389:26)
	render (react.inc.js:11338:55)
	React_render (react.inc.js:12389:26)
	om.dom/render (om/dom.cljs:50:4)
	om$core$root_$_rootf (om/core.cljs:1129:32)
	om$core$root (om/core.cljs:1188:8)
	global code (NO_SOURCE_FILE)
```