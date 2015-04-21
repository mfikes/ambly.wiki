The Objective-C portion of Ambly has two components that you can integrate into your iOS app:

1. `ABYContextManager` provide a set of facilities for managing the JavaScriptCore execution engine
2. `ABYServer` for establishing the REPL server.

<table>
 <tr><th>Component</th><th>Dev</th><th>Prod</th></tr>
 <tr><td>ABYContextManager</td><td>Optional</td><td>Optional</td></tr>
 <tr><td>ABYServer</td><td>Required</td><td>Not Recommended</td></tr>
</table>

For development builds, only `ABYServer` is required. You can optionally additionally make use of `ABYContextManager` to help set up JavaScriptCore.

For production builds, neither is required. You can choose to use `ABYContextManager` for managing JavaScriptCore, or you can use any other mechanism to set up JavaScriptCore and load the compiled JavaScript.

For more detail, check out [this blog post](http://blog.fikesfarm.com/posts/2015-03-05-ambly-app-bootstrapping.html) describing the integration of Ambly into a [non-trivial demo app](https://github.com/mfikes/shrimp) can be found.