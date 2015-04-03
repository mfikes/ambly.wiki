Using Tic Tac Toe example app as set up in [[Adding Ambly to React Native]].

Built `"dev"` target in [this ClojureScript project](https://github.com/mfikes/clik-clak-joe), and running `script/jscrepljs` in there. (Currently not loading the `main.js` into Tic Tac Toe app).

Redefined tags in Om with [this commit in a fork of Om](https://github.com/mfikes/om/commit/f9a329033c70a8d86cff7d47efd8f206f27d632a).

Then launch Tic Tac Toe example and Ambly REPL in `clik-clak-joe` (by running `script/jscrepljs` in `clik-clak-joe/ClojureScript`. Then issue:

Note: Stuff below is WIP that was being investigated with the pre-release, and may no longer work.

```clojure
(set! js/React (js/require "react-native/Libraries/react-native/react-native"))

(ns example
  (:require [om.core :as om]
            [om.dom :as dom]))

(defn widget [data owner]
  (reify
    om/IRender
    (render [this]
      (dom/Text nil (:text data)))))

(om/root widget {:text "Hello world!"} {:target 1})
```

This will cause a black bar along the top to be rendered (looks like over the status bar). If you set breakpoints in the React Native code, you can see that a `RCTText` instance is inserted and its text is set to be `"Hello world!"`, but the `RCTText` has `frame = (0 0; 0 0)` and it is given a react tag of 43.

Note, that `:target` value must be congruent to 1 mod 10, as those are the ones reserved by React Native for root views. Otherwise the `om/root` call logs this in Xcode:
```
RCTJSLog> "You cannot render into anything but a top root"
```

Alternative attempt with a wrapping `View` to try to get it to take up more of the screen, but with same result:

```clojure
(defn widget [data owner]
  (reify
    om/IRender
    (render [this]
      (dom/View #js {:style "styles.container"}
        (dom/Text #js {:style "styles.title"} (:text data))))))
```

This shows evidence things are being mounted:
```
(js/require "ReactIOSMount")
#js {:instanceCount 2, ....
```

# Update

With the latest React Native, you now get an error

```
ClojureScript:example> (om/root widget {:text "Hello world!"} {:target 1})
Error: Invariant Violation: ReactCompositeComponent.render(): A valid ReactComponent must be returned. You may have returned undefined, an array or some other invalid object.
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 om$dom$render (jar:file:/Users/mfikes/.m2/repository/org/omcljs/om/0.9.0-SNAPSHOT/om-0.9.0-SNAPSHOT.jar!/om/dom.cljs:49:3))
	 om$core$root_$_rootf (jar:file:/Users/mfikes/.m2/repository/org/omcljs/om/0.9.0-SNAPSHOT/om-0.9.0-SNAPSHOT.jar!/om/core.cljs:1128:23)
	 om$core$root (jar:file:/Users/mfikes/.m2/repository/org/omcljs/om/0.9.0-SNAPSHOT/om-0.9.0-SNAPSHOT.jar!/om/core.cljs:1187:7)
	 (NO_SOURCE_FILE)
```

[Source for om$dom$render](https://github.com/mfikes/om/blob/master/src/om/dom.cljs#L49)

Perhaps React Native components must do more than implement `render`:

```
var MyComponent = React.createClass({
      render: function() {
        return <div>Hello World</div>;
      }
 });
```

Try this instead:

```clojure
(defn widget [data owner]
  (.createClass js/React 
    (reify
      om/IRender
      (render [this]
        (dom/Text nil (:text data))))))
```

And this appears to get further (or at least a different error):

```
ClojureScript:example> (om/root widget {:text "Hello world!"} {:target 1})
Error: Invariant Violation: createClass(...): Class specification must implement a `render` method.
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	om$core$children (om/core.cljs:179:41)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	(NO_SOURCE_FILE)
	om.dom/render (om/dom.cljs:49:4)
	om$core$root_$_rootf (om/core.cljs:1128:32)
	om$core$root (om/core.cljs:1187:8)
	(NO_SOURCE_FILE)
```