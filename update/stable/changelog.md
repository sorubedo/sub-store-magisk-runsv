# Sub-Store 2.46.2-r3.8b67ee5b03f6

- Backend: 2.46.2
- Frontend: 2.35.1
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
6a3c057c325936bc0e32cf0bb77b21f22e490b4fdc6ad0d6e616e29d94643604  sub-store-runsv-2.46.2-r3.8b67ee5b03f6-arm64-v8a.zip
4ddab1e034836c77bcfb588dcebe3bbda2e6ecc431d956c96b22da901d331419  sub-store-runsv-2.46.2-r3.8b67ee5b03f6-armeabi-v7a.zip
99d2118a6098b74bd4c476206851a1bd1b278aa7e21027e2b47d9d6c13edc55e  sub-store-runsv-2.46.2-r3.8b67ee5b03f6-x86_64.zip
14d8e182d68ef5264e2b50c60e3e90d5782e5ba7abe87cb860ed40efee58e9d2  sub-store-runsv-2.46.2-r3.8b67ee5b03f6-x86.zip
```
