## Goals

The overall goal is to provide infrastructural support for developing apps with Om targeting React Native on iOS (allowing for Android in the future).

## Background

The current React Native toolchain involves editing JavaScript and, upon saving, loading the JavaScript into a JavaScript engine. When refreshing the running app, the native component tree re-renders, reflecting the updated code. 

The engine can be on-device (JavaScriptCore) or off-device (V8 in Chrome, taking advantage of Dev Tools facilities). In either case, the native code establishes a bridge with the JavaScript engine.

While the React Native toolchain caters to directly editing JavaScript, there is an opportunity to provide an improved experience catering to the needs of Om developers and the ClojureScript toolchain.

## Vision

The motivations for building something like Ambly include:

* A ClojureScript REPL directly into an Om-based React Native app.
* Tighter integration, making the end-to-end development experience seamless.

Ambly wouldn't be _required_ for Om targeting React Native, but it is a good piece of dedicated infrastructure where dev tooling needs can be addressed to help achieve the overall goals.

Additionally, Ambly has potential use for any ClojureScript programmer who wants to target iOS.