*Note*: See this instead: [ClojureScript-React-Native-Quick-Start](https://github.com/omcljs/ambly/wiki/ClojureScript-React-Native-Quick-Start).

Some notes on exploring how to have both React Native and ClojureScript in same JavaScriptCore, with Ambly connecting.

I created a [small utility class](https://github.com/mfikes/bentho) that helps inject our `JSContext` into React Native.

Here is how you can run things:

1. Clone https://github.com/facebook/react-native (last tested with [this commit](https://github.com/facebook/react-native/commit/5b01e41b24114371260f8314491bf9e3431e5b1c))
2. Go into `react-native/Examples/TicTacToe`
3. (Optional) Do `npm install`. This sets up so that the React Native packager can run.
4. Create `Podfile` with contents as below and do `pod install`.
5. Open `TicTacToe.xcworkspace`.
6. (Optional) In Xcode, navigate to the **Build Phases** for **React.xcodeproj** and add a `#` prior to `nc -w 5 ...` in the **Run Script** to disable the automatic startup of the React Native packager.
7. Navigate to the **Build Settings** for the **TicTacToe** target and in **Linking > Other Linker Flags** and replace `-ObjC` with `${inherited}`. 

### Podfile
```
source 'https://github.com/CocoaPods/Specs.git'
platform :ios, '8.0'

pod "Ambly", "~> 0.1.0"
pod "Bentho", "~> 0.1.0"
```

Then revise Tic Tac Toe `AppDelegate` to look like a mixture of original and Ambly Demo. 

The `AppDelegate` below is the same as for the Tic Tac Toe sample apart from editing as per below:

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

  // DELETE OR COMMENT THIS vvvvvvvvv

  //RCTRootView *rootView = [[RCTRootView alloc] initWithBundleURL:jsCodeLocation
  //                                                    moduleName:@"TicTacToeApp"
  //                                                 launchOptions:launchOptions];

  // DELETE OR COMMENT THIS ^^^^^^^^^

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
  
  // Set React Native to intstantiate our BTHContextExecutor, doing this by slipping the executorClass
  // assignement between alloc and initWithBundleURL:moduleProvider:launchOptions:
  RCTBridge *bridge = [RCTBridge alloc];
  bridge.executorClass = [BTHContextExecutor class];
  bridge = [bridge initWithBundleURL:jsCodeLocation
                      moduleProvider:nil
                       launchOptions:launchOptions];
  
  // Set up a root view using the bridge defined above
  RCTRootView *rootView = [[RCTRootView alloc] initWithBridge:bridge
                                                   moduleName:@"TicTacToeApp"];
    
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