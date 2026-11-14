# Research: notification services and web-push options

Issue: sgiffinlcd/cohort-005-project#2 (child of map #1). Researched 2026-11-14. Findings only; no decision.
Sources are first-party vendor pages and docs fetched on that date. Items marked **Unconfirmed** were not stated on the page read.

Repo note: `app/lib/mailer.server.ts` was not present in this worktree checkout, so Postmark usage here is taken from the issue brief, not the code. No existing research-notes convention was found; this file lives in `docs/research/`.

## Summary table

| Option | Free tier | Paid entry | In-app inbox | Web push | Postmark kept? |
|---|---|---|---|---|---|
| OneSignal | 10k emails/mo; unlimited mobile push + in-app messaging up to 1,000 MAU; web push up to 10k subscribers per send | Growth from $19/mo | Not found in docs read; its "in-app messages" are mobile-only banners/popups | Yes (Chrome, Firefox, Safari, Edge) | Not checked; has its own email channel |
| Knock | 10,000 messages/mo, 500 guide recipients, Knock branding stays | Starter $250/mo (50k messages, then $0.005 each) | Yes, feed on all plans, WebSocket realtime, React components | Not listed among push providers (APNs, FCM Android, SNS, Expo, OneSignal) | Yes, native Postmark channel |
| Courier | Developer plan 10,000 sends/mo | Business $0.005/send, billed from first send | Yes, Courier Inbox (React etc.), toasts, preferences | Not confirmed on pages read | Yes, native Postmark integration |
| FCM | No-cost product | n/a | No (transport only) | Yes, Web (JS) client listed | n/a (no email) |
| web-push + VAPID (DIY) | Free library (MPL-2.0) | n/a | You build it (SQLite/Drizzle table) | Yes, direct to browser push services | Unchanged, you keep it |

## Hosted services

### OneSignal
- Free: email 10,000 sends/mo; mobile push and in-app messaging unlimited up to 1,000 MAU; web push headline 10,000, table says max 10,000 subscribers per send; 3 active journeys. Free excludes time-delayed sends, intelligent delivery, throttling and message events. (https://onesignal.com/pricing)
- Growth from $19/mo: 20,000 emails then $1.50/1,000; mobile push $0.012/MAU; web push $0.004/subscriber. Time-delayed sends and intelligent delivery appear to be in Growth (the table's checkmarks did not render, so inferred). (same page)
- Web push needs HTTPS, an added OneSignal service worker, single origin, user permission; not available in private browsing. iOS 16.4+ requires the user to add the site to the Home Screen (with manifest.json) before the permission prompt appears. (https://documentation.onesignal.com/docs/en/web-push-setup)
- In-app messages are targeted banners/popups/surveys that need the mobile SDK and are not available on web; no persistent per-user inbox was found in the docs read. (https://documentation.onesignal.com/docs/en/in-app-messages-setup)
- Preferences, digest/batching: not found on pages read. **Unconfirmed.**

### Knock
- Free: 10,000 messages/mo, 500 guide recipients, unlimited profiles/workflows/channels, Knock branding retained. No hard cap; Knock contacts you on overage. Starter $250/mo plus usage: 50,000 messages then $0.005 each. A message is one delivery to one user on one channel (so in-app + email = 2). (https://knock.app/pricing)
- In-app feed on all plans, unlimited feeds per recipient, configurable retention; React SDK components or lower-level primitives; WebSocket realtime; read/seen/archive state; badge counts; cross-channel workflows including falling back to email if the in-app message is not seen within a set time. (https://docs.knock.app/in-app-ui/overview, pricing page)
- Preferences by channel, notification and category on all plans; per-tenant preferences are Enterprise only. Batching and Fetch-from-HTTP (digest data) on all plans. (pricing page)
- Delay function: fixed up to 365 days, dynamic, relative, time windows in recipient timezone; runs execute within about 1-5 s of schedule. (https://docs.knock.app/designing-workflows/delay-function)
- Postmark: native channel (API key + from address), optional delivery/bounce/spam webhooks back into Knock, default `outbound` stream unless overridden. (https://docs.knock.app/integrations/email/postmark)
- Push providers listed: Amazon SNS, APNs, Expo, FCM (labelled Android), OneSignal. No browser web push provider is listed. (https://docs.knock.app/integrations/push/overview)
- Per-user request signing is required before production. (in-app docs)

### Courier
- Developer plan free: 10,000 sends/mo, Journeys and broadcasts included. Business $0.005/send, billed from the first send (50,000 = $250). A send is one template to one recipient; multi-channel counts once. Test environments count too. "Digest & batching" is listed under Enterprise features. (https://www.courier.com/pricing)
- Inbox: embeddable notification center plus toasts and a Preferences UI; SDKs for React, Vue, Angular, Web Components, iOS, Android, Flutter, React Native; backend mints a JWT, client calls `signIn({ userId, jwt })`; real-time sync, read/archive state synced across devices; `inbox` is just another routing channel. (https://www.courier.com/docs/platform/inbox/inbox-overview)
- Postmark: native integration with server token and from address; per-send overrides (MessageStream, template via `config.url`); naming Postmark explicitly in routing loses failover. (https://www.courier.com/docs/external-integrations/email/postmark)
- Web push provider: not confirmed on pages read. **Unconfirmed.**

### Firebase Cloud Messaging
- Cross-platform message transport; notification and data messages; targets devices, groups, topics; sent via Admin SDK or v1 API; Web (JavaScript) client supported. No inbox, preferences, digest or scheduling described. (https://firebase.google.com/docs/cloud-messaging)
- Listed as a no-cost product on Spark and Blaze; no FCM-specific limits on the pricing page. (https://firebase.google.com/pricing)

## Build-it-yourself web push
- `web-push` npm package v4.0.0, MPL-2.0, Node >= 16; deps jws, asn1.js, http_ece, https-proxy-agent. (https://registry.npmjs.org/web-push/latest)
- API: `generateVAPIDKeys`, `setVapidDetails(subject, pub, priv)`, `sendNotification(subscription, payload, options)` with TTL, urgency, topic; payloads encrypted `aes128gcm` by default; subscription must carry `p256dh` and `auth`. VAPID subject must be `https:` or `mailto:`; Apple may reject localhost subjects with 403 BadJwtToken. (https://github.com/web-push-libs/web-push)
- iOS/iPadOS 16.4+: only for a site added to the Home Screen with a manifest `display` of `standalone` or `fullscreen`; permission must be requested from a direct user gesture; uses standard Push/Notifications/Service Worker APIs; no Apple Developer membership needed; allow `*.push.apple.com` if you filter egress. (https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)
- Everything else is yours to build: subscription table (endpoint, keys, user id), expired-endpoint cleanup, service worker, inbox table with read state, preferences, digest/scheduling jobs. Library release cadence and maintenance status were not stated on the pages read. **Unconfirmed.**

## Postmark (existing email path)
- Free 100 emails/mo; Basic $15 (10k base, $1.80/1,000 extra); Pro $16.50; Platform $18. No tier between 100 and 10,000. Transactional and broadcast streams are separate. (https://postmarkapp.com/pricing)
- Knock and Courier both send through your own Postmark account, so Postmark can stay the email path with either. OneSignal's email was not checked. FCM and web-push do not touch email.

## Open gaps for the next step
- OneSignal: inbox, preferences, digest features; Postmark compatibility.
- Knock and Courier: any web push (browser) provider route.
- Courier: whether digest/batching is gated to Enterprise (pricing page lists it under Enterprise).
- `web-push` release recency and maintenance status.
