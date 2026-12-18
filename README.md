# Gerber Life Grow-Up® Plan Email: Live-Text Growth Chart

A promotional email for the Gerber Life Grow-Up® Plan. Its centerpiece is a **growth chart built from live HTML text and table cells**, not a flat image, with illustrated characters that overlap the top of each pillar. It's hand-coded in **HTML and CSS**, uses **VML** so the overlap works in Outlook, and was tested across email clients with **Litmus**.

**[View the live preview →](https://gerber-growth-chart.netlify.app/)**

![The growth chart section: three pillars of increasing height with live text](screenshots/growth-chart-pillars.png)

---

## Overview

The message is "small decisions now could make a lasting impact." Three pillars rise in height to show how the plan grows with a child: **Start small**, **Coverage doubles** and **Build coverage**. Each pillar holds real, editable copy, and a character illustration (a toddler, a teen, an adult) stands on top of it. Benefit bullets, a free growth chart offer, a "Take the next step" call to action and trust stats ("50+ Years", "A+ Rating from A.M. Best") follow.

<img src="screenshots/email-full.png" alt="Full view of the Grow-Up Plan email" width="400">

## Tech stack

| Tool | Used for |
| --- | --- |
| **HTML** | Nested table layout, with the pillars built as styled table cells |
| **CSS** | Inline styles, rounded corners, embedded media queries for mobile |
| **VML** | Lets the illustrations overlap the pillars in Outlook, and draws the rounded buttons |
| **ESP merge tags** | `${clickthrough('#')}` tracked links, ready for the sending platform |
| **Litmus** | Rendering checks across clients and devices |

## How it's built

### Pillars made of live text
Each pillar is a table cell with its own height and color. The headings and body copy inside are real text:

| Pillar | Height | Color |
| --- | --- | --- |
| Start small | 116px | `#c2d6e6` |
| Coverage doubles | 188px | `#2476a8` |
| Build coverage | 256px | `#03446b` |

Cells line up along the bottom (`valign="bottom"`), so the pillars read like a bar chart. Because the copy is text, the team can change prices or wording without a designer rebuilding an image, and screen readers can read the chart.

### Overlapping images in Outlook
Modern clients overlap each illustration onto its pillar with short wrappers that cap the image area's height. Outlook for Windows ignores that, so each image is wrapped in an absolutely positioned VML shape pulled up by 30 to 58px, depending on the character's height:

```html
<!--[if mso]>
<v:rect stroked="f" filled="false" style="position:absolute; top:-30px; width:146px;">
  <v:textbox inset="0,0,0,0" style="mso-fit-shape-to-text:true;">
<![endif]-->
```

The overlap looks the same in Outlook as it does in Apple Mail and Gmail.

### Bulletproof buttons
The "Get my price" buttons are live-text HTML buttons, with matching `v:roundrect` versions for Outlook inside MSO conditional comments.

### Responsive behavior
Below 480px, width and spacing utility classes (`.width_100pc`, `.width_auto`, `.fs_13` and others) resize the columns, images and type so the chart and content fit a phone screen. A Yahoo-only media query handles Yahoo quirks.

## Accessibility

- `lang="en"` on the document, and layout tables marked `role="presentation"`
- Pillar titles are real `h3` headings, so the chart's structure is announced
- Decorative illustrations use empty `alt=""`, while meaningful images and icons have descriptive `alt` text
- The chart's content stays readable with images turned off

## Project structure

```
gerber-growth-chart-campaign/
├── index.html   # The complete email
└── images/      # Logo, character illustrations, check icons, trust stat icons, social icons
```

## What this project shows

- Creative, editable data visuals built from HTML instead of images
- Advanced Outlook techniques: absolute VML positioning and `mso-fit-shape-to-text`
- Responsive, accessible promotional email development
- Cross-client QA with Litmus

---

*Gerber Life names, logos and imagery belong to their owner. Phone numbers are placeholders. This repository is shared as a portfolio sample.*
