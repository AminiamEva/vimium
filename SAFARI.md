# Vimium for Safari

This development branch starts from [Vimium PR #4969](https://github.com/philc/vimium/pull/4969).
It uses the upstream content scripts and a Manifest V3 Safari Web Extension. Xcode's converter
generates the native macOS host and embeds the extension.

## Build and install

Open **Actions → Safari build → Run workflow** for the desired revision. The Apple Silicon job runs
the upstream unit tests, generates the Xcode project and builds the host and extension. A successful
run publishes the `Vimium-macOS-arm64` artifact. Extract both ZIP layers if needed, move
`Vimium.app` to Applications and open it on the test Mac. In Safari 17 or later, enable **Show features for web
developers** under **Settings → Advanced**, then enable **Allow unsigned extensions** under
**Settings → Developer**. Safari 16 and earlier put this option in the Develop menu.
Enable Vimium under **Settings → Extensions** and grant access to the test site. The artifact uses
ad hoc signing. Safari resets **Allow unsigned extensions** each time you quit it.

For Apple Development signing, the same project can be generated with
`./make.js package-safari bundle_id=<your.unique.bundle.id>` on a Mac with Deno and Xcode.
Select your development team for both targets in Xcode and build the Vimium scheme. The hosted
workflow requires no developer certificate or provisioning secrets.

## First-stage verification

| Area | Status |
| --- | --- |
| Apple Silicon Xcode build and signed artifact | Workflow configured. See the run for its result. |
| Safari loads the extension and initializes the background | Requires an actual Safari session. |
| Smooth `j` / `k` before native key repeat | Expected from the upstream animator with smooth scrolling enabled. Requires Safari measurement. |
| Link Hints, `yy`, `p` | Reported working by the original PR author. Independent Safari verification pending. |
| Visual Mode, Marks, counts, tabs, clipboard failures, focus, iframes, nested containers, background restart | Pending Safari verification. |
| History and bookmarks in Vomnibar, Sessions tab restore | Unavailable in the starting implementation. |
| SPA and fragment navigation | Missing background navigation events are stubbed by the original PR. Coverage requires Safari verification. |

### Safari smoke test

1. Open a long HTTPS page with Vimium enabled and grant site access. Inspect the extension's
   background console from Safari's developer tools, reload the page and confirm it shows no startup
   exception. Press `f` and follow a link. Repeat after restarting Safari and restoring the site grant.
2. Enable smooth scrolling and set the macOS keyboard repeat delay to its longest setting. Hold
   `j` and then `k` well away from either scroll boundary. Verify multiple scroll updates before
   the first repeating keydown and verify the offset stops changing after release. A short tap may
   finish its initial scroll distance after keyup. Compare with Chromium on the same page and settings.
3. Repeat in a nested scroll container and an iframe. While holding a scroll key in a long page,
   switch focus away and release it. Return to the page and check that scrolling remains stopped.
4. With no commands running, inspect a Safari performance recording for recurring Vimium animation
   frames. Open Vomnibar and run a tab command after the background worker has gone idle.

## Upstream releases

The fork's default branch is `main`. The release workflow checks `philc/vimium` hourly for formal
releases and new stable version tags after `v2.4.2`, the tag baseline at setup. It builds each
unpublished upstream version against the Safari port, then publishes a corresponding `safari-*`
GitHub Release with the Apple Silicon development ZIP. The release tag points to the exact built
source. A merge conflict or a failed build must be resolved before that version can be published.
You can also run the release check manually from the Actions tab.
