# What web push can reach without a mobile app

Research for issue #3 (part of map #1). Researched 2026-12-09.

**Answer in one line:** Web push works in every current desktop browser and in Android browsers,
but on iPhone and iPad it works only after the user adds Cadence to the Home Screen (iOS/iPadOS
16.4+), and every browser makes the user opt in through a prompt that must follow a click. So push
can only ever be an opt-in extra. Email has to be the default channel that reaches everyone.

## 1. Support by browser and OS

| Platform | Web push? | Conditions | Source |
| --- | --- | --- | --- |
| Chrome (desktop) | Yes, since 50 | `userVisibleOnly: true` required | [caniuse][caniuse], [MDN subscribe][mdn-subscribe] |
| Edge (desktop, Chromium) | Yes, since 79 | `userVisibleOnly: true` required | [caniuse][caniuse], [MDN subscribe][mdn-subscribe] |
| Firefox (desktop) | Yes, since 44 | Prompt only after a user gesture (Firefox 72+) | [caniuse][caniuse], [Mozilla][moz-72] |
| Safari (macOS) | Yes, Safari 16+ on macOS **Ventura (13) or later** | User gesture needed; delivered through APNs | [WebKit "Meet Web Push"][webkit-meet] |
| Chrome / Samsung Internet / Firefox on Android | Yes | Works in the normal browser tab. No install needed | [caniuse][caniuse] |
| Safari on iOS / iPadOS | **Only as a Home Screen web app**, iOS/iPadOS **16.4+** | Manifest with `display: standalone` or `fullscreen`; user adds the site to the Home Screen; permission asked after a tap | [WebKit iOS post][webkit-ios] |
| Other browsers on iOS (Chrome, Edge, Firefox…) | Only through the same Home Screen web app | Since 16.4 they can offer "Add to Home Screen" from the Share menu. Push is not available inside the browser tab | [WebKit 16.4 features][webkit-164] |
| Opera Mini, Internet Explorer, old Android Browser | No | — | [caniuse][caniuse] |

Notes:

- caniuse rates the Push API as 83.31% fully supported and 13.62% partially supported, about 97%
  of global traffic combined. iOS Safari 16.4+ counts as "partial" because of the Home Screen rule.
  "Supported" here means "the browser can do it", not "the user will be reachable". ([caniuse][caniuse])
- MDN marks the Push API as Baseline "widely available" since March 2023. ([MDN Push API][mdn-push])
- On iOS the Home Screen app receives notifications "exactly like notifications from other apps",
  and users manage them per web app in Settings > Notifications. Focus modes apply.
  ([WebKit iOS post][webkit-ios], [WebKit 16.4 features][webkit-164])
- Apple-delivered pushes go through Apple Push Notification service (APNs). An Apple Developer
  Program membership is not required. If our server limits which push endpoints it calls, it must
  allow `*.push.apple.com`. ([WebKit "Meet Web Push"][webkit-meet])

## 2. What Cadence must ship

1. **HTTPS.** Service workers and `PushManager.subscribe()` are available only in secure contexts.
   `http://localhost` counts as secure for local development.
   ([MDN Service Worker API][mdn-sw], [MDN subscribe][mdn-subscribe])
2. **A service worker** that handles the `push` event and shows a notification. "For an app to
   receive push messages, it has to have an active service worker." The browser starts it when a
   push arrives, even if no Cadence tab is open. ([MDN Push API][mdn-push])
3. **A web app manifest** with `display: "standalone"` (or `"fullscreen"`). Without it, iOS saves
   the site as a bookmark instead of a web app, and push is not available. Give it a stable `id`,
   because iOS uses the Manifest ID to sync Focus settings. ([WebKit iOS post][webkit-ios])
4. **A VAPID key pair.** Pass the public key to `subscribe()` as `applicationServerKey` (an ECDSA
   P-256 key). Keep the private key on the server and use it to sign a JWT on every push request.
   Chrome's simplest path requires it. ([MDN subscribe][mdn-subscribe], [web.dev][webdev-sub])
5. **`userVisibleOnly: true`**, and show a notification for every push. Chrome and Edge reject the
   subscription without it. Safari revokes the subscription if a push does not show a notification.
   Silent background pushes are not allowed anywhere.
   ([MDN subscribe][mdn-subscribe], [web.dev][webdev-sub], [WebKit "Meet Web Push"][webkit-meet])
6. **Server-side storage of subscriptions.** Each `PushSubscription` holds an endpoint URL and
   encryption keys. The endpoint is a secret capability URL. Protect the "save subscription" route
   against CSRF, as MDN warns. Expect subscriptions to expire or be revoked, and delete them when
   the push service returns an error. ([MDN Push API][mdn-push])
7. **Feature detection, not browser detection:** check for `serviceWorker` in `navigator` and
   `PushManager` in `window`, and hide the push option when either is missing.
   ([web.dev][webdev-sub], [WebKit iOS post][webkit-ios])
8. **An iOS install hint.** In iOS Safari outside a Home Screen app, `PushManager` is missing. The UI
   should explain "Add Cadence to your Home Screen to get notifications" instead of a dead button.
   (This follows from section 1. It is a recommendation, not a quoted rule.)

## 3. Permission-prompt rules browsers enforce

- **A user gesture is required.** Firefox 72+ shows no prompt without a click, tap or key press.
  It shows only a small icon in the address bar. ([Mozilla][moz-72]) Safari on macOS and iOS
  requires "an explicit user gesture" or "direct user interaction".
  ([WebKit "Meet Web Push"][webkit-meet], [WebKit iOS post][webkit-ios]) MDN says `subscribe()`
  "should be done in response to a user gesture". ([MDN subscribe][mdn-subscribe])
- **Chrome's quieter UI.** Since Chrome 80, Chrome replaces the prompt with a small, easy-to-miss
  icon for sites with very low accept rates. This is decided separately for mobile and desktop.
  It also does this for users who keep denying prompts on many sites.
  ([Chrome: notification permission data in CrUX][crux], [Chromium blog, Jan 2020][cr-quiet])
- **Abuse penalties.** Since Chrome 84, sites whose permission requests trick or pressure users are
  moved into the quiet UI automatically, with a warning. Since Chrome 86, Chrome also blocks
  permission requests from sites that send abusive notification content (for example phishing).
  ([Chromium blog, May 2020][cr-abuse])
- **"Block" is permanent until the user changes it.** Once a user blocks notifications, the site
  cannot prompt again. The user must change it in browser settings. ([web.dev][webdev-sub])
  Firefox 70+ replaced "Not Now" with "Never". ([Mozilla][moz-72])
- **Not from cross-origin iframes.** Chrome and Firefox no longer allow the permission request from
  cross-origin `<iframe>`s. ([MDN requestPermission][mdn-reqperm])
- **What this means for Cadence:** ask only from an in-context button, such as "Remind me about
  this", never on page load. Chrome's guidance: "Let your users take the initiative" and "avoid
  showing prompts … immediately after a user lands on the site." ([CrUX post][crux])

## 4. Who push will not reach (reasoned estimate)

Push reach = (browser can do push) × (user did the install step, iOS only) × (user granted
permission) × (subscription still valid). Each factor loses people:

1. **Browsers with no support at all:** about 3% of global traffic (Opera Mini, IE, old Android
   Browser), according to caniuse. ([caniuse][caniuse])
2. **iPhone and iPad users who have not installed Cadence to the Home Screen.** iOS is 27.92% of
   worldwide mobile OS share (StatCounter, Nov 2026), and much higher in the US and some other
   markets. ([StatCounter][statcounter]) Installing a web app on iOS is a manual Share > Add to
   Home Screen step with no browser prompt, so *our estimate* is that most iOS users will never
   do it. In practice, assume nearly all iOS users who use Cadence only in a browser tab are
   unreachable by push.
3. **Mac users on macOS 12 or older in Safari:** no push. ([WebKit "Meet Web Push"][webkit-meet])
4. **People who do not grant permission.** Mozilla measured that about 99% of notification prompts
   were not accepted when sites prompted unprompted. When prompts followed a user action, first-time
   acceptance was 24% for existing users and 56% for new users. ([Mozilla][moz-72]) So even with a
   good, gesture-triggered prompt, *roughly half or more* of eligible users will not opt in.
5. **Lost subscriptions.** Users clear site data, change device or browser, or the push service
   expires the endpoint. The person still has an account but no working subscription.

**Estimate (ours, not from a source):** among all Cadence users, expect **at most about 25–50% to be
reachable by push at a given time**, and fewer if many users are on iPhone. Everyone else (most iOS
browser users, people who never clicked "enable", people who blocked it, users on unsupported or
old browsers, and anyone with an expired subscription) needs **email**. Email should therefore be
the default channel for every user. Push should be an optional, faster channel for those who turn
it on, and the server should fall back to email when a user has no valid subscription.

## Sources

- [caniuse: Push API][caniuse]
- [MDN: Push API][mdn-push]
- [MDN: PushManager.subscribe()][mdn-subscribe]
- [MDN: Service Worker API][mdn-sw]
- [MDN: Notification.requestPermission()][mdn-reqperm]
- [WebKit: Web Push for Web Apps on iOS and iPadOS][webkit-ios]
- [WebKit: WebKit Features in Safari 16.4][webkit-164]
- [WebKit: Meet Web Push][webkit-meet]
- [web.dev: Subscribing a user][webdev-sub]
- [Chrome for Developers: Notification permission data in CrUX][crux]
- [Chromium blog: Introducing quieter permission UI for notifications (Jan 2020)][cr-quiet]
- [Chromium blog: Protecting Chrome users from abusive notifications (May 2020)][cr-abuse]
- [Mozilla: Restricting notification permission prompts in Firefox][moz-72]
- [StatCounter: Mobile OS market share worldwide][statcounter]

Caveat: the two Chromium blog posts would not render for automated fetching. The Chrome 80/84/86
details credited to them were checked against their titles and dates and against the Chrome CrUX
post. They were not re-read in full.

[caniuse]: https://caniuse.com/push-api
[mdn-push]: https://developer.mozilla.org/en-US/docs/Web/API/Push_API
[mdn-subscribe]: https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe
[mdn-sw]: https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
[mdn-reqperm]: https://developer.mozilla.org/en-US/docs/Web/API/Notification/requestPermission_static
[webkit-ios]: https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/
[webkit-164]: https://webkit.org/blog/13966/webkit-features-in-safari-16-4/
[webkit-meet]: https://webkit.org/blog/12945/meet-web-push/
[webdev-sub]: https://web.dev/articles/push-notifications-subscribing-a-user
[crux]: https://developer.chrome.com/blog/notification-permission-data-in-crux
[cr-quiet]: https://blog.chromium.org/2020/01/introducing-quieter-permission-ui-for.html
[cr-abuse]: https://blog.chromium.org/2020/05/protecting-chrome-users-from-abusive.html
[moz-72]: https://blog.mozilla.org/futurereleases/2019/11/04/restricting-notification-permission-prompts-in-firefox/
[statcounter]: https://gs.statcounter.com/os-market-share/mobile/worldwide
