In line with the remote compilation architecture, here is how you can establish an on-device REPL:

In Xcode, launch the app on your device so you can see its IP address (where the WebDAV server is running).

```
[INFO] GCDWebDAVServer started on port 80 and reachable at http://10.0.1.6/
```

On your Mac, mount that WebDav server using finder. Go > Connect to Server &hellip; Put the WebDav endpoint into the Server Address field (in this case `http://10.0.1.6/`). Authenticate as Guest.

 