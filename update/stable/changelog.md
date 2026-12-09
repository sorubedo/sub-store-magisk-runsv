# Sub-Store 2.44.45-r3.ff0e448da635

- Backend: 2.44.45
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
20cf988896b5edcd62c9b3a37765e7003b719329c3a3af3b71bb2acf460db818  sub-store-runsv-2.44.45-r3.ff0e448da635-arm64-v8a.zip
b68dc7969ed5b66c619b17319a57a3c9efc8b6cd8d1990ab91569fb35dd48bb8  sub-store-runsv-2.44.45-r3.ff0e448da635-armeabi-v7a.zip
74ded383368037c1b3abf8b2a8d50a0febe2cae387f756ed3d15bbbc4938e970  sub-store-runsv-2.44.45-r3.ff0e448da635-x86_64.zip
38a54f4d4926ba6b0314f84d8b21b9545741df67a7ec0590ef296bd0d0eb2eed  sub-store-runsv-2.44.45-r3.ff0e448da635-x86.zip
```
