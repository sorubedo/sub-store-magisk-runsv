# Sub-Store 2.44.40-r3.2aa1710607f7

- Backend: 2.44.40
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
3589a8b0f1535423bcfd7ba280dfce6780160c8fbda57dd393e1669c9944cad3  sub-store-runsv-2.44.40-r3.2aa1710607f7-arm64-v8a.zip
180283011fd7f463b2984a069c8c50e9a7c920749ffd02c0de31aa39fe5ed821  sub-store-runsv-2.44.40-r3.2aa1710607f7-armeabi-v7a.zip
a154b0a583abd6139e8eb90507f383b34ef52ba13e9b945779d3b7a80e98b784  sub-store-runsv-2.44.40-r3.2aa1710607f7-x86_64.zip
802afb4e7506fd85e34b75bca5db4d70e475f2332da1e82a44a9f2a60e614166  sub-store-runsv-2.44.40-r3.2aa1710607f7-x86.zip
```
