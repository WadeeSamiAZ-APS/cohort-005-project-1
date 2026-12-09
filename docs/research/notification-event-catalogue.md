# Notification event catalogue

Research for issue #4 (part of map #1, "In-app Notifications for Cadence").

**Question.** What is the full candidate catalogue of Notification types in Cadence? For each: the
triggering event and where it happens in code, who receives it, the data available to render it,
and the natural link target. Which events does Cadence not record today?

**Scope.** Facts only. This is the whole candidate list, not a v1 cut.

**Source.** The Cadence codebase, read at local `main` commit `15257bf` ("trim-the-adrs"). That
commit and the 8 before it (the glossary, `app/lib/refunds.server.ts`, `app/lib/mailer.server.ts`,
`app/routes/admin.refunds.tsx`, `docs/adr/`) are **not yet on `origin/main`**. Every `file:line`
below refers to that commit. Terms follow `GLOSSARY.md`: a **Notification** is a message Cadence
sends a person about something that happened that concerns them.

## Summary

- **36 candidate Notification types** in the catalogue below: 31 on events Cadence records today, 5
  on events it does not record (#17, #18, #24, #30, #36, marked **NOT RECORDED**). Section 7 lists
  every gap, including partial ones.
- By recipient role (a type can have more than one role, so these overlap): **Student 21**,
  **Instructor 15**, **Platform Admin 11**, **Team Admin 9**.
- Only two events send anything today: a Refund Request being raised, and a Refund Request being
  decided. Both send a Postmark email to the buyer (see "Existing email").
- Cadence has no payment provider. Pending, Issued and Failed Refunds exist in `GLOSSARY.md` and in
  ADR 0002, but nothing in the schema or code records them.
- Cadence has no team invites. A Team Admin copies Seat codes from `/team` and shares them outside
  Cadence, so nobody is known to Cadence until they claim a Seat.

## Existing email (`app/lib/mailer.server.ts`)

- `sendEmail(email, transport)` (`app/lib/mailer.server.ts:67`) sends a plain-text email
  (`{ to, subject, body }`) from `Cadence <hello@cadence.dev>`.
- With `POSTMARK_SERVER_TOKEN` set it posts to the Postmark API (`postmarkTransport`, line 21,
  `MessageStream: "outbound"`). Without the token it writes one JSON file per email to `.outbox/`
  (`outboxTransport`, line 49). It throws if Postmark rejects the email.
- The email text is built in `app/lib/refunds.server.ts`, not in the mailer. That file has its own
  `Email` type (line 351).
- It is called in exactly two places:
  1. `app/routes/courses.$slug.refund.ts:75`, after `raiseRefundRequest` succeeds. Subject
     `Refund requested — <course>`.
  2. `app/routes/admin.refunds.tsx:130`, after `approveRefundRequest` or `declineRefundRequest`
     succeeds. Subject `Refund approved — <course>` or `Refund declined — <course>`, built by
     `buildDecisionEmail` (`app/lib/refunds.server.ts:736`).
- In both places the email is sent after the database write and outside its transaction. If the
  send throws, the request or decision is still saved.
- A stub remains in `enrollUser` (`app/routes/courses.$slug.purchase.tsx:173-175`):
  `if (sendEmail) { // Would send welcome email here }`. The only caller passes `sendEmail: false`
  (line 370).

## How to read the catalogue

- **Where**: the route `action` (or lib function) that makes the change, as `file:line`.
- **Recipients**: glossary roles. "Buyer" means the Student or Team Admin who made the Purchase.
  The `users.role` column has only `student`, `instructor` and `admin` (`app/db/schema.ts:11-15`).
  Team Admin is not a user role. It is a `team_members` row with role `admin`
  (`app/db/schema.ts:266-278`).
- **Data**: what is in hand, or one query away, at the moment of the event.
- **Link**: the route in `app/routes.ts` that the Notification would naturally open.

## 1. Purchases and Enrollments

| # | Notification type | Where (trigger) | Recipients | Data available | Link |
|---|---|---|---|---|---|
| 1 | Individual Purchase confirmed (receipt; you are enrolled) | `courses.$slug.purchase.tsx:366-371`, action intent `confirm-purchase`, calls `createPurchase` (:180) then `enrollUser` (:145) | Student (buyer) | course title, slug, cover; `amountPaid` (integer cents, after PPP); `country`; purchase `createdAt`; last day of refund window via `lastDayOfWindow` (`refunds.server.ts:52`) | `/courses/:slug/welcome` (the action redirects there) |
| 2 | New sale / new Student on your course | same as #1 | Instructor (`courses.instructorId`) | Student name and avatar, course, amount paid, country | `/instructor/:courseId/students` |
| 3 | Team Licence bought; Seats ready to share | `courses.$slug.purchase.tsx:375-379`, intent `confirm-team-purchase`, calls `createTeamPurchase` (:245), which creates the purchase, the team if needed (`getOrCreateTeamForUser`, :210) and N coupons (`generateCoupons`, :222) | Team Admin (buyer) | course, quantity, total paid (`pppPrice * quantity`), Seat codes | `/team` (the action redirects there) |
| 4 | Team Licence sold on your course | same as #3 | Instructor | Team Admin name, course, Seat count, amount | `/instructor/:courseId` |
| 5 | Seat claimed (you are enrolled) | `redeem.$code.tsx:185` action, calls `redeemCoupon` (:47), which sets `redeemedByUserId` / `redeemedAt` (:98) and inserts the Enrollment (:107) | Student (claimer) | course, code, Team Licence purchase | `/courses/:slug/welcome` (the action redirects there) |
| 6 | A Seat on your Team Licence was claimed | same as #5 | Team Admin (`team_members` admin of `coupons.teamId`) | claimer name and email (`team.tsx` already shows `redeemedByEmail`), course, claimed / total Seats | `/team` |
| 7 | New Student on your course (via Seat) | same as #5 | Instructor | Student, course | `/instructor/:courseId/students` |
| 8 | New sale on the platform | #1 and #3 | Platform Admin | as #2 and #4 | `/admin/courses` |

Notes:

- An **Enrollment** is created in only two places: `enrollUser` (purchase) and `redeemCoupon` (Seat
  claim). There is no free-enroll path and no admin enroll.
- The welcome page `courses.$slug.welcome.tsx` is the in-app equivalent of #1 and #5 today.

## 2. Refund Requests and Refunds

| # | Notification type | Where (trigger) | Recipients | Data available | Link |
|---|---|---|---|---|---|
| 9 | Refund Request received | `courses.$slug.refund.ts:63` action calls `raiseRefundRequest` (`refunds.server.ts:357`, insert at :379). **Already emailed** (`courses.$slug.refund.ts:75`) | Student or Team Admin (buyer) | course title, amount paid, reason, `refundRequestId`, kind (`individual_purchase` / `team_licence`) | `/settings` (Individual Purchase) or `/team` (Team Licence); the action redirects to these (:77) |
| 10 | New Refund Request to review | same as #9 | Platform Admin (all users with role `admin`) | buyer name and email, course, amount, reason, live figures and rule breaks (`listRefundRequestsForReview`, `refunds.server.ts:463`) | `/admin/refunds` |
| 11 | Refund Request approved | `admin.refunds.tsx:110` action calls `approveRefundRequest` (`refunds.server.ts:614`). **Already emailed** (`admin.refunds.tsx:130`) | Student or Team Admin (buyer) | course, `amountRefunded` (= `amountPaid`), optional `decisionNote`, decider (`resolvedByUserId`), `resolvedAt` | `/settings` or `/team` |
| 12 | Refund Request declined | `admin.refunds.tsx:110` action calls `declineRefundRequest` (`refunds.server.ts:692`). **Already emailed** | Student or Team Admin (buyer) | course, required `decisionNote`, `resolvedAt` | `/settings` or `/team` |
| 13 | A Student lost their Enrollment (became Lapsed) after a refund | `approveRefundRequest`, Individual Purchase branch: Enrollment deleted at `refunds.server.ts:658-665`, unless the buyer also holds a Claimed Seat | Instructor | Student, course; the roster marks them Lapsed (`app/lib/enrollments.ts`, `isLapsed`) | `/instructor/:courseId/students` |
| 14 | Unclaimed Seats cancelled by a refund | `approveRefundRequest`, Team Licence branch: `coupons.refundedAt` set at `refunds.server.ts:638-643` | Team Admin (already covered by #11). The people holding unclaimed codes are not known to Cadence | Seat count, course | `/team` |
| 15 | Seat on hold while a Refund Request is open | derived by `getSeatAvailability` (`refunds.server.ts:111`); the redeem page shows it | Student trying to claim (sees it on the page; no stored event) | course | `/redeem/:code` |
| 16 | Refund Request decided by another Platform Admin | `findOpenRefundRequest` returns 409 "already approved/declined" (`refunds.server.ts:589-595`) | Platform Admin | decider name (`decidedByName`) | `/admin/refunds` |
| 17 | Refund issued (money sent) | **NOT RECORDED** | Student or Team Admin (buyer); Platform Admin | none. `refunds` has only `status` = `open` / `approved` / `declined` (`schema.ts:34-38`, `:232-257`). No Pending / Issued / Failed state, no payment provider | `/settings` or `/team` |
| 18 | Refund failed (money could not be sent) | **NOT RECORDED** (as #17). Glossary: the Refund Request stays approved | Student or Team Admin (buyer); Platform Admin | none | `/settings`, `/admin/refunds` |

Notes:

- The approval email already says the money "is on its way back to you" (`refunds.server.ts:760`).
  That is the nearest thing to #17 today.
- ADR 0002 (`docs/adr/0002-an-enrollment-ends-at-approval.md`) says money movement "is handled
  separately". Nothing in this repo handles it.
- Only Platform Admins decide (glossary; `requirePlatformAdmin` in `admin.refunds.tsx:95`). A Team
  Admin has no say.

## 3. Comments and Instructor questions

There is no separate questions table. A **question** is a top-level comment (`parentId` null) on a
lesson, written by someone who is neither a Platform Admin nor the course's Instructor, with no
live reply from staff (`getUnansweredQuestions`, `instructor.questions.tsx:42-80`).

| # | Notification type | Where (trigger) | Recipients | Data available | Link |
|---|---|---|---|---|---|
| 19 | New question on your course | `courses.$slug.lessons.$lessonId.tsx:898-910` action, intent `create-comment` with no `parentId`, calls `createComment` (:404, insert :431) | Instructor (owner of the course); Platform Admin (the `/instructor/questions` queue spans every course for admins) | asker name and avatar, comment body (Markdown, untrusted: render with `renderComment`, never `renderMarkdown`, see `schema.ts:344-346`), lesson title, course title and slug | `/instructor/questions` or `/courses/:slug/lessons/:lessonId` |
| 20 | Your question was answered by the Instructor | `instructor.questions.tsx:188` action (intent `reply`) calls its own `createComment` (:118). Also the lesson page when staff reply there (#21's trigger) | Student (question author) | replier name, reply body, lesson, course | `/courses/:slug/lessons/:lessonId` |
| 21 | Someone replied to your comment | `courses.$slug.lessons.$lessonId.tsx:898-910`, `create-comment` with a `parentId` | comment author (Student, Instructor or Platform Admin) | replier, reply body, parent comment, lesson, course | `/courses/:slug/lessons/:lessonId` |
| 22 | New reply in a thread you replied in | same as #21 | other repliers in that thread (any role) | as #21 | `/courses/:slug/lessons/:lessonId` |
| 23 | Your comment was removed by staff | `deleteComment` (`courses.$slug.lessons.$lessonId.tsx:459`), soft delete sets `deletedAt`; staff may delete others' comments (`isStaff`) | Student (author) | lesson, course. **Who deleted it is not recorded**, only `deletedAt` | `/courses/:slug/lessons/:lessonId` |
| 24 | Question waiting 3+ days | **NOT RECORDED** as an event: time-based. `STALE_AFTER_DAYS = 3` (`instructor.questions.tsx:160`) is a display rule only | Instructor; Platform Admin | question as #19, days waiting | `/instructor/questions` |

Notes:

- Replies are one level deep only (`schema.ts:339-340`, enforced in both `createComment` copies).
- There are two copies of `createComment`: `courses.$slug.lessons.$lessonId.tsx:404` and
  `instructor.questions.tsx:118`. A Notification hook would need both, or one shared function.
- Comments have no element ids or anchors, so a link can only open the lesson page, not a
  specific comment.

## 4. Learning: lessons, quizzes, completion

| # | Notification type | Where (trigger) | Recipients | Data available | Link |
|---|---|---|---|---|---|
| 25 | Quiz result | `courses.$slug.lessons.$lessonId.tsx:952` action, intent `submit-quiz`, calls `computeResult` (:531), which inserts `quiz_attempts` (:603) and `quiz_answers` (:615) | Student (already shown in the response); Instructor (Student passed or failed) | score, `passed`, grade (`calculateGrade`, :518), correct / total, quiz title, lesson, course | `/courses/:slug/lessons/:lessonId` |
| 26 | Your quiz attempts were wiped | `instructor.$courseId.lessons.$lessonId.quiz.tsx:386` action, intent `save-quiz`, deletes the existing quiz with its attempts and answers (`deleteQuiz`, :205-219); intent `delete-quiz` (:425) does the same | Student (anyone with attempts) | quiz, lesson, course. The attempts are deleted, so who had them must be read before the delete | `/courses/:slug/lessons/:lessonId` |
| 27 | Lesson completed | `courses.$slug.lessons.$lessonId.tsx:947` action, intent `mark-complete`, calls `markLessonComplete` (:218) | Student (milestone); Instructor | lesson, course, completed / total lessons | `/courses/:slug` |
| 28 | New lesson on a course you are enrolled in | `instructor.$courseId.tsx:753` action, intent `add-lesson`, calls `createLesson` (:265) | Student (every Enrollment on the course) | lesson title, module, course | `/courses/:slug/lessons/:lessonId` |
| 29 | Lesson content updated (video or text added) | `instructor.$courseId.lessons.$lessonId.tsx:207` action, intent `update-lesson`, calls `updateLesson` (:66) | Student (enrolled) | lesson, which fields changed (computed in `updateLesson`, not stored) | `/courses/:slug/lessons/:lessonId` |
| 30 | Course completed | **NOT RECORDED.** `enrollments.completedAt` exists (`schema.ts:134`) and is read by `dashboard.tsx` and `instructor.$courseId.students.tsx`, but no code in `app/` writes it | Student; Instructor | none | `/courses/:slug` or `/dashboard` |

Notes:

- **Lessons have no draft or publish state** (`schema.ts:105-119`). `add-lesson` creates a lesson
  with only a title. The content and video arrive later through `update-lesson`. So "new lesson" (#28)
  has no clean "it is ready" moment.
- The pass mark in `computeResult` is hard-coded as `scoreValue > 0.7`. It ignores the stored
  `quizzes.passingScore` (`schema.ts:163`). A quiz result Notification would inherit this.
- Watch progress is recorded as raw `video_watch_events` (`api.video-tracking.ts:15`, insert :30).
  There is no milestone event such as "Watched 50%".

## 5. Courses and catalogue

| # | Notification type | Where (trigger) | Recipients | Data available | Link |
|---|---|---|---|---|---|
| 31 | Course published | `instructor.$courseId.tsx:695` action (intent `update-status`) calls `updateCourseStatus` (:154); also `admin.courses.tsx:141` calls its own `updateCourseStatus` (:76) | Instructor (when a Platform Admin changes their course); Platform Admin (when an Instructor publishes); Students: **no audience recorded** (no follow, wishlist or interest data) | course, new status. **The previous status is not read**, so "draft to published" is not told apart from any other change | `/courses/:slug` or `/instructor/:courseId` |
| 32 | Course archived | same as #31 with status `archived` | Student (enrolled); Instructor (if an admin did it) | course, new status | `/courses/:slug` |
| 33 | New course created (draft) | `instructor.new.tsx:112` action calls `createCourse` (:46) | Platform Admin | course title, Instructor, category | `/admin/courses` |
| 34 | Your course was rated | `courses.$slug.tsx:453` action calls `rateCourse` (:330), which inserts or updates `course_ratings` | Instructor | rating 1-5, Student, course, new average (`getCourseRatingSummary`, :310) | `/instructor/:courseId` or `/instructor/analytics` |

Other course changes that are recorded but have a weaker case: price (`updateCoursePrice`,
`instructor.$courseId.tsx:176`, intent `update-price` :700), PPP on or off (:185, :716), title,
description and sales copy (:145, :163). None of these keep the old value.

## 6. Accounts, teams and coupons

| # | Notification type | Where (trigger) | Recipients | Data available | Link |
|---|---|---|---|---|---|
| 35 | Your role was changed | `admin.users.tsx:126` action (intent `update-role`) calls `updateUserRole` (:60) | the affected user (Student or Instructor) | new role. The old role and who changed it are not stored | `/dashboard` or `/instructor` |
| 36 | Team invite / "you have been given a Seat" | **NOT RECORDED.** There is no invite flow. `/team` lists the Seat codes with a copy button (`team.tsx:167`). The recipient's identity is unknown until they claim (#5) | Student (invitee); Team Admin | Seat code, course | `/redeem/:code` |

Other account events that are recorded but are not obviously Notifications: sign-up
(`signup.tsx:41`, always role `student`), a Platform Admin editing a user's name or email
(`admin.users.tsx:119`, `updateUser` :46), category changes (`admin.categories.tsx:167`).

## 7. Events Cadence does not record

These candidates need new state or a scheduler before they could fire:

1. **Refund issued** (#17) and **Refund failed** (#18): no payment provider; no Pending, Issued or
   Failed Refund state in `refunds`.
2. **Course completed** (#30): `enrollments.completedAt` is never written.
3. **Team invite** (#36): no invitee is recorded before a claim.
4. **Course published to interested Students** (#31): no audience (followers, wishlist).
5. **Status transitions** (#31, #32, #35): the old value is not read or stored, so "became
   published" cannot be told apart from "saved again as published".
6. **Who deleted a comment** (#23): only `deletedAt`.
7. **Time-based reminders**, which have no event at all, only a time check against stored data:
   question waiting 3+ days (#24); refund window closing (`REFUND_WINDOW_DAYS = 14`,
   `app/lib/refund-rules.ts:5`); Watch Limit approaching (`REFUND_WATCH_LIMIT_SECONDS`, 1 hour,
   `refund-rules.ts:6`); progress reminders.
8. **Lesson "ready"** (#28): lessons have no published state.
9. **Watch milestones**: only raw `video_watch_events`.

## Sources

- `GLOSSARY.md`: roles, Refund Request and Refund states, Seat terms.
- `docs/adr/0001` to `0004`: refund effects on progress, Enrollment and Seats.
- `app/db/schema.ts`: every table and enum named above.
- `app/lib/mailer.server.ts`, `app/lib/refunds.server.ts`, `app/lib/refund-rules.ts`,
  `app/lib/enrollments.ts`.
- `app/routes.ts` and the route files cited in each row.
- Map issue #1 (the context for Notification, Inbox and the Postmark mailer).
