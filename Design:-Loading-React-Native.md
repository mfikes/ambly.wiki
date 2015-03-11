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

# Notes 7-Mar-2015

Loading dependencies in the above fashion is challenging. I got to the point where I was having `require` delegate to `goog.require` as needed to actually load a file, but having difficulty getting `module.exports` to do the right thing (needing to declare `global.module = {}` before loading a file). This involved much hacking without me really understanding.

After a while spinning wheels with the above (but not giving up completely), I instead tried the alternate approach of just using the React Native packager for now, with the following compiler options in my `project.clj`:

```clojure
{:output-dir     "out"
                                       :output-to      "js/main.js"
                                       :optimizations  :none
                                       :cache-analysis true
                                       :source-map     true
                                       :foreign-libs   [{:file     "http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle"
                                                         :provides ["react.native"]}]}
```

This loads the app (I left the `TicTacToeApp.js` in place so that it launches).

Then I can play around and poke at what's in JavaScriptCore with the Ambly REPL, reverse engineering as needed.

The following is interesting: It starts up a new TicTacToe game in the root window (they stack vertically):
```clojure
(def app-registry (js/require "AppRegistry"))
(.runApplication app-registry "TicTacToeApp" (clj->js {"rootTag" 1}))
```

I tried loading Om

```
ClojureScript:cljs.user> (require 'om.core)
ReferenceError: Can't find variable: React
	 global code (jar:file:/Users/mfikes/.m2/repository/org/omcljs/om/0.8.8/om-0.8.8.jar!/om/dom.cljs:41:6)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 global code (jar:file:/Users/mfikes/.m2/repository/org/omcljs/om/0.8.8/om-0.8.8.jar!/om/core.cljs:6:13)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
```

The above perhaps indicates a challenge that we will have with the module "protection" scheme: Each module appears to be closed inside a function which serves little purpose but to provide protective scope. The entire TicTacToe game is in a module protected in this way.

# Notes 8-Mar-2015

Going back to trying to use dependency graph to load stuff. Simply invoking
```objective-c
[self.contextManager.context evaluateScript:@"goog.require('invariant');"];
```
causes an error
```
2015-03-08 11:29:46.712 TicTacToe[11571:8434173] [file:///invariant.js:53:7] ReferenceError: Can't find variable: module
global code@file:///invariant.js:53:7
[native code]
CLOSURE_IMPORT_SCRIPT
require
global code
```

`invariant.js` contains:
```javascript
/**
 * Copyright 2013-2014, Facebook, Inc.
 * All rights reserved.
 *
 * This source code is licensed under the BSD-style license found in the
 * LICENSE file in the root directory of this source tree. An additional grant
 * of patent rights can be found in the PATENTS file in the same directory.
 *
 * @providesModule invariant
 */

"use strict";

/**
 * Use invariant() to assert state which your program assumes to be true.
 *
 * Provide sprintf-style format (only %s is supported) and arguments
 * to provide information about what broke and what you were
 * expecting.
 *
 * The invariant message will be stripped in production, but the invariant
 * will remain to ensure logic does not differ in production.
 */

var invariant = function(condition, format, a, b, c, d, e, f) {
  if (__DEV__) {
    if (format === undefined) {
      throw new Error('invariant requires an error message argument');
    }
  }

  if (!condition) {
    var error;
    if (format === undefined) {
      error = new Error(
        'Minified exception occurred; use the non-minified dev environment ' +
        'for the full error message and additional helpful warnings.'
      );
    } else {
      var args = [a, b, c, d, e, f];
      var argIndex = 0;
      error = new Error(
        'Invariant Violation: ' +
        format.replace(/%s/g, function() { return args[argIndex++]; })
      );
    }

    error.framesToPop = 1; // we don't care about invariant's own frame
    throw error;
  }
};

module.exports = invariant;
```

Looking at the Facebook React Native bundler output, we see:

```javascript
__d('invariant',[],function(global, require, requireDynamic, requireLazy, module, exports) {  /**
 * Copyright 2013-2014, Facebook, Inc.
 * All rights reserved.
 *
 * This source code is licensed under the BSD-style license found in the
 * LICENSE file in the root directory of this source tree. An additional grant
 * of patent rights can be found in the PATENTS file in the same directory.
 *
 * @providesModule invariant
 */

"use strict";

/**
 * Use invariant() to assert state which your program assumes to be true.
 *
 * Provide sprintf-style format (only %s is supported) and arguments
 * to provide information about what broke and what you were
 * expecting.
 *
 * The invariant message will be stripped in production, but the invariant
 * will remain to ensure logic does not differ in production.
 */

var invariant = function(condition, format, a, b, c, d, e, f) {
  if (__DEV__) {
    if (format === undefined) {
      throw new Error('invariant requires an error message argument');
    }
  }

  if (!condition) {
    var error;
    if (format === undefined) {
      error = new Error(
        'Minified exception occurred; use the non-minified dev environment ' +
        'for the full error message and additional helpful warnings.'
      );
    } else {
      var args = [a, b, c, d, e, f];
      var argIndex = 0;
      error = new Error(
        'Invariant Violation: ' +
        format.replace(/%s/g, function() { return args[argIndex++]; })
      );
    }

    error.framesToPop = 1; // we don't care about invariant's own frame
    throw error;
  }
};

module.exports = invariant;
});
```

Where the wrapping function `__d` is set up at the beginning (inside a `(function(global) { ... })(this);` where `require`, `define`, _etc._ are set up.
```javascript
  /**
   * All @providesModule files are wrapped by this function by makehaste. It
   * is a convenience function around define() that prepends a bunch of required
   * modules (global, require, module, etc) so that we don't have to spit that
   * out for every module which would be a lot of extra bytes.
   */
  global.__d = function(id, deps, factory, _special, _inlineRequires) {
    var defaultDeps = ['global', 'require', 'requireDynamic', 'requireLazy',
                       'module', 'exports'];
    define(id, defaultDeps.concat(deps), factory, _special || USED_AS_TRANSPORT,
           null, null, _inlineRequires);
  };
```

In short, the third argument to `__d`, the `factory` is the function that is called to define the module, and it looks like `defaultDeps`, which has `module`, and `exports` is part of the machinery.

# Notes 10-Mar-2015

```clojure
(def React (js/require "react-native/react-native"))
(React.createClass nil)
```

But we need to be able to `(js/React.createClass ...)`

So, instead

```clojure
(set! js/React (js/require "react-native/react-native"))
(js/React.createClass nil)
```

Now, we get much farther :)

```
ClojureScript:cljs.user> (require 'om.core)
TypeError: undefined is not an object (evaluating 'React.DOM.input')
	 global code (jar:file:/Users/mfikes/.m2/repository/org/omcljs/om/0.8.8/om-0.8.8.jar!/om/dom.cljs:41:6)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 global code (jar:file:/Users/mfikes/.m2/repository/org/omcljs/om/0.8.8/om-0.8.8.jar!/om/core.cljs:6:13)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
	 (NO_SOURCE_FILE)
```

Redefined tags in Om with [this commit](https://github.com/mfikes/om/commit/f9a329033c70a8d86cff7d47efd8f206f27d632a).

Then:

```clojure
(set! js/React (js/require "react-native/react-native"))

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
This will cause a black bar to be rendered (looks like over the status bar).

That last line logs
```
RCTJSLog> "You cannot render into anything but a top root"
```
if `:target` value is not 1 mod 10.

Alternative attempt with a wrapping `View`, but same result:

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
