# Paystack webhook router

A small FastAPI service that relays Paystack webhook requests to one or more
configured endpoints. It forwards the raw request body and the
`x-paystack-signature` header so each destination can verify the signature.

## Run locally

```bash
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python webhook_forwarder.py
```

The service listens on `0.0.0.0:9000` by default. For local Paystack testing,
expose it with `ngrok http 9000` and set the Paystack webhook URL to
`https://<ngrok-host>/api/v1/webhooks/payments`.

Set `WEBHOOK_FORWARD_TARGETS` to a comma-separated list of destination webhook
URLs. For local development, it can also be set in a `.env` file next to the
script. Command-line `--target` options take precedence:

```bash
python webhook_forwarder.py \
  --target http://localhost:8000/api/v1/webhooks/payments \
  --target https://another-service.example/api/v1/webhooks/payments
```

If no targets are configured, the script uses its development defaults.

## Deploy to Render

The included `render.yaml` defines a Render web service. In Render, choose
**New + → Blueprint**, select this repository, and apply the blueprint. The
blueprint installs `requirements.txt`, starts the service, and checks `/health`.
Render supplies the `PORT` environment variable; the app reads it automatically.

The blueprint defaults `WEBHOOK_FORWARD_TARGETS` to the PaySplit webhook URL.
Change that environment variable in the Render service settings to the
comma-separated destination URLs you need. Do not put credentials or local
`.env` files in the repository; configure deployment values in Render instead.

After deployment, use `https://<service-name>.onrender.com/health` to check the
service and configure Paystack with
`https://<service-name>.onrender.com/api/v1/webhooks/payments`.

## Routes

- `GET /health` — service health and configured target count/details.
- `POST /api/v1/webhooks/payments` — receives and fans out the webhook.
