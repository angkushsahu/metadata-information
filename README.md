### Summary of Values

| Setting | Location | Recommended Value | Why |
| :--- | :--- | :--- | :--- |
| **`theme-color`** | HTML `<meta>` / Framework Metadata | `#0a0a0a` | Matches your background (`oklch(0.145 0 0)`) so the browser toolbar blends seamlessly into the page. |
| **`color-scheme`** | HTML `<meta>` & CSS `:root` | `dark` | Tells the browser to render native UI controls (scrollbars, form inputs, default canvas) in dark mode. |
| **`theme_color`** | `site.webmanifest` | `#0a0a0a` | Sets the default title bar and status bar color when installed as a PWA. |
| **`background_color`** | `site.webmanifest` | `#0a0a0a` | Prevents a bright white flash by painting the PWA splash screen with your dark background before CSS loads. |
