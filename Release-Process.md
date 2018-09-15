Ambly involves deployment to both CocoaPods and Clojars.

# Preparation
1. Update the main `README.md` with the new CocoaPods version (the bit that reads `pod "Ambly", "~> x.y.0"`)
2. Edit the `Ambly.podspec` file to reflect _x_._y_.0 (in two places `s.version` and `s.source`)
3. Update `Clojure/project.clj` with the new version (2nd argument to `defproject`).
4. Update the Ambly Demo app versions (iOS and tvOS) to match (not critical to do this, but can be done with Xcode).
5. Update the version number printed in the CLI app.
6. Push all changes to GitHub
7. Add a new release in GitHub.

# Deployment to CocoaPods
In the top-level directory:
```
pod spec lint Ambly.podspec 
pod trunk push Ambly.podspec
```

# Deployment to Clojars

In the `Clojure` directory: 
```
lein deploy clojars
```