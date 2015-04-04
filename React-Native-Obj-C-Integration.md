Design notes on how an iOS app might integrate Ambly into React Native from the Objective-C perspective.

`RCTRootView` is created in `AppDelegate`. A `RCTJavaScriptExecutor` can be set prior to calling `[RCTRootView setScriptURL:]`. But, setting the script URL causes `[RCTRootView loadBundle]` to be called which unconditionally rates and set an instance of `RCTContextExecutor` as the `RCTJavaScriptExecutor` implementation.

If Facebook revises `RCTRootView` to honor `[RCTRootView setExecutor:]`, then that would serve as a hook for an app to install its own `JSContext`.

Alternatively, `executor` is a property on `RCTRootView`. Perhaps its value can be read, cast to `RCTContextExecutor`, but the `JSGlobalContextRef` held inside as an implementation detail.

The other, more drastic option is for an app to extend or completely replace `RCTRootView` with its own implementation that provides the needed hooks.

*UPDATE*

`RCTRootView` now lets you specify the class of the `RCTJavaScriptExecutor` to use. This lets you override the default of `RCTContextExecutor`.

*UPDATE 2* 

How do we use this? Hmm. At the bottom of [JSContext.h](http://opensource.apple.com/source/JavaScriptCore/JavaScriptCore-7537.65/API/JSContext.h) you can see how to get a `JSGlobalContextRef` from a `JSContext`. Using that you can make a `RCTContextExecutor`. using `[RCTContextExecutor  initWithJavaScriptThread: globalContextRef:]`. We could have a `RCTJavaScriptExecutor` implementation that stashes any instance of itself created in a static var, and have that implementation wrap a `RCTContextExecutor` created with our `JSContext`. We could treat it as a singleton. I'm assuming we _need_ access to the `JSContext` no matter what happens so we can set up `requires` etc.

## Problem Description

React Native ships with two very useful executors, a multithreading aware `RCTContextExector` and a debugging friendly `RCTWebViewExecutor`. We would like Ambly to work seamlessly without having to duplicate all of their logic. Both of the concrete implementations implement the `RCTJavaScriptExecutor` protocol. This is restrictive, you can only invoke methods on JavaScript objects and get the result, or evaluate a JavaScript string (the result will be discarded). Both methods however return the error if any.

## Solution

We can use `evaluateApplicationScript:...` to install our own eval object. We can then use `executeJSCall:...` to evaluate user supplied forms. `evaluateApplicationScript:...` can be used for loading compiled namespaces etc.

However we should treat both of these as *implementation* details. We should provide a higher level protocol and design Ambly around it. This protocol should also expose only three *asynchronous* ways of communicating with the JavaScript context. In order to talk to React native we should investigate extending the two React Native executors to our [protocol at runtime](http://stackoverflow.com/questions/2615725/how-to-create-a-protocol-at-runtime-in-objective-c). We should verify that this can work within Ambly itself by doing so to some other trivial custom `JSContext` wrapper.

The obvious benefit is that we can simply piggieback on all the work that React Native has done without duplicating any code. When building Ambly can use runtime reflection to check for the React Native executors and patch them. Once the patching has been done there is nothing more for us to do. We simply talk to the executor supplied to `RTCRootView`.

### Implementation

We should supply a protocol `ABYJavaScriptExecutor`. The signatures should match the two method `RCTJavaScriptExecutor` along with an additional also *asynchronous* `jsBootstrap` signature. `ABYServer` initialization method would then look something like this:

```objective-c
-(id)initWithContext:(id<ABYJavaScriptExecutor>)context 
     compilerOutputDirectory:(NSURL*)compilerOutputDirectory;
```

We should supply some static class method for taking an arbitrary object and extending it to our protocol dynamically. This method would take two selectors:

```objective-c
+ (void) extendToABYJavaScriptExecutor:(id)class 
         jsBootstrap:(SEL)x
         jsInvoke:(SEL)y
         jsEval:(SEL)z;
```

### Alternatives

Alternatives to dynamic protocol extension are `NSInvocation` and Objective-C blocks. `NSInvocation` instances are stateful objects unless I am mistaken. Objective-C blocks seem like they would fit the bill, however the protocol approach has the benefit of idiomatic verification when not used in a dynamic way.

# Update

Currently, just using a simple approach: https://github.com/mfikes/bentho

The ideas in this page probably lead to a cleaner solution but the above (Bentho) gets us by for now.