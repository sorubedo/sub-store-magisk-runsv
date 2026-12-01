# Sub-Store 2.44.36-r3.606f795a76c9

- Backend: 2.44.36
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
5ccec16af8cfbaaeb6e6744244ab836c512aaea107e1b9de241143f2dc0b9ada  sub-store-runsv-2.44.36-r3.606f795a76c9-arm64-v8a.zip
f4378f3f25ec6d6ee13596067a9a77faf4c3ba82924d4a2139f52df05074b2e7  sub-store-runsv-2.44.36-r3.606f795a76c9-armeabi-v7a.zip
6a33c0b8eba7049a4eac018ec18a151e11654b17651a9a23d6a0deba5ce7480b  sub-store-runsv-2.44.36-r3.606f795a76c9-x86_64.zip
663ab0236250e8134e5c6ee61345b5adfd1b4b273f1030dd5761e748226af593  sub-store-runsv-2.44.36-r3.606f795a76c9-x86.zip
```
