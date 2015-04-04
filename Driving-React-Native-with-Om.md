Using Tic Tac Toe example app as set up in [[Adding Ambly to React Native]].

Built `"dev"` target in [this ClojureScript project](https://github.com/mfikes/clik-clak-joe), and running `script/jscrepljs` in there.

Redefined tags in Om with [this commit in a fork of Om](https://github.com/mfikes/om/commit/f9a329033c70a8d86cff7d47efd8f206f27d632a). (This may not really be needed as the DOM tags can't be used anyway—`createElement` is used below.)

Then launch Tic Tac Toe example (loading JavaScript using React Native bundler; in the future https://github.com/swannodette/jsx-fun will hopefully lead to us being able to use ClojureScript dep management system.)

Launch Ambly REPL in `clik-clak-joe` (by running `script/jscrepljs` in `clik-clak-joe/ClojureScript`. Then issue:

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

(om/root widget {:text "Hello world!"} {:target 1})
```

Note, that `:target` value must be congruent to 1 mod 10, as those are the ones reserved by React Native for root views. Otherwise the `om/root` call logs this in Xcode:
```
RCTJSLog> "You cannot render into anything but a top root"
```

Here is what it looks like:
![](https://pbs.twimg.com/media/CBxa-3qWYAAyldb.png)