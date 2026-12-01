# What a sports-event operator's systems emit

Research date: 2026-12-01. Ticket: ENG-7631. Status: findings for planning, not a decision.
Fixtures: `fixtures/sports-events/` (see its `README.md`).

## Question

Which systems does an operator of sports events at several stadiums typically run, how does each expose
its data (webhook, REST list, export file, warehouse table, stream), and what do the payloads look like?

## Short answer

- **Ticketing is the only system that knows the buyer, and it mostly knows only the buyer.** A group order
  names one contact for all its tickets (SECUTIX, Eventbrite, Tradable Bits import format). The people who
  use tickets 2 to N appear only if the ticket is transferred or personalised.
- **The gate scan knows the barcode, not the person.** In the one access-control interface that is publicly
  documented end to end (SECUTIX), the scanner reports `barcode`, time, result, gate and sector, nothing
  else. The person is reached by joining barcode → ticket → order → contact inside ticketing.
- **Delivery is batch more often than push.** Documented cadences: SECUTIX webhooks drain a queue every
  1 to 1440 minutes (default 15); its gate interface is polled "up to once per minute" on event day;
  Tickets.com offers a replicated database "every few minutes"; Archtics is polled; GA4 and FCM land in
  BigQuery daily; Braze writes files every 5 minutes; sports CDPs take ticketing as a daily batch. True
  per-event push exists at Square, vivenu, Eventbrite, pretix, SendGrid, OneSignal and the Wi-Fi platforms.
- **Most of the large sports vendors publish nothing.** AXS, SeatGeek's enterprise side, Eventim, SKIDATA,
  Axess, Fortress, Tickets.com (API), YinzCam, WaitTime and the cashless wristband vendors are "not public"
  below. For the market leader, Ticketmaster, the request shapes of the Archtics API are public but the
  responses are not.
- **Everything around the ticket is anonymous by default**: card payments at kiosks, Wi-Fi presence,
  camera counts, smiley terminals and iPad intercept surveys carry no person. They join on place and time
  (venue, stand, gate, kiosk, minute), not on identity.

## How to read this document

- "Fact" is the default: the cited page says it. "Inference" is marked and is mine.
- "Not public" means I found no openly readable documentation; it does not mean no interface exists.
- "Search snippet" means the claim comes from a search-result summary of the cited page and I did not open
  the page itself. Re-check before relying on it.
- Most pages were read through a fetch tool that summarises; the SECUTIX legacy portal, vivenu, pretix,
  Eventbrite's API blueprint and the Archtics page were read as raw text. Field names from summarised pages
  should be re-checked against the page before a mapping is built on them.
- No vendor account was used. Nothing here was tested against a live system.

---

## 1. Primary ticketing and resale

### 1.1 Ticketmaster (Discovery, Partner, Archtics)

- **APIs offered.** Discovery and Commerce are open; Partner, Publish and International Discovery are
  partner-only. Default quota is 5000 calls per day and 5 requests per second.
  ([Getting started](https://developer.ticketmaster.com/products-and-docs/apis/getting-started/))
- **Event catalogue (REST list).** The Discovery API returns events with `id`, `name`, `dates.start.*`,
  `dates.timezone`, `dates.status.code` and embedded venues. Status codes are `onsale`, `offsale`,
  `canceled` (one "l"), `postponed`, `rescheduled`. Start times can be unknown: `dateTBD`, `dateTBA`,
  `timeTBA`, `noSpecificTime`. Paging stops at the 1000th item.
  ([Discovery API v2](https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/))
- **Event catalogue (export file).** The Discovery Feed is a gzip file per country in JSON or CSV (XML is
  deprecated), with a metadata file giving checksum, size, `last_updated` and event count. It carries both
  `eventId` and `legacyEventId`, and `venueId` and `legacyVenueId`. The refresh schedule is not stated.
  ([Discovery Feed](https://developer.ticketmaster.com/products-and-docs/apis/discovery-feed/))
- **Orders for distribution partners (REST, polling).** The Partner API returns `order_token`,
  `order_number` and per-ticket `section`, `row`, `seat_name`, `voided`, `ticket_transfer_status`,
  `barcode_id`. Slow calls return HTTP 202 with a `polling_url` and a 4-second wait. No webhooks are
  documented. ([Partner API](https://developer.ticketmaster.com/products-and-docs/apis/partner/))
- **Rotating barcodes.** For SafeTix events the order carries a `secure_entry_data.token` to be rendered by
  an SDK; "The numerical value of the barcode does not change, the tokens changes." The partner supplies a
  `third_party_account_id` per fan and a `deviceId` per app install.
  ([Partner API: SafeTix](https://developer.ticketmaster.com/products-and-docs/apis/partner/safetix/))
  Ticketmaster markets this as "every ticket tied to a verified fan account" with a barcode "that refreshes
  every few minutes". ([SafeTix](https://business.ticketmaster.com/safetix/))
- **Team/venue data: Archtics Transaction Services.** This is the interface a club's own systems use. Every
  call is an HTTPS POST of a JSON command to one URL; the customer key is `acct_id`. Documented commands
  include `customer_query`, `get_accounts_with_updates`, `get_accounts_with_sales`, `seats_sold`,
  `get_sth_status` (is this account a season ticket holder), `get_attendance` ("attendance data for an
  account, an event, or a combination"), `get_attendance_incremental` ("all entry scans since a specified
  date/time") and `verify_barcode` ("the account, seat location and pricing details associated with a
  specified barcode"). Access to a client database is governed by the business relationship and the "Nexus"
  partner program. Calls are asynchronous: a 202 with cookies, then polling for up to 2 to 3 minutes.
  ([Archtics Season Ticketing API](https://developer.ticketmaster.com/products-and-docs/apis/season-ticketing/))
- **Response payloads: not public.** The page shows request bodies only. The fixture
  `ticketmaster/archtics-get_attendance.response.INFERRED.json` is a guess and is labelled as one.
- **Does the scan know the person?** Inference from the command list: Archtics attendance is addressed by
  account and seat, and `verify_barcode` resolves a barcode to an account. So the scan knows the *account
  that holds the seat*, which after a transfer is the recipient's account, and for a group purchase is one
  account for all seats. Whether transfers appear as separate records is not documented publicly.
- Reporting UI (TM1), warehouse shares or scheduled exports for clients: not public.

### 1.2 SECUTIX (S-360)

The best-documented enterprise sports ticketing system. Two portals exist: a new one whose detailed
reference is gated to "SECUTIX customers with an active contract", partners and integrators
([new portal intro](https://platform.secutix.com/docs/intro)), and the legacy one, which is openly
readable and is the source for payloads below.

- **Webhooks, five kinds:** contact (created/updated), order (closed), data export (each row produced by a
  custom query), access control (tickets produced or invalidated), inventory (catalogue change). "URLs are
  accessed directly, with no authentication mechanism provided" in general; individual webhooks support
  none, basic auth or an API key header. ([Webhooks](https://platform-legacy.secutix.com/webhook))
- **Order webhook.** Fires when an order is "finalized (closed or abandonned)". It is not immediate: order
  ids go into a queue "processed every M minutes, with M between 1 and 1440", default 15, in batches of 100.
  On error "the same order will be sent every M minute, 12 times", then dropped and logged. With a bucket
  size above one the body is always a JSON list. The payload nests `orderDetailsData` → `operationDatas`
  (product, tariff, quantity) → `movementDatas` (one per seat/ticket) → `movementTicketDatas`. The buyer is
  `contactReference`, on the order and repeated on each movement. Amounts are integers (`14000`,
  `fractionDigit: 2`). Timestamps carry an offset (`2024-05-27T10:45:49.201+02:00`).
  ([Order webhook](https://platform-legacy.secutix.com/webhook/order))
- **Contact webhook.** Same queue mechanics and defaults; payload is the contact record (individual or
  structure) with selectable sections. ([Contact webhook](https://platform-legacy.secutix.com/webhook/contact))
- **Access control webhook (ticket list out).** S-360 POSTs "all the tickets of the Visit
  Pass/Performance/Event" as a JSON array, manually or every M minutes. Fields per ticket: `barcode`,
  `ticketId`, `ticketState`, `cancellationCause`, `tariffCode`, `productId`, `productCode`,
  `validityStartTime`, `validityEndTime`, `culturalContactNumber` (absent on some rows), `holderInfo`
  (`{}` in every documented row), `salesChannelCodeMapping`, `orderId`, `creationDate`, `groupSize`,
  `price`. The page says it is "not designed to be used as a generic 'ticket' webhook".
  ([Access Control Webhook](https://platform-legacy.secutix.com/webhook/access))
- **Access control service (scans back in).** The gate vendor builds a two-way interface: `exportList`
  pulls the "GREY list of valid and invalid barcodes", `importControlledTicket` reports scans. A reported
  scan has exactly `acIdentifier`, `barcode`, `controlDate`, `controlResult`, `failureReason`, `gateCode`,
  `sectorCode`. `controlDate` in the example has no time zone (`2019-04-03T09:22:15`). SOAP and REST
  variants exist.
  ([Know How](https://platform-legacy.secutix.com/backend/accesscontrol/know_how_integrate))
- **Cadence and its consequences.** "a few times a day (with a maximum of one call per hour) in the lead-up
  to the event"; on event day "up to once per minute", sending only new scans. Because it is "not running
  in near real-time", a ticket can be whitelisted at the gate and invalidated in ticketing meanwhile; the
  import then fails and "there is no point in trying again". Barcodes not issued by S-360 "will be ignored".
  Holder name, ID number and birth date reach the gate system only if the institution decides to send them.
  `taxNumber` is a second, human-readable ticket identifier printed on tickets. Production access needs a
  VPN or a firewall opening.
  ([Q&A](https://platform-legacy.secutix.com/backend/accesscontrol/qa_integrate_access_api))
- **New-generation feeds.** The current portal describes four push feeds for a warehouse (contacts,
  finalized orders, tickets, products) "in near real-time". The ticket feed "carries its access control
  checks (time, result, sector, gate, device) and its resale offers, and is sent again after each scan".
  "an order names its purchaser by contact number, a ticket names its holder the same way". It also advises
  to "schedule a periodic reconciliation to detect and backfill any gaps". Schemas are behind registration.
  ([Data Analytics use case](https://platform.secutix.com/home/usecases/data%20analytics))
- **Warehouse and files.** A Datamart (Oracle SQL on OCI, over VPN, paid add-on, "refreshed on a schedule")
  ([same page](https://platform.secutix.com/home/usecases/data%20analytics)); and scheduled flat files
  from custom queries, usually as deltas, sent by SFTP, S3, HTTP POST or email, "Neither FTP nor FTPS"
  ([Flat file exports](https://platform-legacy.secutix.com/data/flatfile)).
- **Does the scan know the person?** No. It knows the barcode. The ticket knows a contact number, which is
  the purchaser unless the ticket is nominative or was reassigned.

### 1.3 Eventbrite

- **Webhooks.** Actions: `attendee.checked_in` ("Triggered when an attendee's barcode is scanned in"),
  `attendee.checked_out`, `attendee.updated`, `order.placed`, `order.refunded`, `order.updated`,
  `event.created/published/updated/unpublished`, `ticket_class.*`, `venue.updated`, `organizer.updated`.
  ([API blueprint](https://www.eventbrite.com/platform/new/docs/eventbrite-api-v3-public.apib))
- **Payload is a pointer, not data.** The official page documents `api_url` (the changed object) and
  `config.endpoint_url` (search snippet of
  [Using Webhooks](https://www.eventbrite.com/platform/docs/webhooks); the page is rendered by script and
  I could not read it directly). `config.action`, `config.user_id` and `config.webhook_id` appear in
  developer-forum examples, not the official page
  ([forum thread](https://groups.google.com/g/eventbrite-api/c/uZH3MbHuvIk), search snippet). The receiver
  must call the API to learn what happened.
- **Attendee object.** One attendee per sold ticket, with `id`, `order_id`, `event_id`, `ticket_class_id`,
  `profile`, `checked_in`, `cancelled`, `refunded`, `changed`, and `barcodes[]` each with `barcode`,
  `status` (`unused`, `used`, `refunded`), `changed`, and `checkin_type` (0 not validated, 1 "validated via
  scanner", 2 "validated via looking up a name"). List endpoints accept `changed_since`.
  ([API reference](https://www.eventbrite.com/platform/api),
  [API blueprint](https://www.eventbrite.com/platform/new/docs/eventbrite-api-v3-public.apib))
- **Does the scan know the person?** It knows the attendee record, whose profile is whatever was typed at
  checkout. Inference: in a group order all attendees usually carry the buyer's name and email unless the
  organiser collects details per ticket. No scan timestamp field exists apart from the barcode's `changed`.

### 1.4 vivenu

Used here as the openly documented modern platform; it also integrates with Axess and Fortress gates.

- **Webhooks.** Envelope `{id, type, mode, data}`; `id` is "The unique ID of the HTTP transmission". Types
  include `transaction.complete`, `transaction.canceled`, `transaction.partiallyCanceled`, `ticket.created`,
  `ticket.updated`, `ticketTransfer.created/rejected/transferred/expired`, `scan.created`,
  `customer.created/updated`, `event.created/updated/deleted`, `subscription.*`. Signed with HMAC-SHA256 in
  `x-vivenu-signature`. ([Webhooks](https://docs.vivenu.dev/webhooks))
- **Scan object.** `ticketId`, `eventId`, `barcode`, `ticketTypeId`, `type` (`checkin` | `checkout`),
  `scanResult` (`approved` | `declined`), optional `time`, `name`, `deviceId`, `scanZoneId`,
  `parentEventId`. Scans are created by the vivenu app "or by third party systems". A declined scan has no
  reason field. ([Scans](https://docs.vivenu.dev/scans))
- **Ticket object.** Carries buyer fields (`email`, `name`, address), `transactionId`, `customerId`,
  `barcode`, `secret`, `status`, `seatingInfo` (section, row, seat, `gate`), `personalized`, and
  `originTicketId`. ([Tickets](https://docs.vivenu.dev/tickets))
- **Transfer.** A transfer has sender and recipient (email, `customerId`), status `CREATED`, `REJECTED`,
  `TRANSFERRED` or `EXPIRED`, and an `outcome.tickets[]` of `{ticketId, originTicketId}`: the recipient
  gets a *new* ticket id. ([Ticket Transfers](https://docs.vivenu.dev/ticket-transfers))
- Retry policy for webhooks: not found on the page.

### 1.5 pretix (open source, used as the reference for offline scanning)

- **Check-in record.** `id`, `successful`, `error_reason` (`already_redeemed`, `invalid`, `revoked`,
  `canceled`, `unpaid`, `invalid_time`, ...), `position` ("null for unknown scans"), `datetime` ("Logical
  time when the check-in happened"), `created` ("Time when the check-in appeared on the server"), `list`,
  `gate`, `device`, `type` (`entry` | `exit`).
  ([Check-in API](https://docs.pretix.eu/dev/api/resources/checkin.html))
- **Offline upload is a first-class case.** `force` "is usually used to upload offline scans that already
  happened"; `nonce` lets a device retry and "always create only one check-in object". `datetime` is
  client-supplied. ([same page](https://docs.pretix.eu/dev/api/resources/checkin.html))
- **Webhooks** are thin (`notification_id`, `organizer`, `event`, `code`, `action`): "only use it as a
  trigger to fetch updated data". "In very rare cases, you could receive the same webhook notification
  twice." Failed deliveries are retried "for up to three days".
  ([Webhooks](https://docs.pretix.eu/dev/api/webhooks.html))

### 1.6 Tickets.com (ProVenue)

- **Warehouse table.** "Replicated Data" is a "carbon copy of your actual database tables" in BigQuery,
  "including additions, edits, and deletions", refreshed "every few minutes".
  ([Replicated Data](https://provenue.tickets.com/services/replicated-data)) A search snippet of the same
  page said "every 15 minutes"; the two do not agree.
- API: through a Registered Developer Program
  ([program page](https://provenue.tickets.com/services/registered-developer-program), search snippet).
  Table schemas and API reference: not public.

### 1.7 AXS, SeatGeek, Eventim

- **AXS: not public.** No developer portal found. AXS's FAQ describes a barcode that changes every few
  seconds, tied to the fan's identity ([AXS FAQ](https://www.axs.com/faq), search snippet). A sports CRM
  vendor's help centre says it reads AXS data from replicated Amazon Redshift databases
  ([KORE help](https://help.koresoftware.com/hc/en-us/articles/360044536373-AXS-and-Flash-Seats-overview),
  search snippet; the page returned HTTP 403 to me).
- **SeatGeek: not public for clients.** The developer portal
  ([developer.seatgeek.com](https://developer.seatgeek.com/)) is rendered by script and I could not read it;
  I found nothing on order, attendee or scan data for enterprise clients.
- **Eventim: not public.** Marketing copy for its B2B platform mentions a standard API and two-way exchange
  of access data ([eventimtixx](https://www.eventimb2b.nl/en/our-ticketing-technology/eventimtixx), search
  snippet). No reference found.

---

## 2. Access control and gate scanning

| Vendor | Public interface docs | What is known |
|---|---|---|
| SKIDATA | Not public | Marketing describes the ticketing system requesting an NFC token from a SKIDATA e-ticketing service ([SKIDATA e-ticket](https://www.skidata.com/solutions/stadia-attractions/e-ticket), search snippet). The "Handshake" interface spec was not found. |
| Axess | Not public | Integrates with third-party ticketing through partner interfaces, for example vivenu ([vivenu blog](https://vivenu.com/blog/axess-integration), search snippet). |
| Fortress GB | Not public | A ticketing vendor's integration notes say its Fortress plugin cannot retrieve controlled-ticket status back from Fortress ([SECUTIX Confluence](https://it.go.confluence.secutix.com/wiki/x/jix7Ag), search snippet). |

What can be said from the ticketing side of these interfaces (sections 1.2, 1.4, 1.5):

- **Pattern (fact, SECUTIX).** Ticketing sends a list of valid and invalid barcodes; the gate system
  validates locally and sends scans back in batches. The scan record is barcode, time, result, reason,
  gate, sector.
- **Identifiers.** Barcode only. No person, no order, no seat in the scan record.
- **Latency.** Minutes at best, by design; hours if a handheld was offline (pretix models this with
  separate `datetime` and `created`).
- **Loss.** Inference from the Fortress note above: some gate integrations are one-way, so the ticketing
  system never learns who entered and the gate vendor's own export is the only source of scans.
- **Inference.** With rotating barcodes (Ticketmaster, AXS) the scanned value changes over time, so the
  stable key is the ticket or barcode *number* behind the token, not what the scanner optically read.

---

## 3. Fan apps and their analytics

- **App vendors (YinzCam and similar): not public.** No data export or API documentation found.
- **Inference:** fan apps are instrumented with a general analytics SDK. Two documented shapes:
- **GA4 / Firebase → BigQuery (warehouse table).** One row per event: `event_date`, `event_timestamp`
  (microseconds), `event_name`, `event_params[]` (key plus typed value), `user_id` (set by the app, often
  null), `user_pseudo_id` (app-instance id), `device.*`, `app_info.*`, `platform`, `stream_id`,
  `event_server_timestamp_offset`. A daily table `events_YYYYMMDD`; with streaming export an
  `events_intraday_YYYYMMDD` table fills during the day. "Daily tables keep receiving events for that date
  for up to three days". ([GA4 BigQuery export schema](https://support.google.com/analytics/answer/7029846))
- **Segment-style track calls (push or stream).** Common fields `anonymousId`, `userId`, `messageId`,
  `timestamp`, `sentAt`, `receivedAt`, `originalTimestamp`. Device clock skew is corrected as
  "timestamp = receivedAt - (sentAt - originalTimeStamp)".
  ([Segment spec: common fields](https://www.twilio.com/docs/segment/connections/spec/common))
- **Identifiers.** A pseudonymous install id always; a real user id only after login. Linking the app user
  to a ticketing contact requires the app to set `user_id` to the ticketing contact or account id
  (inference; the Ticketmaster SDK flow has a `third_party_account_id` for this purpose, section 1.1).

---

## 4. Point of sale and cashless payment

### 4.1 Square (push)

- `payment.created` body: `merchant_id`, `type`, `event_id`, `created_at`, `data.object.payment` with
  `id`, `amount_money`, `status`, `source_type`, `card_details.card.fingerprint`, `location_id`,
  `order_id`. The documented example has no `customer_id`.
  ([payment.created](https://developer.squareup.com/reference/square/payments-api/webhooks/payment.created))
- "In most cases, event notifications arrive in well under 60 seconds". "Webhooks can be sent more than
  once"; deduplicate on `event_id`. "There's no guarantee of the delivery order". Retries with backoff for
  up to 24 hours, with `square-retry-number` and `square-retry-reason` headers. An Events API exists to
  "recover and reconcile missed event notifications".
  ([Webhooks overview](https://developer.squareup.com/docs/webhooks/overview))

### 4.2 Oracle MICROS Simphony (REST list, polled)

- Common in stadium concessions (inference). The Business Intelligence API is "REST API to query Oracle
  MICROS Simphony transactional, operational and kitchen data on demand"; all endpoints are POST under
  `/bi/v1/{orgIdentifier}/`, including `getGuestChecks`, `getMenuItemDimensions`,
  `getLocationDimensions`, `getTenderMediaDailyTotals` and quarter-hour totals.
  ([REST endpoints](https://docs.oracle.com/en/industries/food-beverage/back-office/20.1/biapi/rest-endpoints.html))
- `getGuestChecks` takes `locRef`, a business date and optionally `changedSinceUTC`; returns `curUTC`,
  `locRef` and `guestChecks[]` with `guestCheckId`, `chkNum`, `opnUTC`, `clsdUTC`, `lastTransUTC`,
  `lastUpdatedUTC`, `clsdFlag`, `gstCnt`, `chkTtl`, `payTtl`, `rvcNum`, `empNum`, `tblName` and
  `detailLines[]` (`detailUTC`, `wsNum`, `seatNum`, `menuItem`, `discount`, `tenderMedia`). No customer or
  loyalty identifier appears in the part of the schema I could read; the tender-media schema was cut off.
  ([getGuestChecks](https://docs.oracle.com/en/industries/food-beverage/back-office/20.1/biapi/op-bi-v1-orgidentifier-getguestchecks-post.html))
- Data latency from till to the API: not stated on the pages read.

### 4.3 Cashless wristbands and closed-loop wallets

Tappit, Glownet, Weezevent, PlayPass: **not public.** A catalogue listing says PlayPass has developer docs
and webhooks ([apitracker listing](https://apitracker.io/a/playpass-be), search snippet); I did not find
them. Inference: a closed-loop wallet is the one payment type that carries a stable holder id (the
wristband or wallet), and it knows the person only if the wallet was registered.

---

## 5. Membership and loyalty

- **Season tickets and memberships live in ticketing.** Archtics answers "is this account a season ticket
  holder" with `get_sth_status` (section 1.1). SECUTIX orders carry memberships and season passes as
  operations (section 1.2). vivenu emits `subscription.created/updated` and payment events (section 1.4).
- **Square Loyalty (push).** `loyalty.event.created` carries `loyalty_account_id`, `location_id`, `source`,
  `type`, points and `created_at`; the customer is reached through the loyalty account, not the event.
  ([loyalty.event.created](https://developer.squareup.com/reference/square/loyalty-api/webhooks/loyalty.event.created))
- **Fortress GB loyalty: not public** (section 2).

---

## 6. Sports CRM and CDP

- **These are consumers of the systems above, on a daily rhythm.** Tradable Bits lists Archtics, AXS and
  Eventbrite as inbound ticketing sources; "Many incoming integrations (like ticketing feeds) refresh
  automatically on a daily batch schedule"; POS sources (Shopify, Square) hourly.
  ([Getting started with integrations](https://resources.tradablebits.com/support/getting-started-with-integrations))
- **Ticket import file (export file shape).** Columns: `ticket_key, customer_key, email, paid_amount,
  num_seats, first_name, last_name, purchase_timestamp, phone, event_date, event_name, event_key,
  artist_name, venue_name, price_code, province, city, country, postal_code`. Dates ISO 8601. One row can
  stand for several seats (`num_seats`). No scan, transfer or resale columns. Delivery by upload or SFTP.
  Delimiter and file naming are not specified.
  ([Tickets import](https://nest.tradablebits.com/developers/tickets))
- **KORE, Data Talks, StellarAlgo: not public.** KORE marketing describes two-way ticketing/CRM syncs and a
  daily sync ([KORE](https://koresoftware.com/sports-entertainment/ticketing-fan-engagement/), search
  snippet).
- Inference: where a club runs a sports CDP, the CDP's warehouse is often the easiest place to Sync from,
  and it is at least a day old and already flattened to "purchase rows per buyer".

---

## 7. Email and push providers

- **SendGrid (push, batched).** The Event Webhook POSTs a JSON array of events. Types: processed, dropped,
  delivered, deferred, bounce, open, click, spam report, unsubscribe, group unsubscribe/resubscribe. Fields
  `email`, `timestamp` (Unix seconds), `event`, `sg_event_id` ("Use this ID for deduplication purposes"),
  `sg_message_id`, `category`, `sg_machine_open`. Custom arguments set at send time come back as top-level
  fields. ([Event Webhook reference](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event))
  Retries "at increasing intervals for up to 24 hours".
  ([Getting started](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/getting-started-event-webhook))
  Batch size and interval: not stated on the pages read.
- **Braze Currents (files or stream).** At-least-once; deduplicate on `id`. Avro files "typically written
  every 5 minutes or every 15,000 events". Late events are written to the partition of the hour they were
  processed and keep their original `time`; Braze does not backfill.
  ([Event delivery semantics](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/event_delivery_semantics))
  Events over 900 KB are dropped; targets include cloud storage and a custom HTTP connector.
  ([Message engagement events](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/event_glossary/message_engagement_events))
- **OneSignal Event Streams (push).** Kinds such as `message.push.sent`, `message.email.received`; the body
  is a template the customer writes, with `event.id`, `event.kind`, `event.external_id`,
  `event.onesignal_id`, `event.subscription_id`. Retries with increasing delays; `event.id` is for
  deduplication. Ordering is not addressed.
  ([Event Streams](https://documentation.onesignal.com/docs/event-streams))
- **Firebase Cloud Messaging (warehouse table).** BigQuery export with `event_timestamp`, `message_id`,
  `instance_id`, `event` (`MESSAGE_ACCEPTED`, `MESSAGE_DELIVERED`, error codes), `analytics_label`,
  `topic`. `message_id` "may not be globally unique in every case". Daily sync that "usually finish[es]
  within 24 hours". No user id, only the app instance.
  ([Understanding message delivery](https://firebase.google.com/docs/cloud-messaging/understand-delivery))
- **Identifiers.** Email address or a device/subscription id, plus whatever external id the sender attached.

---

## 8. Venue Wi-Fi and sensors

- **Cisco Spaces Firehose (stream).** Newline-delimited JSON over a long-lived HTTP response, or push to
  Kinesis, Event Hubs or Pub/Sub (search snippet of
  [HTTP streaming](https://developer.cisco.com/docs/cisco-spaces-firehose/http-streaming/) and
  [push channels](https://developer.cisco.com/docs/cisco-spaces-firehose/push-channels)). Envelope
  `recordUid`, `recordTimestamp`, `spacesTenantId`, `eventType`. `DEVICE_PRESENCE` gives entry, active,
  inactive ("after 10 minutes") and exit per device with `visitId`, `entryTimestamp`,
  `visitDurationMinutes`; `USER_PRESENCE` groups devices by an authenticated user (email, name if a captive
  portal collected them); `DEVICE_COUNT` is a per-location aggregate "at 1-minute intervals" with
  `associatedCount`, `estimatedProbingCount` and `probingRandomizedPercentage`; `CAMERA_COUNT` and
  `SPACE_OCCUPANCY` also exist; `KEEP_ALIVE` every 15 seconds.
  ([Event types](https://developer.cisco.com/docs/cisco-spaces-firehose/event-types/),
  [Sample events](https://developer.cisco.com/docs/cisco-spaces-firehose/sample-events))
- **Cisco Meraki Scanning API (push, batched).** HTTP POST of JSON, "typically batched every minute for
  each AP"; location is "a best effort estimate".
  ([Scanning API](https://developer.cisco.com/meraki/scanning-api/)) v3 body: `version`, `secret`, `type`
  (`WiFi` | `BLE`), `data.networkId`, `observations[]` with `clientMac`, `locations[]`,
  `latestRecord{time, nearestApMac, nearestApRssi}`, `ssid`, `os`, `manufacturer`, `userId`.
  ([v3 payloads](https://developer.cisco.com/meraki/scanning-api/3-0/))
- **Camera counting (Axis Object Analytics; stream).** MQTT JSON per scenario: crossline counts are
  cumulative since the last reset (manual, midnight or never), with `total`, `totalHuman`, `resetTime`;
  occupancy events give the number of objects currently in an area (`total`, `human`). `serial` identifies
  the camera. No person identifier.
  ([Counting data](https://developer.axis.com/analytics/axis-object-analytics-counting-data))
- **Xovis, WaitTime: not public.** A third-party setup guide shows Xovis sensors pushing over HTTP(S) with
  a one-minute resolution and a "drop on failure" retry mode
  ([integrator guide](https://tapway.freshdesk.com/support/solutions/articles/5000878593-how-to-setup-xovis-sensor-pcs2-ul-model-firmware-vers-5-1-5),
  search snippet). The vendor's own payload schema was not found.
- **Identifiers.** A MAC address (inference: mostly randomised for unassociated phones, which is why Cisco
  reports a randomised percentage), or a login id if the fan joined the guest Wi-Fi through a portal, or
  nothing at all for counts. Queue length is a number about a place at a minute.

---

## 9. Intercept surveys on tablets

- **Formbricks (push).** Webhook triggers `responseCreated`, `responseUpdated`, `responseFinished`; body
  `{webhookId, event, data}` where `data` has `id`, `surveyId`, `contact`, `contactAttributes`, `data`
  (answers), `variables`, `finished`, `createdAt`, `meta{country, url, userAgent}`, `singleUseId`. Up to 5
  attempts with backoff from 30 seconds, then the event is dropped; all attempts share a `webhook-id`
  header. ([Webhooks](https://formbricks.com/docs/platform/features/integrations/webhooks.md))
- **Qualtrics Offline app (delayed upload).** Completed responses stay on the device until uploaded;
  uploads are manual by default ("always performed on a 'per request' basis") or automatic "once your
  device is connected to internet". Logging out before upload loses them. Without a connection the app
  saves "the last location recorded on your device".
  ([Collecting offline responses](https://www.qualtrics.com/support/survey-platform/distributions-module/mobile-distributions/offline-app/collecting-and-uploading/))
  A community thread says Recorded Date reflects the upload, not the interview
  ([thread](https://community.qualtrics.com/survey-platform-before-march-2021-56/imports-start-end-date-recorded-date-1550),
  search snippet).
- **HappyOrNot smiley terminals (REST list).** `GET /v1/surveys/:key/results` returns buckets
  `{ts, data:[counts per button]}` truncated by hour, day, week, month or year (hourly: at most 7 days per
  request). `GET /v1/surveys/:key/rawresults` returns one object per press with `ts` and `r`. No person
  field. API v1 is described as legacy; v2 was not read.
  ([Surveys and results](https://happyornot.github.io/docs/api-v1/surveys-and-results),
  [HappyOrNot API](https://support.happy-or-not.com/s/article/HappyOrNot-API), search snippet)
- **QuickTapSurvey: not public** (no API or sync documentation found).
- **Identifiers.** None unless the interviewer asks for one or the survey link carries one. What an
  intercept does reliably know is the device, and through it the staff member, venue and stand
  (inference).

---

## 10. Summary table

| System | Events | Carries | Delivery | Latency / batching | Docs |
|---|---|---|---|---|---|
| Ticketmaster Discovery | event on sale, canceled, postponed, rescheduled | event id, venue id | REST list; gzip feed file | not stated | public |
| Ticketmaster Archtics | account changes, sales, seats, entry scans | `acct_id`, seat, barcode | POST command, async polling | caller-driven; incremental calls | requests public, responses not |
| SECUTIX | contact, order, ticket, product, scans | contact number, order id, ticket id, barcode | webhooks; SOAP/REST; SFTP/S3 files; SQL datamart | webhook queue 1–1440 min (default 15); gate up to 1/min | legacy public, new gated |
| Eventbrite | order placed/refunded, attendee updated, checked in/out | attendee id, order id, barcode | thin webhook + REST | not stated | public |
| vivenu | transaction, ticket, transfer, scan | ticket id, barcode, customer id | webhooks; REST | push | public |
| pretix | order, check-in | order code, position id, device, gate | thin webhook + REST | push; offline upload later | public |
| Tickets.com | all tables | not public | BigQuery replica | "every few minutes" | schemas not public |
| AXS, SeatGeek, Eventim | – | – | – | – | not public |
| SKIDATA, Axess, Fortress | scans | barcode (inference) | – | – | not public |
| GA4 / Firebase | app events | app-instance id, optional user id | BigQuery tables | daily; intraday streaming; late up to 3 days | public |
| Square | payment, order, loyalty | payment id, order id, location, card fingerprint | webhooks; Events API | "well under 60 seconds"; unordered | public |
| Simphony | guest checks, totals | check id, location, revenue centre, workstation | REST (POST), polled | not stated | public |
| Cashless wristbands | top-up, purchase | wallet id (inference) | – | – | not public |
| Tradable Bits | ticket purchases in | customer key, email | CSV by upload/SFTP | daily | public |
| SendGrid | delivered, open, click, bounce | email, message id, custom args | webhook, JSON array | batched; retry 24 h | public |
| Braze | message engagement | user id, external user id | Avro files; HTTP | 5 min or 15,000 events | public |
| FCM | accepted, delivered | app instance | BigQuery | daily | public |
| Cisco Spaces | presence, counts, occupancy | MAC, optional user | NDJSON stream; cloud queues | counts per minute | public |
| Meraki | Wi-Fi/BLE observations | MAC, optional user id | webhook | per AP per minute | public |
| Axis | line crossings, occupancy | camera serial | MQTT | per event; cumulative counters | public |
| Formbricks | response created/updated/finished | response id, optional contact | webhook | push; 5 attempts | public |
| Qualtrics Offline | responses | none by default | upload from device | when the device is online | public |
| HappyOrNot | button presses | terminal/survey key | REST list | hourly buckets or raw | public (v1) |

Sources for each row are in sections 1 to 9.

---

## 11. Identifiers that could join systems

Ordered from strongest to weakest. All are inference built on the facts above.

1. **Ticketing contact / account number** (`contactReference`, `culturalContactNumber`, `acct_id`,
   `customer_key`, `customerId`). The only durable person key. It joins orders, tickets, memberships, CRM
   and, if the club passes it along, email custom arguments, app `user_id` and survey hidden fields.
2. **Order id** (`orderId`, `order_id`, `transactionId`). Joins the tickets of a group. It is the right key
   for "the party that came together", and the wrong key for "the person".
3. **Ticket id**, with **barcode** as its alias. Joins sale → transfer → scan. A ticket can have several
   barcodes over time (reprint, transfer, rotating token) and a second printed number (`taxNumber`), so
   barcode must be an alias set on the ticket, not the ticket's identity. Barcode is the *only* key a gate
   scan has.
4. **Event code and venue code** (`productCode`, `event_key`, Discovery `id` plus `legacyEventId`). Every
   system has its own event id; the same match exists under different ids in ticketing, the catalogue, the
   CRM file and the survey. A small alias table per event is unavoidable.
5. **Seat** (section, row, seat, sometimes gate). Joins ticketing to in-seat ordering (`seatNum`,
   `tblName`) and to stand-level sensors.
6. **Email address.** Joins ticketing contacts to email events, Wi-Fi portal logins and CRM rows. Unstable
   (changes, shared family addresses) and it is personal data.
7. **Place and time** (venue, stand, gate, kiosk, device, minute). The only join for anonymous sources:
   card payments, Wi-Fi counts, camera counts, smiley terminals, intercept surveys. This is a join to the
   *event* and *venue* objects with a time window, not to a person.
8. **Device ids** (scanner, iPad, till workstation, app install, phone MAC). Useful for data quality
   (which device was offline or had a wrong clock) and for app-to-person linking after login. Not a person.

Consequence for the candidate objects: `ticket`, `event` and `venue` have real keys in source data. `visit`
(one person at one event) has none; it has to be derived, and for unscanned or anonymous attendance it can
only be derived as "a ticket that was scanned in", not "a person who attended".

---

## 12. Awkward cases a data model must survive

Each has a fixture (see `fixtures/sports-events/README.md`).

1. **No person known.** Box-office and cash sales have no contact (`culturalContactNumber` absent,
   `holderInfo: {}`); card payments at kiosks carry a card fingerprint only; Wi-Fi, camera, smiley and
   intercept data have no person. `actor` must be optional and most on-site signals will lack it.
2. **The buyer is not the attendee.** One contact on four tickets. Signals about tickets 2 to 4 must not be
   attributed to the buyer as a person, yet feedback from the buyer about "our visit" covers all four.
3. **Ticket transfer.** The recipient gets a new ticket id (vivenu) or the same attendee record changes its
   profile (Eventbrite, inference), or the holder account changes (Archtics, inference). The old barcode
   may still be scanned and declined. A ticket needs a lineage (`originTicketId`) and a holder history.
4. **Rescan at the gate.** Approved, then declined seconds later (double read), then checkout and a second
   approved check-in (re-entry). "First successful entry" must be derived; raw scans are not visits. Some
   systems give no reason for a decline.
5. **Late batches.** A handheld that was offline uploads three hours later; a webhook queue drains every 15
   minutes; a CRM file arrives the next morning; Braze writes late events into the current hour's partition.
   `occurred_at` and `sent_at` (and the receiver's own receive time) must all be kept, and any "who is
   missing" analysis must wait for stragglers.
6. **Clock skew and missing zones.** A scanner whose clock is ahead produces a scan "after" it was received;
   SECUTIX `controlDate` has no offset; Simphony gives both UTC and local; SendGrid uses Unix seconds, GA4
   microseconds, Cisco epoch values. Mappings need an explicit zone per source and the store should not
   reject or silently reorder events whose time is in the future.
7. **Duplicates.** At-least-once delivery is the norm (Square, Braze, pretix, SendGrid retries), a thin
   webhook can fire twice for one change, and a daily file can repeat yesterday's rows. Each source has a
   different dedup key (`event_id`, `sg_event_id`, `id`, `nonce`, `ticket_key`); some have none
   (SECUTIX scans, Axis counts) and need a derived key such as barcode + time + gate.
8. **Thin webhooks.** Eventbrite and pretix send a pointer; the data must be fetched and may already have
   changed again. Hook mode needs a "fetch then map" step, and the stored raw payload alone is not enough
   to replay.
9. **Full-state resends instead of events.** The SECUTIX access-control webhook posts all tickets of a
   match each time; the new ticket feed resends the whole ticket after every scan; Axis counters are
   cumulative until reset at midnight. Turning these into signals means diffing against the previous state.
10. **Cancelled, postponed and rescheduled events.** Status changes on the event, tickets flip to invalid
    with a cause, refunds arrive as separate orders, and a rescheduled match keeps its id with a new or
    unknown time (`timeTBA`). An event's time must be mutable and "planned visit that never happened" must
    be expressible.
11. **Out-of-order and unordered delivery.** Square states no ordering guarantee; a refund can arrive before
    the sale's webhook.
12. **Unknown barcodes.** Scans of tickets the ticketing system never issued (`position: null`; SECUTIX
    ignores them). They are real gate events about no known ticket.
13. **Aggregates, not events.** Queue length, device counts and hourly smiley totals are measurements of a
    place over an interval. They fit `objects: [{type: "venue" | "gate" | "kiosk"}]` with a value in
    `properties`, or they need a separate measure concept; they do not fit actor-centric events.
14. **Several ids for one thing.** `eventId` and `legacyEventId`; barcode and `taxNumber`; order number in
    two formats (`order_token`, `order_number`).
15. **Money and number formats.** Integer minor units (SECUTIX `price: 3700`), decimals (Simphony), money
    objects (Square), counts sent as strings (Axis).
16. **Personal data in gate and Wi-Fi feeds.** Holder name, ID number and birth date can be sent to the
    gate system; captive-portal email appears in presence events. Mappings need a way to drop or mask
    fields before storage.

---

## 13. Open questions and access limits

- **Not public, so not described:** AXS, SeatGeek (client data), Eventim, Tickets.com (schemas and API),
  SKIDATA, Axess, Fortress GB, YinzCam and other fan-app vendors, Tappit, Glownet, Weezevent, PlayPass,
  Xovis (own schema), WaitTime, KORE, Data Talks, StellarAlgo, QuickTapSurvey. A customer's own contract
  documentation is the only route.
- **Ticketmaster Archtics responses** are not public; neither is how transfers and resale appear in
  attendance data. This is the most important gap, given Ticketmaster's share of large venues.
- **SECUTIX new feeds** (Push Tickets, Finalized Orders) are described publicly but their schemas need a
  registered account.
- **Pages I could not read:** Eventbrite's webhook page and SeatGeek's developer portal (rendered by
  script), KORE's help article and Segment's own docs domain (HTTP 403; the Twilio-hosted copy was read).
- **Not checked:** HappyOrNot API v2, Braze's per-event field lists (the page was cut off before the push
  and email open events), Simphony tender-media fields, Salesforce and Microsoft Dynamics as general CRMs,
  Airship, parking and transport systems, merchandise e-commerce.
- **Batch size and interval** of the SendGrid webhook, and till-to-API latency for Simphony, are not on the
  pages read.
- Statements about which vendors are common in stadiums are inference from the brief and vendor marketing,
  not from market data.
