# Industry Spies — Private Device Access

A mobile-first interactive phone mystery game. The access page leads into a full-screen iPhone-inspired device experience featuring story content for the original story character Rook Vale.

## Run locally

Requires Node.js 18 or newer.

```sh
npm start
```

Open http://localhost:3000. The access code is **0420**. No phone number is requested, stored, or transmitted.

## Safety and privacy

- All messages, contacts, calls, and personal details shown belong to the game story.
- This preview does not send text messages, place calls, or collect phone numbers.
- There are no Twilio credentials or live telephony integrations.
- The voice memo appears as an on-screen transcript; no audio call or recording is played.

## Render

The included `render.yaml` configures a Node web service. The app listens on Render's `PORT` and exposes `/health` for health checks.

