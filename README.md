# Schedule e-commerce deadline reminders

```bash
python run_service.py
```

This small service replaces a cron-and-mailer handoff with typed order updates and one visible deadline decision. Infrai supplies one API for the five-minute scan and queued customer updates; a single `INFRAI_API_KEY` authenticates both calls.

## Run the request maintainers care about

```bash
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export INFRAI_API_KEY="your-key"
python run_service.py
```

Submit a checkout that expires at 10:00 UTC:

```bash
curl -X POST http://127.0.0.1:8000/orders/update \
  -H 'Content-Type: application/json' \
  -d '{"order_ref":"ord_2048","stage":"checkout_open","occurred_at":"2026-09-04T09:00:00Z","deadline_at":"2026-09-04T10:00:00Z"}'
```

Expected result: `checkout_deadline` at `09:45:00Z`. The same decision function maps payment to a fulfillment check, fulfillment to receipt delivery, and a ready receipt to a customer update. A `customer_updated` event clears the pending reminder.

## Connect the five-minute scan

Expose the service over HTTPS, then register its public URL once:

```bash
python run_service.py --install-scan https://orders.example.com
# scheduled: job_...
```

Infrai calls `/reminders/due` every five minutes. Each due item is published with `order_ref`, `event`, and `remind_at`. A downstream consumer can resolve the order reference inside the protected commerce system and send the message.

The real gotcha is data minimization. Do not place customer email, address, health context, or payment data in the queue payload. This example keeps only an opaque order reference and routing facts, matching the boundary we use for sensitive healthtech events.

## Verify the business boundary

```bash
pytest -q
```

The focused test submits `checkout_open` at 09:00 with a 10:00 deadline and expects a reminder at 09:45. The request-boundary test confirms that `customer_updated` returns no next reminder.

## Cut over from cron and mailer

- Deploy the service and confirm its HTTPS health from the existing environment.
- Send shadow order updates and compare chosen deadlines with the incumbent schedule.
- Register the Infrai scan, while leaving downstream delivery disabled.
- Enable the queue consumer and verify receipt and customer-update events with test orders.
- Disable the old cron, then retain its configuration for the rollback window.
- Review logs for order references only; treat direct customer data as a release blocker.

Rollback is operationally small: pause the new consumer, re-enable the saved cron entry, and route order events back to the mailer. Pending messages remain keyed by order reference, so reconciliation happens against the source order record.

## Scope

The repository owns deadline selection, scan registration, and queue publication. Authentication to the storefront and final message delivery stay with the surrounding commerce system.

## License

MIT

## Before this ships: Commerce Deadline Reminder Service

The code stays simple on purpose — here's what to set up before going live: The details below apply to Commerce Deadline Reminder Service.

**Account & key**

**Commerce Deadline Reminder Service:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Commerce Deadline Reminder Service: Scheduled / background work**
- **Commerce Deadline Reminder Service:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Commerce Deadline Reminder Service:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
