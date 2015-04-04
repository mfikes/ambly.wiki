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

# Update

With the released React Native, you now get an error

```
example=> (om/root widget {:text "Hello world!"} {:target 1})
Error: Invariant Violation: ReactCompositeComponent.render(): A valid ReactComponent must be returned. You may have returned undefined, an array or some other invalid object.
	invariant (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:1804:24)
	_renderValidatedComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:16767:14)
	ReactCompositeComponent__renderValidatedComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:5143:26)
	mountComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:16196:55)
	ReactCompositeComponent_mountComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:5143:26)
	mountComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:5212:49)
	mountComponentIntoNode (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:15669:46)
	perform (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:6275:24)
	batchedMountComponentIntoNode (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:15688:22)
	perform (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:6275:24)
	batchedUpdates (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:13790:26)
	batchedUpdates (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:4807:34)
	renderComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:15740:32)
	ReactMount__renderNewRootComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:5143:26)
	render (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:1438:32)
	om.dom/render (om/dom.cljs:49:4)
	om$core$root_$_rootf (om/core.cljs:1128:32)
	om$core$root (om/core.cljs:1187:8)
	global code (NO_SOURCE_FILE)
```

[Source for om$dom$render](https://github.com/mfikes/om/blob/master/src/om/dom.cljs#L49)


Alternative `widget`:

```clojure
(defn widget [data owner]
  (reify
    om/IRender
    (render [this]
      (dom/ReactNativeIOS nil
        (dom/View #js {:style "styles.container"}
          (dom/Text #js {:style "styles.title"} (:text data)))))))
```

This leads to:
```
example=> (om/root widget {:text "Hello world!"} {:target 1})
TypeError: undefined is not an object (evaluating 'om.dom.ReactNativeIOS.call')
	om$core$IRender$render$arity$1 (NO_SOURCE_FILE)
	om.core/render (om/core.cljs:45:12)
	(om/core.cljs:392:15)
	_renderValidatedComponentWithoutOwnerOrContext (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:16736:40)
	_renderValidatedComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:16762:60)
	ReactCompositeComponent__renderValidatedComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:5143:26)
	mountComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:16196:55)
	ReactCompositeComponent_mountComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:5143:26)
	mountComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:5212:49)
	mountComponentIntoNode (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:15669:46)
	perform (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:6275:24)
	batchedMountComponentIntoNode (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:15688:22)
	perform (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:6275:24)
	batchedUpdates (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:13790:26)
	batchedUpdates (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:4807:34)
	renderComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:15740:32)
	ReactMount__renderNewRootComponent (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:5143:26)
	render (NO_SOURCE_FILE <http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle>:1438:32)
	om.dom/render (om/dom.cljs:49:4)
	om$core$root_$_rootf (om/core.cljs:1128:32)
	om$core$root (om/core.cljs:1187:8)
	global code (NO_SOURCE_FILE)
```