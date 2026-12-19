# Sub-Store 2.44.53-r3.4ef51e377863

- Backend: 2.44.53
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
dbfdefae54bd33966c19c4d6ed2b74418c48c1242a2c0107c0c9ef484a3988ce  sub-store-runsv-2.44.53-r3.4ef51e377863-arm64-v8a.zip
fe547b2be73bbcd2d766e4a42cdec7678c9df48ce1deffeeff35f94473d75414  sub-store-runsv-2.44.53-r3.4ef51e377863-armeabi-v7a.zip
ab72fae988a14275190aadb490cb7fe8ab3202d71e23b411997bccd7649d50a8  sub-store-runsv-2.44.53-r3.4ef51e377863-x86_64.zip
630f86a6fa3b8717b249977fe9a1a03e98ea940481f9db694af853bbc025e85b  sub-store-runsv-2.44.53-r3.4ef51e377863-x86.zip
```
