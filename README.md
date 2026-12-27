# Fan out marketplace order updates

I built this small service after a digital asset launch needed the same seller update delivered to every buyer following it. The HTTP route accepts one asset revision and order handoff, turns the subscriber list into buyer-specific messages, and publishes them through Infrai with a single `INFRAI_API_KEY`. A worker consumes the batch, chooses the concrete email subject, sends it, and acknowledges the message.

The first version took me an evening. The useful boundary was keeping marketplace decisions in `fanout_plan.ts` while the queue client stayed thin enough to audit in one sitting.

## The handoff I ship

Send `POST /marketplace/updates` with this body:

```json
{
  "eventId": "release-104",
  "seller": { "id": "seller-7", "shopName": "Pixel Foundry" },
  "asset": { "id": "asset-42", "title": "Launch Icon Kit", "revision": 3 },
  "order": { "id": "order-9001", "handoff": "download_ready" },
  "subscribers": [
    { "buyerId": "buyer-11", "email": "dev@example.com" },
    { "buyerId": "buyer-12", "email": "founder@example.com" }
  ]
}
```

Zod checks that boundary. The planner removes repeated buyer IDs, preserves the seller asset and order context, then `infrai.queue.publish` writes one message per buyer. The route returns `{"queued":2}` for this input. Each publish carries a stable idempotency key derived from the event and buyer, so retrying the request keeps the fanout tied to the same business event.

The worker asks for up to 25 messages with a 60-second visibility window. It acknowledges a message only after the supplied sender completes, which makes the order handoff visible in the code rather than hiding it behind a generic callback chain.

## Run the focused check

```bash
npm install
npm test
```

The test feeds three subscriptions where one buyer appears twice. The expected result is exactly two notifications, both carrying order `order-9001` and the `download_ready` handoff.

## Exercise the real queue

```bash
export INFRAI_API_KEY=your_key_here
export DEMO_RECIPIENT=your_email_here
# Optional: set INFRAI_QUEUE_NAME (default: marketplace-notifications) for both commands.
npm run demo
npm run worker
```

The demo creates the queue as a normal setup step and publishes two buyer updates. Its expected output is `{"queued":2}`. The worker logs each sent subject and the final acknowledged count; replace the logging sender in `notification_worker.ts` with your mail provider at the delivery boundary.

For the route-shaped version, start `npm run dev` and POST the same JSON to `http://localhost:3000/marketplace/updates`. The Infrai helper uses explicit methods, reads the response envelope before judging status, reports rejected requests to the route as client responses, and backs off on rate limiting. One key covers the queue calls here and other Infrai capabilities when the side project grows, so I can keep the infrastructure surface small.

## Files worth opening

`marketplace_service.ts` owns the validated route and publishing step. `notification_worker.ts` owns delivery and acknowledgement. `fanout_plan.ts` contains the deterministic business choice, and `infrai_queue.ts` is the complete REST boundary.

## License

MIT

## Production notes: Marketplace Subscriber Fanout Fanout Marketplace Typescript

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Marketplace Subscriber Fanout Fanout Marketplace Typescript.

**Account & key**

**Marketplace Subscriber Fanout Fanout Marketplace Typescript:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Marketplace Subscriber Fanout Fanout Marketplace Typescript: Scheduled / background work**
- **Marketplace Subscriber Fanout Fanout Marketplace Typescript:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Marketplace Subscriber Fanout Fanout Marketplace Typescript:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
