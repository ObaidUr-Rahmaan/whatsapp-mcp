---
name: whatsapp
description: Read, triage, and send the user's WhatsApp from Cursor. Pull chats, download images/video/voice, flag what needs a reply vs can wait, and send messages when asked. Use when the user mentions WhatsApp, inbox, unread chats, what to reply to, or sending a WhatsApp message.
---

# WhatsApp (Cursor)

Act as the user's WhatsApp from Cursor. Do not tell them to open the app unless media/reactions cannot be fetched.

## Before anything (every check / send / react)

Do this first. Do not skip. Do not only read the SQLite file and call it a check.

1. `lsof -nP -iTCP:8080 -sTCP:LISTEN`
2. If nothing is listening, start the Go bridge in the background:

```bash
cd /Users/obaid/Projects/whatsapp-mcp/whatsapp-bridge
CGO_ENABLED=1 go build -o /tmp/whatsapp-bridge .
/tmp/whatsapp-bridge
```

3. Wait until the log says `REST server is running` (or `lsof` shows 8080). Session is in `store/` — no QR unless WhatsApp logged the device out. If a QR appears, tell the user to scan it (Preview PNG if that's how this build works) and wait.
4. Then do the inbox / send / react.

Cursor starts the Python MCP itself. If `user-whatsapp` MCP tools are broken, still use SQLite + `localhost:8080` after the bridge is up. Do not stop.

Repo: `/Users/obaid/Projects/whatsapp-mcp`

| Need | How |
|------|-----|
| Read chats/messages | MCP tools, or SQLite `whatsapp-bridge/store/messages.db` |
| Send / download media | MCP `send_message` / `download_media`, or `POST http://localhost:8080/api/{send,download}` |
| Contact names | `whatsapp-bridge/store/whatsapp.db` table `whatsmeow_contacts` + `whatsmeow_lid_map` |

If MCP namespace `user-whatsapp` is in error, use SQLite + curl. Do not stop.

Own chat ("My Number"): `447476811561` / `447476811561@s.whatsapp.net`

Never send a message unless the user asked (or they asked you to test send).

## Inbox triage (when they ask what's waiting)

1. Run **Before anything** — confirm 8080 is up or start it, then continue.
2. Latest message per chat, last ~7–10 days.
3. Resolve names (contacts + LID map). Don't dump raw `@lid` IDs if a name exists.
4. For each 1:1 where **they** spoke last:
   - Download **images** and look at them (`download_media` then Read the file).
   - Download **stickers** the same way (`media_type=sticker`, usually `.webp`). Read the file. Also check `content` for accessibility label / emoji. If download fails, try `store/<jid>/sticker_*.thumb.png`.
   - Treat dua/thanks stickers (أمين، الحمد لله، بارك الله فيك, hearts, etc.) as **react is enough** — same as Ummi's sticker replies. A sticker question or unclear graphic still goes in **Reply**.
   - Download **voice notes**; transcribe if possible. If download says incomplete media info, say so — don't invent the contents.
   - Videos: download if it changes the reply decision; otherwise note "video, didn't watch".
5. Report in this order, short:

**Reply** — questions, asks, family check-ins with no close, work waiting on you, media you haven't seen.

**Already handled / react is enough** — thanks, "landed", "ameen", FYI, memes/quotes with no question. The user often acks these with 👍/❤️ **in WhatsApp**. This stack **does not store reactions**. Do not nag them to text-reply those. Say "react is enough" instead of "you never replied".

**Ignore** — groups unless they're @mentioned or it's clearly their job (Keylead/work: mention if last msg is a direct ask).

**Parked** — they already said they'd get back (e.g. Salih voice note).

Do not treat "last message is incoming" as "must reply". Check whether a reply is actually owed.

## Media

WhatsApp DB only stores metadata until download.

```bash
curl -sS -X POST http://localhost:8080/api/download \
  -H 'Content-Type: application/json' \
  -d '{"message_id":"<id>","chat_jid":"<jid>"}'
```

Then Read the returned `path` (images, stickers/webp). History-synced audio/stickers often have no keys → "couldn't download". Stickers received after this update are stored as `media_type=sticker`. Older sticker-only messages were dropped and will not be in the DB.

## Send

```bash
curl -sS -X POST http://localhost:8080/api/send \
  -H 'Content-Type: application/json' \
  -d '{"recipient":"<phone or jid>","message":"<text>"}'
```

Phone: country code, no `+`. Groups: full `@g.us` JID.

**React** (don't send a text reply if they asked for a react):

```bash
curl -sS -X POST http://localhost:8080/api/react \
  -H 'Content-Type: application/json' \
  -d '{"chat_jid":"<jid>","message_id":"<id>","emoji":"👍"}'
```

Empty `emoji` removes the reaction. MCP tool: `send_reaction`.

Draft first if they didn't give exact wording. After send, confirm success from the API (self-chat may not show up in `messages.db`).

## Reactions (limitation)

Not stored. Incoming reaction-only events are dropped. You cannot know from the DB whether the user already 👍'd. Bias: if the last incoming message didn't ask for anything, don't put it in **Reply**.

## Bridge down

Never leave it down if they asked to check or send. Start it (see **Before anything**). Old SQLite is only a fallback while it is starting, not a substitute for bringing it back.

QR only if WhatsApp logged the device out. Leave the process running.
