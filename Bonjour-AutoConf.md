Goal is to, when starting REPL, allow users to pick device to connect to.

## Browsing Example

```
orion:~ mfikes$ dns-sd -B _http._tcp .
Browsing for _http._tcp
DATE: ---Mon 16 Feb 2015---
 8:41:12.285  ...STARTING...
Timestamp     A/R    Flags  if Domain               Service Type         Instance Name
 8:41:12.286  Add        3   6 local.               _http._tcp.          Ambly WebDAV Server on Mike’s Light Grey iPad
 8:41:12.286  Add        3   6 local.               _http._tcp.          Ambly WebDAV Server on iPhone Simulator
 8:41:12.286  Add        3   6 local.               _http._tcp.          Ambly WebDAV Server on Mike's iPod touch
 8:41:12.286  Add        3   6 local.               _http._tcp.          Living Room
 8:41:12.286  Add        3   9 local.               _http._tcp.          Ambly WebDAV Server on iPhone Simulator
 8:41:12.286  Add        2  10 local.               _http._tcp.          Ambly WebDAV Server on iPhone Simulator
```

### Getting Connection info

```
orion:~ mfikes$ dns-sd -L AmblyServer _http._tcp .
Lookup AmblyServer._http._tcp.local
DATE: ---Mon 16 Feb 2015---
 8:10:24.278  ...STARTING...
 8:10:24.279  AmblyServer._http._tcp.local. can be reached at Mikes-Light-Grey-iPad.local.:8080 (interface 6) Flags: 2
```

## Command-Line Mounting of WebDAV

(Only needed unless ClojureScript compiler talks WebDAV directly).

```
$ mkdir /Volumes/Ambly-Mikes-Light-Grey-iPad
$ mount_webdav http://Mikes-Light-Grey-iPad.local:8080/ /Volumes/Ambly-Mikes-Light-Grey-iPad
```

and later

```
umount /Volumes/Ambly-Mikes-Light-Grey-iPad
```

# Design

## Inside of `-setup`

Use some Java Bonjour browsing library.

`com.apple.dnssd` is mentioned [here](http://www.onjava.com/pub/a/onjava/excerpt/bonjour_ch08/)

When the REPL starts, present list of discovered Ambly endpoints, and let user pick one.

```
  [1] Mike’s Light Grey iPad
  [2] Mike's iPod touch
  [3] iPhone Simulator

  Choose target to connect to: _
```

Then the REPL manually sets up the mount point (until / if ClojureScript support WebDAV as `:output-dir`).

The REPL sets `:host` and `:output-dir` based on user's choice, and returns the `{:merge ...}` construct needed to communicate `:output-dir` back out to to the compiler environment.

## Inside of -tear-down

Use the command-line to unmount the WebDAV share.


# Bonjour Client Library

```clojure
(com.apple.dnssd.DNSSD/browse "_http._tcp" 
  (reify com.apple.dnssd.BrowseListener 
    (serviceFound [this browser flags if-index service-name reg-type domain] 
      (println "service found")
      (prn browser flags if-index service-name reg-type domain)) 
    (serviceLost [this browser flags if-index service-name reg-type domain] 
      (println "service lost")
      (prn browser flags if-index service-name reg-type domain))))
```

```
service found
=> #<AppleBrowser com.apple.dnssd.AppleBrowser@35612e7c>
#<AppleBrowser com.apple.dnssd.AppleBrowser@35612e7c> 3 6 "Living Room" "_http._tcp." "local."
service found
#<AppleBrowser com.apple.dnssd.AppleBrowser@35612e7c> 3 6 "Ambly WebDAV Server on iPhone Simulator" "_http._tcp." "local."
service found
#<AppleBrowser com.apple.dnssd.AppleBrowser@35612e7c> 3 9 "Ambly WebDAV Server on iPhone Simulator" "_http._tcp." "local."
service found
#<AppleBrowser com.apple.dnssd.AppleBrowser@35612e7c> 2 10 "Ambly WebDAV Server on iPhone Simulator" "_http._tcp." "local."
```