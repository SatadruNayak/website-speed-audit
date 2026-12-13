# Speed Up a Website — PageSpeed Insights Audit

**Author:** Satadru Nayak | **Date:** December 13, 2026  
**Tool Used:** Google PageSpeed Insights (Mobile)

---

## Summary Comparison

| Website | Mobile Performance Score | First Contentful Paint (FCP) | Largest Contentful Paint (LCP) | Speed Index |
| :--- | :---: | :---: | :---: | :---: |
| **1. My First Site** (`satadrunayak.github.io/my-first-site`) | **100 / 100** | 0.9 s | 0.9 s | 1.1 s |
| **2. Amazon India** (`amazon.in`) | **61 / 100** | 4.5 s | 10.8 s | 5.9 s |
| **3. DSMS India** (`dsmsindia.org`) | **62 / 100** | 3.5 s | 6.2 s | 11.9 s |

---

## 1. My First Site (`https://satadrunayak.github.io/my-first-site/`)
* **Mobile Performance Score:** **100 / 100** (Accessibility: 100, Best Practices: 100, SEO: 90)
* **Key Metrics:** FCP: `0.9 s` | LCP: `0.9 s` | Total Blocking Time: `0 ms` | CLS: `0` | Speed Index: `1.1 s`

### Top Problems (in Plain Language)
1. **Render-blocking requests (Est. savings: 150 ms):** Even though the site is very fast, the browser still has to pause briefly to download `style.css` before drawing the page on screen.
2. **Short cache lifetimes (Est. savings: 1 KiB):** Returning visitors may re-download static files sooner than necessary because GitHub Pages uses a short default cache duration (10 minutes).

### Plain-Language Fixes
* **Inline critical CSS:** Since the stylesheet is tiny, placing the CSS directly inside a `<style>` tag in `index.html` removes the extra network request and lets the page appear even faster.
* **Use a CDN with longer caching (optional):** Placing the site behind a free CDN like Cloudflare allows longer browser caching for static assets so repeat visits load almost instantly.

---

## 2. Amazon India (`https://www.amazon.in/`)
* **Mobile Performance Score:** **61 / 100** (Accessibility: 92, Best Practices: 77, SEO: 92)
* **Key Metrics:** FCP: `4.5 s` | LCP: `10.8 s` | Total Blocking Time: `20 ms` | CLS: `0` | Speed Index: `5.9 s`

### Top Problems (in Plain Language)
1. **Render-blocking requests (Est. savings: 1,330 ms):** Heavy CSS and script files force mobile browsers to wait over a second before showing the main page content.
2. **Slow initial server response / document latency (Est. savings: 770 ms):** The server takes extra time to assemble and send the personalized homepage HTML before the browser can even start loading images.
3. **Heavy & unused JavaScript (1.4 s execution time; 345 KiB unused):** The page downloads a large amount of script code that isn't needed right away, slowing down mobile processors.
4. **Unoptimized image delivery (Est. savings: 317 KiB) & font delays (180 ms):** Large promotional banners take 10.8 seconds to finish loading on slower 4G connections, delaying the main visual (LCP).

### Plain-Language Fixes
* **Defer non-essential scripts & strip unused code:** Load only the JavaScript needed for the top of the page first, and delay carousels, tracking, and lower-page widgets until after the page is visible.
* **Compress and resize hero images:** Serve promotional banners in modern formats (WebP/AVIF) sized specifically for mobile screens, and preload the main hero image so LCP drops sharply.
* **Use `font-display: swap`:** Show fallback system text immediately while custom fonts finish downloading so users aren't staring at blank spaces.

---

## 3. DSMS India (`https://dsmsindia.org/`)
* **Mobile Performance Score:** **62 / 100** (Accessibility: 87, Best Practices: 96, SEO: 92)
* **Key Metrics:** FCP: `3.5 s` | LCP: `6.2 s` | Total Blocking Time: `0 ms` | CLS: `0` | Speed Index: `11.9 s`

### Top Problems (in Plain Language)
1. **Very slow visual load (Speed Index: 11.9 s & FCP: 3.5 s):** Visitors on mobile networks stare at a blank screen for over 3 seconds, and the visible top section of the page takes nearly 12 seconds to finish painting.
2. **Slow main banner loading (LCP: 6.2 s):** The large campus banner and homepage graphics are heavy and unoptimized for mobile screens, holding up the main content.

### Plain-Language Fixes
* **Compress and lazy-load images:** Convert large campus banners and course icons to compressed **WebP** format, resize them for mobile screens, and add `loading="lazy"` to images below the fold.
* **Enable browser caching and Gzip/Brotli compression:** Configure the web server (or put the site behind Cloudflare) to compress HTML/CSS/JS files and cache static assets so returning students load the site much faster.
* **Minify and defer CSS/JS:** Remove unnecessary whitespace from stylesheets/scripts and defer non-critical scripts so the header and navigation appear right away.

---

## Key Takeaway
Comparing a lightweight static site (**100/100**) against real-world e-commerce (**61/100**) and college (**62/100**) sites shows that **page weight, render-blocking files, and unoptimized images** are the biggest speed killers on mobile networks. Keeping code lean, compressing images to WebP, and loading non-essential scripts later can dramatically improve user experience.
