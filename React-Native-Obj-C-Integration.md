Design notes on how an iOS app might integrate Ambly into React Native from the Objective-C perspective.

`RCTRootView` is created in `AppDelegate`. A `RCTJavaScriptExecutor` can be set prior to calling `[RCTRootView setScriptURL:]`. But, setting the script URL causes `[RCTRootView loadBundle]` to be called which unconditionally rates and set an instance of `RCTContextExecutor` as the `RCTJavaScriptExecutor` implementation.

If Facebook revises `RCTRootView` to honor `[RCTRootView setExecutor:]`, then that would serve as a hook for an app to install its own `JSContext`.

Alternatively, `executor` is a property on `RCTRootView`. Perhaps its value can be read, cast to `RCTContextExecutor`, but the `JSGlobalContextRef` held inside as an implementation detail.

The other, more drastic option is for an app to extend or completely replace `RCTRootView` with its own implementation that provides the needed hooks.

*UPDATE*

`RCTRootView` now lets you specify the class of the `RCTJavaScriptExecutor` to use. This lets you override the default of `RCTContextExecutor`.