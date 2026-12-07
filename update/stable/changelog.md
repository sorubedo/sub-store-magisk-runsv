# Sub-Store 2.44.41-r3.8ce7dedf6acf

- Backend: 2.44.41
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
c1d2ef6f037f26d715f4067eb6fa94081073b71cf9a6e0b0f51137b621ca6a40  sub-store-runsv-2.44.41-r3.8ce7dedf6acf-arm64-v8a.zip
c49ec671dcbef38e4142fc37394593a08cb99d2029c9b41e730afd849eaa8b42  sub-store-runsv-2.44.41-r3.8ce7dedf6acf-armeabi-v7a.zip
f2e7772d2a3bfd6471721e46f39cf45860382a3b0717b2861fa4174391168cf8  sub-store-runsv-2.44.41-r3.8ce7dedf6acf-x86_64.zip
4107e7535c6e7454494c04518435abdc77735fef90852cf3c31273c54fbda12b  sub-store-runsv-2.44.41-r3.8ce7dedf6acf-x86.zip
```
