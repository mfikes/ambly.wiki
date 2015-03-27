Some notes on exploring how to have both React Native and ClojureScript in same JavaScriptCore.

I created a [small utility class](https://github.com/mfikes/bentho) that helps inject our `JSContext` into React Native.

Here is how you can run things:

1. Clone https://github.com/facebook/react-native
2. Go into `react-native/Examples/TicTacToe` and create `Podfile` with contents as below.
3. Do `pod install`.
4. (Optional) Do `npm install`. This sets up so that the React Native packager can run.
4. Open `TicTacToe.xcworkspace`.
5. (Optional) In Xcode, navigate to the **Build Phases** for **ReactKit.xcodeproj** and add a `#` prior to `nc -w 5 ...` in the **Run Script** to disable the automatic startup of the React Native packager.
6. Navigate to the **Build Settings** for the **TicTacToe** target and in **Linking > Other Linker Flags** and replace `-ObjC` with `${inherited}`. 
7. Switch from **Basic** to **All** and in **Search Paths > Header SearchPaths** add `"$(SRCROOT)/../../ReactKit"` and choose **recursive** in the pulldown on the right.

### Podfile
```
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'

pod 'Ambly', :git => 'https://github.com/omcljs/ambly.git'
pod 'Bentho', :git => 'https://github.com/mfikes/bentho.git'
```

Then revise Tic Tac Toe `AppDelegate` to look like a mixture of original and Ambly Demo. 

In the below, I copied a `main.jsbundle` into the Xcode project, where the file was previously created using `curl http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle -o main.jsbundle` when the package manager was running. You can also just run the React Native packager.

The `AppDelegate` below is the same as for the Tic Tac Toe sample apart from 3 new hunks inserted as marked below.

```objective-c
#import "AppDelegate.h"

#import "RCTRootView.h"

// vvvvv   NEW HUNK 1 START   vvvvv

#import "ABYServer.h"
#import "ABYContextManager.h"
#import "BTHContextExecutor.h"

@interface AppDelegate()

@property (strong, nonatomic) ABYServer* replServer;
@property (strong, nonatomic) ABYContextManager* contextManager;

@end

// ^^^^^    NEW HUNK 1 END    ^^^^^

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    NSURL *jsCodeLocation;
    RCTRootView *rootView = [[RCTRootView alloc] init];
    
    // Loading JavaScript code - uncomment the one you want.
    // ... (Elided. Just make sure jsCodeLocation is set via OPTION 1 or OPTION 2)
    jsCodeLocation = [[NSBundle mainBundle] URLForResource:@"main" withExtension:@"jsbundle"];    
    
    rootView.scriptURL = jsCodeLocation;
    rootView.moduleName = @"TicTacToeApp";
    
// vvvvv   NEW HUNK 2 START   vvvvv

    // Set up the compiler output directory
    NSURL* compilerOutputDirectory = [[self privateDocumentsDirectory] URLByAppendingPathComponent:@"cljs-out"];
    [self createDirectoriesUpTo:compilerOutputDirectory];
    
    // Set up our context
    self.contextManager = [[ABYContextManager alloc] initWithCompilerOutputDirectory:compilerOutputDirectory];
    
    // Inject our context into the BTHContextExecutor (it sets the static variable)
    [BTHContextExecutor setContext:self.contextManager.context];
    
    // Set React Native to intstantiate our BTHContextExecutor
    rootView.executorClass = [BTHContextExecutor class];

// ^^^^^    NEW HUNK 2 END    ^^^^^

    self.window = [[UIWindow alloc] initWithFrame:[UIScreen mainScreen].bounds];
    UIViewController *rootViewController = [[UIViewController alloc] init];
    rootViewController.view = rootView;
    self.window.rootViewController = rootViewController;
    [self.window makeKeyAndVisible];
    
// vvvvv   NEW HUNK 3 START   vvvvv

    // Now that React Native has been initialized, fire up our REPL server
    self.replServer = [[ABYServer alloc] initWithContext:self.contextManager.context
                                 compilerOutputDirectory:compilerOutputDirectory];
    BOOL successful = [self.replServer startListening];
    if (!successful) {
        NSLog(@"Failed to start REPL server.");
    }
    
// ^^^^^    NEW HUNK 3 END    ^^^^^

    return YES;
}

- (NSURL *)privateDocumentsDirectory
{
   // Same as Ambly Demo
}

- (void)createDirectoriesUpTo:(NSURL*)directory
{
    // Same as Ambly Demo
}
```

The Ambly Demo private documents directory code is [here](https://github.com/omcljs/ambly/blob/master/ObjectiveC/Ambly%20Demo/Ambly%20Demo/AppDelegate.m#L50).