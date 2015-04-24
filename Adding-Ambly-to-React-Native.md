Some notes on exploring how to have both React Native and ClojureScript in same JavaScriptCore, with Ambly connecting.

Note: The approach below was working with the React Native pre-release, but with 0.1.0, https://github.com/facebook/react-native/issues/288 results in ClojureScript being in a separate JavaScriptCore instance from React Native, but James Ide's proposed patch fixes the issue. (Just edit your local copy of React Native to add the dispatch async as James does [here](https://github.com/ide/react-native/commit/e1620979f19a5780301aff5e747317d139b590aa).)

Update: Things have evolved, so the approach no longer works with the latest React Native code. I chatted with James Ide in `#reactnative` about the disposition of [#288](https://github.com/facebook/react-native/issues/288), and he indicates that [#652](https://github.com/facebook/react-native/pull/652) needs to be merged. He asked me to comment on that ticket expressing interest, so I did.

I created a [small utility class](https://github.com/mfikes/bentho) that helps inject our `JSContext` into React Native.

Here is how you can run things:

1. Clone https://github.com/facebook/react-native
2. Go into `react-native/Examples/TicTacToe` and create `Podfile` with contents as below.
3. Do `pod install`.
4. (Optional) Do `npm install`. This sets up so that the React Native packager can run.
4. Open `TicTacToe.xcworkspace`.
5. (Optional) In Xcode, navigate to the **Build Phases** for **React.xcodeproj** and add a `#` prior to `nc -w 5 ...` in the **Run Script** to disable the automatic startup of the React Native packager.
6. Navigate to the **Build Settings** for the **TicTacToe** target and in **Linking > Other Linker Flags** and replace `-ObjC` with `${inherited}`. 

### Podfile
```
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'

pod 'Ambly', :git => 'https://github.com/omcljs/ambly.git'
pod 'Bentho', :git => 'https://github.com/mfikes/bentho.git'
```

Then revise Tic Tac Toe `AppDelegate` to look like a mixture of original and Ambly Demo. 

The `AppDelegate` below is the same as for the Tic Tac Toe sample apart from 4 new hunks inserted as marked below.

```objective-c
/**
 * The examples provided by Facebook are for non-commercial testing and
 * evaluation purposes only.
 *
 * Facebook reserves all rights not expressly granted.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
 * OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NON INFRINGEMENT. IN NO EVENT SHALL
 * FACEBOOK BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN
 * AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
 * CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
 */

#import "AppDelegate.h"

#import "RCTRootView.h"

// NEW CHUNK 1 START vvvvvvvvvvv

#import "ABYServer.h"
#import "ABYContextManager.h"
#import "BTHContextExecutor.h"

@interface AppDelegate()

@property (strong, nonatomic) ABYServer* replServer;
@property (strong, nonatomic) ABYContextManager* contextManager;

@end

// NEW CHUNK 1 END ^^^^^^^^^^^^^

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
  NSURL *jsCodeLocation;

  // Loading JavaScript code - uncomment the one you want.

  // OPTION 1
  // Load from development server. Start the server from the repository root:
  //
  // $ npm start
  //
  // To run on device, change `localhost` to the IP address of your computer, and make sure your computer and
  // iOS device are on the same Wi-Fi network.
  jsCodeLocation = [NSURL URLWithString:@"http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle"];

  // OPTION 2
  // Load from pre-bundled file on disk. To re-generate the static bundle, run
  //
  // $ curl http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle -o main.jsbundle
  //
  // and uncomment the next following line
  // jsCodeLocation = [[NSBundle mainBundle] URLForResource:@"main" withExtension:@"jsbundle"];

  RCTRootView *rootView = [[RCTRootView alloc] initWithBundleURL:jsCodeLocation
                                                      moduleName:@"TicTacToeApp"
                                                   launchOptions:launchOptions];

  // NEW CHUNK 2 START vvvvvvvvvvv

  // Set up the compiler output directory
  NSURL* compilerOutputDirectory = [[self privateDocumentsDirectory] URLByAppendingPathComponent:@"cljs-out"];
  [self createDirectoriesUpTo:compilerOutputDirectory];
    
  // Set up our context
  self.contextManager = [[ABYContextManager alloc] initWithContext:[[JSContext alloc] init]
                                           compilerOutputDirectory:compilerOutputDirectory];
  [self.contextManager setUpAmblyImportScript];
    
  // Inject our context into the BTHContextExecutor (it sets the static variable)
  [BTHContextExecutor setContext:self.contextManager.context];
    
  // Set React Native to intstantiate our BTHContextExecutor
  rootView.executorClass = [BTHContextExecutor class];
    
  // NEW CHUNK 2 END ^^^^^^^^^^^^^

  self.window = [[UIWindow alloc] initWithFrame:[UIScreen mainScreen].bounds];
  UIViewController *rootViewController = [[UIViewController alloc] init];
  rootViewController.view = rootView;
  self.window.rootViewController = rootViewController;
  [self.window makeKeyAndVisible];
  
  // NEW CHUNK 3 START vvvvvvvvvvv
  
  // Now that React Native has been initialized, fire up our REPL server
  self.replServer = [[ABYServer alloc] initWithContext:self.contextManager.context
                               compilerOutputDirectory:compilerOutputDirectory];
  BOOL successful = [self.replServer startListening];
  if (!successful) {
      NSLog(@"Failed to start REPL server.");
  }
   
  // NEW CHUNK 3 END ^^^^^^^^^^^^^
 
  return YES;
}

// NEW CHUNK 4 START vvvvvvvvvvv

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

// NEW CHUNK 4 END ^^^^^^^^^^^

@end
```