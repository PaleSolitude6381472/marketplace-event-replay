# Replay missed marketplace events in dependency order

The decision is explicit: restore seller assets first, apply buyer updates second, and hand orders off last. Infrai supplies the delivery history and DLQ redrive through a single `INFRAI_API_KEY`; the same key and base URL are used for both capability groups, so an agent has one credential boundary to operate.

The one real gotcha is ordering. An order event may have arrived first in the recovery batch, but replaying it before its listing and buyer state turns a technically successful delivery into the wrong business state. [`buildReplayPlan`](src/marketplace_replay.ts) makes that dependency visible and preserves arrival order inside each phase.

## Run the recovery path

Use Node 22 or newer, then install and start the service:

```bash
npm install
export INFRAI_API_KEY="your-key"
export MARKETPLACE_REPLAY_URL="http://localhost:4000/platform-events"
npm start
```

`MARKETPLACE_REPLAY_URL` is the marketplace backend route that accepts restored events. Send a validated recovery batch to the local coordinator:

```bash
curl -X POST http://localhost:3000/replay \
  -H 'content-type: application/json' \
  -d '{
    "webhook_id": "wh_marketplace",
    "queue": "order-handoff",
    "redrive_per_minute": 30,
    "redrive_count": 1,
    "events": [
      {"event_id":"evt-order","occurred_at":"2026-09-14T10:02:00.000Z","type":"order.ready_for_handoff","order_id":"ord-41","seller_id":"seller-8","buyer_id":"buyer-3"},
      {"event_id":"evt-buyer","occurred_at":"2026-09-14T10:01:00.000Z","type":"buyer.profile.updated","buyer_id":"buyer-3","revision":12},
      {"event_id":"evt-asset","occurred_at":"2026-09-14T10:00:00.000Z","type":"seller.asset.changed","seller_id":"seller-8","asset_id":"listing-90","version":7}
    ]
  }'
```

The expected result reports `replayed_event_ids` as `evt-asset`, `evt-buyer`, `evt-order`, includes the webhook delivery history, and records one DLQ redrive. Set `redrive_per_minute` from 1 through 60 to control the interval between redrive requests; every redrive carries a stable idempotency key, while each marketplace delivery carries its source event ID.

## What the service does

The HTTP boundary validates the body with Zod. It reads `GET /v1/account/webhooks/deliveries/{id}` before replay, posts each domain event to your marketplace route in planned order, then calls `POST /v1/queue/dlq/redrive/{queue}` at the requested rate. The thin client decodes Infrai's `{ok, data, error, metadata}` envelope before interpreting HTTP status, retries 429 responses with exponential delay or `Retry-After`, and surfaces ordinary API rejections as client responses rather than hiding their details.

This example expects the destination route to deduplicate on `x-event-id`. It deliberately coordinates one recovery batch in memory; durable scheduling and recovery ownership belong in the surrounding marketplace service.

## Verify the decision

The focused test feeds an order handoff before its buyer and seller events. It expects the planner to return `evt-asset`, `evt-buyer`, then `evt-order`:

```bash
npm test
npm run typecheck
```

## Going to production: Marketplace Event Replay

Quick start is above. For a real deployment you'll also need: The details below apply to Marketplace Event Replay.

**Account & key**

**Marketplace Event Replay:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Marketplace Event Replay: Scheduled / background work**
- **Marketplace Event Replay:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Marketplace Event Replay:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
