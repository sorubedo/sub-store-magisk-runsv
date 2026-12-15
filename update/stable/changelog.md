# Sub-Store 2.44.52-r3.2bc7391fcfe8

- Backend: 2.44.52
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
a0eed7c17453ab8e98ddaa5536ebb1cfe8a6487f1ec7c717cd1aa7c4eebe3be2  sub-store-runsv-2.44.52-r3.2bc7391fcfe8-arm64-v8a.zip
e7bce907d6df855de24f5c31e93621fb860d738e03c165999e7034e2e00ed59a  sub-store-runsv-2.44.52-r3.2bc7391fcfe8-armeabi-v7a.zip
a86c5bf6907db0d77ce7a30a77baf6ac40f6f42ff142a941920356abaf4caa3e  sub-store-runsv-2.44.52-r3.2bc7391fcfe8-x86_64.zip
4a4e315a70bbec43789c1c2ea06e686dd6c99cd9e7c704209038c2bdc46ce3d9  sub-store-runsv-2.44.52-r3.2bc7391fcfe8-x86.zip
```
