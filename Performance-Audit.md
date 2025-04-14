# Performance audit: De Koffie Salon

## mobile lighthouse test
![image](https://github.com/user-attachments/assets/38ec973b-a81d-4a51-9af5-ab941fd16afa)
![image](https://github.com/user-attachments/assets/f828cce6-998c-46ff-9d20-95023454ec3a)

rood
Serve images in next-gen formats Potential savings of 630 KiB
https://developer.chrome.com/docs/lighthouse/performance/uses-webp-images/?utm_source=lighthouse&utm_medium=devtools

Efficiently encode images Potential savings of 493 KiB
https://developer.chrome.com/docs/lighthouse/performance/uses-optimized-images/?utm_source=lighthouse&utm_medium=devtools

Eliminate render-blocking resources Potential savings of 1,170 ms
https://developer.chrome.com/docs/lighthouse/performance/render-blocking-resources/?utm_source=lighthouse&utm_medium=devtools

Largest Contentful Paint element 3,010 ms
https://developer.chrome.com/docs/lighthouse/performance/lighthouse-largest-contentful-paint/?utm_source=lighthouse&utm_medium=devtools

Reduce unused JavaScript Potential savings of 23 KiB
https://developer.chrome.com/docs/lighthouse/performance/unused-javascript/?utm_source=lighthouse&utm_medium=devtools

Minify CSS Potential savings of 5 KiB
https://developer.chrome.com/docs/lighthouse/performance/unminified-css/?utm_source=lighthouse&utm_medium=devtools

Reduce unused CSS Potential savings of 10 KiB
https://developer.chrome.com/docs/lighthouse/performance/unused-css-rules/?utm_source=lighthouse&utm_medium=devtools

geel

Preload Largest Contentful Paint image
https://web.dev/articles/optimize-lcp?utm_source=lighthouse&utm_medium=devtools#optimize_when_the_resource_is_discovered

Image elements do not have explicit width and height
https://web.dev/articles/optimize-cls?utm_source=lighthouse&utm_medium=devtools#images_without_dimensions

Serve static assets with an efficient cache policy 12 resources found
https://developer.chrome.com/docs/lighthouse/performance/uses-long-cache-ttl/?utm_source=lighthouse&utm_medium=devtools

Ensure text remains visible during webfont load
https://developer.chrome.com/docs/lighthouse/performance/font-display/?utm_source=lighthouse&utm_medium=devtools

grijs
Avoid large layout shifts 2 layout shifts found
https://web.dev/articles/cls?utm_source=lighthouse&utm_medium=devtools#what_is_cls
https://web.dev/articles/optimize-cls?utm_source=lighthouse&utm_medium=devtools

Avoid chaining critical requests 6 chains found
https://developer.chrome.com/docs/lighthouse/performance/critical-request-chains/?utm_source=lighthouse&utm_medium=devtools

Minimize third-party usage Third-party code blocked the main thread for 0 ms
https://web.dev/articles/optimizing-content-efficiency-loading-third-party-javascript?utm_source=lighthouse&utm_medium=devtools

Avoid long main-thread tasks 1 long task found
https://web.dev/articles/optimize-long-tasks?utm_source=lighthouse&utm_medium=devtools

passed

Properly size images
Defer offscreen images
Minify JavaScript
Enable text compression
Preconnect to required origins
Initial server response time was short Root document took 10 ms
Avoid multiple page redirects
Use HTTP/2
Use video formats for animated content
Remove duplicate modules in JavaScript bundles
Avoid serving legacy JavaScript to modern browsers
Avoids enormous network payloads Total size was 898 KiB
Avoids an excessive DOM size 179 elements
JavaScript execution time 0.2 s
Minimizes main-thread work 0.9 s
Largest Contentful Paint image was not lazily loaded
Uses passive listeners to improve scrolling performance
Avoids document.write()
Has a <meta name="viewport"> tag with width or initial-scale
Page didn't prevent back/forward cache restoration



## desktoplighthouse test
![image](https://github.com/user-attachments/assets/f2171b1b-cd7e-48c0-90d8-874d2ed72011)
![image](https://github.com/user-attachments/assets/1d3aaaff-d3ab-4463-9bed-af56d05bd98b)

rood
Serve images in next-gen formats Potential savings of 1,006 KiB
Efficiently encode images Potential savings of 493 KiB
Eliminate render-blocking resources Potential savings of 220 ms

geel
Preload Largest Contentful Paint image
Image elements do not have explicit width and height
Minify CSS Potential savings of 5 KiB
Serve static assets with an efficient cache policy 17 resources found
Ensure text remains visible during webfont load
Does not use passive listeners to improve scrolling performance
Properly size images Potential savings of 514 KiB
Reduce unused CSS Potential savings of 10 KiB
Reduce unused JavaScript Potential savings of 136 KiB

grijs
Avoid large layout shifts 1 layout shift found
Avoid non-composited animations 7 animated elements found
Avoid chaining critical requests 7 chains found
Minimize third-party usage Third-party code blocked the main thread for 0 ms
Largest Contentful Paint element 1,000 ms

passed

Defer offscreen images
Minify JavaScript
Enable text compression
Preconnect to required origins
initial server response time was short Root document took 10 ms
Avoid multiple page redirects
Use HTTP/2
Use video formats for animated content
Remove duplicate modules in JavaScript bundles
Avoid serving legacy JavaScript to modern browsers
Avoids enormous network payloads Total size was 1,866 KiB
Avoids an excessive DOM size 347 elements
JavaScript execution time 0.1 s
Minimizes main-thread work 0.6 s
Largest Contentful Paint image was not lazily loaded
Avoids document.write()
Has a <meta name="viewport"> tag with width or initial-scale
Page didn't prevent back/forward cache restoration


## PageSpeed Insights
![image](https://github.com/user-attachments/assets/b2de8b2f-cd18-4088-8fb2-f27008503f82)
![image](https://github.com/user-attachments/assets/16890436-dcc1-4f14-8cca-37e22b8d9296)
![image](https://github.com/user-attachments/assets/d42b00fa-ffe6-4a09-8a02-b402ed0fccea)


![image](https://github.com/user-attachments/assets/a2e9ccdd-a93f-40cb-bde5-13142e3a9791)
![image](https://github.com/user-attachments/assets/9a978bc3-f3a7-43ff-8209-4c96b8a2c2e4)

![image](https://github.com/user-attachments/assets/1ad4fe7d-bca5-4cac-b119-68ff92a39a99)
![image](https://github.com/user-attachments/assets/14d79ca8-776a-4c0c-8f59-13a95aa7a44a)


## WebPageTest
![image](https://github.com/user-attachments/assets/ba4b9429-49b0-4890-841a-d339e8db5d70)
https://www.webpagetest.org/result/250414_AiDcKQ_B4B/1/details/#waterfall_view_step1

Probeer in je Wiki zoveel mogelijk performance problemen te verklaren aan de hand van deze Waterfall chart














