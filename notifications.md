# Notifications

JoAi notifies you in the app and, if you enable it, on your phone. This page explains the channels, how to turn them down, and how bursts are batched.

## Channels

| Channel | Where it lands |
| --- | --- |
| In-app | The bell and the notifications page |
| Push | Mobile app and browser (OneSignal) |
| Email | Your account email |
| Telegram | Your linked Telegram account |

Every notification type has its own channel switches under **Settings → Notifications**. If a type is disabled for a channel, that channel is skipped for it. In-app delivery cannot be turned off, so nothing is ever lost.

You can also mute a single agent under **Settings → Notifications → Agents**. Muted agents stop sending you their notifications until you unmute them.

## Batched bursts

Agents can do a lot of work in a short time, and one push per action quickly becomes noise. For bursty types such as **pending approvals**, JoAi batches follow-ups instead of pushing every action:

1. The first notification is pushed immediately.
2. While that first notification is still unread, further notifications of the same type are counted but not pushed.
3. Once the burst goes quiet for about 5 minutes — or after about 10 minutes at most — you get **one** summary push: “3 more actions are waiting for your approval.”
4. Opening the notifications page marks them read and closes the burst, so the next notification is pushed immediately again.

The individual actions are still listed in the app and in the approvals sidebar. Batching only reduces push noise; it never hides an action. The quiet and maximum windows are configured on the server, so tuning them does not require an app update.

## Good to know

- Critical types (payments, appointments, uptime, security) are never batched.
- Each team has its own burst, so switching teams does not mix summaries.
- If you approve everything from the app, the related pushes are dismissed automatically.

## Related

- [Agents](/agents)
- [Chat & Commands](/chat-commands)
- [Teams](/teams)
- [Integrations](/integrations/)
