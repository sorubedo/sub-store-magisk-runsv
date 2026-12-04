# Sub-Store 2.44.39-r3.25c92f973eff

- Backend: 2.44.39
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
4e31f785e72161fbbf05ec2178045b0997d31e3be060724fafb72bcc72aa94b1  sub-store-runsv-2.44.39-r3.25c92f973eff-arm64-v8a.zip
9b0dd555e625a5e25c5dcb3ee658d529de1892e307f07498e42f3f096971af56  sub-store-runsv-2.44.39-r3.25c92f973eff-armeabi-v7a.zip
87a473defd3d8da76da479b633ecdfd7ecf104e56c57bfc55bae8d7a93e5e10a  sub-store-runsv-2.44.39-r3.25c92f973eff-x86_64.zip
527f92b416b1fa02229e11680b15f2bd3b02abee73ba50cb77fdfd10b8b9ec15  sub-store-runsv-2.44.39-r3.25c92f973eff-x86.zip
```
