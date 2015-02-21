The Objective-C portion of Ambly has two components that you can integrate into your iOS app:

1. `ABYContextManager` provide a set of facilities for managing the JavaScriptCore execution engine
2. `ABYServer` for establishing the REPL server.

For development builds, only `ABYServer` is required. You can optionally additionally make use of `ABYContextManager` to help set up JavaScriptCore.

For production builds, neither is required. You can choose to use `ABYContextManager` for managing JavaScriptCore, or you can use any other mechanism to set up JavaScriptCore and load the compiled JavaScript.