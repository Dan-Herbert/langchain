# LangChain README logo

[Original README](https://github.com/langchain-ai/langchain/blob/08101315df9fb128c463ca30402b4764b51258a9/README.md) · [Updated README](https://github.com/Dan-Herbert/langchain/blob/a7f111d6e44252d45b3ff2b702e67c5b96a1bd46/README.md)

**Live GitHub in Safari · macOS dark, GitHub light**

| Before | After |
|---|---|
| ![Only the chain icon is visible](screenshots/live-safari-light-before.png) | ![The chain icon and LangChain name are visible](screenshots/live-safari-light-after.png) |

<details>
<summary>Appearance settings</summary>

| macOS | GitHub |
|---|---|
| ![Dark appearance](screenshots/mac-dark-settings.png) | ![Light default](screenshots/github-light-settings.png) |

</details>

**Controlled browser comparisons**

I tested both system preferences in Safari, Chrome and Firefox. The first three rows use local copies of GitHub’s rendered HTML, stylesheets and SVGs. The fourth uses CommonMark with raw HTML preserved on a page that follows the browser preference. Each pair shows the original README and the proposed change. All 24 updated cases showed one readable logo and one visible link.

<details>
<summary>Safari · both system settings</summary>

![Safari with a dark system preference. Before and after on GitHub light, dark, dimmed and CommonMark.](screenshots/safari-dark.png)

![Safari with a light system preference. Before and after on GitHub light, dark, dimmed and CommonMark.](screenshots/safari-light.png)

</details>

<details>
<summary>Chrome · both system settings</summary>

![Chrome with a dark system preference. Before and after on GitHub light, dark, dimmed and CommonMark.](screenshots/chrome-dark.png)

![Chrome with a light system preference. Before and after on GitHub light, dark, dimmed and CommonMark.](screenshots/chrome-light.png)

</details>

<details>
<summary>Firefox · both system settings</summary>

![Firefox with a dark system preference. Before and after on GitHub light, dark, dimmed and CommonMark.](screenshots/firefox-dark.png)

![Firefox with a light system preference. Before and after on GitHub light, dark, dimmed and CommonMark.](screenshots/firefox-light.png)

</details>

## Package pages

The [npm](https://www.npmjs.com/package/langchain) and [npmx](https://npmx.dev/package/langchain#readme) pages use the [LangChain.js package README](https://github.com/langchain-ai/langchainjs/blob/main/libs/langchain/README.md). [PyPI](https://pypi.org/project/langchain/1.7.1/) uses the [Python package README](https://github.com/langchain-ai/langchain/blob/master/libs/langchain_v1/README.md). I checked those live pages in Safari and compared the published text with the package sources. None of them uses the root README.

## Limits

GitHub currently removes `hidden` and the image’s `srcset`, and uses the theme suffixes on the two links to hide one. In Chrome I confirmed that both SVG files downloaded and one logo remained visible when the system preference changed in GitHub’s automatic mode.

A service that republishes this exact header can show two logos. A local check with [npmx’s HTML sanitizer](https://github.com/npmx-dev/npmx.dev/blob/dcd528e6f5b254e119058eaf7e9376f772d77256/server/utils/mdKit.ts) reproduced this. The [GitHub discussion](https://github.com/orgs/community/discussions/210469) describes converting a shared README to one standard picture before publishing.
