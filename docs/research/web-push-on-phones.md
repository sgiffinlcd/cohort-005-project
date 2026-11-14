# Research: web push on phones via PWA

Issue: #3 (child of map #1). Researched 2026-11-14. Findings only; no decisions.
Location note: the repo had no existing research-notes convention (only `docs/agents/`), so this lives in `docs/research/`.

## Question

What are the real constraints for getting a push notification to buzz a phone from the Cadence web app (React Router, no native app)? Covers iOS, Android, required PWA pieces, delivery reliability, and what a Student must do to opt in.

## Summary

1. iOS: web push works only for sites the user has added to the Home Screen, as a web app, on iOS/iPadOS 16.4 or later. A plain Safari tab cannot receive push.
2. Android: works from the browser (Chrome, Samsung Internet, Firefox) with no install needed; installing is optional.
3. Required everywhere: HTTPS, a service worker with a `push` handler, a VAPID key pair, and a permission request triggered by a user tap. iOS additionally needs a manifest with `display: standalone`/`fullscreen`.
4. Delivery is best-effort. The protocol does not guarantee delivery; Chrome is rolling out rate limits on abusive senders; Chrome auto-revokes permission for low-engagement, high-volume sites.
5. Student opt-in on iPhone is a multi-step manual flow (Share > Add to Home Screen > open the app > tap a subscribe button > accept the prompt). On Android it is one tap plus one prompt.

## iOS / iPadOS

- Minimum version 16.4. Web Push is available only to Home Screen web apps, whose manifest sets `display` to `standalone` or `fullscreen`; otherwise the site is saved as a bookmark. Source: [WebKit, Web Push for Web Apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/).
- Permission can be requested only in response to direct user interaction (e.g. tapping a subscribe button). The system then shows its prompt. Users can change it later per web app in Notification Settings. Same source.
- Notifications integrate with Focus, appear on Lock Screen, Notification Center and paired Apple Watch. Same source.
- Badging (`setAppBadge`) is available to Home Screen web apps, and badges show only if notification permission is granted. Source: [WebKit features for Safari 17.2](https://webkit.org/blog/14112/webkit-features-for-safari-17-2/) (from a summary of that page's text).
- Delivery runs over Apple Push Notification service; no Developer Program membership needed; `*.push.apple.com` must be reachable if the push server restricts egress. Source: WebKit 13878 above.
- Every push must produce a visible notification (`userVisibleOnly`); no silent push. Source: [WebKit, Meet Declarative Web Push](https://webkit.org/blog/16535/meet-declarative-web-push/).
- Declarative Web Push: available on iOS/iPadOS 18.4 for Home Screen web apps ([WebKit, Safari 18.4 features](https://webkit.org/blog/16574/webkit-features-in-safari-18-4/)). Payload uses a top-level `"web_push"` key, needs a non-empty title and `navigate` URL, and works without an installed service worker. A service worker can still modify the notification. Source: WebKit 16535.
- Installing: on iOS 16.4+ the Share menu can install PWAs from Safari, Chrome, Edge, Firefox and Orion. `beforeinstallprompt` is not supported on iOS, so the site cannot trigger an install prompt. Source: [MDN, Making PWAs installable](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable).
- iOS 26: "By default, every website added to the Home Screen opens as a web app" (with an "Open as Web App" toggle). Source: [WebKit, WWDC25 news](https://webkit.org/blog/16993/news-from-wwdc25-web-technology-coming-this-fall-in-safari-26-beta/). That page does not discuss notifications.
- caniuse lists Safari on iOS Push API as "partial support" from 16.4 through 27.x, without saying what is partial ([caniuse push-api](https://caniuse.com/push-api)).

### Open / unverified

- EU: Apple said it would keep Home Screen web apps in the EU (iOS 17.4); forum reports are mixed on whether standalone/push worked post-release. I found no official current (2026) statement. Check Apple's DMA pages and WebKit bugs (e.g. bugs.webkit.org/show_bug.cgi?id=268643) before relying on EU behaviour.
- Apple's developer documentation page for web push could not be retrieved, so version claims above rest on WebKit blog posts.

## Android

- Push API is supported in Chrome for Android, Firefox for Android and Samsung Internet; it has been available across browsers since March 2023 (MDN Baseline). Sources: [MDN, Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API), [caniuse](https://caniuse.com/push-api).
- Installing is not required for push on Android (the browser is itself a push client); this is inferred from the above, not stated as such in a source. Installation, if wanted: Chrome (with Google Mobile Services) and Samsung Internet install PWAs as WebAPKs; Firefox and Chrome without GMS add a browser-badged shortcut. `beforeinstallprompt` is Chromium-only. Sources: MDN Making PWAs installable; [MDN, Trigger install prompt](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/How_to/Trigger_install_prompt).
- Chrome and Edge reject `subscribe()` unless `userVisibleOnly: true`. Source: [MDN, PushManager.subscribe()](https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe).

## Required technical pieces

- HTTPS (secure context). Source: MDN PushManager.subscribe().
- Active service worker; the browser starts it to handle incoming pushes. Subscriptions are per service worker. Source: MDN Push API. (Declarative Web Push on iOS 18.4+ relaxes this for Apple only.)
- VAPID: `applicationServerKey` is an ECDSA P-256 public key; all messages must then carry a VAPID JWT signed with the private key. Not the same as the payload-encryption key. Source: MDN PushManager.subscribe().
- Manifest for installability (Chromium): `name` or `short_name`, `icons` with 192px and 512px, `start_url`, `display`/`display_override`, `prefer_related_applications` false or absent; linked from every page. Source: MDN Making PWAs installable. For iOS push, `display` must be `standalone` or `fullscreen` (WebKit 13878).
- Subscription endpoint is a capability URL; whoever knows it can push to it, so store it as a secret. Protect the subscribe endpoint against CSRF. Source: MDN Push API.
- `subscribe()` should be called from a user gesture; browsers are moving to require it (Firefox since 72). Source: MDN PushManager.subscribe().

## Delivery reliability

- A 201 from the push service means accepted, not delivered. The service SHOULD retry but MAY stop before expiry, and need not store messages indefinitely. Sender must set `TTL`; after TTL the service must not deliver. TTL 0 is delivered only if the device is reachable right then. `Urgency` header: very-low, low, normal (default), high. Expired subscriptions are signaled with 404 (a 410 appears only with receipt subscriptions). Source: [RFC 8030](https://www.rfc-editor.org/rfc/rfc8030) sections 5, 5.2, 5.3, 6.2, 7.2, 7.3.
- A push service may expire a subscription at any time (RFC 8030 7.3), so the server must handle dead subscriptions and the app needs a way to re-subscribe.
- Chrome rate limits (rolling out from January 2026): flagged sites capped at no less than 1,000 messages per minute, HTTP 429 above; penalty durations 1, 7, then 14 days; reset after 42 clean days; applies to the Push API only. Source: [Chrome for Developers, push rate limits](https://developer.chrome.com/blog/web-push-rate-limits).
- Chrome auto-revokes notification permission for sites with very low engagement and high notification volume; installed web apps are excluded; Safe Browsing can also revoke for abusive sites. Source: [Chromium blog, Oct 2025](https://blog.chromium.org/2025/10/automatic-notification-permission.html) (via search summary; full post not fetched).
- Firefox has a push quota, but pushes that show notifications are exempt; Chrome has no per-message limit beyond the above. Source: MDN Push API.
- Battery impact: waking a service worker costs battery and browsers handle it differently; no standard mechanism. Source: MDN Push API.
- iOS: user Focus modes and per-app Notification Settings can silence delivery (WebKit 13878).

## What a Student must do to opt in

iPhone/iPad (16.4+):
1. Open the site (Safari, or Chrome/Edge/Firefox/Orion on 16.4+), Share > Add to Home Screen. The site cannot prompt for this (no `beforeinstallprompt`).
2. Launch Cadence from the Home Screen icon (must be the installed web app, not the tab).
3. Tap an in-app subscribe control (permission requires a user gesture).
4. Accept the system notification prompt.
5. Later changes: iOS Settings > Notifications > the web app.

Android:
1. In the browser, tap an in-app subscribe control.
2. Accept the browser permission prompt. Installing is optional.
3. Later changes: Chrome site settings or Android app notification settings; Chrome may auto-revoke for inactive, noisy sites.

Not verified: exact wording/UI of the iOS and Android prompts, and exact iOS Add to Home Screen menu labels as of iOS 26 (the Share-menu path is from MDN).
