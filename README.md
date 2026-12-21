# WordPress Performance Notes

Field notes from diagnosing PageSpeed Insights / Core Web Vitals problems on WordPress sites built with Elementor and LiteSpeed Cache.

## Latest diagnosis

- Mobile: Performance 63, FCP 2.6s, LCP 12.3s, TBT 40ms, CLS 0
- Desktop: Performance 91, FCP 0.5s, LCP 1.4s, TBT 90ms, CLS 0.001
- Example site I maintain: https://meyerschimneysweep.com/
- Report: https://pagespeed.web.dev/analysis/https-meyerschimneysweep-com/vpco3rxao5uhwyus0u206f?form_factor=mobile

The FCP-to-LCP gap pointed at the hero element and resource loading, not layout shift or main-thread blocking.

## What to check first

1. LCP hero image: compress to display size, preload, exclude from lazy-load, and verify the exclusion still exists after cache regeneration / critical CSS rebuilds.
2. Render-blocking combined CSS: generate critical CSS, load the rest async, test Elementor exclusions on staging.
3. reCAPTCHA and third-party JS: delay until form interaction, audit duplicate script loads.
4. Images: convert animated GIFs to video/WebP, size to display size, add width/height.
5. Fonts: font-display swap, preload key fonts, fix cache lifetimes.
6. Retest after each single change.

## Tool

I built a small calculator from these diagnostics: https://meyers-chimney-sweep.github.io/wp-performance-budget-calculator/
