# Project state

## Baseline and scope

- Repository: `hajosattila/youtube-webos-cobalt-adfree-hu-subs`. Available checkout: `main` at `753ee69`. README documents stable v3.0.0, Cobalt 25 LTS (`25.lts.60`) and Starboard 14. The remote advertised only `main`; no testing branch or pending testing release was found.
- The objective is native Hungarian auto-translation on an LG OLED C5 while preserving existing caption and playback behavior. The available branch does not contain the earlier Hungarian implementation.

## Components and verification

- `webapp/src/adblock-preload.js` is the early JavaScript integration point. Caption controls are in `webapp/src/subtitle-shortcut.js`. Native integration and patches live in `cobalt-platform/` and `cobalt-patches/`.
- Use `webapp/package.json` for the Node test and build commands. README documents the separate runtime and IPK workflows. `scripts/package-starterless-cobalt.sh` packages the app, and `scripts/verify-ipk-container.py` checks the resulting container.

## Earlier experiment and confirmed results

- The earlier local `feature/hungarian-auto-translate` branch used Cobalt 23 / IPK 2.1.0. Its latest known commit was `90c298b`; the branch is unavailable in this workspace and was not found on the remote. Relevant earlier commits were `568cd35` for language-list injection, `f1e7d52` for package permissions, and `92bea09` for bounded retries on empty successful caption responses.
- The C5 launched after the IPK permission fix. Normal videos played when signed in. Guest mode produced a format error for normal videos while Shorts played.
- The C5 showed the Hungarian option in Auto-translate, and the Hungarian caption request returned HTTP 429. Hungarian translation worked in the desktop YouTube player. The cause of the Cobalt request restriction remains unknown.
- The last experimental build added a direct Hungarian caption track alongside Auto-translate and displayed Retry-After when present. Its 130 web tests passed. Rendering Hungarian on the C5 with the direct track was unverified. These results belong to the older branch, not the current v3 baseline.

## Pending

- Development on the caption issue was paused at the user's request. If explicitly resumed, recover the original feature branch or establish an approved development branch, then reassess the patch against Cobalt 25 and test on the C5 before claiming support.
- The upstream `feature/auto-subtitles-v2` branch handles CC and video transitions. It does not modify YouTube translation requests or address the observed HTTP 429.
