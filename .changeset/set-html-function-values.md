---
'@astrojs/runtime': patch
---

Fixes `set:html` escaping the output when passed a function, such as `set:html={async () => html}`. The function is now called and its result is rendered as raw HTML, matching how function expressions are rendered elsewhere in templates.
