# Jameel Noori Nastaliq Kasheeda (Web Font & CSS)

![npm](https://img.shields.io/badge/npm-jameel--noori--nastaliq--kasheeda-cb3837) ![Format](https://img.shields.io/badge/format-WOFF2-blue) ![Size](https://img.shields.io/badge/size-5.9%20MB-slate) ![RTL](https://img.shields.io/badge/script-Urdu%20%7C%20RTL-10b981)

> **Live Interactive Preview:** Test all 14 Urdu, Arabic & Persian fonts live at **[https://gaazi.github.io/Urdu-Fonts/](https://gaazi.github.io/Urdu-Fonts/)**


Web font package and CDN-ready CSS stylesheet for Jameel Noori Nastaliq Kasheeda (v3) Urdu calligraphy.

> **Note:** Fixed stylesheet bug where `src` previously loaded regular Jameel Noori instead of `JameelNooriNastaliqKasheeda3.woff2`, and corrected `font-family` to `JameelNooriNastaliqKasheedah` (with `J.N.N.Kashida` alias).

## Quick Start (CDN — No Download Needed)

Add this `<link>` inside your HTML `<head>`:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/Gaazi/Jameel-Noori-Nastaliq-Kaseeda@main/jameel-noori-nastaliq-kasheeda.css">
```

Or import it inside your CSS file:

```css
@import url("https://cdn.jsdelivr.net/gh/Gaazi/Jameel-Noori-Nastaliq-Kaseeda@main/jameel-noori-nastaliq-kasheeda.css");
```

```bash
npm install jameel-noori-nastaliq-kasheeda
```

## Direct WOFF2 URL

```text
https://cdn.jsdelivr.net/gh/Gaazi/Jameel-Noori-Nastaliq-Kaseeda@main/fonts/JameelNooriNastaliqKasheeda3.woff2
```

## HTML & CSS Usage Example (RTL)

```html
<p class="urdu-text" lang="ur" dir="rtl">
  خوش آمدید! یہ Jameel Noori Nastaliq Kasheeda ویب فونٹ کا نمونہ ہے۔
</p>
```

```css
.urdu-text {
  font-family: "JameelNooriNastaliqKasheedah", "Mehr", "Noto Nastaliq Urdu", serif;
  direction: rtl;
  line-height: 2.2;
}
```

## Font Details

| Field | Value |
| :--- | :--- |
| **Font Family** | `JameelNooriNastaliqKasheedah` |
| **WOFF2 File** | `fonts/JameelNooriNastaliqKasheeda3.woff2` (`5.9 MB`) |
| **CSS File** | `jameel-noori-nastaliq-kasheeda.css` |
| **Loading Strategy** | `font-display: swap` (fast initial render) |
| **Full Font Collection** | [Gaazi/Urdu-Fonts](https://github.com/Gaazi/Urdu-Fonts) |

---

## Need Custom Urdu / Arabic / Persian RTL Help?

Need help adding Nastaliq web fonts, fixing broken RTL layouts, or building a fast bilingual Urdu/Arabic/English website?

- **Fiverr:** [https://www.fiverr.com/gaazi_in](https://www.fiverr.com/gaazi_in) (`@gaazi_in`)
- **LinkedIn:** [Md Ubaidullah](https://www.linkedin.com/in/md-ubaidullah-689109458/)
- **More Urdu Fonts & Projects:** [https://github.com/Gaazi/Urdu-Fonts](https://github.com/Gaazi/Urdu-Fonts) · [@Gaazi](https://github.com/Gaazi)

## Font Credits & Licensing

Original font copyrights belong to their respective creators and foundries. This repository provides web-ready CSS stylesheets and packaging helpers for easier web typography setup. Please verify the original font's license for your intended commercial or redistribution use.
