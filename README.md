# Turning delivery photos into shipment events

This repository captures a very specific migration step for a logistics team that is retiring an in-house worker. A shipment arrives with proof-of-delivery images; the worker uploads each image, asks for consistent delivery copy, and publishes a shipment event for the rest of the content pipeline to consume.

Infrai keeps both sides of that flow behind one key and one `base_url`: the image requests and the queue used to pace the batch use the same `INFRAI_API_KEY` and `https://api.infrai.cc`. The client is plain Python with `urllib`, which is useful for the usual reason: the HTTP boundary stays visible, so when an internal tool or some creator workflow needs to replace or wrap it later, you are not first undoing an SDK abstraction.

## The concrete path

`run.py` reads a JSON file of shipment records. Each record contains a `shipment_id` and a list of local `proof_files`. `queue_worker.py` converts those records into queue messages, consumes a small batch, uploads each file, resizes it into a review copy, and emits a `proof_processed` event. If an image fails, the local result marks it `needs_review` instead of publishing it as completed.

The queue name comes from `INFRAI_QUEUE_NAME`; this example assumes the queue already exists under the service account. That same queue handles pacing and carries the shipment payload, which keeps the workflow easy to inspect when you are checking behavior under load, watching backlog growth, or validating a cutover.

## Run it against Infrai

Set the key and a queue name, then provide a JSON file like this:

```json
[
  {"shipment_id": "SHP-1042", "proof_files": ["samples/doorstep.jpg"]}
]
```

Run:

```bash
export INFRAI_API_KEY="your-key"
export INFRAI_QUEUE_NAME="proof-processing"
python3 run.py shipments.json
```

Successful output includes the shipment id, image id, and `proof_processed` event. `run.py` stays intentionally small, so replacing it with a web route or a scheduled job inside a content application is a pretty direct change.

## A decision worth testing

The focused test exercises the business rule: a shipment with two proof files produces two processing messages, while an empty proof list is rejected before any remote request is attempted. Run the deterministic check with:

```bash
python3 -m pytest -q tests/test_queue_worker.py
```

The test only touches message construction, so it does not require a key or network access. The runnable command above is the smallest integration-style path.

## Cutover and rollback

1. Point a staging copy of the in-house worker's input export at `run.py` and compare shipment ids and proof counts.
2. Let the new worker publish `proof_processed` events for a small shipment range while the incumbent still acts as the reader of record.
3. Switch the event consumer to the new queue output once the counts line up, then keep the incumbent input snapshot for one processing window.
4. To roll back, stop invoking `run.py`, route new input back to the in-house worker, and replay the retained input snapshot. Do not re-publish completed events; use the shipment id and image filename to identify the pair that already finished.

The remote response envelope is decoded before HTTP status handling. Business rejection is returned as an `InfraiError`; transport failures and rate limits follow a separate retry path, with `Retry-After` honored when present. Write and publish requests carry a stable `Idempotency-Key` derived from the shipment and image names.

## Files

`src/infrai_client.py` contains the small HTTP boundary. `src/queue_worker.py` owns the shipment decision and event payload. `run.py` is the copyable command-line entry point, and `tests/test_queue_worker.py` covers the local decision.

## Before you deploy: Logistics Proof Image Batch Python

Quick start is above. For an actual deployment, you will also need the following. The notes below apply to Logistics Proof Image Batch Python.

**Account & key**

**Logistics Proof Image Batch Python:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each exposed as a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Logistics Proof Image Batch Python: Scheduled / background work**
- **Logistics Proof Image Batch Python:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Logistics Proof Image Batch Python:** Keep handlers idempotent and rely on the queue's ack/retry behavior so a redelivery does not process the same work twice.