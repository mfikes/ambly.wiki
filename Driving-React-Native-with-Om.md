Using Tic Tac Toe example app as set up in [[Adding Ambly to React Native]], doing the bits marked as optional, so that the React Native bundler is set up.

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

Note, that `:target` value must be congruent to 1 mod 10, as those are the ones reserved by React Native for root views. Otherwise the `om/root` call logs this in Xcode:
```
RCTJSLog> "You cannot render into anything but a top root"
```

If you then click on the iOS simulator, here is what it looks like:
![](https://pbs.twimg.com/media/CBxa-3qWYAAyldb.png)