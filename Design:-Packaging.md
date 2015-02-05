# Design Notes on Packaging

If we end up releasing this stuff, that could involve Clojars and CocoaPods.

In its current form, you could see that the REPL impl could be a Clojars artifact, and the files in `ObjectiveC/src/` could be a CocoaPods. 

You could imagine, if the Objective-C code were reusable in its current form, the `ObjectiveC/src/` could be used by some iOS app out there, while the stuff under the `Ambly Demo` tree simply shows how to use it. 

I (Mike) have released Goby as a "hybrid" Clojars/CocoaPods "thing", and where the [Goby PodSpec](https://github.com/mfikes/goby/blob/master/Goby.podspec) illustrates how a portion of the tree containing Objective-C source was release.