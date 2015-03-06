Some notes on exploring how to have both React Native and ClojureScript in same JavaScriptCore.

Define a tiny "glue" class `ABYContextExecutor`, which is an extension of `RCTContextExecutor`. The only thing this extension really does is to inject a different `JSContext` into `RCTContextExecutor` (using public API!)

Header:

```objective-c
#import <Foundation/Foundation.h>
#import "../../ReactKit/Executors/RCTContextExecutor.h"
#import "ABYContextManager.h"

@interface ABYContextExecutor : RCTContextExecutor

+(void) setContext:(JSContext*)context;

@end
```

Implementation:

```objective-c
#import "ABYContextExecutor.h"

#import <JavaScriptCore/JavaScriptCore.h>

static JSContext* staticContext = nil;

@interface ABYContextExecutor()

@end

@implementation ABYContextExecutor

- (instancetype)init
{
    return [self initWithJavaScriptThread:[NSThread mainThread] globalContextRef:staticContext.JSGlobalContextRef];
}

+(void) setContext:(JSContext*)context
{
    staticContext = context;
}
@end
```

Then revise Tic Tac Toe `AppDelegate` to look like a mixture of original and Ambly Demo. 

In the below, I copied a `main.jsbundle` into the Xcode project, where the file was previously created using `curl http://localhost:8081/Examples/TicTacToe/TicTacToeApp.includeRequire.runModule.bundle -o main.jsbundle` when the package manager was running.

```objective-c
#import "AppDelegate.h"

#import "ABYServer.h"
#import "ABYContextManager.h"
#import "ABYContextExecutor.h"
#import "../../ReactKit/Base/RCTRootView.h"

@interface AppDelegate()

@property (strong, nonatomic) ABYServer* replServer;
@property (strong, nonatomic) ABYContextManager* contextManager;

@end

@implementation AppDelegate

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    NSURL *jsCodeLocation;
    RCTRootView *rootView = [[RCTRootView alloc] init];
    
    // Loading JavaScript code - uncomment the one you want.
    
    // ...
    
    // Set up the compiler output directory
    NSURL* compilerOutputDirectory = [[self privateDocumentsDirectory] URLByAppendingPathComponent:@"cljs-out"];
    [self createDirectoriesUpTo:compilerOutputDirectory];
    
    // Set up our context
    self.contextManager = [[ABYContextManager alloc] initWithCompilerOutputDirectory:compilerOutputDirectory];
    
    // Inject our context into the ABYContextExecutor (it sets the static variable)
    [ABYContextExecutor setContext:self.contextManager.context];
    
    // Set react native to use our ABYContextExecutor
    rootView.executorClass = [ABYContextExecutor class];
    
    jsCodeLocation = [[NSBundle mainBundle] URLForResource:@"main" withExtension:@"jsbundle"];
    
    rootView.scriptURL = jsCodeLocation;
    rootView.moduleName = @"TicTacToeApp";
    
    self.window = [[UIWindow alloc] initWithFrame:[UIScreen mainScreen].bounds];
    UIViewController *rootViewController = [[UIViewController alloc] init];
    rootViewController.view = rootView;
    self.window.rootViewController = rootViewController;
    [self.window makeKeyAndVisible];
    
    // Now that React Native has been initialized, fire up our REPL server
    self.replServer = [[ABYServer alloc] initWithContext:self.contextManager.context
                                 compilerOutputDirectory:compilerOutputDirectory];
    BOOL successful = [self.replServer startListening];
    if (!successful) {
        NSLog(@"Failed to start REPL server.");
    }
    
    return YES;
}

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
```