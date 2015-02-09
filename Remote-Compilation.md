When running in the simulator the existing ClojureScript compilation pipeline is simple and satisfactory. However when running on an actual device we want to support all REPL interactions including those that today drive incremental compilation (think `:reload` and `:reload-all`).

## Architecture

In a typical workflow we imagine a user has compiled all of his dev time files including source maps, analysis caching, ClojureScript sources copied out of JARs, generated JavaScript etc. into an `:output-dir`. For the simplest most straightforward approach that replicates the setup of the simulator this `:output-dir` should be copied into the application's bundle.

However this leave's the open question, what happens when you connect a REPL to a remote device?

## WebDAV

The ClojureScript compiler compiles to `:output-dir` in only a few key places. There is in fact no requirement that `:output-dir` be local to the development machine. `:output-dir` could in fact be a WebDAV server running on the device itself. When connecting a REPL to the running application we could use `PROPFIND` to get the current directory structure. Once we have that we can treat the WebDAV server as a simple remote file system - instead of worrying about synchronization between local compiled state and remote compiled state, we can simply read everything off the device - source maps, analysis caches, etc. When compilation is triggered we can simply `PUT` and so on.

### Client

There are many possible routes to go with WebDAV clients. I've looked at Apache Jackrabbit, Sardine, Milton, http-kit, clj-http, and Apache HttpComponent.

* Jackrabbit is far too wide in scope (a compliant JCR implementation)
* Sardine is small and written over Apache HttpComponent, but an extra dependency
* Milton has licensing issues
* http-kit, has no dependencies but this is a liability more than a benefit
* clj-http has numerous dependencies, also written over Apache HttpComponent
* Apache HttpComponent is simple, well maintained and we only need a small bit of functionality

Of these options going with plain Apache HttpComponent will likely provide the least amount of hassle in the long run.

### Server

GCDWebServer is a GCD based WebServer that ships with WebDAV support. It is installable via CocoaPods. The project seems active and well maintained and my experience with it so far has been positive. It just works as advertised.

## Bonjour (MDNS)

By leveraging MDNS (aka ZeroConf/Bonjour) we can make the REPL workflow likely better than the one offered by regular ClojureScript REPLs. MDNS would allow us to automatically connect both the REPL as well as the WebDAV connection.


# Notes from Mike

With Goby, here is what I experience: I compile with `:whitespace` and the resulting single `.js` file is bundled with the app and the app launches. Then I connect with Weasel and Weasel analyzes the source. (If you comment out that analysis step in Weasel, things still work but you get warnings if you refer to things that exist in your codebase.) Of course, in this simple setup, if you revise and recompile anything in your project, this produces a new `.js` file that the app knows nothing about. So, with Weasel and Goby, I end up sending new function definitions to the app via the REPL.

The bit I'm noodling on is how to get the REPL to know about new stuff that may have been compiled and sent to the app via WebDAV. Let's say you define a new function and it makes it's way into the app via JS pushed via WebDAV. You would like to then be able to call this new function from the REPL. I think this boils down to something related to analysis in the REPL. 

I'm gonna learn more about `:reload` and `:reload-all`. I've heard of them but have no experience. I think this was core to an explanation Craig Andera gave at our group for his workflow involving Sierra's Component. I still want to understand it, vs the style that Figwheel offers.