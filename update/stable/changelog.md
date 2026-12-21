# Sub-Store 2.45.0-r3.e6ea324d3cb4

- Backend: 2.45.0
- Frontend: 2.34.6
- Android Node.js LTS: 24.24.0-1 (Termux nodejs-lts)
- Channel: stable

Requires runsvdir-magisk installed and rebooted first. Android 7.0+.
Merged frontend/backend, localhost port 3001, random backend path. No http-meta.
First install is down; use the action menu to view the URL and enable the service.

All programs and shared libraries live in /data/adb/runsvdir/service/sub-store.
Runs as root; default data is service/data. A running service restarts after update.
Node and libraries are replaced as a complete set; removed libraries are cleaned up.
Each ZIP contains one ABI: arm64-v8a, armeabi-v7a, x86_64 or x86.
The release ID covers backend, frontend, Node, dependency checksums and module revision.

```text
4f24b4424e0e524342bc730e92565e204beaa10b9ba8124d0767b0e72e328a8f  sub-store-runsv-2.45.0-r3.e6ea324d3cb4-arm64-v8a.zip
666e5c20c9d89231635d541060503789f700c3a257facb0b980a1ae987dc47c0  sub-store-runsv-2.45.0-r3.e6ea324d3cb4-armeabi-v7a.zip
8aefcf113c732bdbfc2c49ed9e9e21d325b05733f45d16f9ffb668787252b4f9  sub-store-runsv-2.45.0-r3.e6ea324d3cb4-x86_64.zip
1f5993d156e9ca1be92e3587161f418ba03b4eb454738f24ac5344d08f4ca05b  sub-store-runsv-2.45.0-r3.e6ea324d3cb4-x86.zip
```
