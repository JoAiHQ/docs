# Challenges

Install **Challenges** under **Team settings → Apps**. Challenges is the generic JoAi domain for reusable questions, observations, quests and evidence requests. A challenge can be played on its own, attached to a route place, or reused by another app such as a course or fitness program. Consumers own a **context**: a team-scoped key that gives each use its own progress and optional loyalty reward.

## What it does

- Stores reusable challenge content separately from the consumer that plays it
- Keeps published versions immutable; editing a published challenge creates a new draft
- Tracks a participation per context and contact, with attempts, submissions and review
- Evaluates answers on the server; answer keys, image targets and facts never reach participants
- Optionally awards a server-configured loyalty point when a context is completed
- Supports automatic, self-reported and reviewer-approved verification

## Content and evaluation

Supported content types are `quiz`, `observation`, `audio`, `ar`, `code`, `ordering`, `image-search`, `comparison`, `photo` and `review`. Prompts, choices, instructions, labels, transcripts and media alt text may be a string or a map of locale codes to strings. The optional `fact` feedback is plain text. Media must use HTTPS or a root-relative URL.

Any content type may also carry an optional `preview`: an image with `url`, localized `alt` and an optional `credit`. It is participant-safe, so a route can show the station picture before the challenge is unlocked and while it is played.

Evaluation policies are:

| Policy | Used by | Verification |
| --- | --- | --- |
| `choice` | quiz, observation, audio, AR | Automatic |
| `code` | code | Automatic |
| `ordering` | ordering | Automatic |
| `image_search` | image-search | Automatic |
| `self_report` | comparison, photo | Self-reported |
| `review` | review | Reviewer approval |

A self-reported submission is recorded as `self_report`; it is never presented as independently verified. A review submission stays `pending` until a team manager approves or rejects it. Rejecting an approved submission reverses the completion and the loyalty award as an auditable adjustment.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/challenges` | List team challenges (`team`, `status`, `search`, `limit`, `page`); managers see drafts, team members receive only published participant-safe challenges |
| `POST` | `/v1/challenges` | Create a challenge draft |
| `GET` | `/v1/challenges/{challenge}` | Manager: full authoring record. Public: published content only |
| `PATCH` | `/v1/challenges/{challenge}` | Edit the draft |
| `DELETE` | `/v1/challenges/{challenge}` | Delete a draft and remove its route assignments; archive when it is published or has participations |
| `POST` | `/v1/challenges/{challenge}/publish` | Publish the current draft as an immutable version |
| `POST` | `/v1/challenges/{challenge}/archive` | Stop new participations |
| `GET` | `/v1/challenges/{challenge}/participations/current` | Participant's participation for a context, or the standalone participation when `context` is omitted |
| `POST` | `/v1/challenges/{challenge}/participations` | Start or resume a participation (`context`, optional manager-only `contactId`) |
| `POST` | `/v1/challenge-participations/{participation}/submissions` | Submit an attempt (`payload`, optional `idempotencyKey`) |
| `GET` | `/v1/challenge-participations/{participation}/submissions` | List attempts |
| `GET` | `/v1/challenge-submissions/{submission}` | Read one submission |
| `POST` | `/v1/challenge-submissions/{submission}/review` | Approve or reject a reviewable submission (`decision`, `note`) |
| `POST` | `/v1/challenge-contexts` | Ensure a consumer context and its challenges |
| `GET` | `/v1/challenge-contexts/{context}` | Read a context (team-manage) |
| `POST` | `/v1/challenge-contexts/{context}/complete` | Complete a context for a contact, optionally with device location |

Authoring and context management require team-manage permission. Participants can start and submit only for their own contact. Agent tokens need the `challenges` ability (an `app` ability also grants it).

## Contexts and progress

A context has a consumer-owned `type` and stable `key`, for example `type: "route"` and `key: "route.<routeId>.place.<routePlaceId>"`. It may restrict the participant, carry metadata, and list required challenges. A standalone challenge uses an internal context automatically.

A participation is unique per challenge version, context and contact, so the same challenge can be used independently in a route, a course and a standalone play. Progress never leaks between contexts.

A context may carry an optional loyalty reward:

```json
{
  "reward": { "type": "loyalty", "collectPointKey": "route.<routeId>.place.<routePlaceId>", "points": 1 }
}
```

When every required challenge is complete and any required location claim is present, JoAi completes the context and awards the configured collect point once. Retries are idempotent; a failed award is recorded and can be retried by completing again. Location is a device-reported signal, not proof against spoofing.

## Projections

Team managers receive content, the current and draft versions, and evaluation. Everyone else receives only published content with `fact` and `evaluation` removed. Submission payloads are visible to the participant and team managers; review notes, reviewer identity and review history are team-manager only.

## SDK

```ts
const challenge = await client.challenges.create({
  team: 'hollabrunn-digital',
  slug: 'tower-quiz',
  content: { type: 'quiz', prompt: 'Which animal waits at the tower?', choices: ['Cat', 'Dragon'] },
  evaluation: { policy: 'choice', answer: 0, maxAttempts: 3 },
})
await client.challenges.publish(challenge.data.id)

const context = await client.challenges.ensureContext({
  team: 'hollabrunn-digital',
  type: 'route',
  key: 'route.<routeId>.place.<routePlaceId>',
  challenges: [{ challengeId: challenge.data.id, required: true }],
  reward: { type: 'loyalty', collectPointKey: 'route.<routeId>.place.<routePlaceId>', points: 1 },
})

const participation = await client.challenges.start(challenge.data.id, { context: context.data.id })
await client.challenges.submit(participation.data.id, { payload: { answer: 0 } })
await client.challenges.completeContext(context.data.id, { contact: 'contact_hashid' })
```

Never call `challenges.get` with a team-manage credential from a browser.

## MCP

Requires the Challenges app, the `challenges` ability and team-manage access. Route-place assignment is part of the Routes app: use `update_route` with the complete ordered `places` list, including each place’s `challenges`, and `get_route` to read the assigned IDs and `updatedAt`.

| Tool | Purpose |
| --- | --- |
| `list_challenges` | List team challenges |
| `get_challenge` | Read the private authoring definition |
| `create_challenge`, `update_challenge` | Author a draft |
| `publish_challenge`, `archive_challenge`, `delete_challenge` | Manage lifecycle |

## Related

- [Routes](/apps/routes)
- [Places](/apps/places)
- [Loyalty](/apps/loyalty)
- [MCP](/protocols/mcp)
