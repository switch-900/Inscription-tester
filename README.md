# Inscription Tester 

Test your Ordinals HTML builds before spending sats. The biggest diffrence with this and other tester is that you can share your build and test with others, great for multiplayer. note: that some wallets like Xverse won't connect via iframe. This does not mean that it cannont work just thhat it wont connect via Iframe. 

This repo lets you load a build from GitHub Pages into an existing Ordinals HTML receiver, so you can quickly test your app in the `ordinals.com` content environment.

Receiver used:

```text
https://ordinals.com/r/sat/25483050759410/at/-1/content
```

---

## Quick start

1. Fork this repo.
2. Add your app to the `build` folder.
3. Make sure your main file is:

```text
/build/index.html
```

4. Turn on GitHub Pages for your fork.
5. Open your GitHub Pages link.

The loader will automatically fetch your build and send it into the Ordinals receiver.

---

## Repo layout

```text
Inscription-tester/
├─ index.html          ← GitHub Pages loader. Do not replace this.
├─ .nojekyll           ← Keeps GitHub Pages paths clean.
└─ build/
   ├─ index.html       ← Replace this with your app/build.
   └─ assets/          ← Optional JS, CSS, images, etc.
```

The important part:

```text
/index.html        = the loader
/build/index.html  = your app
```

Do **not** replace the root `index.html`.

Replace this file instead:

```text
/build/index.html
```

---

## How it works

```text
1. You open the GitHub Pages site.

2. The root index.html checks for:
   /build/index.html

3. If a build exists, it loads the Ordinals receiver.

4. The loader sends your build HTML to the receiver using postMessage.

5. The receiver renders your app inside the ordinals.com environment.
```

This means you can update your build in GitHub without reinscribing a new test file every time.

---

## Simple HTML build

Put this in:

```text
/build/index.html
```

Example:

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <title>My Ordinals Test</title>
</head>
<body>
  <h1>Hello from GitHub Pages</h1>
  <p>This is being loaded into the Ordinals receiver.</p>
</body>
</html>
```

---

## Vite / React builds

For Vite, use relative paths:

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  base: "./",
  build: {
    outDir: "build"
  }
});
```

Then commit the output like this:

```text
/build/index.html
/build/assets/...
```

---

## Optional website visit analytics

Analytics is disabled by default. Each fork can use its own GoatCounter dashboard; no shared account, API token or analytics code is needed in the app being tested.

1. Create a site at [GoatCounter](https://www.goatcounter.com/) (or use your existing hosted GoatCounter site).
2. In the root `index.html`, find the following line in the head:

   ```html
   <meta name="visit-analytics-goatcounter" content="" />
   ```

3. Set the content to your own GoatCounter site code. For example, if your dashboard is `https://my-build.goatcounter.com`:

   ```html
   <meta name="visit-analytics-goatcounter" content="my-build" />
   ```

4. Commit the change, wait for GitHub Pages to publish, then visit your Pages URL. Select **Allow counting** in the analytics preference panel and check your GoatCounter dashboard for the `/launcher` visit. To test, use a normal HTTPS browser session without a tracker blocker or DNT/GPC enabled.
5. To disable analytics for your entire site, restore the empty content value.

### Privacy and limitations

- Analytics only runs in the top-level HTTPS launcher, never in `build/index.html`, an Ordinals receiver, or the inscription payload.
- Visitors must opt in. They can turn counting off using the persistent Visit analytics control. Their choice is stored locally per project and provider code, with no tracking cookies added by the integration.
- The request is restricted to the configured GoatCounter subdomain and a constant `/launcher` label. It omits cookies, referrers, URLs, query parameters and application or wallet data. The provider still receives standard connection metadata such as the visitor's IP address and browser user agent; see [GoatCounter's privacy policy](https://www.goatcounter.com/help/privacy).
- Global Privacy Control, Do Not Track, browser automation and receiver-reset handoffs are excluded. Analytics failures do not affect launching.
- The dashboard reports recorded visits, not every visitor or every refresh. Opt-outs, tracking blockers, browser automation, direct visits to the build or receiver, and GoatCounter's session deduplication affect the totals. In automatic tab mode, a new visitor may leave the launcher before choosing to opt in.
- This feature requires a separate GoatCounter account and does not recover historical GitHub Pages traffic. Keep the provider dashboard private unless you intend to publish your statistics.
- If you enable analytics, review your privacy notice and applicable requirements for your site. Do not enter a private API key in a public repository.

---

## Why use this?

- Test before inscribing
- Save sats
- Share a GitHub Pages link
- Check your build on different devices
- Quickly update and retest builds
- Test Ordinals paths like `/content/...` and `/r/...`

---

## Common issues

### My app does not load

Check this file exists:

```text
/build/index.html
```

### I replaced the wrong file

Do not replace:

```text
/index.html
```

Replace:

```text
/build/index.html
```

### My assets do not load

Use relative paths:

```html
<script src="./assets/app.js"></script>
<link rel="stylesheet" href="./assets/app.css" />
```

For Vite, make sure you use:

```js
base: "./"
```

---

## Notes

This is a testing tool.

For final immutable releases, inscribe your finished app directly.

Do not use this with seed phrases, private keys, wallet passwords, or sensitive wallet data.
