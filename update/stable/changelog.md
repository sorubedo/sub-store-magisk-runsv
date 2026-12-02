# Sub-Store 2.44.38-r3.15cbdb6d1150

- Backend: 2.44.38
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
7f0de5ad02682e33eed1c6a2913ebb7bab8bb025e981b75ece64104396846c3b  sub-store-runsv-2.44.38-r3.15cbdb6d1150-arm64-v8a.zip
c3dd5809af8c107f06405c6faf6a2de851a09e2513540f1370844fb20f1afd33  sub-store-runsv-2.44.38-r3.15cbdb6d1150-armeabi-v7a.zip
e3a1a96544074339068dc94e0793889e508e33dd345b54cc77ede2b826f9ed9d  sub-store-runsv-2.44.38-r3.15cbdb6d1150-x86_64.zip
b20d214d83740e19ee130987cfe404444e467de30d75d215e5fd9f7db42b8f23  sub-store-runsv-2.44.38-r3.15cbdb6d1150-x86.zip
```
