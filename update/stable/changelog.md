# Sub-Store 2.46.0-r3.9c446d4240b3

- Backend: 2.46.0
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
6b036140945e143365ae16580616149234dfaf90657b6e1f05c9ef238fcdc6a7  sub-store-runsv-2.46.0-r3.9c446d4240b3-arm64-v8a.zip
bf38466612456f30b08d26378ad81dcb727e70689d5a3401bc650b1a4f940553  sub-store-runsv-2.46.0-r3.9c446d4240b3-armeabi-v7a.zip
4109b90c7e963566c09b56c5331aca2dc53c9fb6745bfa140d5a578e89ae9733  sub-store-runsv-2.46.0-r3.9c446d4240b3-x86_64.zip
7d87fb6f01670819181b0d4dd5d51f5368cee1670ae31e08e6676fbe18d487b6  sub-store-runsv-2.46.0-r3.9c446d4240b3-x86.zip
```
