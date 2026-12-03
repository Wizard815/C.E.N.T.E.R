# Arbiter

Unmanic plugins for the media library.

- **Repo:** [Wizard815/Arbiter](https://github.com/Wizard815/Arbiter) (MIT, because it imports GPL Unmanic code)
- **Runs on:** inside Unmanic on Unraid (upload the zip to port 8888)
- **Status:** built, Media Doctor tested against real Unmanic 0.4.1, as of 2026-12-03

| Plugin | What it does |
|---|---|
| **Arbiter service** | always-on governor and library auditor: keeps Unmanic within worker, CPU, GPU and VRAM limits; health-checks files; reports titles in the wrong folder, incomplete files, stuck Seerr requests |
| **Media Doctor** | decodes media like a player would, finds corruption, broken streams, bad timestamps and truncated files, repairs what it can, keeps the result only if it's better |

Sends results to [Overseer](overseer.md) as `import:unmanic`.

Read more: [README](https://github.com/Wizard815/Arbiter/blob/main/README.md)
