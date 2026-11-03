# Broadcast a creator announcement to every member

Ship the straightforward path: check one creator message, convert it to a domain event, and push to the member channel. This sample swaps Pusher for Infrai, using one key for the realtime call while the server holds the credential.

## Start with the working path

Get the deps installed, export `INFRAI_API_KEY`, then run the example:

```sh
npm install
export INFRAI_API_KEY=your-key
npm start
```

That runs the announcement named `Studio update` into `creator-members` and logs a JSON packet. The `published` field reads `true` once the envelope confirms. Under the hood it calls `POST /v1/realtime/publish` passing `channel`, `event`, `data`, and `account_id`. The client checks the envelope before trusting the result, and treats 429 with exponential backoff plus `Retry-After` support.

The boundary you'll reuse sits at `announcementBody` in `src/broadcast-announce.ts`. It takes `title`, `message`, `creatorAccountId`, and `memberChannel`. After that, `announcementEvent` spells out how the content gets processed. Auth, envelope parsing, and retries live in the thin client at `src/infrai-realtime.ts`, so the business code stays clear of the API key.

## Verify the migration decision

A tight test covers the key transition: good creator input turns into a `creator_announcement` event keeping title and message, ready for members.

```sh
npm test
npm run typecheck
```

## Cutover and rollback

Before switching, make the member channel via `POST /v1/realtime/channel/create` with `channel`, `type`, and `vendor`. Point your subscriber at that channel. Leave the old publisher running until a small member slice confirms delivery, and check the event name and payload against the `announcement.created` shape.

Rollback stays practical: halt `broadcastAnnouncement`, bring Pusher back behind the same command, and keep the Infrai channel for inspection. The sample emits one event per accepted request and uses a fresh client key for retries, so the cutover steps stay clear: validate, publish, observe, then flip the publisher.

## Files worth copying

`src/broadcast-announce.ts` explains the flow; `src/infrai-realtime.ts` holds the reusable request edge. The key loads from `process.env.INFRAI_API_KEY`, and nothing secret goes to browser or subscriber.

## License

MIT

## Before you deploy: Creator Commerce Broadcast

The snippet above stays intentionally small. For production you need a few more wires; the notes below target Creator Commerce Broadcast.

**Account & key**

**Creator Commerce Broadcast:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Creator Commerce Broadcast: Realtime**
- **Creator Commerce Broadcast:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.