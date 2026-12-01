# Research: how browser autocapture works in practice (ENG-7639)

Researched 2026-12-01. Scope: how existing tools autocapture browser interactions, what they send, what went wrong, the legal baseline in the EU, licences, mobile, and what Formbricks already has. Session replay is out of scope and only mentioned where a vendor's docs mix it in.

## How to read this

- **Evidence** is a vendor document, a vendor's source code at a pinned commit, a regulator's text, or a file in `/home/user/formbricks`. Every factual claim carries its source.
- **Inference** is marked as such and is collected in the last section.
- Source code was read from shallow clones made on 2026-12-01. Pinned commits:
  - posthog-js `d3b5fbb` — base URL `PH/` = `https://github.com/PostHog/posthog-js/blob/d3b5fbbf395f9794e66540b933202fb6fa0027af/`
  - mixpanel-js `ad5c638` (v2.86.0) — `MP/` = `https://github.com/mixpanel/mixpanel-js/blob/ad5c6385436ebbbf6ca5dced0baea2a49cc37524/`
  - Amplitude-TypeScript `2f8d863` — `AMP/` = `https://github.com/amplitude/Amplitude-TypeScript/blob/2f8d863b34402af3bf669681fa82783186d00adf/`
  - formbricks `483d83a` — paths under `/home/user/formbricks/`
- Vendor doc pages were read through a fetch tool that summarises; quotes below are the ones it returned verbatim. Where a page could not be read, the gap is listed under "Not verified".

## Summary of findings

1. Every tool sends the same shape per interaction: the event type, the page, and a **list of elements from the click target up to `<body>`**, each with tag, id, classes, a filtered set of attributes, a position among siblings, and (optionally) text. PostHog, Mixpanel and Amplitude differ in detail, not in kind.
2. Retroactive definitions ("actions", "virtual events", "labeled events") are matched with **CSS selector + text + href + page URL** against that stored element list. All three vendors that do this say the same thing about the weak point: class names and positions change on redeploy and the definition silently stops matching. All recommend a dedicated `data-*` attribute.
3. Element text is the open privacy question and the industry is split: PostHog and Amplitude capture text by default (with pattern masking); Mixpanel (relaunched 2025) and Heap default to **no text**. Mixpanel is the vendor that had the public incident (2018).
4. The one documented leak (Mixpanel 2018) did not come from text. It came from **attributes**: a framework copied input values into DOM attributes, and the autocapture script collected attributes. Vendors responded with attribute allowlists, not with better text masking.
5. In the EU a script like this needs consent before it runs in almost every configuration. The EDPB says JavaScript that makes the browser send information is "gaining access" under Article 5(3) ePrivacy, cookies or not. The CNIL exemption covers audience statistics only. The German DSK refuses to bless any "reach measurement" category.
6. `packages/js-core` already has the browser plumbing an autocapture script needs (document-level click listener, history patch, visit store, batched `keepalive` send on `pagehide`, user identification) and an element matcher. It matches on **exact `innerHTML`**, which is the brittle part.

## 1. PostHog

### 1.1 What is captured and when

- Web autocapture covers clicks on `a`, `button`, `form`, `input`, `select`, `textarea`, `label`; form submissions and changes; changes on `contenteditable`; and clipboard copies. Source: https://posthog.com/docs/product-analytics/autocapture
- The source has the same list as `autocaptureCompatibleElements` and adds a rule the docs do not spell out: a click on any element whose computed `cursor` is `pointer` is captured, and so is a click on an element with such an ancestor. Source: `PH/packages/browser-common/src/utils/autocapture-utils.ts` (`shouldCaptureDomEvent`, `getElementAndParentsForElement`).
- Default event types per tag: `form` → `submit`; `input`/`select`/`textarea` → `change`, `click`; everything else → `click`. Source: same file, `shouldCaptureDomEvent`.
- `autocapture` defaults to `true`; `mask_all_text` and `mask_all_element_attributes` default to `false`. Source: `PH/packages/browser/src/posthog-core.ts` lines 324, 370–371; https://posthog.com/docs/libraries/js/config
- Other automatic events, each a separate event name:
  - `$pageview` and `$pageleave`. `capture_pageview` defaults to `'history_change'` for `defaults >= '2025-05-24'`; `capture_pageleave` defaults to `'if_capture_pageview'`. Source: `PH/packages/browser/src/posthog-core.ts` lines 304, 334.
  - `$rageclick`: three clicks, each within 30 px and 1 s of the previous. Source: `PH/packages/browser-common/src/rageclick.ts` lines 8–10; https://posthog.com/docs/product-analytics/autocapture
  - `$dead_click`: a click not followed by a DOM mutation within 2500 ms, a scroll within 100 ms or a selection change within 100 ms; clicks on or inside `<a>` are skipped because navigation is not observable. Source: `PH/packages/browser/src/entrypoints/dead-clicks-autocapture.ts` lines 100–162; `autocapture-utils.ts` `shouldSkipDeadClick`.
  - `$web_vitals`: LCP, CLS, FCP, INP by default, via Google's `web-vitals` library. Source: https://posthog.com/docs/web-analytics/web-vitals ; dependency in `PH/packages/browser/package.json`.
  - `$exception`: wraps `window.onerror` and `window.onunhandledrejection`; enabled in project settings. Source: https://posthog.com/docs/error-tracking/installation/web
  - `$copy_autocapture`: optional; sends the selected text. Source: `PH/packages/browser-common/src/autocapture.ts` lines 790–804.
  - Heatmaps: mouse movements, clicks, dead clicks and rage clicks by coordinate, not by element; "Heatmap data is free to ingest". Source: https://posthog.com/docs/toolbar/heatmaps

### 1.2 The exact payload of one `$autocapture` event

Source for this whole subsection: `PH/packages/browser-common/src/autocapture.ts`, functions `getPropertiesFromElement` (lines 130–188) and `autocapturePropertiesForElement` (lines 190–342).

Event-level properties:

| Property | Content |
|---|---|
| `$event_type` | DOM event type (`click`, `change`, `submit`) |
| `$ce_version` | `1` |
| `$elements_chain` | The element list serialised to one string. Always sent. |
| `$elements` | The same list as JSON. Deprecated: "Only one client on US cloud uses this." |
| `$el_text` | Text of the target element, duplicated at top level |
| `$external_click_url` | The href, when its host differs from the page host |
| `$element_selectors` | Which server-configured selectors matched the target |
| any key | From `data-ph-capture-attribute-<key>` on the target or an ancestor; the closest one wins |

Per element, from the target up to `<body>` (ancestors are walked through shadow hosts and slots):

| Field | Content | Limit |
|---|---|---|
| `tag_name` | lower-case tag | |
| `$el_text` | Only for the seven "compatible" tags and only when text is not masked. For `a` and `button`: own text plus nested `span` text. Otherwise: own text nodes only, never `textContent` of children. | 1024 chars; each text node is scrubbed and cut at 255 first |
| `classes` | class list | |
| `attr__<name>` | **Every attribute** on the element whose value passes the value check, minus the ignore list and Angular style attributes | 1024 chars each |
| `nth_child`, `nth_of_type` | position among siblings | |

Things that follow from the code and are easy to miss:

- Attributes are **deny-listed, not allow-listed**. Any `data-*`, `title`, `aria-label`, `href` with query string, etc. is sent unless listed in `element_attribute_ignorelist`. The only built-in narrowing is for "sensitive elements" (inputs other than button/checkbox/submit/reset, `select`, `textarea`, `contenteditable`), where only `name`, `id`, `class`, `aria-label` are kept. Source: `getPropertiesFromElement` and `isSensitiveElement` in `autocapture-utils.ts`.
- There is **no cap on the number of ancestors** below a safety limit of 1000 (`MAX_DOM_ANCESTOR_DEPTH`). Payload size therefore scales with DOM depth and with how many attributes the app puts on wrappers.
- A click on an SVG inside a button is re-attributed to the button. Source: `autocapture.ts` lines 232–246.
- Value scrubbing: a string is dropped if it looks like a credit card number or a US social security number. Elements are dropped if `type` is `password` or `hidden`, or if `name`/`id` matches `/^cc|cardnum|ccnum|creditcard|csc|cvc|cvv|exp|pass|pwd|routing|seccode|securitycode|securitynum|socialsec|socsec|ssn/i`. Source: `autocapture-utils.ts`, `shouldCaptureElement`, `shouldCaptureValue`.
- Input values are never sent unless the customer sets `capture_value_css_selector_allowlist`, which adds `$input_value`. Source: `autocapture.ts` lines 806–826.

No vendor document states a typical byte size for this payload. See "Not verified".

### 1.3 Privacy controls

- `ph-no-capture` class on the target or any ancestor: the whole event is dropped. `ph-sensitive`: treated the same in the ancestor check. `ph-include`: forces capture of an element the heuristics would skip. Source: `autocapture-utils.ts` (`isAutocapturePrivacyBlocked`, `shouldCaptureElement`); `autocapture.ts` lines 273–277.
- `.ph-no-autocapture` and `[data-ph-no-autocapture]` are the default `css_selector_ignorelist`. "Providing a custom list replaces the defaults", so a customer who adds one selector silently loses the built-in opt-out unless they re-add it. Source: https://posthog.com/docs/privacy/data-collection
- `mask_all_text`: "Prevent PostHog autocapture from capturing any text from your elements." `mask_all_element_attributes`: same for attributes. Both off by default. Source: https://posthog.com/docs/libraries/js/config
- Allow/ignore lists: `url_allowlist`, `url_ignorelist`, `dom_event_allowlist`, `element_allowlist`, `css_selector_allowlist`, `css_selector_ignorelist`, `element_attribute_ignorelist`. Source: https://posthog.com/docs/product-analytics/autocapture
- PostHog's own wording on the limit of this: the heuristics are a "best effort", cited in the search result for https://posthog.com/docs/product-analytics/privacy (not opened directly).
- A PostHog engineer's unmerged PR (#2888, opened 2026-01-13, closed for inactivity 2026-01-28) describes a hole in the old filter: the name regex blocked attribute capture on an element but "still expose[d] the same elements (including attributes) in `$elements_chain`", which "created a false sense of security while still leaking sensitive data"; it also reports false positives (a reset-password link's `href` blocked, any field containing "exp" blocked). Source: https://github.com/PostHog/posthog-js/pull/2888 . The current code anchors the regex at the start of the name (see 1.2), so part of this was addressed elsewhere; I did not trace which commit.

### 1.4 Actions, retroactive matching, toolbar

- "Actions are retroactive, meaning they also apply to past events". Source: https://posthog.com/docs/data/actions
- An autocapture action matches on element text, link target (href), "Only match if URL contains", and a CSS selector; all given conditions must match. Source: https://posthog.com/docs/data/actions ; filter list on https://posthog.com/docs/toolbar
- Selector support is a subset: "Recommended: Attribute selectors", e.g. `[data-attr="value"]`. Not supported: wildcard operators, combining multiple attribute selectors, non-alphanumeric classes. Source: https://posthog.com/docs/data/actions
- Matching runs against the stored `elements_chain` string, with helpers that pull `href` and `text` out by regex and compare by exact / contains (SQL `LIKE`) / regex. Source: `PH/packages/browser-common/src/utils/elements-chain-utils.ts`.
- Degradation: "Selectors based on CSS classes or element position (like `:nth-child`) can break when your site's markup changes." Source: https://posthog.com/docs/toolbar
- Stable anchors: "You can use any `data-*` attribute name you prefer, such as `data-analytics`, `data-track`, or `data-ph-capture`." Source: https://posthog.com/docs/toolbar . `data-ph-capture-attribute-<key>` adds a property rather than an anchor. Source: https://posthog.com/docs/product-analytics/autocapture
- The toolbar is an overlay on the customer's site, launched from PostHog with an authorised-URL list; it "injects an API token in the format `#__posthog=JSON` in your site's URL". Known breakage: ad blockers, strict CSP (Firefox), Astro view transitions, fetch interceptors. Source: https://posthog.com/docs/toolbar

### 1.5 Transport: batching, unload, proxy, size

- Batching is on by default (`request_batching: true`); the queue flushes on a timer clamped to 250–5000 ms. Source: `PH/packages/browser/src/posthog-core.ts` line 368; `PH/packages/browser/src/request-queue.ts` lines 24–27.
- Bodies are gzipped in the browser (`fflate`, or `CompressionStream` when available). Source: `PH/packages/browser/src/request.ts` lines 14, 142–147, 234–246.
- Unload: the handler is bound to `pagehide` when available, else `unload`, and sends via `navigator.sendBeacon`. Source: `PH/packages/browser/src/posthog-core.ts` lines 1135–1141, 1513–1535.
- The 64 KiB limit is the real constraint at unload. "Fetch's 64KiB keepalive quota is shared by outstanding requests, not per body", so `keepalive` is only set while pending bytes stay under 80 % of 64 KiB; a rejected beacon is split in half and retried, then falls back to plain `fetch`. Beacon bodies must keep a CORS-simple content type because "a CORS preflight cannot complete" during unload. Source: `PH/packages/browser/src/request.ts` lines 56–60, 461–469, 542–585, 663–664.
- Offline: a retry queue listens to `online`/`offline` and holds requests while offline. Source: `PH/packages/browser/src/retry-queue.ts` lines 47–73.
- Reverse proxy: "This typically increases event capture by 10-30% depending on your user base." Subdomain advice: avoid "words like `analytics`, `tracking`, `telemetry`, `posthog`, or `ph`". Limit: a DNS-level blocker can still uncloak it. The managed proxy strips the `Cookie` header. Source: https://posthog.com/docs/advanced/proxy
- **The 1 MB proxy issue.** PostHog's own older proxy guides shipped the nginx default: "Older versions removed the `Authorization` header and kept the 1MB default request limit in nginx and ingress-nginx." The current requirement is "Support 64MB request bodies, session recordings can be large", and the troubleshooting list is web server (`client_max_body_size`, `LimitRequestBody`), CDN/WAF, serverless function. Source: https://posthog.com/docs/advanced/proxy/proxy-reference.md (read raw). Separately, "PostHog discards events exceeding 1 megabyte in size after processing." Source: https://posthog.com/docs/data/ingestion-warnings . The SDK core halves its batch size on HTTP 413. Source: `PH/packages/core/src/posthog-core-stateless.ts` lines 1783–1799.
- A proxy that runs on the app's own compute is billed: on Vercel "each invocation counts as an Edge Request". Source: https://posthog.com/docs/advanced/proxy/nextjs-middleware.md

### 1.6 Consent and cookieless

- Default persistence is `localStorage+cookie`. Source: `PH/packages/browser/src/posthog-core.ts` line 326.
- APIs: `opt_out_capturing()`, `opt_in_capturing()`, `has_opted_out_capturing()`, `opt_out_capturing_by_default: true`. PostHog's advice is to always load the script and gate capture, because "if the SDK never loads, it can't count the visitors who ignore or dismiss the banner". Note: "Events already queued on the device can still be sent to PostHog after the user opts out." Source: https://posthog.com/docs/privacy/data-collection
- `cookieless_mode: 'always'` never stores anything and "ignores opt-in and opt-out calls"; `'on_reject'` stores nothing and captures nothing until the user decides, then goes cookieless on rejection. Source: https://posthog.com/docs/privacy/data-collection
- The cookieless ID is computed on the server as `hash(team_id, daily_salt, ip_address, user_agent, hostname)`, the salt is deleted after the day's events are processed, and unique-user counts beyond one day are inflated. Source: search-result excerpt of https://posthog.com/docs/privacy/cookieless-tracking (the page body did not load; treat as unverified wording).
- PostHog's GDPR page still says "you should also use a cookie banner" and "This guide is not legal advice." Source: https://posthog.com/docs/privacy/gdpr-compliance

### 1.7 Script size, SPA, shadow DOM, iframes

- Measured 2026-12-01 from `us-assets.i.posthog.com/static/`: `array.js` 396,570 bytes raw, 129,026 gzip (`gzip -c`); `array.full.js` 776,501 / 241,791; lazy chunks `dead-clicks-autocapture.js` 8.6 KB gzip, `exception-autocapture.js` 6.7 KB gzip, `web-vitals.js` 3.9 KB gzip.
- Extensions are lazy-loaded; a "slim bundle" exists and is "currently experimental". Source: https://posthog.com/docs/libraries/js
- SPA: `history.pushState` and `replaceState` are patched and `popstate` is listened to. Source: `PH/packages/browser/src/extensions/history-autocapture.ts` lines 72–106.
- Shadow DOM: the target is taken from `composedPath()[0]` when the event target has a shadow root, and the ancestor walk crosses `assignedSlot` and shadow hosts. Source: `autocapture-utils.ts` `getEventTarget`; `autocapture.ts` lines 213–231.
- Iframes: the autocapture module has no iframe handling (no occurrence of "iframe" in `packages/browser-common/src/autocapture.ts` or `packages/browser/src/browser-autocapture.ts` at the pinned commit). A document-level listener does not see events inside a child frame; that is browser behaviour, not a PostHog statement.

### 1.8 Volume and cost

- `$web_vitals` events are estimated at about 30 % of `$pageview` volume, and are billed as normal events. Source: https://posthog.com/docs/web-analytics/web-vitals
- Dead-click capture "is priced as a standard product analytics event"; the heatmap version is free. Source: https://posthog.com/docs/product-analytics/autocapture
- "Autocapture is a powerful feature that captures many events automatically. It can also capture more than you need." Anonymous events "can be up to 4x cheaper than identified ones". Source: https://posthog.com/docs/product-analytics/cutting-costs
- No PostHog page gives events per session.

## 2. Heap (now part of Contentsquare)

Heap's help centre returned HTTP 403 to direct fetches; items marked (snippet) come from search-result excerpts of the named page.

- The model: capture "all user interactions automatically, with one snippet of code"; a Virtual Event is "just a human-readable name that points to the underlying data"; "the Virtual Event that you create is retroactive to the moment you installed Heap." Input values are not captured: Heap "will NOT capture the value". Source: https://heap.io/blog/how-autocapture-actually-works (2019-08-26).
- What breaks, in Heap's words: after a redesign, "Event count for the blue button will go to 0, and Heap will let you know." The repair is a second definition plus a "Combo Event" that ORs old and new. Source: same post.
- What autocapture cannot do: "custom properties like this are not included in what we Autocapture"; Snapshot properties are not retroactive. Source: same post.
- The stored element description is a hierarchy that is queried with a CSS selector; the hierarchy is capped at 1024 characters and a definition fails if the path between child and parent selectors is too long. Source (snippet): https://help.heap.io/?p=688 ; https://help.heap.io/?p=4864
- Minified / hashed class names (styled-components, JSS, Emotion) break visual labels on redeploy: "the event we created via visual labeling will no longer capture events for this updated div because the class name is now different". Source (snippet): https://help.heap.io/hc/en-us/articles/37271861236881-General-Strategies-for-Using-Heap-with-a-Minified-DOM ; https://help.heap.io/hc/en-us/articles/37271665284113-React-Styling-Libraries-DOM-Minification
- **Text default: off.** "Target text capture is off globally by default to limit sensitive data collection", with the stated cost that it is harder to build events because you cannot filter by target text. Source (snippet): https://help.heap.io/hc/en-us/articles/37271854858385-Capture-Controls
- Redaction: `data-heap-redact-text`, `data-heap-redact-attributes` (masked "before leaving the browser"), `heap-ignore` to drop an element entirely, `disableTextCapture` globally. "the `id` attribute specifically can't be redacted using `data-heap-redact-attributes`". Source: https://developers.heap.io/docs/ignoring-sensitive-data-and-pii
- Shadow DOM: open roots capture click, submit and change; with closed roots "we only capture `click` events propagated to the regular DOM host element"; "the Visual Labeler does not support Shadow DOM." Source: https://developers.heap.io/docs/shadowdom
- Visual labelling is officially supported in Chrome only, is blocked by ad blockers, and "won't load properly on self-hosted heap.js sites". Source (snippet): https://help.heap.io/hc/en-us/articles/37271978469393-I-can-t-get-visual-labeling-web-to-work-Why
- Ad blockers: "If a user is using an ad blocker, their interactions will not be autocaptured in Heap." Source (snippet): https://help.heap.io/?p=9292
- Script: `cdn.heapanalytics.com/js/heap-1.js` measured 123,771 bytes raw, 41,049 gzip on 2026-12-01.

## 3. Amplitude

- Web autocapture: sessions, page views, clicks, form interactions, file downloads, attribution. Clicks produce `[Amplitude] Element Clicked` and `[Amplitude] Element Changed`. Source: https://amplitude.com/docs/data/autocapture ; `AMP/packages/plugin-autocapture-browser/src/constants.ts`.
- Per-event properties (constant names in `constants.ts`): Element ID, Class, Tag, Text, Hierarchy, Href, Position Left/Top, Aria Label, Attributes, Path, Parent Label, Page URL, Page Title, Viewport Height/Width.
- Per hierarchy node: `tag`, `index`, `indexOfType`, `prevSib` (previous sibling's tag), `id`, `classes`, `attrs`. Source: `AMP/packages/plugin-autocapture-browser/src/hierarchy.ts` (`getElementProperties`).
- Limits: hierarchy 1024 characters (`MAX_HIERARCHY_LENGTH`), attribute values 128, text 255. Source: `hierarchy.ts` line 48; `constants.ts`.
- Attributes are deny-listed: `id`, `class`, `style`, `value`, inline event handlers, React internals are dropped; on sensitive elements only `type` is kept; password/hidden inputs and SVG nodes get no attributes. Source: `hierarchy.ts` (`BLOCKED_ATTRIBUTES`, `SENSITIVE_ELEMENT_ATTRIBUTE_ALLOWLIST`).
- Default tracked elements: `a`, `button`, `input`, `select`, `textarea`, `label`, `video`, `audio`, `[contenteditable="true" i]`, `[data-amp-default-track]`, `.amp-default-track`. `div`, `span`, `h1`–`h6` are tracked only when the click changes the page. Attributes prefixed `data-amp-track-` are passed through. Source: `AMP/packages/analytics-core/src/types/element-interactions.ts` lines 14–36.
- **Text default: captured, pattern-masked.** `textContent` is captured; text resembling credit card numbers, SSNs or e-mail addresses is masked; `data-amp-mask` masks an element's text as `*****` recursively; `data-amp-mask-attributes` masks listed attributes but "You can't mask ID or Class attributes, because they matter for visual labeling". Source: https://amplitude.com/docs/data/autocapture . The code masks before truncating because "Truncating first can split an email, card, or SSN so the pattern no longer matches." Source: `constants.ts` (`SENSITIVE_MASK_LOOKAHEAD`).
- Frustration signals: rage click = 4 clicks in 1 s (50 px out-of-bounds threshold); dead click window 3 s; also error clicks and thrashed cursor. Source: `AMP/packages/analytics-core/src/types/frustration-interactions.ts` lines 164–184; `constants.ts`.
- Visual labeling: definitions apply to "historical click and form interaction data captured since your instrumentation went live"; "Amplitude uses AI to recommend precise CSS selectors"; a repaired definition is added "as an additional OR condition to your existing definition, keeping all historical data"; a Recency column shows when each labeled event last fired. Labeled events "don't impact event volume beyond Autocapture" and cannot be streamed to destinations. Requires `cross-origin-opener-policy` `unsafe-none` or unset. Source: https://amplitude.com/docs/data/visual-labeling
- Shadow DOM support exists behind a remote-config switch with a depth limit. Source: `AMP/packages/plugin-autocapture-browser/src/shadow-mode.ts`.
- Volume: Amplitude recommends "monitoring your event volume" and offers selector/page allowlists to cut it. Source: https://amplitude.com/docs/data/autocapture

## 4. Mixpanel

- 2016–2018 "Autotrack", withdrawn after the incident in section 9. Relaunched as Autocapture; events are `$mp_click`, `$mp_dead_click`, `$mp_input_change`, `$mp_rage_click`, `$mp_scroll`, `$mp_submit`, `$mp_page_leave` plus page views. Source: `MP/src/autocapture/index.js` lines 63–69.
- Defaults: click, dead click, input, rage click, scroll, submit on; page leave off; `capture_text_content: false`; scroll checkpoints 25/50/75/100 %. Source: `MP/src/autocapture/index.js` lines 39–57.
- **Text default: off.** "By default, Autocapture will not capture the text that your website or app displays". Source: https://docs.mixpanel.com/docs/tracking-methods/autocapture
- **Attributes are allow-listed**: only `aria-label`, `aria-labelledby`, `aria-describedby`, `href`, `name`, `role`, `title`, `type`, plus what the customer names in `capture_extra_attrs`. Source: `MP/src/autocapture/utils.js` (`TRACKED_ATTRS`).
- Payload: `$event_type`, `$host`, `$pathname`, `$elements` (list to `<body>`, each with `$tag_name`, `$id`, `$classes`, `$attr-<name>`, `$nth_child`, `$nth_of_type`), `$el_attr__href`, `$viewportHeight/Width`, `$pageHeight/Width`, `$target`, `$el_id`, `$el_tag_name`, `$el_classes`, click coordinates, and `$el_text` (≤255 chars) only when text capture is on. Source: `MP/src/autocapture/utils.js` lines 150–300, 312–332.
- Controls: `mp-no-track` (drop), `mp-sensitive` (never include, even as an ancestor), `mp-include`; `block_selectors`, `block_url_regexes`, `allow_selectors`, `block_attrs`, callbacks. Source: `utils.js` lines 26–28; `index.js` lines 19–37.
- Rage click: 4 clicks, 1 s, 30 px. Dead click: 500 ms. Source: `MP/src/autocapture/rageclick.js` lines 3–5; `deadclick.js` line 5.
- Mixpanel "does not recommend Autocapture for highly sensitive data such as Protected Health Information". Source: https://docs.mixpanel.com/docs/tracking-methods/autocapture
- Script: `mixpanel-2-latest.min.js` measured 128,642 bytes raw, 41,848 gzip on 2026-12-01.
- Retroactive definitions were not covered on the autocapture page.

## 5. FullStory and Contentsquare: how they describe elements

- FullStory identifies elements by CSS selector and lets users name a selector ("Named Elements"), which is retroactive with exceptions. It recommends attribute selectors such as `data-testid` or `aria-label` over generated class names, which "can change on every page load" in MUI or Ant Design. Source (snippets): https://help.fullstory.com/hc/en-us/articles/360063014873 ; https://help.fullstory.com/hc/en-us/articles/24732235019927
- FullStory's code-side anchor is `data-fs-element` (names the element) with `data-fs-properties-schema` (declares which attributes become properties). Source (snippet): https://developer.fullstory.com/browser/fullcapture/set-element-properties/
- FullStory privacy classes: `.fs-exclude` (events on the element are dropped), `.fs-mask` ("Interaction events targeting masked elements ... are captured" without text, so you search by selector instead of text), `.fs-unmask`. Passwords, `[autocomplete^=cc-]` and hidden inputs are excluded by default. Source: https://help.fullstory.com/hc/en-us/articles/360020623574-How-do-I-protect-my-users-privacy-in-Fullstory
- Contentsquare builds a "target" from the element's HTML path; "If your site's HTML code changes, an element(s)' HTML path and therefore target may be affected". The tag walks up to the first ancestor with an id and skips ids that look generated (four consecutive digits). The stable anchor is `data-cs-override-id` with a static value. Source (snippets): https://support.contentsquare.com/hc/en-us/articles/37271895474705 ; https://docs.contentsquare.com/en/web/events-handling/
- Contentsquare text: `data-cs-mask` removes an element's text and children; with Full or Partial masking the clicked element's text is not collected. Source: https://docs.contentsquare.com/en/web/personal-data-handling/

## 6. Plausible and Fathom: consent-free design

- Plausible counts a visitor with `hash(daily_salt + website_domain + ip_address + user_agent)`; "The salt is rotated and deleted every 24 hours"; "We do not use cookies, browser cache or local storage to identify visitors"; raw IP and User-Agent are not stored. It claims "you do not need cookie banners". Source: https://plausible.io/data-policy
- Plausible's script measured 2,841 bytes raw, 1,294 gzip (`plausible.io/js/script.js`, 2026-12-01).
- Fathom uses "request information, including IP address and user-agent, to generate site-specific signatures", rotated with a daily salt, and states the limit itself: "A GDPR lawful basis does not replace consent required under device-access rules." Source: https://usefathom.com/legal/compliance/gdpr-compliant-website-analytics . Script measured 6,981 bytes raw, 2,095 gzip.
- Both are page-view counters. Neither captures clicks on arbitrary elements, so their consent argument does not transfer to interaction capture (see section 10).

## 7. Snowplow and RudderStack: the explicit-tracking camp

- Snowplow has no single autocapture switch. "The main built-in events are page views and page pings"; other events come from plugins that are "imported, enabled, and configured individually". Source: https://docs.snowplow.io/docs/sources/trackers/web-trackers/tracking-events/
- Button click plugin: one typed event (`iglu:com.snowplowanalytics.snowplow/button_click/jsonschema/1-0-0`) with `label` (button text, or `data-sp-button-label`), `id`, `classes`, `name`. No ancestor chain. Source: https://docs.snowplow.io/docs/sources/trackers/web-trackers/tracking-events/button-click/
- Form plugin: `change_form`, `submit_form`, `focus_form` capture field **values**; "Events on password fields will not be tracked"; allowlist, denylist, filter and transform functions are the customer's job. Source: https://docs.snowplow.io/docs/sources/trackers/web-trackers/tracking-events/form-tracking/
- RudderStack deprecated interaction autotrack in its JavaScript SDK; the legacy docs warned the data "will be verbose". What remains under `autoTrack` is page lifecycle only (a `Page Unloaded` event with time on page), default `false`. Source: https://www.rudderstack.com/docs/sources/event-streams/sdks/rudderstack-javascript-sdk/autotrack-page-metrics/ ; deprecation note via search excerpt of https://github.com/rudderlabs/rudder-sdk-js/blob/main/README.md

## 8. Cross-vendor comparison

| | PostHog | Mixpanel | Amplitude | Heap |
|---|---|---|---|---|
| Element text by default | on, pattern-scrubbed | **off** | on, pattern-masked | **off** |
| Text length cap | 1024 (255 per text node) | 255 | 255 | not verified |
| Attributes | all except deny-list | **allow-list of 8** | all except deny-list | data attributes, toggle |
| Ancestor list | to `<body>`, no cap | to `<body>` | 1024-char cap | 1024-char cap |
| Sibling position | `nth_child`, `nth_of_type` | same | `index`, `indexOfType`, `prevSib` | not verified |
| Opt-out marker | `ph-no-capture` | `mp-no-track` | `data-amp-mask` (text) | `heap-ignore` |
| Rage click | 3 / 1 s / 30 px | 4 / 1 s / 30 px | 4 / 1 s | not verified |
| Dead click window | 2500 ms mutation | 500 ms | 3000 ms | not verified |
| Retroactive definitions | actions | not found | labeled events | virtual events |
| Stable anchor | any `data-*`; `data-attr` in examples | — | `data-amp-track-*` | not verified |

Sources: sections 1–4.

## 9. Incidents

- **Mixpanel, 2018.** On 2018-01-05 a customer reported that Autotrack was sending password values. Cause: a March 2017 React change "placed copies of the values of hidden and password fields into the input elements' attributes", which Autotrack collected; the same could happen with browser plugins such as 1Password. "Only about 4% of Mixpanel projects were impacted." Fixes: a server-side filter on 2018-01-09, deletion of received data by 2018-02-01, an SDK fix, Autotrack disabled by default for new projects and the product "put on hiatus". Source: https://mixpanel.com/blog/update-autotrack-data-collection/
  - What the relaunch changed, visible in today's code: an attribute allow-list and text off by default (section 4).
- **PostHog.** No public incident found. The closest evidence is the engineer-authored PR in 1.3 describing sensitive attributes still present in `$elements_chain`.
- **Heap, Amplitude.** No public autocapture leak found in this research. That is an absence of findings from a limited search, not evidence of absence.

## 10. Legal baseline in the EU

Not legal advice; this is what the texts say.

- **ePrivacy Directive, Article 5(3)** requires consent for storing information, or gaining access to information already stored, in the user's terminal equipment, unless strictly necessary for a service the user explicitly requested. Text: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02002L0058-20091219 (cited from the directive; not re-fetched in this research).
- **EDPB Guidelines 2/2023 on Technical Scope of Art. 5(3)**, Version 2.0, adopted 7 October 2024. Source: https://www.edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf
  - Para 33: "Additional examples would include JavaScript code, where the accessing entity instructs the browser of the user to send asynchronous requests with the targeted information. Such access clearly falls within the scope of Article 5(3) ePD".
  - Para 53: if locally processed information is "sent back over the network to a server, such an operation ... would constitute a 'gaining of access to information already stored'. The fact that this information is being produced locally does not preclude the application of Article 5(3) ePD."
  - Para 62: "the fact that information is being entered by the user would not preclude the application of Article 5(3) ePD".
  - Consequence: going cookieless does not take an autocapture script out of Article 5(3). What matters is that script reads state from the device and sends it.
- **Germany, § 25 TDDDG** (the renamed TTDSG). Abs. 1: storing or accessing information in the end user's terminal equipment is only allowed with consent given on clear and comprehensive information. Abs. 2 Nr. 2: no consent where it is "unbedingt erforderlich" for a digital service the user "ausdrücklich gewünscht" has. Source: https://www.gesetze-im-internet.de/ttdsg/__25.html
- **German DSK, "Orientierungshilfe für Anbieter:innen von digitalen Diensten", Version 1.2, November 2024.** Source: https://datenschutzkonferenz-online.de/media/oh/OH_Digitale_Dienste.pdf (it supersedes OH Telemedien 2021 v1.1, https://datenschutzkonferenz-online.de/media/oh/20221130_OH_Telemedien_2021_Version_1_1.pdf)
  - Rn. 21: web storage (local and session storage) counts as storage.
  - Rn. 24: actively reading device properties "mittels JavaScript-Code" and sending them to a server is access.
  - Rn. 26: § 25 applies "unabhängig von einem Personenbezug".
  - Rn. 87–90: the DSK declines to say that "Reichweitenmessung" is consent-free. What needs no consent is at most a plain page-impression count; third-party analytics that record device data, user IDs, entry and exit pages, internal searches, downloads and "Eingaben" are a "Reichweitenanalyse mit nicht fest definiertem Umfang". A decision "kann allenfalls für eine genau definierte Konfiguration und Zweckbestimmung getroffen werden", and "Selbst die einfache Messung von Besucherzahlen ist daher nicht per se als Bestandteil des Basisdienstes einzustufen".
- **France, CNIL audience-measurement exemption.** Trackers are exempt only if "utilisés pour une finalité strictement limitée à la seule mesure de l'audience du site ou de l'application", "pour le compte exclusif de l'éditeur", and serve "à produire des données statistiques anonymes uniquement"; they must not "conduire à un recoupement des données avec d'autres traitements" nor "permettre le suivi global de la navigation de la personne". Recommended: tracker lifetime of e.g. thirteen months, data retention at most twenty-five months. Source: https://www.cnil.fr/fr/cookies-et-autres-traceurs/regles/cookies-solutions-pour-les-outils-de-mesure-daudience . The guidelines and recommendation were adopted on 17 September 2020. Source: https://www.cnil.fr/fr/cookies-et-autres-traceurs/regles/cookies/lignes-directrices-modificatives-et-recommandation
- **GDPR.** Consent under § 25 / Article 5(3) is about device access; the processing of any personal data that follows needs its own basis under Article 6 GDPR. The DSK says so at Rn. 25 of the same document; Fathom's compliance page says the same ("A GDPR lawful basis does not replace consent required under device-access rules").

Reading for Signals (inference): per-user interaction streams used to analyse individual customer experience are not "anonymous statistics for the publisher only" (CNIL) and are well past a page-impression count (DSK). Design for consent-first in the EU; do not market a consent-free mode for interaction capture. A consent-free tier, if wanted, would have to be aggregate counts with no per-visitor stream, and even that the DSK does not pre-approve.

## 11. Licences

| Project | Licence | Evidence |
|---|---|---|
| posthog-js (repo root) | Apache-2.0, with "Copyright 2020 Posthog / Hiberly, Inc." and "Copyright 2015 Mixpanel, Inc." | `PH/LICENSE` |
| `posthog-js` npm package | `(Apache-2.0 AND MIT)` | `PH/packages/browser/package.json` line 10 |
| `@posthog/browser-common` (where the autocapture module now lives) | MIT | `PH/packages/browser-common/package.json` |
| `@posthog/core` | MIT | `PH/packages/core/package.json` |
| mixpanel-js | Apache-2.0 | `MP/package.json` line 53; `MP/LICENSE` |
| Amplitude-TypeScript | MIT | `AMP/LICENSE` |
| Snowplow JavaScript tracker | BSD-3-Clause | https://github.com/snowplow/snowplow-javascript-tracker/blob/master/LICENSE |
| RudderStack JS SDK | MIT | https://github.com/rudderlabs/rudder-sdk-js/blob/main/LICENSE.md |
| Google `web-vitals` | Apache-2.0 (file fetched; see repo) | https://github.com/GoogleChrome/web-vitals/blob/main/LICENSE |
| Plausible (server and tracker) | AGPL-3.0 | https://github.com/plausible/analytics/blob/master/LICENSE.md |
| Heap, FullStory, Contentsquare scripts | proprietary | no licence published |
| Signals | Apache-2.0 | `/home/user/signals/LICENSE` |
| Formbricks `packages/js-core` | **ambiguous**: `package.json` says MIT; the root `LICENSE` lists the MIT directories (`packages/js/`, `android/`, `ios/`, `api/`, `surveys/`, `survey-ui/`) and does not list `js-core`, which leaves it under AGPLv3 by that file | `/home/user/formbricks/packages/js-core/package.json`; `/home/user/formbricks/LICENSE` |

Is forking or depending realistic for an Apache-2.0 project?

- Licence-wise yes for PostHog, Mixpanel, Amplitude, Snowplow and RudderStack: Apache-2.0, MIT and BSD-3 code may be included in an Apache-2.0 work if the copyright and licence notices are kept (for PostHog that includes the Mixpanel notice). Plausible's AGPL tracker may not.
- Practically, a PostHog fork is a large strip job (inference from the tree at the pinned commit). The autocapture module imports `@posthog/core`, `@posthog/types` and a dozen shared utils, and reads config, remote config and persistence from the client object. To get only capture you would remove: session replay (`rrweb*` packages), surveys, feature flags, product tours, conversations, toolbar, web experiments, site apps, the Sentry/Segment/Intercom/Crisp integrations, persistence and identity, and the remote-config loader. `packages/browser/src` alone has about 40 top-level modules. What is worth keeping is roughly 1,500 lines: `autocapture.ts` (838), `autocapture-utils.ts`, `rageclick.ts` (97), the dead-click entrypoint, and the unload/beacon logic in `request.ts`.
- Mixpanel's `src/autocapture/` is the smallest self-contained reference (five files) and already has the privacy posture Signals wants (attribute allow-list, text off).
- Blocker for reuse inside the company: `js-core`'s licence must be settled before its code is copied into an Apache-2.0 repo. Formbricks GmbH owns it and can relicense; someone has to decide.

## 12. Mobile: what "autocapture" means there

- **PostHog.** iOS: application lifecycle (`Application Installed/Updated/Opened/Backgrounded`) and `$screen` on by default; UIKit interaction events only "when `captureElementInteractions` is enabled"; touch events carry `description`, `text`, `screen_name`, `elements_chain`; "Password fields automatically excluded"; text limited to 255 characters. Android: "navigation, lifecycle, and deep-link autocapture enabled by default; interaction autocapture is not supported." React Native: autocapture "disabled by default"; `elements_chain` is the "Component hierarchy from target to root"; a `ph-no-capture` prop anywhere in the hierarchy drops the touch. Flutter: lifecycle only; interaction autocapture "is not supported on iOS or Android". Source: https://posthog.com/docs/product-analytics/autocapture ; https://posthog.com/docs/privacy/data-collection
- **Amplitude.** Default is sessions only on both platforms. iOS `Element Interacted` fires on "UIControl / gesture interaction" with Action, Target View Class, Target Text, Target Accessibility Label, Target Accessibility Identifier, Action Method, Gesture Recognizer, Hierarchy, Screen Name. Android fires on a "Clickable view or Compose" with Action, Target Class, Target Resource, Target Tag, Target Text, Target Source, Hierarchy, Screen Name. iOS screen views cover UIKit view controllers; the SDK "skips SwiftUI views". Source: https://amplitude.com/docs/data/mobile-autocapture-schema ; https://amplitude.com/docs/sdks/analytics/ios/ios-swift-sdk ; https://amplitude.com/docs/sdks/analytics/android/android-kotlin-sdk
- **Heap.** iOS tracks "a wide range of user interactions, view controller changes, and app version changes"; SwiftUI autocapture arrived in SDK 0.9.0. React Native apps capture only the React Native layer by default; capturing native events too has "known performance issues"; Android Fragment transitions are not captured. Core mobile SDKs "do not support visual labeling". WebView capture is not supported through React Native or Flutter bridges. Source (snippets): https://developers.heap.io/docs/ios ; https://developers.heap.io/docs/react-legacy ; https://help.heap.io/hc/en-us/articles/37271913775377-Do-Heap-s-mobile-SDKs-support-visual-labeling ; https://help.heap.io/hc/en-us/articles/37271976666001-How-does-Heap-work-with-WebViews
- Common limits (inference from the above): there is no DOM, so the "element" is a view class plus accessibility identifier or test tag; declarative UI (SwiftUI, Compose, Flutter) is covered late, partly or not at all; retroactive definition and visual labelling mostly do not exist on mobile. The mobile equivalent of `data-signal` is the accessibility identifier (iOS) or tag (Android/Compose).

## 13. What `packages/js-core` already does

All paths under `/home/user/formbricks/` at commit `483d83a`.

- **Purpose today.** The SDK tracks in order to trigger surveys and creatives. It does not send an interaction stream to the server: the API client has two endpoints, `/api/v2/client/{workspaceId}/user` and `/api/v1/client/{workspaceId}/environment` (`packages/js-core/src/lib/common/api.ts` lines 78, 91). A matched action is handled in the browser by `trackAction` (`packages/js-core/src/lib/survey/action.ts`).
- **Action classes.** Two types. *Code* actions are fired by `formbricks.track(code)` and looked up by `key` (`action.ts`, `trackCodeAction`). *No-code* actions are matched in the browser. Schema: `packages/types/action-classes.ts`; table `ActionClass` with a `noCodeConfig` JSON column (`packages/database/schema/main.prisma` line 688).
- **No-code types**: `click`, `pageView`, `exitIntent`, `fiftyPercentScroll`, `pageDwell` (`packages/types/action-classes.ts` lines 76–121).
- **Element matching** (`packages/js-core/src/lib/common/utils.ts`, `evaluateNoCodeConfigClick`):
  - `cssSelector`: `target.matches(selector)`, else `target.closest(selector)`, so a click on an icon inside a button resolves to the button.
  - `innerHtml`: **exact string equality with the matched element's `innerHTML`**. Any markup change inside the element, a translated label or an added icon breaks it.
  - URL filters: `exactMatch`, `contains`, `startsWith`, `endsWith`, `notMatch`, `notContains`, `matchesRegex`, joined by `or`/`and`, tested against `window.location.href` (`checkUrlMatch`, `handleUrlFilters`; an invalid regex fails closed).
- **Listeners** (`packages/js-core/src/lib/survey/no-code-action.ts`, wired in `packages/js-core/src/lib/common/event-listeners.ts`): one `click` listener on `document`; `mouseleave` on `body` for exit intent; `scroll` for 50 % depth; a per-action timer for dwell.
- **SPA routes.** `history.pushState` and `replaceState` are monkey-patched to dispatch `pushstate` / `replacestate` window events; `hashchange`, `popstate` and `load` are also listened to (`no-code-action.ts`, `addPageUrlEventListeners`).
- **Page views and visit.** `packages/js-core/src/lib/visit/visit-tracking.ts` and `visit-store.ts` keep, in `sessionStorage` under `formbricks-visit`: start time, entry referrer, page-view count, the path journey (≤50), unique paths, time on site banked on `pagehide`, and the latest UTM set. bfcache restores are counted via `pageshow`. `replaceState` corrects the path without counting a page. If storage is blocked there is no visit.
- **Device.** Device type, browser and screen width (`packages/js-core/src/lib/visit/device.ts`).
- **User identification.** `setUserId`, `setEmail`, `setAttributes`, `setLanguage`, `logout` (`packages/js-core/src/index.ts`; `packages/js-core/src/lib/user/user.ts`, `attribute.ts`, `update-queue.ts`). Config and user state persist in `localStorage` under `formbricks-js` (`packages/js-core/src/lib/common/config.ts`, `constants.ts`).
- **Batched send on unload already exists** for creatives: one request per page view, `text/plain` to stay CORS-simple, `keepalive: true`, flushed on `pagehide` and `visibilitychange` (`packages/js-core/src/lib/creatives/events.ts` lines 38–57).
- **Admin UI for matching**: `apps/web/modules/ui/components/no-code-action-form/components/css-selector.tsx`, `inner-html-selector.tsx`, `page-url-selector.tsx`.
- **Relevant decision on volume**: ADR 0007 chose counters over event rows for creative impressions and clicks because "A row per event would be about 1 B rows a year", with the stated cost that "A breakdown added later can't be backfilled" (`docs/adr/0007-counters-not-event-rows.md`). Raw interaction storage for Signals is the opposite trade and should be argued against this ADR.
- **Not present**: element description (no ancestor list, no text extraction), form change/submit capture, rage or dead click detection, error or failed-request capture, web vitals, consent API, sampling, shadow-DOM-aware targeting (`event.target` is used, not `composedPath()`), an opt-out attribute.

## Not verified

- Typical bytes per interaction event and events per session: no vendor publishes either. The only volume ratio found is PostHog's "about 30% of `$pageview` volume" for web vitals.
- PostHog pricing tiers: the pricing page did not render.
- PostHog's cookieless hash formula and the "best effort" sentence: search excerpts only.
- Heap help-centre pages (autocaptured property list, capture controls, minified DOM): HTTP 403; search excerpts only. Heap's text cap, sibling position fields and rage/dead thresholds were not found.
- PostHog blog "Is autocapture still bad?": the URL returned 404 / redirected to the docs page.
- CNIL deliberation numbers (2020-091, 2020-092) were not confirmed on the page read; only the adoption date was.
- ePrivacy Article 5(3) wording is cited from the directive, not re-fetched.
- Iframe behaviour: no vendor statement found; the claim rests on how DOM events work.
- Whether PR #2888's fixes landed through other commits.

## Recommendations (inference)

**1. Element text: default off, with an explicit "buttons and links only, masked" mode as the first step up.**
The two vendors that default to text-on (PostHog, Amplitude) rely on regexes for card numbers, SSNs and e-mails; those catch formats, not names, balances, diagnoses or message previews rendered inside a link or button. The two that default off (Mixpanel after its incident, Heap) accept the cost Heap names: definitions are harder to write without text. Signals has a way around that cost that they lacked: `data-signal` anchors written by agents, plus `aria-label`/`role`/`href`. So:
- `off` (default): no text. Send a text length and a salted hash of the normalised text, so mappings can still say "same label as before" and detect label changes without storing the label.
- `interactive` (opt-in per tenant): text of `button`, `a`, `[role=button|link|tab|menuitem]`, own text nodes plus nested `span` only, 255 chars, pattern-masked before truncation (Amplitude's ordering), never from inside `[data-signal-mask]`.
- No third mode that captures arbitrary element text.

**2. Payload fields worth keeping.**
- Event: `type` (click, change, submit, rage_click, dead_click, error, request_failed, page_view, page_leave, web_vital), timestamp, page-view id, session id, URL split into host / path / query-key names (no query values by default), page title only on opt-in, viewport size, click x/y relative to the element.
- Target: `tag`, `id`, `classes`, `role`, `type` (inputs), `name`, `href` (path only by default), `aria-label`, `data-signal`, `data-testid`, text per the mode above, `nth_child`, `nth_of_type`.
- Ancestors: same fields without text, **capped** (suggest 8 levels or 1 KB, whichever first) and always including the nearest ancestor that has `data-signal` or an `id`, even beyond the cap.
- Attributes by **allow-list** (Mixpanel's eight plus `data-signal*`, `data-testid`), extended per tenant. Never `value`, `style`, inline handlers.
- For `change`: the fact, the field's type and name. Never the value.
- Drop: PostHog's capture-all attributes, uncapped ancestor chains, clipboard text, cursor-pointer heuristics as the only capture gate.

**3. Top five failure modes to design against.**
1. **Sensitive data in attributes and text.** The one real incident came from a framework writing values into attributes. Allow-list attributes; treat the server as a second filter that can drop a field for all tenants within hours (Mixpanel's first fix was server-side).
2. **Mappings that silently stop matching.** Every vendor reports this. Store when each mapping last matched and alert on a drop to zero (Heap, Amplitude's Recency column); let a mapping hold several alternative matchers ORed together (Heap Combo Events, Amplitude repair); rank matchers `data-signal` > `id`/`data-testid` > role + label hash > href > class > position, and warn when a mapping depends only on the last two.
3. **Running before consent.** Under the EDPB reading the script itself needs consent in the EU. Ship opted-out by default for EU tenants, queue nothing before the decision, and make opt-out discard the unsent queue (PostHog admits queued events can still be sent after opt-out).
4. **Data lost at the edges.** 64 KiB shared `keepalive`/beacon quota at unload, CORS preflight impossible during unload, 1 MB default body limits in nginx-style proxies, ad blockers on vendor domains. Keep batches small (well under 64 KiB compressed), flush on `visibilitychange`/`pagehide`, use a CORS-simple content type, document a first-party path and its body limit, and have the server report what it dropped.
5. **Volume and noise.** Uncapped chains times every click, rage-click false positives on steppers, pagers and text selection (PostHog had to add ignore lists in 2025–2026), dead clicks on links. Sample per tenant at the session level so sessions stay whole, cap events per page view, and ship the false-positive filters from day one.

**4. Build, fork or extend: build the capture module new, inside the existing Formbricks SDK, using Mixpanel's and PostHog's source as references.**
- Do not fork posthog-js: licence is fine, but the useful part is about 1,500 lines out of a product-suite SDK whose main bundle is 129 KB gzipped, and its defaults (text on, attributes deny-listed, uncapped chain) are the opposite of the planned ones.
- Do not take a runtime dependency on any vendor SDK: each sends to its own backend in its own format.
- Extend `js-core` rather than ship a second script: it already has the document listener, history patch, visit store, identification, command queue and a `keepalive` batch sender. Customers who have Formbricks installed get Signals without a new tag. Add a separate lazy-loaded chunk so survey-only customers do not pay for it.
- Two things to settle first: the `js-core` licence (MIT in `package.json`, AGPL by the root `LICENSE`) if any of it is to live in the Apache-2.0 Signals repo; and replacing exact-`innerHTML` matching with the matcher ranking above, so no-code actions and Signals mappings share one element model.
- Borrow, with attribution: Mixpanel's attribute allow-list and class markers (Apache-2.0), PostHog's shadow-DOM ancestor walk, SVG-to-control re-attribution, beacon splitting and dead-click liveness rules (Apache-2.0/MIT), Amplitude's mask-then-truncate ordering (MIT), Google's `web-vitals` for load performance.
