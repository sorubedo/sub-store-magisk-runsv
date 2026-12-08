# Sub-Store 2.44.43-r3.44982242f01a

- Backend: 2.44.43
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
cdef3349a0757426d05545a1a838cf38b00e9835e1a1b7982cb28e3249d58ca3  sub-store-runsv-2.44.43-r3.44982242f01a-arm64-v8a.zip
5c55f73d213b943a1806592baa63fc8384c984d12fe287fe99d73248780437e3  sub-store-runsv-2.44.43-r3.44982242f01a-armeabi-v7a.zip
36b9a61de3b5e26a03747ec0ff03c31e91f7479b92e3d4c91d2c14410278628f  sub-store-runsv-2.44.43-r3.44982242f01a-x86_64.zip
724a885b92536b9528496187b3e9f0f57d2bfba3cfb416d26cdce12dfdea521c  sub-store-runsv-2.44.43-r3.44982242f01a-x86.zip
```
