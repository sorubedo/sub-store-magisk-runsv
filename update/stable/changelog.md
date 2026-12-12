# Sub-Store 2.44.51-r3.98d4560e906f

- Backend: 2.44.51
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
53b5a2173dca6314b1be4e80d8db199ca2379193ec716e6c2a2272bc9e9c3acf  sub-store-runsv-2.44.51-r3.98d4560e906f-arm64-v8a.zip
4696173ab331e18f066d63c5f22004b08e3edfbc7d6505cc819acfc20f35af85  sub-store-runsv-2.44.51-r3.98d4560e906f-armeabi-v7a.zip
ac64e0078609c8f024a238175bb57fc6ca96530c0ab0534be5bdb22dc6a38f0a  sub-store-runsv-2.44.51-r3.98d4560e906f-x86_64.zip
695cd8f64a77ca9cec3f79c4b939f15ef0093304107b4899e051d131ccb2ba61  sub-store-runsv-2.44.51-r3.98d4560e906f-x86.zip
```
