# Eagle Check — releases

This repository holds only public download builds of **Eagle Check** for end users.

There is no source code here. Eagle Check's source lives in a private repository; this repo
exists solely so the app's built-in update checker can find and download new versions over a
plain, unauthenticated HTTPS request - no GitHub sign-in, personal access token, or git
credential of any kind is required to check for or install an update.

Each release is a GitHub Release with:
- one .zip containing the self-contained Windows build, and
- one SHA256SUMS.txt the app checks the download against, since builds here are not yet
  code-signed (a signing certificate has not been purchased yet - see this project's own
  architecture notes, ADR-0031, for why that check exists and what it does and does not protect
  against).
