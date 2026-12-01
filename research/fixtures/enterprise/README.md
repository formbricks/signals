# Enterprise system fixtures (ENG-7632)

Synthetic payloads shaped after public vendor documentation, for testing the Signals mapping layer.
Findings and sources: [`../../enterprise-system-shapes.md`](../../enterprise-system-shapes.md).

- All data is invented. People are `Test Customer-NNNN`, companies are `Example ...`, e-mail uses `example.com`,
  phone numbers use the `555-01xx` range, carrier and airline codes (`XMPL`, `XQ`) are made up.
- Signatures, HMACs and checksums (`X-Shopify-Hmac-Sha256`, Mailgun `signature`, DEX `G85`) are placeholders and do not verify.
- **Fidelity** column: `doc` = field names and envelope checked against the vendor page this session; `partial` = envelope
  checked, inner fields from memory; `memory` = shaped from general knowledge of the format, doc page could not be read
  (see "Could not verify" in the findings). Treat `memory` fixtures as shape tests, not as schema references.
- Expected signals are the answer key. `occurred_at` is UTC. Where a file has no time zone, the answer assumes the
  **mapping config** named in the row; that assumption is part of the test.
- "Intent" is the mapping the answer key assumes (e.g. "one signal per line item"). Another intent gives another count.

## Shape classes

| ID | Shape class | One-line test |
|----|-------------|---------------|
| A | Single self-describing event | One message, one signal, all fields present |
| B | Batch of independent events | Top-level (or wrapped) array; several signals; order in the array is not time order |
| C | Thin notification | Carries an id and a type only; the mapping must fetch, or emit nothing |
| D | Parent with nested children | One message fans out to several signals (line items, parcels, legs, status history) |
| E | Before/after change | CDC or field diff; signal exists only if a watched field changed |
| F | Current-state snapshot | No event inside; diff against the previously seen state |
| G | Wide row with milestone columns | One row, one signal per non-null timestamp column |
| H | Telemetry and counters | Samples or cumulative totals; signal comes from a rule (edge, threshold, delta) |
| I | Needs context outside the message | Call/result pairing, alias tables, schema registry, earlier messages |
| J | Non-JSON text | Form-encoded, XML, X12, EDIFACT, CSV, fixed width, DEX |
| K | Binary frame | Protobuf, Avro with wire header |
| L | No event at all | Heartbeat, ack, tombstone, gap marker, birth, retry duplicate |
| M | Customer-defined shape | No vendor schema; the customer wrote the template or the table |

## Files

Columns: file · imitates · shaped after · classes · fidelity · expected signals.

### Commerce and order management

| File | Imitates | Doc | Classes | Fidelity | Expected signals |
|------|----------|-----|---------|----------|------------------|
| `shopify/orders-create.json` (+ `orders-create.headers.txt`) | Shopify `orders/create` webhook body and headers | https://shopify.dev/docs/apps/build/webhooks | A, D | partial (headers doc; body fields memory) | Intent: one per order, one per line item. **3 signals**, all `occurred_at 2026-03-02T09:15:42Z` (`created_at`, offset +01:00): `order.placed` objects `order:5550001234567`, actor `customer:7770001112223`; `order_item.purchased` ×2 objects `order:5550001234567` + `line_item:9990000000001` / `line_item:9990000000002`. Dedupe key: header `X-Shopify-Webhook-Id`. |
| `commercetools/order-state-changed.json` | commercetools Subscription delivery, `OrderStateChanged` message | https://docs.commercetools.com/api/projects/subscriptions | A, E | partial | **1**: `order.cancelled`, `order:6f2a1c9d-7e3b-4a55-b0c1-9d8e7f6a5b4c` (number `EO-10427`), `2026-03-02T11:02:13.417Z`. No customer in the message. Dedupe: `resource.id` + `sequenceNumber`. |
| `commercetools/payload-not-included.json` | Same, payload over queue size limit | https://docs.commercetools.com/api/projects/messages | C | partial | **0 signals** from the message alone. Correct behaviour: fetch message `9d1e2f3a-...` by id, or report "needs fetch". Must not emit an empty `order.placed`. |
| `square/order-updated.json` | Square `order.updated` webhook | https://developer.squareup.com/reference/square/orders-api/webhooks/order.updated | C | doc | **1**: `order.completed`, `order:eA3vssLHKJrv9H0IdJCM3gNqfdcZY`, `2026-03-02T18:03:21.901Z` (`updated_at`, not `created_at` of the event). No actor and no items without `RetrieveOrder`. Dedupe: `event_id`. |
| `toast/order-updated.json` | Toast orders webhook | https://doc.toasttab.com/doc/devguide/devOrdersWebhookRef.html | A, D | partial (envelope from doc summary; `details.order` memory) | Intent: one per order. **1**: `order.paid`, `order:0d1e2f3a-0000-4b5c-8d6e-7f8091a2b3c4`, actor e-mail `test.customer.0417@example.com`, `2026-03-02T18:03:20Z` (`closedDate`, offset written `+0000`). Dedupe: `guid`. |
| `lightspeed/sale-update.form.txt` | Lightspeed Retail (X-Series) `sale.update` webhook | https://x-series-api.lightspeedhq.com/docs/webhooks | J, D | partial (encoding doc; sale fields memory) | Body is form-encoded; field `payload` holds JSON. **1**: `sale.completed`, `sale:0af7b240-abc5-11ed-f584-0a0b0c0d0417`, actor `customer:0af7b240-aba0-11ed-f584-0a0b0c0d0001`, `2026-03-02T18:03:20Z`. |

### ERP

| File | Imitates | Doc | Classes | Fidelity | Expected signals |
|------|----------|-----|---------|----------|------------------|
| `sap-idoc/delvry07-shpcon.xml` | SAP IDoc XML, type `DELVRY07`, message `SHPCON` | https://learn.microsoft.com/en-us/biztalk/adapters-and-accelerators/adapter-sap/message-schemas-for-idoc-operations | J, D | memory (only `EDI_DC40` control record confirmed) | Intent: one per delivery, one per item. **3**, all `2026-03-02T09:12:00Z` (`E1EDT13` `QUALF=006` `ISDD`+`ISDZ` = 10:12:00 in `TZONE_BEG=CET`; not `CREDAT`/`CRETIM`): `delivery.goods_issued` objects `delivery:0080004711`, `order:0000123456`, actor `customer:0000104217`; `delivery_item.goods_issued` ×2 for `POSNR 000010`, `000020`. Dedupe: `DOCNUM`. |
| `sap-odata/sales-orders-page.json` with `sales-orders-previous-state.json` | SAP OData v2 collection page (`d.results`, `__next`) | https://www.odata.org/documentation/odata-version-2-0/json-format/ | F | partial (wrapper and `/Date()/` doc; entity fields memory) | Diff against the previous state. **2**: `sales_order.delivery_completed`, `sales_order:123456`, actor `customer:104217`, `2026-03-02T10:12:05Z`; `sales_order.created`, `sales_order:123457`, actor `customer:104388`, `2026-03-02T10:03:10Z`. Must follow `__next` before advancing the cursor. Without the previous-state file: 0 or 2 "first seen" signals, by config. |
| `dynamics365/business-event-sales-order-confirmed.json` | Dynamics 365 Finance & Operations business event | https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/business-events/home-page | A | memory (only `ControlNumber`, business event id, legal entity confirmed) | **1**: `sales_order.confirmed`, `sales_order:SO-000123456`, actor `customer:C-104217`, `2026-03-02T09:16:05Z` (`/Date(ms)/`). Dedupe: `ControlNumber`. |
| `dynamics365/dataverse-incident-update.json` | Dataverse webhook body (`RemoteExecutionContext`) | https://learn.microsoft.com/en-us/power-apps/developer/data-platform/use-webhooks | E | doc (structure); attribute values invented | **1**: `case.resolved` (`statecode` 0 → 1 between `PreEntityImages` and `PostEntityImages`), `case:6d81597f-0f9f-4711-8122-000d3aa2331c`, actor `contact:0a0b0c0d-1111-4222-8333-444455556666`, `2026-03-02T15:42:10Z` (`modifiedon`). Key/value arrays, not objects. |

### CRM and helpdesk

| File | Imitates | Doc | Classes | Fidelity | Expected signals |
|------|----------|-----|---------|----------|------------------|
| `salesforce/cdc-case-update.json` | Salesforce Change Data Capture event (JSON form) | https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_event_fields_header.htm | E, D | partial (header fields from doc via search; wrapper memory) | One event, two records. **2**: `case.closed` for `case:500XX0000000001AAA` and `case:500XX0000000002AAA`, both `2026-03-02T16:20:31Z` (`commitTimestamp`, ms). No customer: only changed fields are sent. |
| `salesforce/cdc-gap-overflow.json` | Salesforce CDC gap event | same | L | partial | **0 signals**. Correct behaviour: flag "resync Case from the API". |
| `hubspot/webhook-batch.json` | HubSpot legacy (v3) webhook delivery | https://developers.hubspot.com/docs/api-reference/legacy/webhooks/guide | B, L | memory (field list via third-party summary) | 3 array items, the third is a retry of the first (`attemptNumber` 1). **2**: `deal.won`, `deal:880012345`, `2026-03-02T13:05:10.417Z`; `contact.created`, `contact:440098765`, `2026-03-02T13:04:58.002Z`. Array is not in time order. Epoch milliseconds. |
| `zendesk/ticket-status-changed.json` | Zendesk ticket event webhook | https://developer.zendesk.com/api-reference/webhooks/event-types/ticket-events/ | A, E | doc | **1**: `ticket.solved`, `ticket:4711`, actor `user:900417` (`detail.requester_id`), `2026-03-02T14:11:09.827Z` (nanosecond precision in source). |
| `freshdesk/automation-webhook.json` | Freshdesk automation-rule webhook with a customer-written body | https://support.freshdesk.com/support/solutions/articles/132589 | M | memory | Config: account time zone `Europe/Berlin`. **1**: `ticket.resolved`, `ticket:INC-2093`, `order:EO-10431`, actor e-mail `test.customer.0388@example.com`, `2026-03-02T14:11:00Z` (from `March 2 2026 at 03:11 PM`). No event id: dedupe on ticket + status + time. |
| `servicenow/incident-table-page.json` with `incident-previous-state.json` | ServiceNow Table API result page | https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html | F | memory | Config: values are UTC. **2**: `incident.resolved`, `incident:INC0010427`, actor `user:5137153cc611227c000bbd1bd8cd2007`, `2026-03-02T14:11:09Z`; `incident.opened`, `incident:INC0010431`, actor `user:62826bf03710200044e0bfc8bcbe5df1`, `2026-03-02T13:55:41Z`. All values are strings, `state` is a code. |

### Contact centre, telephony, messaging

| File | Imitates | Doc | Classes | Fidelity | Expected signals |
|------|----------|-----|---------|----------|------------------|
| `genesys/conversation-customer-end.json` | Genesys Cloud notification, topic `v2.detail.events.conversation.{id}.customer.end` | https://developer.genesys.cloud/notificationsalerts/notifications/ | A | memory | **1**: `call.ended`, `conversation:b1d5c1a0-3b7e-4c11-9f00-aa11bb22cc33`, actor phone `+15550100417`, `2026-03-02T17:14:55.120Z`. |
| `genesys/channel-heartbeat.json` | Genesys WebSocket heartbeat on `channel.metadata` | https://developer.genesys.cloud/forum/t/will-websocket-connection-closes-automatically/22831 | L | partial (forum) | **0 signals**. |
| `twilio/voice-status-callback.form.txt` | Twilio Voice `StatusCallback` | https://www.twilio.com/docs/voice/api/call-resource | J, A | doc | **1**: `call.completed`, `call:CA00000000000000000000000000000417`, actor phone `+15550100417`, `2026-03-02T17:14:55Z` (RFC 2822 `Timestamp`). |
| `twilio/sms-status-callback.form.txt` | Twilio Messaging status callback | https://www.twilio.com/docs/messaging/guides/track-outbound-message-status | J, A | doc | **1**: `sms.delivered`, `message:SM00000000000000000000000000000417`. **No usable timestamp**: `occurred_at` = receive time, marked as such; `RawDlrDoneDate` (`YYMMDDhhmm`, no zone) stays a property. |
| `twilio/event-streams-batch.json` | Twilio Event Streams webhook sink | https://www.twilio.com/docs/events/webhook-quickstart | B | partial (array of CloudEvents doc; `data` fields memory) | **2**: `sms.delivered`, `message:SM...0417`, `2026-03-02T10:16:03Z`; `sms.failed`, `message:SM...0388`, `2026-03-02T10:16:04Z`. Same delivery as the previous file through a second path: dedupe on message + status. |
| `five9/call-log.csv` | Five9 call log report exported as CSV | https://cxbracket.five9.com/sites/default/files/2023-09/Data_Sheet_Five9_Reporting.PDF | J, B, M | memory (column names not confirmed) | Config: time zone `America/Los_Angeles`. Row 3 repeats row 1. **2**: `call.completed`, `call:300000000417`, actor phone `5550100417`, `2026-03-02T17:09:37Z`; `call.abandoned`, `call:300000000418`, actor phone `5550100388`, `2026-03-02T17:12:02Z`. |
| `sendgrid/events-batch.json` | SendGrid Event Webhook POST | https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event | B | doc | Intent: skip `processed`. **3**: `email.delivered`, `email:14c5d75ce93.dfd.64b469...`, `order:EO-10427`, `2026-03-02T09:16:04Z`; `email.bounced`, `order:EO-10431`, `2026-03-02T09:16:05Z`; `email.opened`, `order:EO-10427`, `2026-03-02T09:41:30Z`, property `machine_open=true`. Actor is the `email` field. Epoch seconds. Dedupe: `sg_event_id`. |
| `mailgun/delivered.json` | Mailgun webhook | https://documentation.mailgun.com/docs/mailgun/user-manual/webhooks/securing-webhooks | A | partial (`signature` + `event-data` doc; inner fields memory) | **1**: `email.delivered`, `email:20260302091602.1.0A1B2C3D4E5F6071@mg.example.com`, `order:EO-10427`, `2026-03-02T09:16:05.521Z` (float epoch seconds in `event-data.timestamp`, not `signature.timestamp`). |

### Logistics

| File | Imitates | Doc | Classes | Fidelity | Expected signals |
|------|----------|-----|---------|----------|------------------|
| `dhl/tracking-poll-1.json` | DHL Shipment Tracking (unified) response | https://developer.dhl.com/api-reference/shipment-tracking | F, D | partial (via DHL support articles) | Config: zone `Europe/Berlin` for offset-less times. **2**: `shipment.announced`, `shipment:00340434161094000417`, `order:EO-10427`, `2026-03-02T09:20:00Z`; `shipment.in_transit`, `2026-03-02T18:31:00Z` (source `2026-03-02T19:31:00`, no offset). |
| `dhl/tracking-poll-2.json` | Same shipment polled later | same | F, D | partial | After poll 1: **2 new**: `shipment.out_for_delivery`, `2026-03-03T06:58:00Z`; `shipment.delivered`, `2026-03-03T10:42:00Z`. The two older events are repeated in the response and must not be emitted again. Events are newest first. |
| `x12/214-shipment-status.edi` | X12 004010 214 carrier shipment status | https://stedi.com/app/guides/view/radiant-logistics/214/01HD1FD7EHHVCWY5HZ5814P2PP | J, D | partial (segment layout from guides; code meanings memory) | Time code `LT` = local time at the `MS1` city. **2**: `shipment.departed_pickup` (`AT7*AF`), `shipment:PRO0004711`, `order:EO-10427`, `2026-03-02T13:45:00Z` (08:45 Columbus OH); `shipment.delivered` (`AT7*D1`), `2026-03-02T19:32:00Z` (14:32 Pittsburgh PA). Dedupe: ISA + GS + ST control numbers. |
| `x12/856-ship-notice.edi` | X12 004010 856 advance ship notice | https://stedi.com/app/guides/view/radiant-logistics/214/01HD1FD7EHHVCWY5HZ5814P2PP (same envelope rules) | J, D | memory | Intent: one per shipment, one per item. **3**, all `2026-03-02T13:45:00Z` (`DTM*011*20260302*0845*ET`): `shipment.shipped`, `shipment:SHP0004711`, `order:EO-10427`, actor `customer:104217`; `order_item.shipped` ×2 (`XMP-BOOT-42` qty 1, `XMP-SOCK-M` qty 2). HL parent pointers give the hierarchy. |
| `x12/997-functional-ack.edi` | X12 997 functional acknowledgement | same | L | memory | **0 signals**. |
| `edifact/iftsta-status.edi` | UN/EDIFACT IFTSTA D.01B status report | https://service.unece.org/trade/untdid/d01b/trmd/iftsta_c.htm | J, D | memory (page returned 403) | Config: zone `Europe/Berlin`; status codes 13 = collected, 21 = delivered (code meanings not confirmed). **2**: `shipment.collected`, `shipment:00340434161094000417`, `order:EO-10427`, `2026-03-02T09:15:00Z`; `shipment.delivered`, `shipment:00340434161094000388`, `order:EO-10431`, `2026-03-02T09:42:00Z`. `DTM+137` is the message date, not the event. |

### Devices, machines, access

| File | Imitates | Doc | Classes | Fidelity | Expected signals |
|------|----------|-----|---------|----------|------------------|
| `sparkplug/tvm-07-messages.jsonl` (+ `.decoded.json`) | MQTT Sparkplug B, a ticket machine behind an edge node; topic plus protobuf payload as hex and base64 | https://raw.githubusercontent.com/eclipse-tahu/tahu/master/sparkplug_b/sparkplug_b.proto | K, H, I, L | doc (field numbers from the proto; bytes parse back with a wire-format reader) | DBIRTH: 0 signals, it defines aliases 1 to 5. DDATA carries aliases only. **3**: `ticket.sold`, `ticket_machine:TVM-07`, `transaction:TX-0000417`, `2026-03-02T07:41:12Z` (metric timestamp, not payload timestamp); `machine.fault_raised` (code 17), `2026-03-02T08:03:47Z`; `machine.fault_cleared`, `2026-03-02T08:19:30Z`. `seq` 3 (paper level 43 %) gives nothing. |
| `opcua/pubsub-networkmessage.json` | OPC UA PubSub JSON `ua-data` NetworkMessage | https://reference.opcfoundation.org/Core/Part14/v105/docs/7.2 | B, H | memory | Rule: `FaultCode` ≠ 0. **1**: `escalator.fault_raised` (code 204), `escalator:E3`, `2026-03-02T06:02:11.031Z` (`SourceTimestamp`). E4 and temperatures give nothing. |
| `ocpp/cp-0417-session.frames.jsonl` | OCPP 1.6-J WebSocket frames in both directions for one charge point | https://www.openchargealliance.org/ | I, L, H | memory (frame layout confirmed by secondary sources) | **3**: `charging_session.started`, `charging_session:88417`, `connector:CP-0417/1`, actor `id_tag:04A1B2C3D4E5F6`, `2026-03-02T08:00:41Z` (the `transactionId` is only in the CALLRESULT with the same unique id `1003`); `charger.fault_raised` (`GroundFailure`), `2026-03-02T08:21:07Z`; `charging_session.stopped`, 4680 Wh, reason `EmergencyStop`, `2026-03-02T08:21:09Z`. Heartbeat, CALLRESULT, CALLERROR and MeterValues frames give nothing. |
| `vending-dex/readout-2026-03-02.dex.txt`, `readout-2026-03-03.dex.txt` | Vending machine DEX / EVA-DTS audit readouts | https://en.wikipedia.org/wiki/DEX_(protocol) | J, H, F | memory (record ids from general knowledge, layout simplified) | One file alone: **0**. Diff of the two: **2**: `vending.sales_recorded`, `vending_machine:XMP000417`, product 11 quantity 2; product 12 quantity 3. Counters are cumulative since installation. The files carry no clock: `occurred_at` = collection time of the second readout, marked as an upper bound. |
| `kisi/lock-unlock-denied.json` | Kisi event webhook `lock.unlock` | https://docs.kisi.io/platform/apis/webhooks/track_unlocks | A | doc | **1**: `access.denied` (`success=false`), `lock:31001`, actor `user:900417`, `2026-03-02T05:41:17Z`. Same `type` is used for granted and denied. |
| `gtfs-rt/feed-0730.pb.hex`, `feed-0731.pb.hex` (+ `.decoded.json`) | GTFS Realtime `FeedMessage` (protobuf), two consecutive polls | https://gtfs.org/documentation/realtime/reference/ | K, F | doc (built and re-parsed with the official bindings) | Rule: delay ≥ 300 s. First feed alone: **0**. Second after first: **2**, both `2026-03-02T07:31:00Z` (feed header timestamp = first seen): `trip.delayed`, `trip:T-881`, 420 s at `S-CENTRAL`; `trip.cancelled`, `trip:T-902`. |

### Travel and hospitality

| File | Imitates | Doc | Classes | Fidelity | Expected signals |
|------|----------|-----|---------|----------|------------------|
| `mews/general-webhook.json` | Mews Connector API general webhook | https://docs.mews.com/connector-api/events/wh-general | C, B | doc | **0 signals** from the message alone. Fetch list: reservation `bfee2c44-...` once, customer `794dbb77-...` once (Added and Updated arrive together). No timestamp in the message. |
| `opera-ohip/business-event-checkin.json` | Oracle OPERA Cloud business event, streaming form | https://docs.oracle.com/en/industries/hospitality/integration-platform/ohipu/c_interpreting_the_event.htm | A, E | partial (field names doc; GraphQL wrapper memory) | Config: hotel zone `Europe/Vienna`. **1**: `reservation.checked_in`, `reservation:5104417`, `hotel:XMPVIE`, actor `profile:771204`, `2026-03-02T15:45:48Z` (source `2026-03-02 16:45:48.000`, no zone). Dedupe: `metadata.uniqueEventId`. |
| `aidx/flightleg-notif.xml` | IATA AIDX `IATA_AIDX_FlightLegNotifRQ` | https://www.oag.com/hubfs/Inbound-Services/OAG-AIDX-Message-Types-and-Examples.pdf | J, D, F | memory (element names via search summary) | Two legs. **2**: `flight.delayed`, `flight:XQ417/2026-03-02/XAA`, 45 min (EST 07:50Z vs SCT 07:05Z), `occurred_at 2026-03-02T06:41:10Z` (message `TimeStamp`: when the delay became known); `flight.arrived`, `flight:XQ388/2026-03-02/XCC`, `2026-03-02T06:38:00Z` (ACT on-block). |
| `darwin/ts-forecast.xml` | UK Darwin Push Port train status (sent gzip-compressed) | https://wiki.openraildata.com/index.php/Darwin:Push_Port | J, D, F | memory (page returned 403) | Intent: one per location, rule: delay ≥ 5 min. **2**, both `occurred_at 2026-04-06T08:14:07.417Z` (`Pport/@ts`, +01:00): `train.delayed`, `train:202604067100417`, `XMPLCEN`, 6 min, expected arrival `2026-04-06T08:26:00Z`; `XMPLEST`, 6 min, expected arrival `2026-04-06T23:04:00Z` (source `00:04`, clock time without date, past midnight, British Summer Time). |

### Billing and payments

| File | Imitates | Doc | Classes | Fidelity | Expected signals |
|------|----------|-----|---------|----------|------------------|
| `stripe/invoice-payment-failed.json` | Stripe snapshot event | https://docs.stripe.com/webhooks | A, E | partial (event wrapper doc; invoice fields memory) | **1**: `invoice.payment_failed`, `invoice:in_1Qx0000000000000000b0417`, `subscription:sub_1Qx0000000000000000c0417`, actor `customer:cus_Rx0000000a0417`, `2026-03-02T03:00:14Z` (`created`, epoch seconds). Dedupe: event `id`. |
| `adyen/authorisation-refused.json` | Adyen standard webhook | https://docs.adyen.com/development-resources/webhooks/webhook-types | A, B | partial (wrapper doc; string booleans memory) | **1**: `payment.refused`, `payment:XMPL0000000388AA`, `order:EO-10431`, actor `shopper:104388`, `2026-03-02T10:03:12Z`. `success` and `live` are the strings `"false"` / `"true"`. Dedupe: `pspReference` + `eventCode`. |

### Warehouse, CDC, event bus, flat files

| File | Imitates | Doc | Classes | Fidelity | Expected signals |
|------|----------|-----|---------|----------|------------------|
| `warehouse/fct_order_milestones.csv` | Accumulating-snapshot fact table exported from a warehouse | none (customer-defined) | G, M | n/a | **12**: per non-null column `order.placed`, `order.payment_captured`, `order.picked`, `order.shipped`, `order.delivered`, `order.return_requested`. EO-10427: 5 (09:15:42Z, 09:15:44Z, 09:58:03Z, 12:45:00Z on 03-02; 10:42:00Z on 03-03). EO-10431: 1 (`2026-03-02T10:03:10Z`). EO-10390: 6 (02-27 15:20:00Z, 15:20:03Z, 16:01:00Z; 02-28 08:10:00Z; 03-01 11:05:00Z; 03-03 19:30:00Z). Re-reading the table must not repeat them: dedupe on order + milestone. |
| `warehouse/snowflake-stream-orders.csv` | Rows read from a Snowflake stream | https://docs.snowflake.com/en/user-guide/streams-intro | E | doc (metadata columns) | Config: `TIMESTAMP_NTZ` is UTC. **2**: `order.shipped`, `order:EO-10427`, `2026-03-02T12:45:00Z` (DELETE + INSERT pair with `ISUPDATE=TRUE`, same `ROW_ID`); `order.placed`, `order:EO-10440`, `2026-03-02T12:50:11Z`. The lone DELETE (EO-10102) is a purge: 0. |
| `warehouse/databricks-cdf-tickets.ndjson` | Delta Lake change data feed rows | https://docs.databricks.com/aws/en/delta/delta-change-data-feed | E | doc (change columns) | **2**: `ticket.solved`, `ticket:T-4711`, actor `customer:104217`, `2026-03-02T14:11:09Z`; `ticket.opened`, `ticket:T-4712`, actor `customer:104388`, `2026-03-02T13:55:41Z`. Version 813 changes no watched field: 0. `_commit_timestamp` is load time, not event time. |
| `debezium/orders-update.json` | Debezium change event (key + value, schemas off) | https://debezium.io/documentation/reference/stable/connectors/postgresql.html | E | doc (envelope) | **1**: `order.shipped`, `order:EO-10427`, actor `customer:104217`, `2026-03-02T12:45:00Z` (`after.updated_at`, epoch **micro**seconds; `ts_ms` values are capture times). |
| `debezium/orders-update-no-status-change.json` | Same, update that touches no watched column | same | E, L | doc | **0 signals**. |
| `debezium/orders-delete-then-tombstone.json` | Delete event followed by a tombstone (`value: null`) | https://debezium.io/documentation/reference/stable/connectors/mysql.html | L | doc | **0 signals**; the tombstone must not crash the mapping. |
| `debezium/snapshot-read.json` | Snapshot read (`op: r`) | same | F, L | doc | **0 signals** by default: seeds state for `order:EO-10390`. |
| `kafka-avro/order-shipped.value.hex` (+ `.avsc`, `.record-metadata.json`) | Kafka record value in Confluent wire format: byte 0 = 0, 4-byte schema id 423, Avro body | https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/index.html | K, I, D | doc (written and re-read with fastavro) | **1**: `order.shipped`, objects `order:EO-10427`, `parcel:00340434161094000417`, `parcel:00340434161094000418`, actor `customer:104217`, `2026-03-02T12:45:00Z` (`shipped_at`, timestamp-millis). Cannot be decoded without the schema for id 423. Same fact as `debezium/orders-update.json` and the Snowflake row. |
| `cloudevents/binary-mode-http.txt` | CloudEvents 1.0 HTTP binary content mode (attributes in `ce-` headers) | https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md | A | partial (attributes doc; header binding memory) | **1**: `parcel.collected`, `parcel:00340434161094000417` (from `ce-subject`), `locker:L-17-042`, actor `customer:104217`, `2026-03-03T18:22:05Z`. Type and time are not in the body. Dedupe: `ce-source` + `ce-id`. |
| `flatfile/store-visits-export.csv` | Semicolon CSV export with BOM, German dates and decimals | none (customer-defined) | J, M, L | n/a | Config: zone `Europe/Berlin`, one `store.visit` per row at `Besuch_Beginn`. **3 signals, 1 duplicate dropped, 1 row rejected**: `store:0417`, actor `customer:104217`, `2026-03-02T09:15:00Z`, amount 1249.90; `store:0417`, `customer:104388`, `2026-03-02T10:02:00Z`; `store:0420`, no actor, `2026-03-30T07:00:00Z` (summer time). Row 3 = row 1. Row 4 (`29.03.2026 02:30`) does not exist in that zone (clock change) and must be rejected, not shifted silently. |
| `flatfile/pos-tlog-fixedwidth.txt` | Generic fixed-width POS transaction log (header, transaction, item, trailer records) | none (generic; layout below) | J, D, M | n/a | Config: zone `Europe/Berlin`, one signal per `T` record. **2**: `pos.sale_completed`, `transaction:0417-03-000081`, actor `customer:104217`, `2026-03-02T17:03:20Z`, amount 47.50, 2 items; `pos.return_completed`, `transaction:0417-03-000082`, no actor, `2026-03-02T17:14:55Z`, amount 7.55. `H` and `Z` give nothing; `Z` (5 records, total 5505) is the completeness check. |

### Fixed-width layout for `flatfile/pos-tlog-fixedwidth.txt`

Position 1 is the record type. Numbers are zero-padded, text is space-padded, amounts are cents.

| Record | Fields (name:width) |
|--------|---------------------|
| `H` | sender:12, business_date:8 (`YYYYMMDD`), file_type:6, sequence:4 |
| `T` | store:4, register:2, transaction_no:6, date:8, time:6 (`HHMMSS`, store local), customer_no:10 (blank if unknown), type:4 (`SALE`/`RETN`), total_cents:9, currency:3 |
| `I` | store:4, register:2, transaction_no:6, line:3, sku:14, quantity:4, amount_cents:9 |
| `Z` | record_count:6 (T + I), total_cents:12 |

## Cross-file checks

The fixtures share one story (order `EO-10427`, customer `104217`, parcel `00340434161094000417`), so they also test deduplication across sources:

- "Order shipped at 2026-03-02T12:45:00Z" appears in `debezium/orders-update.json`, `kafka-avro/order-shipped.value.hex`, `warehouse/snowflake-stream-orders.csv` and `warehouse/fct_order_milestones.csv`.
- "Delivered at 2026-03-03T10:42:00Z" appears in `dhl/tracking-poll-2.json` and `warehouse/fct_order_milestones.csv`.
- The same customer is `7770001112223` (Shopify), `104217` (ERP, warehouse), `0000104217` (IDoc, zero-padded), `C-104217` (Dynamics), `cus_Rx0000000a0417` (Stripe), an e-mail address (SendGrid, Toast) and a phone number (Twilio, Genesys, Five9).

## Counts

63 files, 38 system directories, 13 shape classes, each class covered at least once (G by one file, all others by two or more).
