# Underground Rapper's Cloned Phone

A mobile-first fictional horror experience. The landing page is intentionally plain; the mystery begins inside the simulated phone.

## Run locally

Requires Node.js 18 or newer.

```sh
npm start
```

Open http://localhost:3000. The access code for the simulated verification screen is **0420**. No phone number is collected or transmitted.

## Safety and privacy

- This prototype does not send SMS messages, place calls, or collect phone numbers.
- There are no Twilio credentials or live telephony integrations.
- The verification step is simulated in the browser.
- All characters and events are fictional.

## Render

The included `render.yaml` configures a Node web service. The app listens on Render's `PORT` and exposes `/health` for health checks.
