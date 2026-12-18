# Courses

Install **Courses** under **Team settings → Apps**, then open **Courses** in the sidebar. Courses is a native JoAi app for team-owned video courses with versioned content, learner enrollment and progress. Learners are existing team [Contacts](/apps/contacts) and sign in with their normal JoAi account.

## Overview

- Author **sections and lessons** with localized titles, text, challenge and resource blocks
- Attach **lesson videos** through external video providers; uploads go directly from the browser to the provider
- Keep published versions **immutable** — editing a published course creates a draft
- Sell access through [Shop](/apps/shop) products or enroll learners manually
- Track per-lesson progress and complete the enrollment when every lesson is done
- Public learner host: **courses.joai.ai** (`devnet-courses.joai.ai`, local `http://localhost:3013`)

## In the app

1. Open **Courses**
2. **Create course** — fill in the slug, localized title/summary/description, sections and lessons
3. Add lessons, reorder sections and lessons, and add content blocks:
   - **Text** — localized lesson text
   - **Challenge** — references an existing [Challenge](/apps/challenges) from the same team; completion gating stays in the Challenges domain
   - **Resource** — localized label plus a media reference
4. Upload lesson videos in the lesson editor, set release days after enrollment and optionally require challenge completion
5. Link **Shop products** to sell the course; a paid order enrolls the buyer automatically
6. **Publish** the draft. Published content is immutable; later edits create a new draft version
7. Open **Enrollments** on a course to see learners, source, progress, and manually enroll or revoke access

## Selling via Shop

Link one or more Shop products to a course in the course editor. When an order is paid/confirmed, JoAi resolves the buyer contact (order contact or buyer email) and creates an enrollment with `source_type: order` and `source_id: <order id>`. Duplicate webhook/event deliveries are idempotent.

- Canceled or returned orders revoke enrollments sourced from that order.
- Manual grants are not revoked by order refunds (`source_type: manual` wins).
- Checkout never fails because course provisioning failed; failures are logged.

## Learner access and progress

Learners sign in at `courses.joai.ai` with the email address of their team contact. JoAi resolves the learner contact by email and only shows that contact’s enrollments. Playback is issued as short-lived signed provider tokens bound to the enrollment; provider asset URLs and secrets are never returned unprotected.

Progress is keyed by the stable `lessonKey` across versions. Updates are clamped, throttled on the client, and idempotent on the server. A lesson observation can require completing linked challenges before it is marked complete. Completing the last lesson completes the enrollment once.

## Video prerequisites

Video is handled by a provider behind `CourseVideoProvider`:

- `COURSES_VIDEO_PROVIDER=fake` for local/tests (default)
- `COURSES_VIDEO_PROVIDER=cloudflare` with `COURSES_CLOUDFLARE_ACCOUNT_ID`, `COURSES_CLOUDFLARE_API_TOKEN`, `COURSES_CLOUDFLARE_CUSTOMER_CODE`, `COURSES_CLOUDFLARE_SIGNING_KEY_ID`, `COURSES_CLOUDFLARE_SIGNING_KEY_PRIVATE`
- Webhook secret: `COURSES_VIDEO_WEBHOOK_SECRET`; token TTL: `COURSES_VIDEO_TOKEN_TTL` (default 300s)
- Webhook route: `POST /v1/webhooks/course-video/{provider}` (signed, no Sanctum auth)

## API

Public:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/courses?team=&search=&limit=&page=` | Published course catalog (managers also receive drafts) |
| `GET` | `/v1/courses/{course}` | Published course detail (managers receive authoring record) |

Manager (team-manage + Courses app):

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/v1/courses` | Create course draft |
| `PATCH` | `/v1/courses/{course}` | Edit draft / create new draft version |
| `DELETE` | `/v1/courses/{course}` | Delete draft; refuses published or enrolled courses |
| `POST` | `/v1/courses/{course}/publish` | Publish latest draft as immutable version |
| `POST` | `/v1/courses/{course}/archive` | Archive course |
| `GET` | `/v1/courses/{course}/enrollments` | List enrollments |
| `POST` | `/v1/courses/{course}/enrollments` | Manually enroll a contact |
| `PATCH` | `/v1/course-enrollments/{enrollment}` | Update enrollment status/expiry/meta |
| `DELETE` | `/v1/course-enrollments/{enrollment}` | Revoke enrollment |
| `POST` | `/v1/course-videos` | Create direct video upload |
| `GET` | `/v1/course-videos/{video}` | Read video processing status |
| `DELETE` | `/v1/course-videos/{video}` | Delete unreferenced video (or `force=1`) |

Learner (authenticated JoAi user, own contact only):

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/v1/course-enrollments?team=` | My enrollments |
| `GET` | `/v1/course-enrollments/{enrollment}` | My enrollment detail |
| `POST` | `/v1/course-enrollments/{enrollment}/lessons/{lessonKey}/playback` | Signed short-lived playback token |
| `PUT` | `/v1/course-enrollments/{enrollment}/lessons/{lessonKey}/progress` | Upsert progress (`positionSeconds`, `percent`, `completed`) |

## SDK

```ts
import { createClient } from '@joai/sdk'

const client = createClient({ env: 'mainnet', apiToken })

const course = await client.courses.create({
  team: 'hollabrunn-digital',
  slug: 'tower-course',
  content: {
    title: { en: 'Tower Course', de: 'Turm-Kurs' },
    description: { en: 'Learn about the tower.' },
    summary: { en: 'A short video course.' },
    sections: [],
  },
  productIds: ['tower-course-product'],
})
await client.courses.publish(course.data.id)

const enrollments = await client.courses.enrollments({ team: 'hollabrunn-digital' })
const enrollment = enrollments.data[0]
const playback = await client.courses.playback(enrollment.id, 'lesson-1')
const progress = await client.courses.updateProgress(enrollment.id, 'lesson-1', { positionSeconds: 42, percent: 50 })
```

## MCP

Requires the Courses app, the `courses` ability (an `app` ability also grants it) and team-management access.

| Tool | Purpose |
| --- | --- |
| `list_courses`, `get_course` | List or read authoring course |
| `create_course`, `update_course` | Author a draft |
| `publish_course`, `archive_course`, `delete_course` | Manage lifecycle |
| `list_course_enrollments`, `create_course_enrollment`, `revoke_course_enrollment` | Enrollments |
| `create_course_video_upload`, `get_course_video` | Video upload and status |

Agents never receive other learners’ progress or video provider secrets.

## Limits

- No cohorts, waitlists or seat limits
- No drip automation beyond `release.daysAfterEnrollment` stored in content
- No certificates, subscriptions access, comments, SCORM/xAPI, custom domains, watermarking or DRM in this version
- Published versions are immutable; archive stops public listing

## Related

- [Shop](/apps/shop)
- [Challenges](/apps/challenges)
- [Contacts](/apps/contacts)
- [Public surfaces](/apps/public-surfaces)
- [MCP](/protocols/mcp)
