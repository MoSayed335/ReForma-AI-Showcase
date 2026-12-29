![ReForma AI](media/github-banner.png)

# ReForma AI

Three skills for coding agents that redesign existing websites. Use **Lite** to fix a single page, **Pro** to bring consistency to a whole site, or **Ultimate** to compare design directions and document a client delivery.

**[Mohamed Sayed Abdelkader on Agensi](https://www.agensi.io/creators/mohamed-sayed-1)** · [Compare features](#compare-features) · [Try the demos](#try-the-demos)

| [<img src="media/lite.png" width="64" alt="Lite">](#reforma-lite) | [<img src="media/pro.png" width="64" alt="Pro">](#reforma-pro) | [<img src="media/ultimate.png" width="64" alt="Ultimate">](#reforma-ultimate) |
|:---:|:---:|:---:|
| **[ReForma Lite](#reforma-lite)** | **[ReForma Pro](#reforma-pro)** | **[ReForma Ultimate](#reforma-ultimate)** |
| Free | $9.99 one-time | $19.99 one-time |
| [Search Agensi for Lite](https://www.agensi.io/skills?q=ReForma%20Lite) | [Search Agensi for Pro](https://www.agensi.io/skills?q=ReForma%20Pro) | [Search Agensi for Ultimate](https://www.agensi.io/skills?q=ReForma%20Ultimate) |

Prices are suggested in USD. The links open marketplace searches. Check the creator profile for availability and current pricing.

## Compare features

| Capability | Lite | Pro | Ultimate |
|---|:---:|:---:|:---:|
| Mobile layout, typography and focus checks | ✓ | ✓ | ✓ |
| Multi-page audits and shared components | — | ✓ | ✓ |
| Light and dark themes, Arabic RTL layouts | — | ✓ | ✓ |
| Before-and-after audit reports | — | ✓ | ✓ |
| Up to three creative directions and motion planning | — | — | ✓ |
| Token exports to CSS, JSON, SCSS and TypeScript | — | — | ✓ |
| Local screenshot comparisons at eight widths | — | — | ✓ |
| Recovery checks for selected files | — | — | ✓ |
| Client reports in Markdown and standalone HTML | — | — | ✓ |

## ReForma Lite

Start here when a page overflows on a phone, a heading is hard to read or keyboard focus gets lost. Ask your agent to limit edits to that page and check the original links.

**[▶ Watch the ReForma Lite demo](videos/ReForma-Lite-Demo.mp4)** · 32 seconds · Silent MP4

[![Fix a mobile shop layout and test the quantity field](videos/ReForma-Lite-Demo.png)](videos/ReForma-Lite-Demo.mp4)

> Fix my portfolio at 320px. Keep the HTML and project links intact. Show me which CSS rule caused the overflow.

### One page, same HTML

The portfolio below kept its original content and links. The revised stylesheet replaces a 980px fixed layout with wrapping navigation and a fluid project illustration. At a 320px viewport the recorded horizontal overflow fell from 668px to zero.

|Before · 390px|After · 390px|
|---|---|
|![Original portfolio](media/portfolio-before.png)|![Revised portfolio](media/portfolio-after.png)|

Explore the [original portfolio](demos/portfolio/before/index.html) and [revised portfolio](demos/portfolio/after/index.html). Download the demo folders to open them locally. GitHub displays the HTML source.

## ReForma Pro

Choose Pro when the same problem keeps coming back across pages. Trace the shared styles, agree on reusable components and check both reading directions.

**[▶ Watch the ReForma Pro demo](videos/ReForma-Pro-Demo.mp4)** · 32 seconds · Silent MP4

[![Compare light and dark themes, Arabic layouts and React filters](videos/ReForma-Pro-Demo.png)](videos/ReForma-Pro-Demo.mp4)

> Compare the booking form and account settings. Unify field spacing, error states and focus styles across English and Arabic. Keep form submissions unchanged.

| Shared themes | Arabic layout |
|---|---|
| [![Light and dark theme example](media/themes.png)](media/themes.png) | [![Arabic interface example](media/arabic.png)](media/arabic.png) |

## ReForma Ultimate

Choose Ultimate when a client needs to approve a direction, review evidence and understand how to recover selected edits. Capture the baseline before changing files.

**[▶ Watch the ReForma Ultimate demo](videos/ReForma-Ultimate-Demo.mp4)** · 32 seconds · Silent MP4

[![Choose a portfolio design, check eight screen widths and review the client handoff](videos/ReForma-Ultimate-Demo.png)](videos/ReForma-Ultimate-Demo.mp4)

> Compare two directions for our shop. Wait for approval, then check the chosen layout at eight widths and prepare a report with remaining risks.

![Shop test showing horizontal overflow reduced from 548px to zero at 320px](media/visual-qa.png)

[View the token export example](media/tokens.png) · [Preview the client report](media/handoff.png)

Visual checks use local test pages and capture the first viewport. Review motion and interactions separately. Recovery needs eligible clean files in Git, saved snapshots and matching receipts. Keep independent backups.

## Try the demos

Download the repository using **Code → Download ZIP** and extract it. Open the before and after HTML files in your browser, then resize to 390px. No agent or installation is required for these static examples.

| Demo | Original | Redesigned | Try this |
|---|---|---|---|
| Portfolio | [Before](demos/portfolio/before/index.html) | [After](demos/portfolio/after/index.html) | Follow the project link on a narrow screen. |
| Shop | [Before](demos/shop/before/index.html) | [After](demos/shop/after/index.html) | Tab to the quantity field and check horizontal scrolling. |

## From checkout to booking

|Example|Before|After|Checked|
|---|---|---|---|
|[Shop](demos/shop/after/index.html)|![Original shop](media/shop-before.png)|![Revised shop](media/shop-after.png)|Quantity field focus and navigation|
|React dashboard|![Old dashboard](media/dashboard-before.png)|![New dashboard](media/dashboard-after.png)|Filter and reset|
|Arabic landing page|![Old RTL](media/arabic-before.png)|![New RTL](media/arabic-after.png)|RTL direction and anchor destination|
|MVC booking|![Old form](media/booking-before.png)|![New form](media/booking-after.png)|Form route, antiforgery presence and server validation|

These are original synthetic fixtures. The [shop baseline](demos/shop/before/index.html) has no real cart. Chrome captured the portfolio and shop at eight widths from 320 to 1920px. The other examples used a 390px viewport with a replacement stylesheet. These checks describe the examples only.

## Using a skill

Find the edition on [Mohamed’s Agensi profile](https://www.agensi.io/creators/mohamed-sayed-1) when available. Connect Agensi through your coding agent’s MCP settings. Open a trusted working copy and try the prompt under your edition. Review the plan before allowing edits.

This showcase includes examples and screenshots only. Skill packages and private project files are excluded.

## FAQ

**Does it require React?** No. The workflow follows the existing framework and styling conventions.

**Do I need a browser?** Browser measurements require a local test environment. A source review alone cannot verify rendering.

**What should I share?** Only a reviewed, sanitized copy with synthetic data. Keep secrets and customer records out of scope.

**Is every framework verified?** See the demonstrations above for exercised cases. Wider framework support is guidance.

Created by [Mohamed Sayed Abdelkader](https://github.com/MoSayed335). All rights reserved.
