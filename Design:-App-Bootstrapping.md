(This is based on experience with Shrimp/Goby, which is likely similar to React Native).

When an iOS app launches in dev, ideally the JavaScript needed to run the app would be available, without having to wait for a REPL to connect. If you look at the startup of Shrimp, it is pretty clear that this would be simpler because the main view in Shrimp is a scrolling list that shows the contents of a CoreData database, with the implementation of this being driven by JavaScript. If we had to wait for a REPL, this would add complexity. Besides, being able to just launch the app without a REPL feels like it would be a normal part of the dev experience.

The app has local files in its WebDAV compiler output directory (`.../Private Documents/cljs-out` in the Ambly Demo app) and could use the JavaScript there to bootstrap on launch, but this data could be lacking files that the app uses for functionality but were never deposited there via a `(require ...)` in the REPL.

For dev, `project.clj` can be set to have a conventional `:output-dir "out"` in a `dev` target so that `lein cljsbuild [once|auto] dev` can be used to compile the app sources. Then the Xcode project structure for the app can be set up to include the contents of this `out` directory in the bundle (for an example, see how Shrimp does this for the `main.js` file. I'm assuming that there is some way to include the entire contents of a directory.)

When the app launches (either from Xcode, or SpringBoard), it can overwrite the contents of its WebDAV compiler output directory (e.g., `cljs-out`) with the contents of the bundled `out` directory, and bootstrap from `cljs-out`, with the app coming up and running.

With this approach, Shrimp would run, and presumably a React Native app would also run, and the UI would be live prior to an Ambly REPL connecting.

Then when an Ambly REPL connects, things would probably just work without any modification, but it may be prudent for us to look at the Ambly REPL bootstrap sequence to see if it is doing anything undesirable in this case such as overwriting files that are already there, etc. 

*UPDATE 23-Feb-2014*: Probably not directly relevant, but elision of `-setup` and `-tear-down` in [CLJS-1060](http://dev.clojure.org/jira/browse/CLJS-1060) seem to be catering to the fact that state may exist, and concerns about what happens if `-setup` is executed when working without a clean slate.

The developer could then make change to ClojuresScript source and use the REPL to `(require ... :reload)` to get changes into the device.

The question in my mind then is what `lein cljsbuild` does after that. If the ClojureScript compiler is updated to support writing to WebDAV this would be interesting because subsequent builds could be directed at the device. There would be a probably a much more complicated discussion surrounding how development proceeds with this model. I just wanted to jot down some design notes on app bootstrap.