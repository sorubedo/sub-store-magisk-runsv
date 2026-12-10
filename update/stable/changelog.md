# Sub-Store 2.44.49-r3.d2e4b5834b2c

- Backend: 2.44.49
- Frontend: 2.34.6
- Android Node.js LTS: 24.23.0 (Termux nodejs-lts)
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
0c1db916ccb35ff8e847f3004e335c48386f4743aaa7408dc6b7e98634a31d02  sub-store-runsv-2.44.49-r3.d2e4b5834b2c-arm64-v8a.zip
33471dd011a6cac57d00bed15d06c0008a9ff4dc50948ceef8af774d324de472  sub-store-runsv-2.44.49-r3.d2e4b5834b2c-armeabi-v7a.zip
d7ad74d4f0f83e16e7040238741794765c6b4e254a200082472347dc6583092f  sub-store-runsv-2.44.49-r3.d2e4b5834b2c-x86_64.zip
69f7bfec0bee72920f4becc527ee96ebc03808642acf1882f3b30d423e367d6c  sub-store-runsv-2.44.49-r3.d2e4b5834b2c-x86.zip
```
