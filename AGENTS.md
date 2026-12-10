# Project-specific working rules

- Before rebuilding the Windows desktop executable, check whether a process is running from the exact output path being rebuilt (normally `target/fast/myxterm.exe`). If it is, stop that process so the build can replace the executable. Do not stop a process running from any other path.
- **GitHub destination:** create and manage pull requests, tags, and GitHub Releases only in `kilanoff/MyXterm`, the user's fork. Never open a PR against, push tags to, or publish a release in `adramelech/MyXterm` (upstream).
- Before publishing, verify that `origin` points to `https://github.com/kilanoff/MyXterm`. PRs must use `kilanoff/MyXterm` as the base repository and its `main` branch as the base. If the destination cannot be verified or differs, stop and ask.
- Create releases only in the fork, following `docs/BUILD_GUIDE.md` and the release workflow: version the changelog section before tagging, and push the release tag only to the fork's `origin`.
