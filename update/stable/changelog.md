# Sub-Store 2.44.51-r3.7b41fb3f6175

- Backend: 2.44.51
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
3ffd5a69ee5d74481d0d5d60f3f3b9e1f23ebb3211d674311d334f4d0e29a957  sub-store-runsv-2.44.51-r3.7b41fb3f6175-arm64-v8a.zip
233aaf2ae18480891869c5f230674eceb3321ebe14dc2e91ca5b68a5ad67f94f  sub-store-runsv-2.44.51-r3.7b41fb3f6175-armeabi-v7a.zip
8d1607b1f827957252a825f2bd620c800f4d2bf8602ef4e83f9044f9456b0914  sub-store-runsv-2.44.51-r3.7b41fb3f6175-x86_64.zip
9efe784393fd14b6065f61ea278a2d4016a54ce4b6fdad51015455bc09bc0dd2  sub-store-runsv-2.44.51-r3.7b41fb3f6175-x86.zip
```
