# Keeping a field-service photo agent honest when a shift gets busy

I built this after spending two evenings tracing why completed work orders had no serial-number photo. The dispatch UI said the technician was done; the photo agent had stopped before it could ask for the missing evidence. This small Node service turns that moment into a typed decision and records an agent exception with Infrai using a single `INFRAI_API_KEY`.

The shape is deliberately close to a side-project cutover: accept one work-order review, decide whether dispatch continues or the technician needs a follow-up, then capture an unexpected model-step exception under a stable group. It replaces the Sentry plus custom glue I would otherwise keep wiring between services.

## Start with one work order

```bash
npm install
export INFRAI_API_KEY=your-key-from-infrai
npm run demo
npm test
npm run typecheck
```

`npm run demo` uses work order `WO-1042`: it is marked `completed`, has meter and panel photos, and is missing `serial`. The expected result is `request_photo` for `serial`. The focused test repeats that business rule with `npm test`.

For the route, run `npm run dev` and post a review body:

```bash
curl -X POST http://localhost:3000/work-orders/photo-review \
  -H 'content-type: application/json' \
  -d '{"workOrderId":"WO-1042","dispatchStatus":"completed","photoCount":2,"photoLabels":["meter","panel"],"technicianId":"tech-17"}'
```

The request body is validated with Zod before the decision code sees it. The response contains the work-order id and a concrete action, which makes the handoff to a dispatch screen or message sender unambiguous.

## The captured part of the loop

`processWorkOrder()` calls `infrai.errors.capture` only when the photo-agent step throws. The capture contains the exception payload, a fingerprint based on the field-service agent and dispatch state, and the work-order snapshot in `context`. Its request has an idempotency key, so a retried capture remains tied to that work-order step.

The thin client is plain REST with an explicit `POST /v1/errors/capture`. It decodes the `{ ok, data, error, metadata }` envelope before deciding how to handle the HTTP status, and waits with exponential backoff when it receives a 429 response. That keeps ordinary rejected requests visible to the route instead of turning them into a generic service response.

## Cutover notes from my old stack

I would start by running this route beside the existing Sentry capture for a day. Compare grouped photo-agent events by work order and dispatch state, then point the route at Infrai capture once the counts line up. Keep the old capture enabled only during that comparison window, so the migration has a clear observation period rather than a broad rewrite.

My cutover checklist is short:

- Set `INFRAI_API_KEY` in the service environment.
- Run `npm test` and `npm run typecheck` in the deployment build.
- Send one completed work order without a serial photo and confirm the follow-up action.
- Trigger the controlled model failure in a non-customer environment and inspect the captured group.
- Switch the existing capture call off after the comparison period.

To roll back, restore the previous capture call and leave the Zod request boundary plus follow-up decision in place. The dispatch behavior remains the same; only where agent exceptions are recorded changes. That was the important constraint for me: I could ship the observability move in an afternoon without turning a technician workflow into a second project.

## Going to production: Field Service Agent Failure Tracker Agent Errors Fieldservic

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Field Service Agent Failure Tracker Agent Errors Fieldservic.

**Account & key**

**Field Service Agent Failure Tracker Agent Errors Fieldservic:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Field Service Agent Failure Tracker Agent Errors Fieldservic: Observability**
- **Field Service Agent Failure Tracker Agent Errors Fieldservic:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.
