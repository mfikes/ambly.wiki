Using Tic Tac Toe example app as set up in [[Adding Ambly to React Native]], so that the React Native packager is set up.

Launch Tic Tac Toe example (having it load its JavaScript using the React Native bundler).

Note: In the future https://github.com/swannodette/jsx-fun will hopefully lead to us being able to use ClojureScript Closure-based dependency management system. This also now appears to be a component of [this  GSoC project](http://www.google-melange.com/gsoc/project/details/google/gsoc2015/mneise/5668600916475904), covered under [CLJS-1177](http://dev.clojure.org/jira/browse/CLJS-1177), [CLJS-1092](http://dev.clojure.org/jira/browse/CLJS-1092), and other tickets.

Clone [this ClojureScript project](https://github.com/mfikes/clik-clak-joe), `cd` to `clik-clak-joe/ClojureScript` and run `script/repl` to start the Ambly REPL.

After connecting to the Tic Tac Toe app, execute the following form in the Ambly REPL:

```clojure
(require 'clik-clak-joe.core)
```

If you then click on the iOS simulator, here is what it looks like:
![](https://pbs.twimg.com/media/CBxa-3qWYAAyldb.png)

Watch a demo of more extensive interactions:

[![Extensive Demo](https://www.youtube.com/watch?v=Dt2zNemLCCk/0.jpg)](https://www.youtube.com/watch?v=Dt2zNemLCCk "Driving React Native with ClojureScript / Om")

A more extensive app (Luke VanderHart's Quantum Tic Tac Toe) is [here](https://github.com/mfikes/qttt) along with a demo video:

[![QTTT](https://www.youtube.com/watch?v=7HtOTzllwTY/0.jpg)](https://www.youtube.com/watch?v=7HtOTzllwTY "Quantum Tic Tac Toe React Native Port ")

[![Bocko Demo](http://img.youtube.com/vi/piJPrP3BKIk/0.jpg)](http://www.youtube.com/watch?v=piJPrP3BKIk "Bocko Clojure simple graphics")