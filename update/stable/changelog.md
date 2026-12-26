# Sub-Store 2.46.1-r3.161356ae0c8c

- Backend: 2.46.1
- Frontend: 2.35.0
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
379874baf08d2c4a9e071704bf01eff4d4a80ad15c716022138630dfe1e0a29d  sub-store-runsv-2.46.1-r3.161356ae0c8c-arm64-v8a.zip
31e3f6446bd6abbc5125b3a34282bf411cf7e86012ebd9af5032a36652137536  sub-store-runsv-2.46.1-r3.161356ae0c8c-armeabi-v7a.zip
ef8d1c4498aed59bd0b530d64735def79694ed1c1631c8b90c17458202bb7bb7  sub-store-runsv-2.46.1-r3.161356ae0c8c-x86_64.zip
d0b81d2c8c6cd14a4290fe7f27f4e9f21ecdbf659873a585a9873ed070d21991  sub-store-runsv-2.46.1-r3.161356ae0c8c-x86.zip
```
