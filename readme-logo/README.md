# LangChain README logo comparison

The original README chooses an SVG from the browser’s color preference. The fork uses GitHub’s theme selectors on the links around the same two SVGs. The logo should remain legible when the GitHub theme differs from the system appearance.

## Live GitHub comparison

I opened the [upstream README](https://github.com/langchain-ai/langchain/tree/08101315df9fb128c463ca30402b4764b51258a9#readme-ov-file) and [the same README on my fork](https://github.com/Dan-Herbert/langchain/tree/bca11cff68a646d6869b844d150b7cf466e682ee#readme-ov-file) in Safari with these settings.

| macOS appearance | GitHub appearance · Single theme |
| --- | --- |
| ![macOS with Dark selected][mac-dark-settings] | ![GitHub with Light default selected][github-light-settings] |

| Before · upstream | After · fork |
| --- | --- |
| ![Safari on GitHub, white letters blend into the light page][live-safari-light-before] | ![Safari on the fork, the full logo is readable on the light page][live-safari-light-after] |

## Different themes

To test both directions in each browser, I loaded local copies of GitHub’s rendered README headers, SVGs and stylesheets. I set the page theme independently of macOS. These are controlled browser captures. The Safari comparison above shows the live site.

| Browser | macOS | GitHub | Before | After |
| --- | --- | --- | --- | --- |
| Safari | Dark | Light | ![Safari with dark macOS and light GitHub theme, before — white lettering disappears][safari-light-mismatch-before] | ![Safari with dark macOS and light GitHub theme, after — full logo is visible][safari-light-mismatch-after] |
| Chrome | Dark | Light | ![Chrome with dark macOS and light GitHub theme, before — white lettering disappears][chrome-light-mismatch-before] | ![Chrome with dark macOS and light GitHub theme, after — full logo is visible][chrome-light-mismatch-after] |
| Firefox | Dark | Light | ![Firefox with dark macOS and light GitHub theme, before — white lettering disappears][firefox-light-mismatch-before] | ![Firefox with dark macOS and light GitHub theme, after — full logo is visible][firefox-light-mismatch-after] |
| Safari | Light | Dark | ![Safari with light macOS and dark GitHub theme, before — dark lettering is barely visible][safari-dark-mismatch-before] | ![Safari with light macOS and dark GitHub theme, after — full logo is visible][safari-dark-mismatch-after] |
| Chrome | Light | Dark | ![Chrome with light macOS and dark GitHub theme, before — dark lettering is barely visible][chrome-dark-mismatch-before] | ![Chrome with light macOS and dark GitHub theme, after — full logo is visible][chrome-dark-mismatch-after] |
| Firefox | Light | Dark | ![Firefox with light macOS and dark GitHub theme, before — dark lettering is barely visible][firefox-dark-mismatch-before] | ![Firefox with light macOS and dark GitHub theme, after — full logo is visible][firefox-dark-mismatch-after] |

<details>
<summary>Matching themes · live GitHub checks in all three browsers</summary>

With GitHub following the system appearance, both versions show the full logo in each browser.

| Browser | macOS | GitHub | Before | After |
| --- | --- | --- | --- | --- |
| Safari | Light | Light | ![Safari with light macOS and light GitHub theme, before — full logo is visible][safari-light-before] | ![Safari with light macOS and light GitHub theme, after — full logo is visible][safari-light-after] |
| Chrome | Light | Light | ![Chrome with light macOS and light GitHub theme, before — full logo is visible][chrome-light-before] | ![Chrome with light macOS and light GitHub theme, after — full logo is visible][chrome-light-after] |
| Firefox | Light | Light | ![Firefox with light macOS and light GitHub theme, before — full logo is visible][firefox-light-before] | ![Firefox with light macOS and light GitHub theme, after — full logo is visible][firefox-light-after] |
| Safari | Dark | Dark | ![Safari with dark macOS and dark GitHub theme, before — full logo is visible][safari-dark-before] | ![Safari with dark macOS and dark GitHub theme, after — full logo is visible][safari-dark-after] |
| Chrome | Dark | Dark | ![Chrome with dark macOS and dark GitHub theme, before — full logo is visible][chrome-dark-before] | ![Chrome with dark macOS and dark GitHub theme, after — full logo is visible][chrome-dark-after] |
| Firefox | Dark | Dark | ![Firefox with dark macOS and dark GitHub theme, before — full logo is visible][firefox-dark-before] | ![Firefox with dark macOS and dark GitHub theme, after — full logo is visible][firefox-dark-after] |

</details>

## Environment

macOS 27.2.1 · Safari 27.2 · Chrome 159.0.8154.113 · Firefox 162.0.2. This affects the repository page and requires no Python installation.

Related reports on GitHub Community include [#210469](https://github.com/orgs/community/discussions/210469) and [#210983](https://github.com/orgs/community/discussions/210983).

I used Codex to help implement the fix and collect the comparisons.

[mac-dark-settings]: screenshots/mac-dark-settings.png
[github-light-settings]: screenshots/github-light-settings.png
[live-safari-light-before]: screenshots/live-safari-light-before.png
[live-safari-light-after]: screenshots/live-safari-light-after.png
[safari-light-mismatch-before]: screenshots/safari-light-mismatch-before.png
[safari-light-mismatch-after]: screenshots/safari-light-mismatch-after.png
[chrome-light-mismatch-before]: screenshots/chrome-light-mismatch-before.png
[chrome-light-mismatch-after]: screenshots/chrome-light-mismatch-after.png
[firefox-light-mismatch-before]: screenshots/firefox-light-mismatch-before.png
[firefox-light-mismatch-after]: screenshots/firefox-light-mismatch-after.png
[safari-dark-mismatch-before]: screenshots/safari-dark-mismatch-before.png
[safari-dark-mismatch-after]: screenshots/safari-dark-mismatch-after.png
[chrome-dark-mismatch-before]: screenshots/chrome-dark-mismatch-before.png
[chrome-dark-mismatch-after]: screenshots/chrome-dark-mismatch-after.png
[firefox-dark-mismatch-before]: screenshots/firefox-dark-mismatch-before.png
[firefox-dark-mismatch-after]: screenshots/firefox-dark-mismatch-after.png
[safari-light-before]: screenshots/safari-light-before.png
[safari-light-after]: screenshots/safari-light-after.png
[chrome-light-before]: screenshots/chrome-light-before.png
[chrome-light-after]: screenshots/chrome-light-after.png
[firefox-light-before]: screenshots/firefox-light-before.png
[firefox-light-after]: screenshots/firefox-light-after.png
[safari-dark-before]: screenshots/safari-dark-before.png
[safari-dark-after]: screenshots/safari-dark-after.png
[chrome-dark-before]: screenshots/chrome-dark-before.png
[chrome-dark-after]: screenshots/chrome-dark-after.png
[firefox-dark-before]: screenshots/firefox-dark-before.png
[firefox-dark-after]: screenshots/firefox-dark-after.png
