# Sub-Store 2.44.35-r3.f24453809a9e

- Backend: 2.44.35
- Frontend: 2.34.6
- Android Node.js LTS: 24.22.3 (Termux nodejs-lts)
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
b5540975bef5c7eec10dceefeae914db55c8d13a27001e084541d45fa4ab0707  sub-store-runsv-2.44.35-r3.f24453809a9e-arm64-v8a.zip
cd5e6933c36f94c7dea8d047ea0f577432295f4b4f340dead74757a69e8ecad0  sub-store-runsv-2.44.35-r3.f24453809a9e-armeabi-v7a.zip
5f87cdba7eb802012388b4b8675fc27cc126d18f2cce98e20f8c12f671412874  sub-store-runsv-2.44.35-r3.f24453809a9e-x86_64.zip
c5ab73a1b1e24feabd1154d4f6abebd39370b5b26cd3e419d653e48eee106d2a  sub-store-runsv-2.44.35-r3.f24453809a9e-x86.zip
```
