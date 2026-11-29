# Sub-Store 2.44.33-r3.a8ac620d49a1

- Backend: 2.44.33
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
0a69577628e74007125298e10f093bafe27d6d3b124b50ee452d6020e3448a6c  sub-store-runsv-2.44.33-r3.a8ac620d49a1-arm64-v8a.zip
5fe5f81da3c01068b7ddb843d247ca0ba8acbdbbe230181096ec06a67e86ca82  sub-store-runsv-2.44.33-r3.a8ac620d49a1-armeabi-v7a.zip
030c5e9d871d2738931f6389e34a9fa03b8dc4cef26caa413ee4dfd79fb85271  sub-store-runsv-2.44.33-r3.a8ac620d49a1-x86_64.zip
d97f1a15697d7196b58abbf65a746eaa732ce2d6237119bbe736ef696d9b6b22  sub-store-runsv-2.44.33-r3.a8ac620d49a1-x86.zip
```
