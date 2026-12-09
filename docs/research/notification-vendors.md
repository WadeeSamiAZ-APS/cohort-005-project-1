# Hosted notification vendors for Cadence

Research for issue #2 (map: #1). Researched 2026-12-09 from vendor docs and pricing pages. Prices and
limits change often, so check the linked page again before signing up.

## Answer in one line

**Knock, Novu Cloud and Courier** meet every hard requirement on their free tier and can send email
through our existing Postmark account. **MagicBell** meets the requirements but has no Postmark
integration (only generic SMTP) and only 1,000 free deliveries a month. **SuprSend** meets them only on
its $250/month Business plan, because its free plan has no preferences. **Stream** fails: it sends
neither email nor web push.

## Requirements checked

Hard requirements, from issue #2:

1. A free tier we can develop on.
2. A React Inbox we can restyle to match Tailwind/shadcn, or a headless API.
3. Web push **and** email from the same vendor.
4. Per-type user preferences.

Also noted: Postmark routing, Node/TypeScript server SDK, how users are identified, a local or test
mode, and pricing past the free tier.

"Web push" here means browser push (Cadence has no mobile app). Most vendors do not run their own web
push service. They forward to Firebase Cloud Messaging (FCM), OneSignal or similar, which means one
more account (FCM is free) and a service worker in Cadence either way.

## Knock

- **Free tier:** $0, up to 10,000 messages a month; "We don't hard cap your messages." Starter is
  $250/month with 50,000 messages, then $0.005 per message. In-app feed, preferences and unlimited
  environments are on every plan. [knock.app/pricing](https://knock.app/pricing)
- **Inbox:** `@knocklabs/react` has a prebuilt feed. Restyle it by overriding `--rnf-` CSS variables,
  replacing Knock's stylesheet, or passing `renderItem` / `renderHeader`.
  [Feed docs](https://docs.knock.app/in-app-ui/react/feed). Headless: the `useNotifications` and
  `useNotificationStore` hooks let us build our own UI with shadcn components.
  [Headless feed](https://docs.knock.app/in-app-ui/react/headless/feed)
- **Web push:** Knock "does not have a first-party web push channel". Web push goes through FCM: the
  browser gets an FCM token and Cadence stores it on the user as channel data.
  [FCM web push tutorial](https://docs.knock.app/tutorials/sending-web-push-notifications-with-fcm),
  [push providers](https://docs.knock.app/integrations/push/overview)
- **Email via Postmark:** Yes. Postmark is a built-in email channel, configured per environment with
  the Postmark server API key, and has a sandbox-mode setting.
  [Postmark integration](https://docs.knock.app/integrations/email/postmark)
- **Preferences:** Per workflow (one workflow ≈ one Notification type), per category, per channel type
  and per channel. Everything defaults to on. Knock offers a hosted preference page, or we build our
  own page on the preferences API. [Preferences](https://docs.knock.app/preferences/overview)
- **Node SDK:** `@knocklabs/node` (used in the preferences examples, `users.setPreferences`).
- **Users:** Identify users ahead of time with the identify API, or inline when triggering a workflow.
  Each environment has its own users. [Users](https://docs.knock.app/concepts/users). In production the
  client must send a signed user token (RS256 JWT minted by our server) in "enhanced security mode".
  [Security](https://docs.knock.app/in-app-ui/security-and-authentication)
- **Test mode:** A separate development environment with its own keys, users and channel credentials.
  The docs describe no mode that suppresses delivery, apart from Postmark's sandbox setting.
  [Environments](https://docs.knock.app/concepts/environments)

## Novu Cloud

- **Free tier:** $0, 10,000 workflow runs a month, 5 workflows, 2 environments, unlimited subscribers,
  24-hour activity log. Usage above the free limit is not offered ("Not included"). Pro is $30/month
  (30,000 runs), Team $250/month (250,000 runs), both $1.20 per extra 1,000 runs. Inbox, Preferences,
  email and push are on all plans. [novu.co/pricing](https://novu.co/pricing)
- **Inbox:** `<Inbox />` from `@novu/react`. The `appearance` prop takes theme `variables` and an
  `elements` map that accepts **Tailwind classes** per element.
  [Styling](https://docs.novu.co/platform/inbox/configuration/styling). Headless: `useNotifications`,
  `useCounts` and `useNovu` hooks in `@novu/react`, or `@novu/js`.
  [Headless mode](https://docs.novu.co/platform/inbox/headless-mode)
- **Web push:** Push providers include FCM (with a web example), OneSignal, Pusher Beams, Pushpad
  ("a web push service that supports sending notifications to all major browsers") and Push Webhook
  (Novu POSTs to our endpoint, so we could send web push ourselves).
  [Push](https://docs.novu.co/platform/integrations/push),
  [Pushpad](https://docs.novu.co/platform/integrations/push/pushpad),
  [Push Webhook](https://docs.novu.co/platform/integrations/push/push-webhook)
- **Email via Postmark:** Yes. Add Postmark under Integrations with the Postmark server API token.
  [Postmark](https://docs.novu.co/platform/integrations/email/postmark)
- **Preferences:** Per workflow and per channel, plus global subscriber preferences. "Critical"
  workflows ignore preferences. Subscribers change preferences **inside the `<Inbox />` Preferences
  view**, so no separate settings page is required.
  [Preferences](https://docs.novu.co/platform/concepts/preferences)
- **Node SDK:** `@novu/api` (`import { Novu } from "@novu/api"`).
- **Users:** "Subscribers" keyed by our own `subscriberId`. Created just-in-time on trigger, or ahead of
  time via `POST /v2/subscribers` or bulk import. [Subscribers](https://docs.novu.co/platform/concepts/subscribers).
  In production, turn on HMAC: our server sends a `subscriberHash` (HMAC-SHA256 of the subscriberId),
  or the Inbox will not load. [Prepare for production](https://docs.novu.co/platform/inbox/prepare-for-production)
- **Test mode:** Development and production environments (2 on free). Novu is also open source and can
  be self-hosted, though "some features exclusive to Novu's cloud-managed solution will not be
  available". [Self-hosting](https://docs.novu.co/community/self-hosting-novu/overview)

## Courier

- **Free tier:** "Developer", 10,000 sends a month, free. Adding a credit card moves you to Business,
  which bills **every** send at $0.005, including the first 10,000. Test-environment sends count too.
  [courier.com/pricing](https://www.courier.com/pricing)
- **Inbox:** `<CourierInbox />` from `@trycourier/courier-react` (v9, React 18+). Restyle with a
  `CourierInboxTheme` object and replace rows with `renderListItem`. Headless: the `useCourier` hook
  exposes feeds and actions (`readMessage`, `fetchNextPageOfMessages`).
  [Inbox overview](https://www.courier.com/docs/platform/inbox/inbox-overview),
  [Custom inbox](https://www.courier.com/docs/in-app/build-a-custom-inbox)
- **Web push:** Through a provider: FCM ("Android/iOS/Web push") or OneSignal, among 12 push
  providers. [Push providers](https://www.courier.com/docs/integrations/push/overview),
  [FCM](https://courier.com/docs/external-integrations/push/firebase-fcm)
- **Email via Postmark:** Yes, "Keep Postmark as your email provider", configured with the Postmark
  server API token. [Postmark](https://www.courier.com/docs/external-integrations/email/postmark)
- **Preferences:** Subscription topics (one per Notification type), each `OPTED_IN`, `OPTED_OUT` or
  `REQUIRED`, and a per-topic channel choice when the topic allows it. Hosted preference page or an
  in-app preference center. [Preferences](https://www.courier.com/docs/platform/preferences/preferences-overview)
- **Node SDK:** `@trycourier/courier`.
- **Users:** Our backend mints a JWT with the Courier API key; the client calls
  `courier.shared.signIn({ userId, jwt })`. [Inbox overview](https://www.courier.com/docs/platform/inbox/inbox-overview)
- **Test mode:** Every workspace has isolated Production and Test environments with their own keys.
  A Mock key that skips the real provider is listed as an Enterprise feature.
  [Environments and API keys](https://courier.com/docs/platform/workspaces/environments-api-keys)

## MagicBell

- **Free tier:** "Builder", $0, **1,000 deliveries a month**, 1 project, extra deliveries charged per
  use. Startup is $249/month for 50,000, then $0.0025 each. [magicbell.com/pricing](https://www.magicbell.com/pricing)
- **Inbox:** `@magicbell/react` has `Inbox`, `FloatingInbox`, `UserPreferences` and `WebPushButton`
  components. Restyle with CSS variables (`--magicbell-bg-default`), class overrides, or our own
  `ItemComponent`. The docs page does not describe headless hooks; `magicbell-js` is the API client.
  [React](https://www.magicbell.com/docs/libraries/magicbell-react),
  [JS client](https://www.magicbell.com/docs/libraries/magicbell-js)
- **Web push:** **Native**, with our own VAPID key pair. No FCM or OneSignal account needed.
  [Web push](https://www.magicbell.com/docs/channels/web_push)
- **Email via Postmark:** **No Postmark integration.** Listed providers: Mailgun, Ping Email, Amazon
  SES, SMTP, SendGrid. [Email](https://www.magicbell.com/docs/channels/email). Not confirmed by
  MagicBell: Postmark accepts SMTP ([Postmark SMTP](https://postmarkapp.com/developer/user-guide/send-email-with-smtp)),
  so the generic SMTP provider may work.
- **Preferences:** Channel preferences and per-category topic subscriptions; the `UserPreferences`
  component lets users toggle channels per category. [User](https://www.magicbell.com/docs/primitive/user)
- **Node SDK:** `magicbell-js` (`magicbell-js/project-client`).
- **Users:** Identified by external ID (recommended) or email; upsert creates or updates. Client auth is
  a User JWT. [User](https://www.magicbell.com/docs/primitive/user),
  [Auth](https://www.magicbell.com/docs/api/authentication)
- **Test mode:** Not described in the docs we read. The free plan has a single project, so dev and
  production cannot be separated without paying ($99 per extra project on Startup).

## SuprSend

- **Free tier:** $0, 10,000 notifications a month, inbox with SuprSend branding, email and web push,
  multiple environments, but **no preferences**: "Channel Preferences", "Categories & Sub-category
  preferences", "Ready UI for Preference Center" and "Hosted Preference Page" are all "Not included"
  on Free and on Essentials ($100/month). They start at Business, $250/month for 50,000, then $5 per
  1,000. [suprsend.com/pricing](https://www.suprsend.com/pricing)
- **Inbox:** `@suprsend/react` (drop-in) or `@suprsend/react-core` (headless, `useFeedData`,
  `useFeedClient`). [React inbox](https://docs.suprsend.com/docs/inbox-react),
  [Headless](https://docs.suprsend.com/docs/headless-inbox)
- **Web push:** Native; "SuprSend generates the VAPID key pair for you".
  [Inbox quick start](https://docs.suprsend.com/docs/inbox-quick-start)
- **Email via Postmark:** Yes, with the Postmark server token.
  [Postmark](https://docs.suprsend.com/docs/postmark)
- **Preferences (paid):** Global channel opt-outs, category opt-in/out, and channel opt-outs within a
  category. [User preferences](https://docs.suprsend.com/docs/user-preferences)
- **Node SDK and users:** Node SDK identifies users by immutable `distinct_id`; client auth is a signed
  JWT user token. [Users](https://docs.suprsend.com/docs/users),
  [Node users](https://docs.suprsend.com/docs/node-create-user-profile)
- **Test mode:** Every account has Sandbox, Staging and Production workspaces that share no data.
  [What is SuprSend](https://docs.suprsend.com/)

## Stream (Activity Feeds)

Fails two hard requirements. "The Stream API doesn't support web push notifications"
([push docs](https://getstream.io/docs/platform/push-notifications/)), and the notification-inbox recipe
does not send email; Stream says to use webhooks and your own provider
([recipe](https://getstream.io/activity-feeds/docs/node/notification-inbox-recipe/)). Free "Build"
plan: 5,000 activities a month; next plan $499/month.
[Pricing](https://getstream.io/activity-feeds/pricing/). Not considered further.

## Comparison

| | Knock | Novu Cloud | Courier | MagicBell | SuprSend | Stream |
|---|---|---|---|---|---|---|
| Free tier | 10k msgs/mo | 10k runs/mo, 5 workflows, hard cap | 10k sends/mo | 1k deliveries/mo | 10k/mo, branded | 5k activities/mo |
| React Inbox restyle | CSS vars, render props | `appearance` with Tailwind classes | theme object, render props | CSS vars, custom components | drop-in components | recipe only |
| Headless | Yes (hooks) | Yes (hooks, `@novu/js`) | Yes (`useCourier`) | API client only (no hooks documented) | Yes (`react-core`) | Yes (SDK) |
| Web push | Via FCM | Via FCM / Pushpad / OneSignal / webhook | Via FCM / OneSignal | Native VAPID | Native VAPID | **No** |
| Email | Yes | Yes | Yes | Yes | Yes | **No** |
| Postmark | Yes | Yes | Yes | No (SMTP, unverified) | Yes | n/a |
| Per-type preferences | Yes, all plans | Yes, all plans, in Inbox UI | Yes (topics) | Yes (categories) | **Paid ($250/mo) only** | No |
| Node SDK | `@knocklabs/node` | `@novu/api` | `@trycourier/courier` | `magicbell-js` | Node SDK | Node SDK |
| Client auth | Signed JWT (enhanced security) | HMAC `subscriberHash` | JWT | User JWT | Signed JWT | — |
| Dev/test separation | Dev + prod envs | 2 envs (free) | Test + prod envs | 1 project on free | Sandbox/Staging/Prod | — |
| First paid step | $250/mo (50k) | $30/mo (30k) | $0.005 per send, all sends | $249/mo (50k) | $100/mo (no prefs) / $250 | $499/mo |

## Shortlist (facts for ticket #5, not a pick)

1. **Novu Cloud.** Only vendor whose Inbox takes Tailwind classes directly, and its Inbox ships a
   Preferences view. Cheapest paid step ($30/month). Free tier is hard-capped and limited to 5
   workflows, which caps the v1 catalogue at 5 Notification types while on free. Open source, so it
   can be self-hosted if needed.
2. **Knock.** Most granular preferences (workflow, category, channel type, channel) on every plan,
   Postmark with a sandbox setting, separate dev environment. Paid step is a big jump ($250/month).
3. **Courier.** All requirements on free, Postmark supported. Once a card is added, every send is
   billed, including Test-environment sends.

Excluded: **Stream** (no email, no web push). Weaker fits: **SuprSend** (preferences need the
$250/month plan) and **MagicBell** (no Postmark integration, 1,000 free deliveries, one project on
free).

Common to all three shortlisted vendors: web push needs a Firebase (FCM) project or another push
provider, plus a service worker in Cadence. None of the docs we read describes an offline local mode,
so tests and the DevUI user switcher will need our own fake, like the mailer's `.outbox/` fallback.
