# Overview

This tutorial will guide you through setting up a new React Native iOS project and configuring it so that you can use ClojureScript with Om for implementation.

Given the nascent state of the libraries and tooling, this tutorial hopefully helps you develop and understanding of the rational behind the approach, which is still evolving. 

# Create Project
Set up `AwesomeProject` using
```
react-native init AwesomeProject
```
as described at React Native [Getting Started](http://facebook.github.io/react-native/docs/getting-started.html), but don't yet start Xcode or edit any files.

# Configure Ambly Dependencies

Next, we will set things up so that the [Ambly](https://github.com/omcljs/ambly) iOS ClojureScript REPL can be used for development with this project. To do this, we will use [CocoaPods](https://cocoapods.org).

Go into the `AwesomeProject` directory and create a `Podfile` file with the following contents:

```
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'

pod "Ambly", "~> 0.6.0"
pod "Bentho", "~> 0.4.0"
```

[Bentho](https://github.com/mfikes/bentho) contains a tiny bit of code that we will use to help connect Ambly to the JavaScriptCore instance that runs in the app.

With this `Podfile` in place, run
```
pod install
```
in the `AwesomeProject` directory. When this completes, open `AwesomeProject.xcworkspace`. You can do this with
```
open AwesomeProject.xcworkspace
```
Now, within Xcode, navigate to the _Build Settings_ for the AwesomeProject target and find _Other Linker Flags_. It should currently be set to
```
-ObjC
```
Revise this so that it is instead set to
```
${inherited}
```

# Hook in Ambly

Now, we want to modify the `AppDelegate` so that it sets things up for Ambly when the app launches. Prior to `@implementation AppDelegate`, add the following:
```objectivec
#import "RCTEventDispatcher.h"
#import "ABYServer.h"
#import "ABYContextManager.h"
#import "BTHContextExecutor.h"

@interface AppDelegate()

@property (strong, nonatomic) ABYServer* replServer;
@property (strong, nonatomic) ABYContextManager* contextManager;
@property (strong, nonatomic) NSURL* compilerOutputDirectory;

@end
```

## Root View Initialization 
Within `application:didFinishLaunchingWithOptions:` find the lines that set up the root view:
```objectivec
  RCTRootView *rootView = [[RCTRootView alloc] initWithBundleURL:jsCodeLocation
                                                      moduleName:@"AwesomeProject"
                                                   launchOptions:launchOptions];
```
Replace this with code that sets up a root view in such a way that Ambly can access the JavaScriptCore instance:
```objectivec
  // Set up the ClojureScript compiler output directory
  self.compilerOutputDirectory = [[self privateDocumentsDirectory] URLByAppendingPathComponent:@"cljs-out"];

  // Set up our context
  self.contextManager = [[ABYContextManager alloc] initWithContext:JSGlobalContextCreate(NULL)
                                           compilerOutputDirectory:self.compilerOutputDirectory];

  // Inject our context into the BTHContextExecutor
  [BTHContextExecutor setContext:self.contextManager.context];

  // Set React Native to intstantiate our BTHContextExecutor, doing this by slipping the executorClass
  // assignement between alloc and initWithBundleURL:moduleProvider:launchOptions:
  RCTBridge *bridge = [RCTBridge alloc];
  bridge.executorClass = [BTHContextExecutor class];
  bridge = [bridge initWithBundleURL:jsCodeLocation
                      moduleProvider:nil
                       launchOptions:launchOptions];

  // Set up a root view using the bridge defined above
  RCTRootView *rootView = [[RCTRootView alloc] initWithBridge:bridge
                                                   moduleName:@"AwesomeProject"];

  // Set up to be notified when the React Native UI is up
  [[NSNotificationCenter defaultCenter] addObserver:self
                                           selector:@selector(contentDidAppear)
                                               name:RCTContentDidAppearNotification
                                             object:rootView];
```

## Helper Methods
The code above uses a couple of helper methods that you can add prior to `@end` in the `AppDelegate` implementation:
```objectivec
- (NSURL *)privateDocumentsDirectory
{
    NSURL *libraryDirectory = [[[NSFileManager defaultManager] URLsForDirectory:NSLibraryDirectory inDomains:NSUserDomainMask] lastObject];

    return [libraryDirectory URLByAppendingPathComponent:@"Private Documents"];
}

- (void)createDirectoriesUpTo:(NSURL*)directory
{
    if (![[NSFileManager defaultManager] fileExistsAtPath:[directory path]]) {
        NSError *error = nil;

        if (![[NSFileManager defaultManager] createDirectoryAtPath:[directory path]
                                       withIntermediateDirectories:YES
                                                        attributes:nil
                                                             error:&error]) {
            NSLog(@"Can't create directory %@ [%@]", [directory path], error);
            abort();
        }
    }
}

-(void)requireAppNamespaces:(JSContext*)context
{
  [context evaluateScript:[NSString stringWithFormat:@"goog.require('%@');", [self munge:@"awesome-project.core"]]];
}

- (JSValue*)getValue:(NSString*)name inNamespace:(NSString*)namespace fromContext:(JSContext*)context
{
  JSValue* namespaceValue = nil;
  for (NSString* namespaceElement in [namespace componentsSeparatedByString: @"."]) {
    if (namespaceValue) {
      namespaceValue = namespaceValue[[self munge:namespaceElement]];
    } else {
      namespaceValue = context[[self munge:namespaceElement]];
    }
  }

  return namespaceValue[[self munge:name]];
}

- (NSString*)munge:(NSString*)s
{
  return [[[s stringByReplacingOccurrencesOfString:@"-" withString:@"_"]
           stringByReplacingOccurrencesOfString:@"!" withString:@"_BANG_"]
          stringByReplacingOccurrencesOfString:@"?" withString:@"_QMARK_"];
}
```

### ClojureScript Initialization

We add a `contentDidAppear` handler to `AppDelegate.m` and within it set things up so that the ClojureScript compiler can write to the device's filesystem (see Ambly's [Remote Compilation](https://github.com/omcljs/ambly/wiki/Remote-Compilation) architecture). We initialize our app by calling on a ClojureScript `init` method. And finally, we trigger our UI to appear.

```objectivec
- (void)contentDidAppear
{
  // Ensure private documents directory exists
  [self createDirectoriesUpTo:[self privateDocumentsDirectory]];
  
  // Copy resources from bundle "out" to compilerOutputDirectory
  
  NSFileManager* fileManager = [NSFileManager defaultManager];
  fileManager.delegate = self;
  
  // First blow away old compiler output directory
  [fileManager removeItemAtPath:self.compilerOutputDirectory.path error:nil];
  
  // Copy files from bundle to compiler output driectory
  NSString *outPath = [[NSBundle mainBundle] pathForResource:@"out" ofType:nil];
  [fileManager copyItemAtPath:outPath toPath:self.compilerOutputDirectory.path error:nil];
  
  [self.contextManager setUpAmblyImportScript];
  
  NSString* mainJsFilePath = [[self.compilerOutputDirectory URLByAppendingPathComponent:@"main" isDirectory:NO] URLByAppendingPathExtension:@"js"].path;
  
  NSURL* googDirectory = [self.compilerOutputDirectory URLByAppendingPathComponent:@"goog"];
  
  [self.contextManager bootstrapWithDepsFilePath:mainJsFilePath
                                    googBasePath:[[googDirectory URLByAppendingPathComponent:@"base" isDirectory:NO] URLByAppendingPathExtension:@"js"].path];
  
  JSContext* context = [JSContext contextWithJSGlobalContextRef:self.contextManager.context];
  [self requireAppNamespaces:context];
  
  JSValue* initFn = [self getValue:@"init" inNamespace:@"awesome-project.core" fromContext:context];
  NSAssert(!initFn.isUndefined, @"Could not find the app init function");
  [initFn callWithArguments:@[]];
  
  // Send a nonsense UI event to cause React Native to load our Om UI
  RCTRootView* rootView = (RCTRootView*)self.window.rootViewController.view;
  [rootView.bridge.modules[@"RCTEventDispatcher"] sendInputEventWithName:@"" body:@{@"target": @1}];
}

```

Additionally, you need to revise AppDelegate.h to indicate that AppDelegate satisfies the NSFileManagerDelegate protocol (just add it after UIApplicationDelegate).

### REPL Server Startup

All that remains is to add a bit of code that starts up the Ambly REPL support when the app launches. Add this code to the end of `contentDidAppear` above:
```objectivec
  // Now that React Native has been initialized, fire up our REPL server
  self.replServer = [[ABYServer alloc] initWithContext:self.contextManager.context
                               compilerOutputDirectory:self.compilerOutputDirectory];
  [self.replServer startListening];
```

## Set up ClojureScript Project

Within the `AwesomeProject` directory, make a `ClojureScript` subdirectory, and within that subdirectory do:
```
lein new awesome-project
```

Go into the resulting `awesome-project` directory, and edit the `project.clj` file. Change the dependencies to be:
```clojure
  :dependencies [[org.clojure/clojure "1.7.0"]
                 [org.clojure/clojurescript "0.0-3308"]
                 [org.omcljs/om "0.8.8"]
                 [org.omcljs/ambly "0.6.0"]]
```

Also add `cljsbuild` support:
```clojure
  :plugins [[lein-cljsbuild "1.0.6"]]
  :cljsbuild {:builds {:dev {:source-paths ["src"]
                             :compiler {:output-to "target/out/main.js"
                                        :output-dir "target/out"
                                        :optimizations :none}}}}
```

Rename `src/awesome_project/core.clj` to be `src/awesome_project/core.cljs` and replace its contents with a simple "Hello World!"-style Om UI:
```clojure
;; Need to set js/React first so that Om can load
(set! js/React (js/require "react-native/Libraries/react-native/react-native"))

(ns awesome-project.core
  (:require [om.core :as om]))

;; Reset js/React back as the form above loads in an different React
(set! js/React (js/require "react-native/Libraries/react-native/react-native"))


;; Setup some methods to help create React Native elements

(defn view [opts & children]
  (apply js/React.createElement js/React.View (clj->js opts) children))

(defn text [opts & children]
  (apply js/React.createElement js/React.Text (clj->js opts) children))


;; Set up our Om UI

(defonce app-state (atom {:text "Hello from ClojureScript!"}))

(defn widget [data owner]
  (reify
    om/IRender
    (render [this]
      (view {:style {:flexDirection "row" :margin 40 :backgroundColor "cyan"}}
        (text nil (:text data))))))

(om/root widget app-state {:target 1})

(defn ^:export init []  
  ((fn render []
     (.requestAnimationFrame js/window render))))
```

The ClojureScript compiler doesn't yet have the support needed to consume the CommonJS and JSX artifacts that are used by React Native, so we instead rely on the app using the React Native packager. Owing to subtle issues with the way Om then loads, we have the code above perform a trick where we set `js/React`, load Om, and then set it back to the one being used by React Native. This odd approach will likely go away as the ClosureScript compiler gains the ability to directly consume the artifacts, but this gets us by for now.

## Add ClojureScript build output to Xcode project

Now build the project using: 
```
lein cljsbuild once dev
```

This will cause the ClojureScript compiler to emit its JavaScript into `target/out`. To bundle this output with your app, using the OS X Finder, drag the `target/out` directory into the `AwesomeProject` tree in the Xcode project navigator. You can drop it anywhere; adjacent to the existing `main.jsbundle` is fine. Make sure _Copy items if needed_ is not checked, and that _Create folder references_ is chosen.

## Try It Out

Run the project in Xcode on one of the simulators. You should see the "AwesomeProject" launch screen, briefly followed by a screen displaying "Welcome to React Native!", followed by a screen indicating "Hello from ClojureScript!"

The intermediary "Welcome to React Native!" screen exists because of the [state of ClojureScript's support](http://blog.fikesfarm.com/posts/2015-07-06-clojurescript-with-react-native.html). We are using the React Native packager, replacing the root app with our own. In the future we will be able to eliminate this completely. 

But for now, edit the top-level `index.ios.js` file so that, while this interim view is created, it just looks like a temporary white screen:

```javascript
var AwesomeProject = React.createClass({
  render: function() {
    return (
      <View/>
    );
  }
});
```

You can also delete the styles while in there; they won't be used.

With this, restart your app in Xcode, and from the user's perspective you should see it transition from the launch image to your ClojureScript app.

# REPL Interaction

Start up the Clojure REPL by running the following from within the `AwesomeProject/ClojureScript/awesome-project` directory:
```
lein repl
```
Once the REPL starts, launch the Ambly REPL by evaluating these two forms:
```clojure
(require
  '[cljs.repl :as repl]
  '[ambly.core :as ambly])
```

```
(repl/repl (ambly/repl-env) :analyze-path "src")
```

You may bee curious about the `:analyze-path` REPL option being passed above, it is documented [here](https://github.com/clojure/clojurescript/wiki/REPL-options#analyze-path) and some exposition on it is [here](http://blog.fikesfarm.com/posts/2015-06-10-analyze-path-ftw.html).

The running `AwesomeProject` app should be discovered and you can then connect to it.

> Note: See [Connectivity](https://github.com/omcljs/ambly/wiki/Connectivity) for details, should any networking difficulty arise.

```
[1] AwesomeProject on iPhone Simulator (My-MacBook-Pro)

[R] Refresh

Choice: 1

Connecting to AwesomeProject on iPhone Simulator (My-MacBook-Pro) ...

To quit, type: :cljs/quit
cljs.user=> 

```

Then go into the `awesome-project.core` namespace:
```clojure
(in-ns 'awesome-project.core)
```

If you now click in the simulator you should see "Hello from ClojureScript!"

You can then update the `app-state` atom to display a different string:

```clojure
(swap! app-state assoc :text "Hello again!")
```

Update the rendering code in `core.cljs` (say, revise the `:backgroundColor` of the top-level View element), and then save the file and dynamically reload it:
```
(require 'awesome-project.core :reload)
```
The change should be immediately reflected in the simulator.

## Ambly Start Script

To make it easier to start the Ambly REPL you could add a script somewhere in your project with the following contents. This script additionally checks for `rlwrap` (which adds keyboard input editing and history support) and uses it if installed.

This script must be executed from `AwesomeProject/ClojureScript/awesome-project` (where `project.clj` resides). So, it could be placed in `AwesomeProject/ClojureScript/awesome-project/script/repl`, for example, and started by executing `script/repl`.

```
#!/bin/bash

type lein >/dev/null 2>&1 || { echo >&2 "I require lein but it's not installed.  Aborting."; exit 1; }

if hash rlwrap 2>/dev/null; then
    COMMAND="rlwrap lein"
else
    COMMAND="lein"
fi

$COMMAND trampoline run -m clojure.main -e \
"(require '[cljs.repl :as repl])
(require '[ambly.core :as ambly])
(repl/repl (ambly/repl-env) :analyze-path \"src\")"
```

# Fake Figwheel Hot Loading

You can use the `:reload` option to `require` to reload changes to your code. While Ambly doesn't support Figwheel, it is possible to simulate the aspect of automatic reloading whenever changes to your code are made. This is described [in this blog post](http://blog.fikesfarm.com/posts/2015-05-30-poor-mans-figwheel-for-ambly.html) and can be achieved with a revised start script:

```
#!/bin/bash

type lein >/dev/null 2>&1 || { echo >&2 "I require lein but it's not installed.  Aborting."; exit 1; }

if hash rlwrap 2>/dev/null; then
    COMMAND="rlwrap lein"
else
    COMMAND="lein"
fi

$COMMAND trampoline run -m clojure.main -e \
"(require '[cljs.repl :as repl])
(require '[ambly.core :as ambly])
(let [repl-env (ambly.core/repl-env)] 
  (cljs.repl/repl repl-env 
    :watch \"src\" 
    :watch-fn 
      (fn [] 
        (cljs.repl/load-file repl-env 
          \"src/awesome_project/core.cljs\"))
    :analyze-path \"src\"))"
```

# Standalone App Startup

The above gets you to a working REPL. But, you may want to build an app that automatically runs your ClojureScript code upon launch.

To do this, first set up things so that your code can be compiled. Edit your `project.clj` and add `cljsbuild` support:
```clojure
  :plugins [[lein-cljsbuild "1.0.6"]]
  :cljsbuild {:builds {:dev {:source-paths ["src"]
                             :compiler {:output-to "target/out/main.js"
                                        :output-dir "target/out"
                                        :optimizations :none}}}}
```

Now build the project using: 
```
lein cljsbuild once dev
```

This will cause the ClojureScript compiler to emit its JavaScript into `target/out`. To bundle this output with your app, using the OS X Finder, drag the `target/out` directory into the `AwesomeProject` tree in the Xcode project navigator. You can drop it anywhere; adjacent to the existing `main.jsbundle` is fine. Make sure _Copy items if needed_ is not checked, and that _Create folder references_ is chosen.

Now it is just a matter of having this code loaded when the app launches. If we are compiling using `:optimizations :advanced`, then it is a simple matter of having JavaScriptCore load the single JavaScript file by using `[JSContext evaluateScript:]`, but for `:optimizations :none`, in order to support interactive development, we have the app copy all files from the bundle into the compiler output directory so that you can then continue to work with the REPL.

This is done by:

1. Making use of `[NSFileManager copyItemAtPath:toPath:error:]` to copy the bundle to the compiler output directory.
2. Making use of `[ABYContextManager bootstrapWithDepsFilePath:googBasePath:]`.
3. Explicitly loading our "top level" ClojureScript namespace(s) (and optionally calling any `^:export`ed init methods).

Replace the _Root View Initialization_ implementation in  `application:didFinishLaunchingWithOptions:` with code that will accomplish these additional goals: 

```objectivec
  // Set up the ClojureScript compiler output directory
  NSURL* compilerOutputDirectory = [[self privateDocumentsDirectory] URLByAppendingPathComponent:@"cljs-out"];
  
  // Ensure private documents directory exists
  [self createDirectoriesUpTo:[self privateDocumentsDirectory]];
  
  // Copy resources from bundle "out" to compilerOutputDirectory
  
  NSFileManager* fileManager = [NSFileManager defaultManager];
  fileManager.delegate = self;
  
  // First blow away old compiler output directory
  [fileManager removeItemAtPath:compilerOutputDirectory.path error:nil];
  
  // Copy files from bundle to compiler output driectory
  NSString *outPath = [[NSBundle mainBundle] pathForResource:@"out" ofType:nil];
  [fileManager copyItemAtPath:outPath toPath:compilerOutputDirectory.path error:nil];
  
  // Set up our context
  self.contextManager = [[ABYContextManager alloc] initWithContext:JSGlobalContextCreate(NULL)
                                           compilerOutputDirectory:compilerOutputDirectory];
  [self.contextManager setUpAmblyImportScript];
  
  // Inject our context into the BTHContextExecutor (it sets the static variable)
  [BTHContextExecutor setContext:self.contextManager.context];
  
  // Set React Native to intstantiate our BTHContextExecutor, doing this by slipping the executorClass
  // assignement between alloc and initWithBundleURL:moduleProvider:launchOptions:
  RCTBridge *bridge = [RCTBridge alloc];
  bridge.executorClass = [BTHContextExecutor class];
  bridge = [bridge initWithBundleURL:jsCodeLocation
                      moduleProvider:nil
                       launchOptions:launchOptions];
  
  // Set up a root view using the bridge defined above
  RCTRootView *rootView = [[RCTRootView alloc] initWithBridge:bridge
                                                   moduleName:@"AwesomeProject"];
  
  NSString* mainJsFilePath = [[compilerOutputDirectory URLByAppendingPathComponent:@"main" isDirectory:NO] URLByAppendingPathExtension:@"js"].path;
  
  NSURL* googDirectory = [compilerOutputDirectory URLByAppendingPathComponent:@"goog"];
  
  [self.contextManager bootstrapWithDepsFilePath:mainJsFilePath
                                    googBasePath:[[googDirectory URLByAppendingPathComponent:@"base" isDirectory:NO] URLByAppendingPathExtension:@"js"].path];
  
  
  
  dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(1 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
    JSContext* context = [JSContext contextWithJSGlobalContextRef:self.contextManager.context];
    [self requireAppNamespaces:context];
    
    // If you had an init function, it could be called explicitly here
    //JSValue* initFn = [self getValue:@"init" inNamespace:@"awesome-project.core" fromContext:context];
    //NSAssert(!initFn.isUndefined, @"Could not find the app init function");
    //[initFn callWithArguments:@[]];
  });
```

Note that the code above loads the namespace within a `dispatch_after` block; this allows React Native to make use of the event loop to load independently first.

This makes use of three more helper functions that need to be added to `AppDelegate`:
```objectivec
-(void)requireAppNamespaces:(JSContext*)context
{
  [context evaluateScript:[NSString stringWithFormat:@"goog.require('%@');", [self munge:@"awesome-project.core"]]];
}

- (JSValue*)getValue:(NSString*)name inNamespace:(NSString*)namespace fromContext:(JSContext*)context
{
  JSValue* namespaceValue = nil;
  for (NSString* namespaceElement in [namespace componentsSeparatedByString: @"."]) {
    if (namespaceValue) {
      namespaceValue = namespaceValue[[self munge:namespaceElement]];
    } else {
      namespaceValue = context[[self munge:namespaceElement]];
    }
  }
  
  return namespaceValue[[self munge:name]];
}

- (NSString*)munge:(NSString*)s
{
  return [[[s stringByReplacingOccurrencesOfString:@"-" withString:@"_"]
           stringByReplacingOccurrencesOfString:@"!" withString:@"_BANG_"]
          stringByReplacingOccurrencesOfString:@"?" withString:@"_QMARK_"];
}
```

Additionally, you need to revise `AppDelegate.h` to indicate that `AppDelegate` satisfies the `NSFileManagerDelegate` protocol (just add it after `UIApplicationDelegate`).

Now if you launch the app and then click on it you should see the "Hello from ClojureScript!" UI, even without being connected with a REPL. You can additionally connect with the Ambly REPL with the app set up this way and make runtime changes post-app-launch.

If building an app for release mode, much of the above can involve `#ifdef DEBUG` conditional compilation to omit the `ABYServer` Ambly REPL server implementation, load the single minified file, etc.