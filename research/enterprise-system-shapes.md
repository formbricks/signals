# What enterprise systems and machines emit, across industries

Research ticket: ENG-7632. Date: 2026-12-01.
Fixtures with an answer key: [`fixtures/enterprise/README.md`](fixtures/enterprise/README.md).

## How to read this

Every factual claim carries a source link and an evidence tag:

- **[doc]** the vendor or standards page was read this session.
- **[search]** the vendor page could not be fetched directly (403, JavaScript-only, login); the claim comes from a search-engine summary of that page. The link points to the vendor page.
- **[3p]** third-party source (integration vendor, forum, partner implementation guide).
- **[memory]** general knowledge of the format, not verified this session. Treat as a lead, not a fact.
- **[inference]** my conclusion from the evidence.

Section 4 lists what could not be found or verified.

## 1. Summary

1. **There is no common shape.** Across 20 families the same business fact ("order shipped") arrives as a JSON webhook, a row pair in a change stream, a segment loop in an EDI file, a binary Avro record and a non-null column in a fact table. The fixtures show this for one order. [inference]
2. **A mapping of "raw payload in, zero or more signals out" covers about half of the systems.** The other half needs one of three things the payload does not contain: the **previous state** (polled APIs, tracking history, snapshots, counters), **another message** (OCPP call/result pairs, Sparkplug alias tables, Avro schemas), or **a fetch** (thin webhooks from Mews, Square, commercetools over the size limit). [inference from sections 2 and 3]
3. **"Zero signals" is a normal, frequent outcome.** Heartbeats, acknowledgements, tombstones, gap markers, birth messages, retries and updates to unwatched fields all produce nothing. A mapping layer that treats "no signal" as an error will be noisy. [inference]
4. **Ordering is not guaranteed by almost anyone**, and duplicates are expected. Shopify, Stripe, Square, commercetools, HubSpot, Twilio and Dynamics all say so in their docs (sources in section 2). The dedupe key is different for each and is sometimes in an HTTP header, not the body.
5. **Timestamps are the largest source of silent errors.** Found this session: ISO 8601 with offset, ISO without offset, epoch seconds, epoch milliseconds, epoch microseconds, float epoch seconds, `/Date(ms)/`, RFC 2822, `YYMMDDhhmm`, `CCYYMMDDHHMM` with a separate zone code, clock time without a date, local time with the zone held in account settings, and no timestamp at all (sources in section 2 and table 3.3).
6. **The customer is rarely identified the same way twice**: internal numeric id, zero-padded ERP number, e-mail, phone number, RFID tag, loyalty card, or nothing (most machine data and most CDC updates). Identity resolution is outside the mapping, but the mapping must be able to output an actor of any identifier type, or none. [inference]

## 2. Findings by family

Each block: what matters for customer experience, how it is delivered, format and envelope, identity, batching and latency, ordering and duplicates, timestamps.

### 2.1 Shop and order management

**Shopify**
- Delivery: webhook to HTTPS, Google Pub/Sub or Amazon EventBridge. [doc](https://shopify.dev/docs/apps/build/webhooks)
- Envelope: the body is the resource; topic, shop, dedupe id and trigger time are in headers (`X-Shopify-Topic`, `X-Shopify-Webhook-Id`, `X-Shopify-Triggered-At`). [doc](https://shopify.dev/docs/apps/build/webhooks) Consequence: a Hook that stores only the body loses the event type. [inference]
- Events: `orders/create` and similar topics; an order carries nested `line_items` and `fulfillments`. [memory]
- Ordering and duplicates: "Shopify doesn't guarantee ordering within a topic, or across different topics for the same resource"; duplicates are ignored using `X-Shopify-Webhook-Id`; delivery "isn't always guaranteed", so Shopify recommends reconciliation jobs. [doc](https://shopify.dev/docs/apps/build/webhooks)
- Retries and latency: up to 8 retries in 4 hours; the endpoint must answer in 5 seconds; the subscription is removed if failures persist. [doc](https://shopify.dev/docs/apps/build/webhooks/troubleshooting-webhooks) "Near-real-time", no figure given. [doc](https://shopify.dev/docs/apps/build/webhooks)
- Timestamps: ISO 8601 with the shop's offset in the body [memory]; UTC trigger time in the header. [doc](https://shopify.dev/docs/apps/build/webhooks)
- Identity: order id, customer id and e-mail in the body. [memory]

**commercetools**
- Delivery: Subscriptions push to SQS, SNS, EventBridge, Azure Service Bus, Azure Event Grid, Google Pub/Sub or Confluent Cloud; no plain HTTPS webhook in that list. [doc](https://docs.commercetools.com/api/projects/subscriptions)
- Envelope: platform format by default, CloudEvents as an option; three notification kinds (Message, Change, Event). [doc](https://docs.commercetools.com/api/projects/subscriptions)
- Thin fallback: if the payload exceeds the queue's size limit, the fields are replaced by a `PayloadNotIncluded` object and the message must be fetched. [doc](https://docs.commercetools.com/api/projects/messages)
- Ordering and duplicates: "Notifications are not guaranteed to be delivered in their natural order"; "the same notification may be sent several times"; no delivery-time guarantee; `sequenceNumber` and `resource.id` are provided for ordering and idempotency. [doc](https://docs.commercetools.com/api/projects/subscriptions)
- Retries: up to 48 hours, after which notifications may be dropped. [doc](https://docs.commercetools.com/api/projects/subscriptions)
- Identity: `resource` reference (type and id); the customer is not in a state-change message. [memory]

**Adobe Commerce (Magento)**
- Delivery: Commerce sends events to Adobe I/O Events, which routes them to App Builder apps; the app then calls REST or GraphQL for the full data. Event names look like `plugin.magento.sales.api.order_management.place`. [doc](https://developer.adobe.com/commerce/extensibility/events/)
- Payload format, field selection, ordering and latency: not on the page read. See section 4.

### 2.2 ERP

**SAP IDoc**
- Structure: a control record (`EDI_DC40`), data records (`EDI_DD40`, one per segment) and status records kept separately; available as flat file or XML. [3p](https://learn.microsoft.com/en-us/biztalk/adapters-and-accelerators/adapter-sap/message-schemas-for-idoc-operations) Status is "not forwarded as part of the IDoc but separately using status processing". [search](https://help.sap.com/saphelp_erp2005/helpdata/EN/dc/6b824843d711d1893e0000e8323c4f/content.htm)
- Shape: hierarchical segments, e.g. `ORDERS05` with header segment `E1EDK01` and item segments below it. [3p](https://opus.tracelink.com/documentation/2024.6/en-US/api/prod-tracking-mo/material_purchase_order/material_po_idoc-guidelines.htm) One IDoc is one document with its items, so it fans out. [inference]
- Delivery: file drop, tRFC/ALE, or through middleware. Batching: collected or immediate output per partner profile. [memory]
- Identity: document number, partner numbers with a role qualifier (sold-to, ship-to), usually zero-padded. [memory]
- Timestamps: separate date (`YYYYMMDD`) and time (`HHMMSS`) fields; the control record's creation time is system time without a zone; business dates sit in qualifier-driven date segments. [memory]

**SAP OData (S/4HANA APIs)**
- Delivery: pull. OData v2 wraps collections in `d.results`, pages with a `__next` link and defers related entities with `__deferred`. [doc](https://www.odata.org/documentation/odata-version-2-0/json-format/)
- Timestamps: `Edm.DateTime` is `"/Date(<milliseconds since 1970>)/"`. [doc](https://www.odata.org/documentation/odata-version-2-0/json-format/)
- Shape: current state of each record. A status change is visible only by comparing with the last poll. [inference]

**Microsoft Dynamics 365**
- Finance and Operations business events go to Power Automate, Service Bus, Event Grid or other endpoint types; they are "lightweight" and explicitly not a data export. [doc](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/business-events/home-page)
- Idempotency and ordering: a control number in the payload detects duplicates; it is not sequential and has gaps; delivery order is not guaranteed. [doc](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/business-events/home-page)
- Retries: default 3 attempts, 1 second apart, then an error log with manual resend. Events are processed in bundles by up to 4 threads. [doc](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/business-events/home-page)
- Schema: each business event has its own downloadable JSON schema; developers add custom ones. [doc](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/business-events/home-page)
- Dataverse (CRM side) webhooks post a serialized `RemoteExecutionContext`: `MessageName`, `PrimaryEntityName`, `PrimaryEntityId`, `InputParameters`, `PreEntityImages`, `PostEntityImages`, all as arrays of `{key, value}` pairs with `__type` markers, and dates as `"/Date(1506409448000-0700)/"`. [doc](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/use-webhooks)
- Size limit: above 256 KB the header `x-ms-dynamics-msg-size-exceeded` is sent and `InputParameters` and both entity images are removed, which turns the message into a thin notification. [doc](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/use-webhooks)
- Timeout 60 seconds; one extra attempt only on 502, 503, 504. [doc](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/use-webhooks)

### 2.3 CRM

**Salesforce**
- Change Data Capture: each event has a `ChangeEventHeader` with `entityName`, `recordIds` (an array), `changeType` (`CREATE`, `UPDATE`, `DELETE`, `UNDELETE`, and `GAP_` variants including `GAP_OVERFLOW`), `transactionKey`, `sequenceNumber` (position inside the transaction, from 1) and `commitTimestamp` (milliseconds since 1970). [search](https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_event_fields_header.htm)
- One event can cover several records: identical changes in one transaction are merged and `recordIds` lists all of them. [search](https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_event_fields_header.htm)
- Gap events carry no field data; the consumer has to read the record again. [search](https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_event_fields_header.htm)
- Delivery: Pub/Sub API over gRPC with binary Avro payloads; each message names a schema id that must be fetched to decode it. [search](https://developer.salesforce.com/docs/platform/pub-sub-api/guide/event-message-durability.html)
- Retention and replay: events are stored for 72 hours; replay ids are opaque, not contiguous, and not guaranteed unique after org maintenance. [search](https://developer.salesforce.com/docs/platform/pub-sub-api/guide/event-message-durability.html)
- Identity: 15/18-character record ids; an update carries only changed fields, so the contact or account behind a case is usually absent. [inference from the changed-fields design]

**HubSpot**
- Two generations. Current: a "webhooks journal" that the app polls; files contain `offset`, `journalEvents[]` and `publishedAt`; each event has `type`, `portalId`, `occurredAt` (ISO 8601 UTC), `action`, `objectTypeId`, `objectId` and `propertyChanges`. [doc](https://developers.hubspot.com/docs/api/webhooks)
- Legacy push webhooks: the body is a JSON array of notifications with `eventId`, `subscriptionId`, `portalId`, `occurredAt`, `attemptNumber`, and for property changes `propertyName` and `propertyValue`. [3p](https://hookdeck.com/webhooks/hubspot/guide-duplicates-ordering-retries-timeouts)
- `eventId` is not guaranteed unique. [search](https://developers.hubspot.com/docs/apps/legacy-apps/public-apps/create-generic-webhook-subscriptions.md)
- Ordering: not guaranteed; use `occurredAt`. [search](https://developers.hubspot.com/docs/api-reference/2026-03/webhooks/guide)
- Shape: one notification per changed property, so one user action can produce several notifications. [inference]

### 2.4 Helpdesk

**Zendesk**
- Event webhooks have a fixed envelope: `account_id`, `id`, `subject` (`zen:ticket:<id>`), `time`, `type` (`zen:event-type:ticket.status_changed`), `zendesk_event_version`, `detail` (ticket fields at event time) and `event` (what changed, often `current` and `previous`). [doc](https://developer.zendesk.com/api-reference/webhooks/event-types/ticket-events/)
- Not every change uses `current`/`previous`: tags use `tags_added`/`tags_removed`, comments use a `comment` object. [doc](https://developer.zendesk.com/api-reference/webhooks/event-types/ticket-events/)
- Ordering: `event.meta.sequence.id` groups events of one action; `position` orders them, without guarantee. [doc](https://developer.zendesk.com/api-reference/webhooks/event-types/ticket-events/)
- Identity: `detail.requester_id` (a user id, no e-mail). [doc](https://developer.zendesk.com/api-reference/webhooks/event-types/ticket-events/)

**Freshdesk**
- Pull: `GET /api/v2/tickets?updated_since=...`, 30 per page (max 100), `link` header for the next page, hard cap of 300 pages; timestamps are UTC ISO 8601; status and source are numeric codes (2 Open, 3 Pending, 4 Resolved, 5 Closed). [doc](https://developers.freshdesk.com/api/)
- Push: a "Trigger Webhook" action inside an automation rule; the URL and body are written by the customer with placeholders. [search](https://support.freshdesk.com/support/solutions/articles/132589) No delivery id, event id or timestamp unless the customer adds them; about 1000 calls per hour. [3p](https://hookdeck.com/webhooks/platforms/guide-to-freshdesk-webhooks-features-and-best-practices)
- Consequence: there is no "Freshdesk webhook schema". Each customer's body is its own shape. [inference]

**ServiceNow**
- Pull through the Table API; `sysparm_display_value` switches between database values and display values; reference fields return the `sys_id` (and a link). [search](https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html)
- Incremental sync pattern: order by `sys_updated_on,sys_id` and filter on both. [3p](https://www.servicenow.com/community/developer-forum/fetch-only-updated-records-from-table-api/m-p/2793246)
- Timestamps: `YYYY-MM-DD HH:MM:SS` without zone; users report offsets between returned and queried values that depend on instance time-zone settings. [3p](https://www.servicenow.com/community/servicenow-ai-platform-forum/why-sys-updated-on-time-returned-in-get-call-is-different-than/m-p/1215979)
- Push: customer-scripted outbound REST from business rules or flows, so the shape is customer-defined. [memory]

### 2.5 Contact centre and telephony

**Twilio Voice**
- Status callbacks are HTTP requests with form parameters (`CallSid`, `CallStatus`, `From`, `To`, `Direction`, plus `Timestamp`, `CallDuration`, `SequenceNumber`, `CallbackSource` for progress events). [doc](https://www.twilio.com/docs/voice/api/call-resource)
- `Timestamp` is UTC in RFC 2822 format; `SequenceNumber` starts at 0; "there is no guarantee they will arrive in the same order". [doc](https://www.twilio.com/docs/voice/api/call-resource)
- One call produces several callbacks (`initiated`, `ringing`, `answered`, `completed`). [doc](https://www.twilio.com/docs/voice/api/call-resource)
- Twilio Event Streams is a second path for the same facts: the webhook body is "a JSON array of CloudEvents". [doc](https://www.twilio.com/docs/events/webhook-quickstart)

**Genesys Cloud**
- Delivery: notification channels over WebSocket with topic subscriptions such as `v2.detail.events.conversation.{id}.customer.end`; heartbeats arrive on topic `channel.metadata` with the text "WebSocket Heartbeat". [3p](https://developer.genesys.cloud/forum/t/will-websocket-connection-closes-automatically/22831)
- Limits reported by users in Genesys forum posts: 20 channels, 1000 topics per channel; delayed events may be discarded because the service targets live UIs. [3p, exact thread not confirmed](https://community.genesys.com/discussion/subscriptions-api)
- Official reference: https://developer.genesys.cloud/notificationsalerts/notifications/ (JavaScript-only page, not readable; see section 4).
- Identity: phone number (`ani`) and conversation id; no CRM id. [memory]

**Five9**
- Call detail is a configurable "Call Log" report, exported as CSV among other formats. [3p](https://cxbracket.five9.com/sites/default/files/2023-09/Data_Sheet_Five9_Reporting.PDF)
- Column names, time-zone handling and the report web-service calls could not be confirmed. See section 4.
- Shape: because the report is configurable, columns differ per customer. [inference]

### 2.6 Logistics and carrier tracking

**DHL**
- Pull: unified tracking API returning `shipments[]`, each with a top-level `status` and an `events[]` history. Status codes: `pre-transit`, `transit`, `delivered`, `failure`, `unknown`. [search](https://support-developer.dhl.com/support/solutions/articles/47001197243-what-are-the-different-status-codes-available-in-the-dhl-shipment-tracking-unified-api-)
- The response is not uniform across DHL divisions; the `status` text under `events` has mixed types. [search](https://support-developer.dhl.com/support/solutions/articles/47001251141-the-property-status-under-events-property-has-a-mixed-type-of-values-why-)
- Late and out-of-order events: a delayed `pre-transit` event can appear after the shipment is already in transit or delivered. [search](https://support-developer.dhl.com/support/solutions/articles/47001271948-i-m-receiving-a-delayed-pre-transit-status-event-once-the-shipment-is-already-in-transit-or-deli)
- Timestamps: parcel-de is moving from local time without offset to ISO 8601 with explicit offset, so both forms occur. [search](https://developer.dhl.com/api-reference/shipment-tracking)
- Rate limit at the entry level: 250 calls per day, 1 call per 5 seconds. [search](https://developer.dhl.com/api-reference/shipment-tracking) Polling latency is therefore hours for larger volumes. [inference]
- A push variant exists. [search](https://developer.dhl.com/api-reference/shipment-tracking-unified-push)

**UPS**: activity list per package with separate date and time strings; local and GMT variants exist; formats differ between API generations. [3p](https://app.beeceptor.com/virtual-sandbox/ups-track) Not confirmed against UPS's own reference. See section 4.

**EDI X12 214 (carrier status) and 856 (ship notice)**
- 214 layout: `B10` (carrier reference, shipment id, SCAC), then `LX` loops, each with `AT7` (status code, reason code, date `CCYYMMDD`, time `HHMM`, time code), `MS1` (city, state) and `MS2` (equipment). [3p](https://stedi.com/app/guides/view/radiant-logistics/214/01HD1FD7EHHVCWY5HZ5814P2PP)
- Example segment from a partner guide: `AT7*D1*NS***20121127*1210*LT`. [3p](https://stedi.com/app/guides/view/radiant-logistics/214/01HD1FD7EHHVCWY5HZ5814P2PP)
- Partner guides disagree on which code means what and on where references go (`B10` use differs between ArcBest and Procter & Gamble guides). [3p](https://arcb.com/sites/www/files/2024-12/ArcBest-EDI-Specs-214.pdf)
- Time: the time code (`LT` local, `ET`, `UT` and so on) decides the zone; local time means "at the reported location". [memory]
- 856: hierarchical `HL` loops (shipment, order, pack, item) with parent pointers. [memory]
- Delivery: files over AS2, SFTP or a VAN, in interchanges (`ISA`/`GS`/`ST`) that batch many transactions; 997 acknowledgements flow back. Latency from minutes to a day. [memory]

**UN/EDIFACT IFTSTA**: status report with consignment groups (`CNI`), each with `STS` status, `RFF` references, `DTM` dates and `LOC` places; one message can report several consignments and several statuses. The directory page returned 403. [memory](https://service.unece.org/trade/untdid/d01b/trmd/iftsta_c.htm)

### 2.7 Point of sale

**Square**
- Envelope: `merchant_id`, `type`, `event_id`, `created_at`, `data{type, id, object}`. For `order.updated` the object holds only `order_id`, `version`, `location_id`, `state`, `created_at`, `updated_at`: no line items, no customer. [doc](https://developer.squareup.com/reference/square/orders-api/webhooks/order.updated)
- "There's no guarantee of the delivery order"; "Webhooks can be sent more than once"; dedupe with `event_id`; retries for up to 24 hours; most arrive "in well under 60 seconds". [doc](https://developer.squareup.com/docs/webhooks/overview)

**Toast**
- Envelope: `timestamp`, `eventCategory`, `eventType`, `guid`, `details`; duplicates share the event `guid`. [search](https://doc.toasttab.com/doc/cookbook/apiWebhookUsageChecklist.html)
- Retries stop after the second resend fails; every webhook has a fallback API to poll. [search](https://doc.toasttab.com/doc/devguide/apiRetrySupport.html)
- One subscription covers one event category. [search](https://doc.toasttab.com/doc/devguide/apiWebhookBasics.html)

**Lightspeed Retail (X-Series)**
- The POST is `application/x-www-form-urlencoded`; the field `payload` "contains a JSON-encoded object". Event types: `sale.update`, `customer.update`, `inventory.update`, `product.update`, `register_closure.create`, `consignment.send`, `consignment.receive`. [doc](https://x-series-api.lightspeedhq.com/docs/webhooks)
- Up to 20 retries over 48 hours; after sustained failure the backlog is erased and events pause for 24 hours; delivery is not guaranteed and polling is recommended. [doc](https://x-series-api.lightspeedhq.com/docs/webhooks)
- `sale.update` fires on create and on modify; layby and account sales fire several times. [search](https://x-series-api.lightspeedhq.com/docs/reacting_to_vend_events)

**NCR Voyix**: no public payload documentation found. See section 4. In large retail the usual hand-over is a transaction log file per store and day. [memory]

### 2.8 Kiosks, vending, access control

**Vending (DEX / EVA-DTS)**
- The machine controller accumulates sales and cash audit data and transmits it on request; data is cumulative since installation. [3p](https://en.wikipedia.org/wiki/DEX_(protocol))
- Standard owner: European Vending Association (EVA-DTS, current 6.2.2). [3p](https://www.vending-europe.eu/?p=8914) A NAMA standard covers server-to-server DEX transfer. [3p](https://namanow.org/wp-content/uploads/NAMA-VDI-Compliant-Standard-Server-to-Server-DEX-Message-TransferStandard.pdf)
- Format: line-based, `*`-delimited records with two- or three-letter ids. [memory]
- Shape: a readout is a counter snapshot. Sales since the last readout come from subtracting; single vend times are not in the audit data. [inference]
- An OPC UA companion specification for unattended retail and coffee machines exists. [3p](https://reference.opcfoundation.org/specs/OPC-30210-1/4.1)

**Access control (Kisi as the example)**
- Event webhook `lock.unlock` with `actor_type` (`User`, `GroupLink` or null), `actor_id`, `actor_name`, `object_type`, `object_id`, `success`, `error_code`, `error_message`, `created_at` (UTC). [doc](https://docs.kisi.io/platform/apis/webhooks/track_unlocks)
- Up to 12 retries with backoff over about a day; duplicates are possible; missed events can be read back from an Events endpoint. [doc](https://docs.kisi.io/platform/apis/webhooks/track_unlocks)
- Granted and denied attempts share one event type and differ only in `success`. [doc](https://docs.kisi.io/platform/apis/webhooks/track_unlocks)
- Verkada documents a comparable access-event webhook. [3p](https://apidocs.verkada.com/reference/access-events-webhooks)

### 2.9 IoT and machine telemetry

**MQTT with Sparkplug B**
- Topic: `spBv1.0/{group_id}/{message_type}/{edge_node_id}/[device_id]`; message types include `NBIRTH`, `NDEATH`, `DBIRTH`, `NDATA`, `DDATA`. [3p](https://hivemq.com/blog/mqtt-payload-structures-iiot)
- Payload: protobuf. `Payload` has `timestamp` (1), repeated `metrics` (2), `seq` (3), `uuid` (4), `body` (5). `Metric` has `name` (1), `alias` (2), `timestamp` (3), `datatype` (4), `is_historical` (5), `is_transient` (6), `is_null` (7) and a typed value (10 to 19). [doc](https://raw.githubusercontent.com/eclipse-tahu/tahu/master/sparkplug_b/sparkplug_b.proto)
- Two timestamps: payload timestamp is "at message sending time", metric timestamp is "data acquisition time". [doc](https://raw.githubusercontent.com/eclipse-tahu/tahu/master/sparkplug_b/sparkplug_b.proto)
- Data messages may carry only the alias, with the name given once in the birth message, so a data message cannot be read alone. [memory]
- `is_historical` marks buffered values sent after an outage, so late data is a designed-in case. [doc for the field](https://raw.githubusercontent.com/eclipse-tahu/tahu/master/sparkplug_b/sparkplug_b.proto), [inference for the consequence]
- The event type lives in the topic, not in the payload. [inference]

**OPC UA**
- PubSub JSON mapping: a NetworkMessage contains one or more DataSetMessages; message types include `ua-data`, `ua-metadata`, `ua-keepalive`; field encoding is switchable between verbose and compact. [search](https://reference.opcfoundation.org/Core/Part14/v105/docs/7.2)
- A binary mapping (UADP) also exists. [search](https://reference.opcfoundation.org/Core/Part14/v105/docs/7)
- Shape: values of variables, each with its own source timestamp. Events come from rules on values. [inference]

**EV chargers (OCPP)**
- OCPP-J frames are JSON arrays over WebSocket: `[2, "<uniqueId>", "<Action>", {payload}]` for a call, type 3 for the result, type 4 for an error. A heartbeat is `[2, "<id>", "Heartbeat", {}]`. [3p](https://onlinedocs.microchip.com/oxy/GUID-E86BE3A2-EA6C-4470-909F-DDDE5C698911-en-US-1/GUID-6E9CCED2-4FAD-46A1-97EA-830E1BE890C3.html)
- In 1.6 the charger sends `StartTransaction` with `idTag` and a timestamp; the transaction id is assigned by the central system in the result. [3p](https://www.emobilitysimplified.com/2020/02/simplified-explanation-of-ocpp-16.html), [memory for the id assignment]
- Standard owner: Open Charge Alliance. [3p](https://www.openchargealliance.org/) The specification itself was not read. See section 4.
- Identity: RFID tag or token (`idTag`), not a customer id. [memory]
- Where the data really is: the charge point talks to the operator's back end, so an enterprise usually receives it from that back end as webhooks or exports, not as raw frames. [inference]

**Elevators**
- KONE offers APIs over WebSocket with lift position, direction, call status. [3p](https://www.kone.co.uk/existing-buildings/smart-solutions/health-and-wellbeing/elevator_call/) Third parties describe REST and webhook delivery of status and events. [3p](https://docs.kodelabs.com/products/integrations/elevators/kone)
- An ITU-T recommendation (Y.4420, 2026) defines a framework for IoT-based lift monitoring. [3p](https://www.itu.int/dms_pubrec/itu-t/rec/y/T-REC-Y.4420-202605-I!!SUM-HTM-E.htm)
- Payload schemas were not found. See section 4.

**Ticket machines**: no public payload documentation found. The Sparkplug fixture models one as a device behind an edge gateway. [inference]

### 2.10 Booking and reservation

**Mews (hotel PMS)**
- General webhook body: `EnterpriseId`, `IntegrationId`, `Events[]`; each event has a `Discriminator` (e.g. `ServiceOrderUpdated`, `CustomerAdded`) and a `Value` with only an `Id`. Details are fetched with the matching API operation. [doc](https://docs.mews.com/connector-api/events/wh-general)
- One request holds all subscribed events that happened together; a new customer yields `CustomerAdded` and `CustomerUpdated` for the same id, often in one message. [doc](https://docs.mews.com/connector-api/events/wh-general)
- No timestamp per event and no ordering statement on the page. [doc](https://docs.mews.com/connector-api/events/wh-general)

**Oracle OPERA Cloud (OHIP)**
- Two ways to consume business events, polling and streaming; Oracle recommends streaming. [doc](https://docs.oracle.com/en/industries/hospitality/integration-platform/ohipu/c_business_events.htm)
- Event fields: `metadata.offset`, `metadata.uniqueEventId`, `moduleName`, `eventName`, `primaryKey`, `hotelId`, `publisherId`, `actionInstanceId`, `timestamp`, and `detail[]` with `elementName`, `oldValue`, `newValue`, `scopeFrom`, `scopeTo`. The polling API omits `oldValue`. [doc](https://docs.oracle.com/en/industries/hospitality/integration-platform/ohipu/c_interpreting_the_event.htm)
- Timestamp example `2021-06-03 16:45:48.000`, no zone stated. [doc](https://docs.oracle.com/en/industries/hospitality/integration-platform/ohipu/c_interpreting_the_event.htm)
- Polling returns at most 20 events per call and removes them from the queue once fetched. [search](https://docs.oracle.com/en/cloud/paas/application-integration/hospitality-adapter/fetch-business-events-from-opera-cloud.html)
- Oracle ships a "resequencer" accelerator for business events, which suggests ordering is a known problem. [search](https://docs.oracle.com/en/industries/hospitality/enterprise-integrations/business-events/1.0/berug/c_understanding_business_events_resequencer_technical_accelerator.htm), [inference]

**Restaurant reservations**: OpenTable and SevenRooms keep partner documentation behind approval; Tock describes a real-time reservation webhook with JSON objects, not available on all plans. [3p](https://tock.zendesk.com/hc/en-us/articles/25447494175508-API-FAQ) No payload schema found. See section 4.

### 2.11 Airline and rail operations

**IATA AIDX**
- AIDX is the XML standard for exchanging flight data between airlines, airports and third parties. [search](https://www.iata.org/en/publications/info-data-exchange/)
- Flight status uses `IATA_AIDX_FlightLegNotifRQ`, which can hold one or more flight legs; times are UTC, some airlines add local times; operation times carry a qualifier (off-block, on-block) and a time type (scheduled, estimated, actual). [search](https://www.oag.com/hubfs/Inbound-Services/OAG-AIDX-Message-Types-and-Examples.pdf)
- Shape: each message restates the leg's current times. A delay is the gap between scheduled and estimated; "delay announced" is found by comparing with the previous message. [inference]
- Identity: flight leg (airline, number, origin date, airports). No passenger. Linking to customers needs the booking system. [inference]

**Rail: Darwin Push Port (UK)**
- XML push feed of schedule changes and running predictions; messages are gzip-compressed; offered over STOMP/ActiveMQ and Kafka. [search](https://wiki.openraildata.com/index.php/Darwin:Push_Port)
- Heartbeats every 60 seconds are reported by users. [3p](https://groups.google.com/g/openraildata-talk/c/iS0qxIuZkYk)

**Transit: GTFS Realtime**
- Protocol Buffers over HTTP GET (polled). A `FeedMessage` has a header and entities (`TripUpdate`, `VehiclePosition`, `Alert`). [doc](https://gtfs.org/documentation/realtime/reference/)
- `FULL_DATASET`: each fetch replaces all earlier realtime data; `DIFFERENTIAL` is unsupported. Timestamps are POSIX seconds UTC. [doc](https://gtfs.org/documentation/realtime/reference/)
- Shape: a pure snapshot. Delay and cancellation events exist only as differences between two fetches. [inference]

### 2.12 Billing and payments

**Stripe**
- Two payload formats, thin and snapshot; thin is recommended, and snapshot is the one that includes `previous_attributes`. [doc](https://docs.stripe.com/webhooks)
- "Stripe doesn't guarantee the delivery of events in the order that they're generated." Snapshot `created` is in seconds, so events can share a timestamp; Stripe says not to use it for ordering. [doc](https://docs.stripe.com/webhooks)
- Duplicates happen; sometimes two separate Event objects describe the same thing, to be matched on `data.object.id` plus `type`. [doc](https://docs.stripe.com/webhooks)
- Retries for up to three days in live mode. [doc](https://docs.stripe.com/webhooks)
- Also deliverable to Amazon EventBridge and Azure Event Grid. [doc](https://docs.stripe.com/webhooks)

**Adyen**
- Standard webhooks: top-level `live` and `notificationItems`, an array of `NotificationRequestItem` with `eventCode`, `eventDate` (ISO 8601 with offset), `success`, `originalReference`, `additionalData`. JSON webhooks carry one item; SOAP ones up to six. [doc](https://docs.adyen.com/development-resources/webhooks/webhook-types)
- Duplicates have the same `eventCode` and `pspReference`, while `eventDate` can differ; the latest should win. Acknowledge within 10 seconds or the item goes to a retry queue. [doc](https://docs.adyen.com/development-resources/webhooks/handle-webhook-events)
- Not every `eventCode` is a customer event (e.g. `REPORT_AVAILABLE`). [doc](https://docs.adyen.com/development-resources/webhooks/webhook-types)
- `live` and `success` are strings (`"true"`), not booleans. [memory]

### 2.13 E-mail and SMS

**SendGrid**
- The POST body is a JSON array of events (delivery: processed, dropped, delivered, deferred, bounce; engagement: open, click, spam report, unsubscribe). [doc](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event)
- `timestamp` is a UNIX timestamp; `sg_event_id` is for deduplication; custom arguments appear as extra top-level fields, which is how an order id travels with the event. [doc](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event)
- Retries for up to 24 hours. [doc](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/getting-started-event-webhook)
- Identity: recipient e-mail address only. [doc](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event)

**Mailgun**: one event per POST, as a JSON object with `signature` (`timestamp`, `token`, `signature`) and `event-data`. [search](https://documentation.mailgun.com/docs/mailgun/user-manual/webhooks/securing-webhooks) The HMAC covers timestamp and token, not `event-data`. [3p](https://hookdeck.com/webhooks/mailgun/verify)

**Twilio SMS**
- Status callbacks are form-encoded POSTs with `MessageSid`, `MessageStatus`, `ErrorCode`; "there is no guarantee that the status callback requests always arrive at your endpoint in the order they were sent". [doc](https://www.twilio.com/docs/messaging/guides/track-outbound-message-status)
- No general timestamp field; the only time value is `RawDlrDoneDate`, a carrier pass-through in `YYMMDDhhmm`. New properties are added without notice. [doc](https://www.twilio.com/docs/messaging/guides/track-outbound-message-status)

### 2.14 Warehouse tables

- **Snowflake streams** add `METADATA$ACTION` (INSERT or DELETE), `METADATA$ISUPDATE` and `METADATA$ROW_ID`; an update is a DELETE and INSERT pair; streams return the net change between two offsets, so a row inserted and deleted in between never appears. [doc](https://docs.snowflake.com/en/user-guide/streams-intro)
- **Databricks change data feed** adds `_change_type` (`insert`, `update_preimage`, `update_postimage`, `delete`), `_commit_version`, `_commit_timestamp`; readable as batch or stream. [doc](https://docs.databricks.com/aws/en/delta/delta-change-data-feed)
- **BigQuery (GA4 export as the public example of an event table)**: one row per event; `event_timestamp` in microseconds UTC; `event_date` as a string in the property's own time zone; `event_params` and `items` as repeated records; daily tables can change for up to three days after the day. [doc](https://support.google.com/analytics/answer/7029846?hl=en)
- Typical customer-built tables (three kinds, each a different shape) [inference]:
  - event tables: one row per event, already close to a signal;
  - accumulating snapshots: one row per order with one timestamp column per milestone, so one row gives several signals;
  - current-state dimensions: one row per entity, which needs diffing or a change stream.
- Latency is the load schedule, commonly hourly to daily; the load time is not the event time. [inference]

### 2.15 Event buses

- **CloudEvents 1.0**: required attributes `id`, `source`, `specversion`, `type`; optional `time` (RFC 3339), `subject`, `datacontenttype`, `dataschema`. `source` + `id` is unique per event and a re-sent duplicate may keep the same `id`. If the occurrence time is unknown, the producer may use another value such as the current time, so `time` is not always event time. In binary mode the attributes travel as message metadata and only the data is in the body. [doc](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md)
- **Avro or Protobuf on Kafka (Confluent wire format)**: byte 0 is a format version (0), bytes 1 to 4 a big-endian schema id, then for Protobuf a list of message indexes, then the data. The schema is fetched from the registry by id. [doc](https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/index.html)
- **Debezium**
  - Envelope: `before`, `after`, `source`, `op` (`c` create, `u` update, `d` delete, `r` snapshot read), `ts_ms`. [doc](https://debezium.io/documentation/reference/stable/connectors/mysql.html)
  - `before` depends on the table's `REPLICA IDENTITY` in PostgreSQL: with the default, updates and deletes carry only key columns. [doc](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
  - A delete is followed by a tombstone with the same key and a `null` value. [doc](https://debezium.io/documentation/reference/stable/connectors/mysql.html)
  - Time: `source.ts_ms` is when the change was made in the database, envelope `ts_ms` when the connector processed it. Column values use their own encodings (`DATE` as days since epoch, `DATETIME` as epoch milliseconds or microseconds depending on precision). [doc](https://debezium.io/documentation/reference/stable/connectors/mysql.html)
  - Duplicates: after repositioning or during blocking snapshots the connector emits events it has sent before. [doc](https://debezium.io/documentation/reference/stable/connectors/mysql.html)
- Business meaning is absent from CDC: the envelope says "row changed", and which column change counts as "shipped" is the mapping's decision. [inference]

### 2.16 Flat-file exports

- CSV: delimiter, quoting, encoding, byte-order mark, decimal separator and date format vary by exporting system and locale; there is no envelope and usually no event id. [inference]
- Fixed width: record-type prefix, header and trailer records with counts and totals, layout defined in a separate document. [inference]
- XML: IDoc XML, AIDX, Darwin (above).
- EDI: X12 and EDIFACT (section 2.6). Interchange envelopes batch many transactions, and a file can hold several interchanges. [memory]
- Delivery: SFTP or object storage on a schedule; the same file is often re-sent in full after a failure. [inference]

## 3. Cross-cutting

### 3.1 Shape classes a mapping layer must handle

IDs match the fixtures README.

| ID | Shape class | What the mapping needs | Systems (from section 2) |
|----|-------------|------------------------|--------------------------|
| A | Single self-describing event | Field paths and a type lookup | Zendesk, Stripe snapshot, Kisi, Toast, Dynamics business events, Mailgun, Twilio callbacks, OPERA streaming, CloudEvents |
| B | Batch of independent events | Iterate; per-item dedupe; do not trust array order | SendGrid, HubSpot (legacy array and journal files), Twilio Event Streams, Adyen `notificationItems`, Mews `Events`, OPC UA `Messages`, any CSV |
| C | Thin notification | A fetch step with credentials, or an explicit "needs fetch" result | Mews, Square `order.updated`, Stripe thin events, commercetools `PayloadNotIncluded`, Dataverse above 256 KB, Adobe Commerce |
| D | Parent with nested children | Iterate nested arrays or hierarchies and keep parent fields | Shopify orders, Toast orders, Lightspeed sales, IDoc, X12 856 and 214, IFTSTA, AIDX legs, DHL `events[]`, Salesforce `recordIds`, Avro arrays |
| E | Before/after change | Compare two images or read a changed-fields list; emit only on watched fields | Debezium, Salesforce CDC, Dataverse images, Snowflake streams, Databricks change feed, Zendesk `current`/`previous`, Stripe `previous_attributes`, OPERA `oldValue`/`newValue`, commercetools `oldOrderState` |
| F | Current-state snapshot | Stored previous state per object, keyed diff, first-seen policy | SAP OData, ServiceNow and Freshdesk polls, DHL and UPS tracking, GTFS Realtime, AIDX and Darwin forecasts, Debezium snapshot reads, dimension tables |
| G | Wide row with milestone columns | One signal per non-null timestamp column; dedupe on object + milestone | Accumulating-snapshot fact tables, ERP order status exports |
| H | Telemetry and counters | Rules: edge detection, thresholds, counter deltas, with state | Sparkplug metrics, OPC UA values, OCPP meter values, DEX counters |
| I | Needs context outside the message | Correlation store or lookup (schema registry, alias table, call/result pairing, HTTP headers, MQTT topic) | OCPP, Sparkplug aliases, Confluent Avro/Protobuf, Salesforce Pub/Sub Avro, Shopify headers, CloudEvents binary mode |
| J | Non-JSON text | Parsers for form encoding, XML, X12, EDIFACT, delimited, fixed width, DEX; JSON inside a form field | Twilio, Lightspeed, IDoc, AIDX, Darwin, X12, EDIFACT, Five9 CSV, POS logs, DEX |
| K | Binary frame | Decoder plus schema; gzip | Sparkplug B, GTFS Realtime, Kafka Avro/Protobuf, Salesforce Pub/Sub, OPC UA UADP, Darwin (gzip) |
| L | No event at all | "Zero signals" as a valid result; some need a side effect (resync) | Heartbeats (OCPP, Genesys, Darwin), OCPP results and errors, Debezium tombstones, Salesforce gap events, Sparkplug births, X12 997, SendGrid `processed`, Adyen report events, retries and duplicates |
| M | Customer-defined shape | Mapping written per customer; nothing reusable per vendor | Freshdesk and ServiceNow webhooks, Dynamics custom events, Five9 reports, warehouse tables, flat files |

Most real payloads are in two or three classes at once (a Lightspeed sale is J and D; a Sparkplug data message is K, H and I). [inference]

### 3.2 What "raw payload in, zero or more signals out" does not cover

| Need | Classes | Smallest addition |
|------|---------|-------------------|
| Transport metadata as input (HTTP headers, MQTT topic, Kafka key and headers, file name, receive time) | A, I, J | Store it with the raw payload and expose it to the mapping |
| Previous state per object | F, G, H, parts of E | A keyed state store the mapping can read and write |
| A second message | I | Correlation by key with a time window |
| A fetch | C | An enrichment step, or mark the raw record "needs fetch" and let Sync complete it |
| A decoder with external schema | K | Decode before mapping; schema registry and proto descriptors as config |
| A side effect instead of a signal | L (gap events) | A "resync requested" outcome |
| Per-source config | time zones, thresholds, code lists | Mapping parameters, not code |

All rows are [inference] from section 2.

### 3.3 Timestamp formats seen

| Format | Example | Where | Source |
|--------|---------|-------|--------|
| ISO 8601 with offset or `Z` | `2026-03-02T10:15:42+01:00` | Adyen, Zendesk, Square, Kisi, journal HubSpot | sections 2.12, 2.4, 2.7, 2.8, 2.3 |
| ISO 8601 without offset | `2026-03-02T19:31:00` | DHL parcel-de (being phased out) | section 2.6 |
| Space-separated, no zone | `2021-06-03 16:45:48.000` | OPERA, ServiceNow | sections 2.10, 2.4 |
| Epoch seconds | `1513299569` | SendGrid, Stripe, GTFS Realtime | sections 2.13, 2.12, 2.11 |
| Epoch milliseconds | | Salesforce `commitTimestamp`, Debezium `ts_ms`, Sparkplug | sections 2.3, 2.15, 2.9 |
| Epoch microseconds | | Debezium `DATETIME` columns, GA4 `event_timestamp` | sections 2.15, 2.14 |
| `/Date(ms)/`, optionally with offset | `/Date(1506409448000-0700)/` | OData v2, Dataverse | section 2.2 |
| RFC 2822 | `Mon, 02 Mar 2026 17:14:55 +0000` | Twilio Voice | section 2.5 |
| Compact date and time in separate fields, zone by code | `20121127*1210*LT` | X12, IDoc, EDIFACT | sections 2.6, 2.2 |
| `YYMMDDhhmm`, zone unknown | | Twilio `RawDlrDoneDate` | section 2.13 |
| Date string in a business time zone next to a UTC timestamp | | GA4 `event_date`, POS business date | section 2.14 |
| No timestamp | | Twilio SMS callback, Mews webhook, Freshdesk webhook unless templated, DEX audit data | sections 2.13, 2.10, 2.4, 2.8 |

Three different times are often present and are easy to confuse: when it happened, when the source recorded or sent it, and when a pipeline loaded it (Sparkplug metric vs payload timestamp; Debezium column value vs `source.ts_ms` vs `ts_ms`; warehouse `_commit_timestamp`). Sources in sections 2.9, 2.15, 2.14.

### 3.4 Ordering and duplicates

| System | Ordering | Dedupe key | Source |
|--------|----------|------------|--------|
| Shopify | Not guaranteed | `X-Shopify-Webhook-Id` header | 2.1 |
| commercetools | Not guaranteed | `resource.id` + `sequenceNumber` | 2.1 |
| Stripe | Not guaranteed; `created` not usable | event `id`; also object id + type | 2.12 |
| Square | Not guaranteed | `event_id` | 2.7 |
| Toast | Not stated | event `guid` | 2.7 |
| HubSpot | Not guaranteed | `eventId` is not unique: combine with portal, subscription, object and time | 2.3 |
| Dynamics F&O | Not guaranteed | `ControlNumber` | 2.2 |
| Adyen | Check `eventDate` | `pspReference` + `eventCode`, latest wins | 2.12 |
| Twilio | Not guaranteed | `CallSid` + `SequenceNumber` | 2.5 |
| SendGrid | Not stated | `sg_event_id` | 2.13 |
| Salesforce CDC | `transactionKey` + `sequenceNumber` inside a transaction | replay id is not guaranteed unique | 2.3 |
| Debezium | Log order per key; replays after restart | source position (LSN) + key | 2.15 |
| CloudEvents | Not defined | `source` + `id` | 2.15 |
| Kisi | Not stated; duplicates possible | `uuid` | 2.8 |
| Files, polled APIs, snapshots | None | Must be built: object id + state or milestone + time | [inference] |

### 3.5 Identity

| Identifier of the customer | Systems |
|----------------------------|---------|
| Vendor-internal customer id | Shopify, Stripe, Zendesk (`requester_id`), Lightspeed, ERP (zero-padded) |
| E-mail address | SendGrid, Mailgun, Toast, Freshdesk templates |
| Phone number | Twilio, Genesys, Five9 |
| Token or credential | OCPP `idTag`, access-control user or link |
| Profile id local to one property or tenant | OPERA, Mews |
| None in the message | CDC updates with changed fields only, thin webhooks, carrier tracking, flight and train status, vending, telemetry |

The last row is the largest group. For those, the customer is reached through the business object (order, parcel, booking, flight). Rows are [inference] from section 2.

### 3.6 Latency classes

| Class | Typical | Systems |
|-------|---------|---------|
| Seconds | Webhooks, streams | Square says "well under 60 seconds" ([doc](https://developer.squareup.com/docs/webhooks/overview)); most webhook vendors give no figure |
| Seconds to minutes, with retries stretching to hours or days | Failed deliveries | Shopify 4 hours, Square and SendGrid 24 hours, commercetools and Lightspeed 48 hours, Stripe 3 days (sources in section 2) |
| Minutes to hours | Polled APIs under rate limits | DHL entry tier, Freshdesk page caps (section 2) |
| Hours to a day | Files, EDI batches, warehouse loads, vending readouts | [inference] |
| Late by design | Buffered telemetry, late-arriving rows | Sparkplug `is_historical`, GA4 tables changing for three days (sections 2.9, 2.14) |

## 4. Could not find or verify

| Item | Status |
|------|--------|
| Salesforce developer docs | Direct fetch returned 403; claims come from search summaries of the vendor pages |
| Genesys Cloud developer centre | Pages render only with JavaScript; envelope and limits come from forum posts; conversation detail record layout not confirmed |
| Five9 | No public reference for call log columns, time zones or the report web services found; the CSV fixture's column names are a guess |
| UPS Tracking API | Official field formats not confirmed; third-party samples disagree with each other |
| DHL API reference | Portal rejected the request; details come from DHL support articles through search |
| X12 | The standard is licensed; layouts come from partner implementation guides; status code meanings (`AF`, `D1`, `X1`) not confirmed |
| UN/EDIFACT IFTSTA | UNECE directory returned 403; segment order and status code meanings are from memory |
| SAP IDoc | SAP Help pages are not machine-readable; only the control and data record structure names were confirmed; `DELVRY07` segment names in the fixture are from memory |
| SAP S/4HANA OData entity fields | Only the OData v2 wire format was confirmed, not the sales order API fields |
| Dynamics business event payload example | Field names other than control number, event id and legal entity are from memory |
| HubSpot legacy webhook limits | Batch size, retry count and concurrency not confirmed from HubSpot's own page |
| Adobe Commerce | Payload format, ordering and latency not on the page read |
| OCPP | Specification is a download from the Open Charge Alliance and was not read; frame layout confirmed only by secondary sources |
| Sparkplug specification text | Only the protobuf definition was read; alias rules and `seq` rules are from memory |
| OPC UA PubSub JSON field list | Reference site returned fragments only |
| KONE and other elevator APIs | Marketing pages only, no payload schema |
| Ticket machines, kiosks | No public payload documentation found for any vendor |
| NCR Voyix | No public payload documentation found |
| Restaurant reservation systems | OpenTable and SevenRooms documentation is partner-gated; no payload schema found |
| OPERA polling payload and retention period | Sample not readable; retention figure not found |
| Darwin Push Port schema | Wiki returned 403; element and attribute names in the fixture are from memory |
| IATA AIDX | Implementation guide PDFs not read; element names come from a search summary of the OAG guide |
| Mailgun retry schedule, SendGrid batching limits | Not found on the pages read |
| Avro and Protobuf conventions for event time on Kafka | No standard; each producer decides |

## 5. Sources

Vendor and standards pages read this session:

- Shopify: https://shopify.dev/docs/apps/build/webhooks, https://shopify.dev/docs/apps/build/webhooks/troubleshooting-webhooks
- commercetools: https://docs.commercetools.com/api/projects/subscriptions, https://docs.commercetools.com/api/projects/messages
- Adobe Commerce: https://developer.adobe.com/commerce/extensibility/events/
- OData v2 JSON: https://www.odata.org/documentation/odata-version-2-0/json-format/
- Microsoft: https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/business-events/home-page, https://learn.microsoft.com/en-us/power-apps/developer/data-platform/use-webhooks
- HubSpot: https://developers.hubspot.com/docs/api/webhooks
- Zendesk: https://developer.zendesk.com/api-reference/webhooks/event-types/ticket-events/
- Freshdesk: https://developers.freshdesk.com/api/
- Twilio: https://www.twilio.com/docs/voice/api/call-resource, https://www.twilio.com/docs/messaging/guides/track-outbound-message-status, https://www.twilio.com/docs/events/webhook-quickstart
- SendGrid: https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event, https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/getting-started-event-webhook
- Square: https://developer.squareup.com/docs/webhooks/overview, https://developer.squareup.com/reference/square/orders-api/webhooks/order.updated
- Lightspeed: https://x-series-api.lightspeedhq.com/docs/webhooks
- Kisi: https://docs.kisi.io/platform/apis/webhooks/track_unlocks
- Sparkplug B protobuf: https://raw.githubusercontent.com/eclipse-tahu/tahu/master/sparkplug_b/sparkplug_b.proto
- Mews: https://docs.mews.com/connector-api/events/wh-general
- Oracle OPERA: https://docs.oracle.com/en/industries/hospitality/integration-platform/ohipu/c_business_events.htm, https://docs.oracle.com/en/industries/hospitality/integration-platform/ohipu/c_interpreting_the_event.htm
- GTFS Realtime: https://gtfs.org/documentation/realtime/reference/
- Stripe: https://docs.stripe.com/webhooks
- Adyen: https://docs.adyen.com/development-resources/webhooks/webhook-types, https://docs.adyen.com/development-resources/webhooks/handle-webhook-events
- Snowflake: https://docs.snowflake.com/en/user-guide/streams-intro
- Databricks: https://docs.databricks.com/aws/en/delta/delta-change-data-feed
- Google Analytics BigQuery export: https://support.google.com/analytics/answer/7029846?hl=en
- CloudEvents: https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md
- Confluent wire format: https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/index.html
- Debezium: https://debezium.io/documentation/reference/stable/connectors/postgresql.html, https://debezium.io/documentation/reference/stable/connectors/mysql.html

Pages that could not be fetched and third-party sources are linked inline with their tag.
