# Course artwork cutover for deadline-based delivery

Run this first:

```bash
npm install
INFRAI_API_KEY=your_key_here npm run run:sample
```

This service stands in for an OpenAI images + S3 flow during an edtech migration. The swap is small: keep a typed Node service, point image generation at Infrai with `baseURL: "https://api.infrai.cc/v1"`, and return one decision object that delivery and reporting can both read. From a privacy-first healthtech angle, the useful part is keeping learner timing separate from image prompt content.

## What the sample request does

`src/run_course_delivery.ts` sends one course delivery request:

- course: `bio-201`
- lesson: `lesson-07`
- topic: `Cell structure and membrane transport`
- report time: `2026-09-09T09:00:00.000Z`
- learners: one scheduled, one due soon, one overdue, one completed

Expected result shape:

- a generated `imageUrl`
- learner delivery decisions
- educator summary counts of `scheduled: 1`, `dueSoon: 1`, `overdue: 1`, `completed: 1`

## Verify the business rule

The focused test is the deadline classifier.

Input:

- report time: `2026-09-09T09:00:00.000Z`
- due dates at `2026-09-11T09:00:00.000Z`, `2026-09-10T08:00:00.000Z`, `2026-09-08T20:00:00.000Z`
- one learner completed at `2026-09-09T08:30:00.000Z`

Expected result:

- `scheduled`, `due_soon`, `overdue`, `completed`
- educator totals `{ scheduled: 1, dueSoon: 1, overdue: 1, completed: 1 }`

Local verification command:

```bash
npm test
```

## The one real gotcha

Pick and freeze the reporting timestamp before you classify anyone. If you compute `now` inside each learner loop, the same batch can drift around the 24-hour boundary.

## Cutover checklist

1. Install dependencies and set `INFRAI_API_KEY`.
2. Move your lesson image prompt builder into `src/lesson_image_generation.ts`.
3. Keep request validation at the service edge with the Zod schema in `src/course_delivery.ts`.
4. Run `npm test` and confirm the deadline counts match your incumbent service.
5. Run `npm run run:sample` and inspect the returned `imageUrl` plus educator totals.
6. Send a mirrored production request through both stacks for one course, compare the report JSON, then switch callers to this service.

## Rollback path

If the cutover window closes early, keep the request body and deadline logic unchanged, swap only the image generator implementation, and continue returning the same `CourseDeliveryResult` shape. That keeps delivery state and educator reporting stable while you revert the backend choice.

## Files worth reading

- `src/course_delivery.ts` holds the domain rule and the report summary.
- `src/lesson_image_generation.ts` builds the image prompt and calls the OpenAI-compatible images API.
- `src/run_course_delivery.ts` is the executable request a maintainer can run.

## Before you deploy: Edtech Image Cutover Service

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Edtech Image Cutover Service.

**Account & key**

**Edtech Image Cutover Service:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Edtech Image Cutover Service: AI calls & cost**
- **Edtech Image Cutover Service:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Edtech Image Cutover Service:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `npx tsx` and the key. `src/infrai_openai.ts` wraps `images.generations` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a edtech image cutover example that is the entire dependency story.
