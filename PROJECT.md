# RateMe: product plan

This file is the source of truth for **what** RateMe is and **why**. Read it in full before building anything.
For **how** to build it (stack, layout, commands, milestones, guardrails), read [AGENTS.md](AGENTS.md).

Status: planning, as of 2026-12-12. No product code exists yet beyond the Vite + React scaffold.

Items marked **(assumption)** are working guesses that the owner has not confirmed. Build so they are easy to change
(config, constants, seed data), and do not treat them as fixed requirements. Items marked **(decided)** are confirmed.

---

## 1. Summary

RateMe lets anyone rate any business, product or service with a **face emoji instead of stars**, in one tap, with
optional text and photos. It launches in Kenya (Nairobi first) as a **web app installable as a PWA**.

Four ideas define the product:

1. **Faces, not stars.** People pick the face that matches how they felt. Each page shows a **mood mix** (for example
   "62% happy, 21% neutral, 17% unhappy") instead of an average star score.
2. **Anything at a business is rateable, out of the box.** Any signed-in user can add a business. There are **no QR
   codes** and the business does not need to sign up. Each business gets a short, Reddit-style **handle** such as
   `/nairobinationalpark`, where its ratings live. **(decided)**
3. **Public for products and services, private for people.** RateMe rates businesses. Feedback about staff goes
   **privately to the business**. Only business, product and service ratings are public. **(decided)**
4. **Rich reviews, emoji first.** The face is the only required step. Text and photos are optional (audio and video
   come later). Readers vote on public reviews with **"Same here"** and **"Not my experience"** so the most
   representative reviews rise. **(decided)**

Long-term goal: be the place East Africans check before they visit, buy or call, and the tool businesses use to hear
honest feedback about their service.

---

## 2. Decisions and assumptions

### Decided by the owner

| # | Decision |
| --- | --- |
| D1 | Model: rate businesses. Staff feedback is private to the business; product and service ratings are public. |
| D2 | No QR codes. Anyone can rate any business out of the box; businesses can claim their page later. |
| D3 | Reviews = emoji + optional text + photos (MVP), then audio (phase 2), then video (phase 3, once moderation exists). |
| D4 | Every business or place has a unique Reddit-style handle, e.g. `/nairobinationalpark`. |
| D5 | Reviews can be upvoted and downvoted, shown as "Same here" / "Not my experience", with anti-brigading rules. |
| D6 | First platform: web app installable as a PWA. Native apps are out of scope. |
| D7 | Stack: Vite + React frontend, FastAPI backend, Supabase for database, auth and file storage. |
| D8 | Sign-in uses **email** for now. Phone number (OTP) sign-in comes later; design for it but do not build it. |
| D9 | ODPC (Kenya data protection) registration and other legal filings are handled by the owner, not by the code. |

### Assumptions (not yet confirmed)

| # | Assumption | Why it matters |
| --- | --- | --- |
| A1 | Launch city is Nairobi, then other Kenyan towns. | Seed data, map defaults, moderation language. |
| A2 | UI in English and Swahili; reviews may contain Sheng. | Text filters and moderation must handle all three. Ship English first, keep all strings translatable. |
| A3 | Most users are on Android phones with limited data bundles. | Small bundle, compressed media, no autoplay, data saver. |
| A4 | Rating and voting need an account; browsing does not. | One account per person reduces fake reviews. Email now, phone later (D8). |
| A5 | Reviewers are anonymous to the public and to businesses by default. | Users fear retaliation. |
| A6 | A small team builds the MVP in about 3 months. | Sets MVP size. |
| A7 | Public ratings stay free forever; businesses pay for extra tools later. | Paid plans must never change public ratings. |
| A8 | The emoji set is a fixed list of about 8 faces, not every face emoji. | Keeps the mood mix readable and the score mapping reliable. |
| A9 | Held staff feedback for unclaimed businesses is deleted after 12 months. | Retention rule; make the period configurable. |
| A10 | One rating per business per user every 30 days. | Anti-spam; make configurable. |

---

## 3. Users

| User | What they want | Example |
| --- | --- | --- |
| Reviewer | Say how an experience felt, fast, and be heard | Rates a matatu Sacco after a rough ride; tells a clinic its receptionist was dismissive (privately) |
| Reader | Know what to expect before going or buying | Checks the mood mix of a restaurant or phone shop |
| Business owner or manager | Hear honest feedback, fix problems, answer critics | Reads private staff feedback, replies to a public review |
| Moderator (internal) | Keep the platform safe and lawful | Handles reports, takedown requests, flagged media |

Typical things rated: shops, restaurants, salons and barbers, clinics, banks, matatu Saccos, delivery and ride
services, telcos, hotels, events, online sellers, parks and public offices.

---

## 4. Core concepts

### 4.1 Emoji scale (assumption A8)

Users only see faces. Each face maps to a **hidden score** so pages can be sorted, ranked and searched.

| Face | Key | Label | Mood group | Hidden score |
| --- | --- | --- | --- | --- |
| 😍 | `loved` | Loved it | happy | +2 |
| 😊 | `happy` | Happy | happy | +1 |
| 🙂 | `fine` | Fine | neutral | +0.5 |
| 😐 | `neutral` | Neutral | neutral | 0 |
| 😕 | `disappointed` | Disappointed | unhappy | -0.5 |
| 😤 | `frustrated` | Frustrated | unhappy | -1 |
| 😡 | `angry` | Angry | unhappy | -2 |
| 🤢 | `disgusted` | Disgusted | unhappy | -2 |

The faces, labels, groups and scores are an open question and will be user-tested. Store the scale as **data** (one
config/seed table), never hard-code faces or scores in UI or SQL logic. Store the face **key** on each rating, and
compute scores from the scale so it can be re-tuned.

### 4.2 Mood mix and ranking

- **Mood mix:** share of ratings in each mood group (happy / neutral / unhappy), plus the top 3 faces.
- **Ranking score (assumption):** a recency-weighted, small-sample-adjusted average of hidden scores, so one rating
  cannot top a list. Suggested starting formula: weight each rating by `0.5 ^ (age_days / 180)`, then a Bayesian
  average `(C * m + Σ w·s) / (C + Σ w)` with `C = 10` and `m` = the global mean score. Keep the constants configurable.
- Votes on reviews never change the mood mix or ranking score. Only ratings count.

### 4.3 What gets rated

| Target | What it is | Visibility |
| --- | --- | --- |
| **Business** | A place or company: name, category, map location, handle. The anchor for everything else. | Public |
| **Offering** (product or service) | Something the business sells, e.g. "chicken burger", "home delivery". Users can add offerings to a business. | Public |
| **Touchpoint** | A part of the business where staff serve people: front desk, cashier, waiter, driver, support line, security, other. **Fixed list** in the MVP; no free-text touchpoints. | **Private** to the business |

People are **never** rated by name. There is no "staff member" entity.

### 4.4 Out-of-the-box businesses

Any signed-in user can add a business by name, category and map pin. New entries are checked against nearby
businesses with similar names (duplicate check), and users can suggest merges. A business owner can later **claim**
the page after verification.

---

## 5. Handles and votes

### 5.1 Handles (decided D4)

- **Format:** lowercase letters, digits and hyphens; 3 to 30 characters; must start with a letter or digit; no
  leading/trailing or double hyphens. Example: `/javahouse-kimathi`. Unique across RateMe, case-insensitive.
- **Created with the page:** the app suggests a handle from the name and area (e.g. "Java House, Kimathi Street" →
  `javahouse-kimathi`) and the adder can edit it before saving.
- **Branches:** a chain has a parent page (`/javahouse`) and branch pages (`/javahouse-kimathi`). The mood mix shows
  per branch and for the whole brand.
- **Near-duplicates:** a new handle too close to an existing one (e.g. `/javahouse1`, `/java-house`) triggers the
  duplicate check and a prompt to pick the existing page.
- **Reserved names:** a starter list of well-known brands, government bodies and public places can only be used for
  the real entity (assigned by moderators). Offensive or misleading handles are blocked.
- **No squatting:** handles belong to the page, not the user who created it. Creating a page gives no ownership.
- **Change once:** a business that claims its page can request one handle change through the claim flow. The old
  handle keeps **redirecting** forever so shared links still work.
- **Public places** (parks, roads, landmarks) that nobody will claim are managed by RateMe moderators (open question).

### 5.2 Votes on reviews (decided D5)

- **Labels:** "Same here" (up) and "Not my experience" (down). The vote is about whether the review matches the
  reader's experience.
- **Ranking only:** votes change the order of reviews on a page. Downvotes **never** hide or delete a review on their
  own. Removal happens only through reports and moderation.
- **Sorting:** default "Most relevant" (votes + recency), option "Newest". Show counts, e.g. "42 same here".
- **Separate from the mood mix:** votes never change a business's mood mix or ranking.
- **Private feedback has no votes.**

### 5.3 Anti-brigading

- An account is needed to vote; one vote per account per review, which can be changed or removed.
- Votes from new accounts carry less weight until the account has some history (e.g. weight 0.25 for accounts under
  7 days old or with no ratings) **(assumption)**.
- Rate limits per account and per device/IP, plus alerts when a review or page gets a sudden burst of votes.
- Votes by a business's own verified owner accounts on its own page are ignored for ranking.
- Moderators can reset votes on a brigaded review.

---

## 6. Public vs private feedback (decided D1)

| Feedback about | Visible to | Example |
| --- | --- | --- |
| The business overall | Public | "Great place, always clean" |
| An offering (product or service) | Public | "The delivery took 2 hours" |
| A touchpoint (staff) | The verified business only | "The cashier was rude to me" |
| Media that shows people's faces | The verified business only, unless faces are blurred | A photo with a staff member in it |

### Rules for private feedback

- **Held until claimed.** Staff feedback waits in a holding queue until the business claims and verifies its page.
  Held notes are deleted after the retention period (A9, 12 months, configurable). Publicly show only a **count**,
  e.g. "8 private notes waiting for this business", to encourage claims.
- **Verified receivers only.** Only a verified owner/manager of the business can read it.
- **Anonymous by default.** The business sees the note but never who wrote it, unless the reviewer explicitly opts in
  to be contacted.
- **Limited use.** Business terms forbid using feedback to identify, punish or harass reviewers.
- **Status for the reviewer:** "Waiting for the business" → "Delivered" → "Read", plus any reply.
- **No public surface ever:** private notes never appear in public pages, public API responses, search, share cards,
  counts by touchpoint, or analytics visible to anyone but the verified business.

### Routing mixed reviews

Reviews often mix both ("rude cashier and stale bread"). The rating form asks two separate questions:
"How was the product or service?" (public) and "Anything about the staff? Only the business sees this." (private).
A **people-mention check** flags people-related words in the public text (cashier, waiter, attendant, guard, he, she,
yeye, personal names, phone numbers, job titles) and offers to move that sentence to the private part before posting.

---

## 7. Reviews and media (decided D3)

| Media | Phase | Limits | Safety handling |
| --- | --- | --- | --- |
| Emoji | MVP | One per rating, required | None needed |
| Text | MVP | 500 characters | Filter for personal names, phone numbers, emails, abuse and hate speech before posting |
| Photos | MVP | Up to 4, compressed on the device before upload | Strip EXIF/location; auto face blur; nudity/violence checks; held as "processing" until checked |
| Audio | Phase 2 | 60 seconds | Transcribe, run the same text filters, show transcript |
| Video | Phase 3 | 30 seconds, low resolution | Face blur, content checks, no autoplay, tap to load |

Principles:

- **People in media go private.** If a photo shows a face that cannot be blurred reliably, it moves to the private
  side for the business only.
- **Machines first, people second.** Automatic checks run on every upload; only flagged items reach a moderator.
- **Light on data.** Thumbnails first, full media on tap, a "data saver" setting hides media.

---

## 8. Key user flows

Target: a signed-in user posts a rating in **under 10 seconds**.

### 8.1 Rate a business

1. Search by name or handle (`/nairobinationalpark`), or open **Near me** (list + map around the user's location).
2. Open the business page, tap **Rate**.
3. Pick a face. The rating can be posted now.
4. Optionally say what it was about: the place overall, an offering, or a touchpoint.
5. Optionally add public text and up to 4 photos, and/or a private note for the staff part.
6. If the people-mention check fires on public text, review the warning (move to private / edit / post anyway).
7. See the updated mood mix and, for a private note, its delivery status.

Signed-out users who tap **Rate** sign in with email (magic link or 6-digit code) and return to the same step.

### 8.2 Add a missing business

1. Search finds nothing; tap **Add it**.
2. Enter name and category; drop a map pin (defaults to the user's location).
3. The app shows similar businesses nearby: "Is it one of these?"
4. If not, the page is created with a suggested, editable handle, and the user goes straight to the rating screen.

### 8.3 Claim a business

1. Owner taps **Is this your business?** on the page.
2. Verifies with one of: a code by call/SMS to the listed business number (later), a work email on the business
   domain (MVP: email code), or a business registration certificate checked by a moderator.
3. Once verified: sees held private feedback, replies to public reviews, edits page details, may request one handle
   change.
4. Disputed claims (two claimants) go to manual review.

### 8.4 Report a review

1. Anyone taps **Report** and picks a reason: false, abusive, names a person, private info, spam, other.
2. High-risk reasons (names a person, private info) hide the review at once pending review; others stay up.
3. A moderator decides within 48 hours (target). Both sides are told the outcome. Every decision is logged.

### 8.5 Moderate

Moderators see a queue of reports and flagged media, can hide/restore reviews, move content to private, merge
duplicate businesses, assign reserved handles, reset votes, approve/reject claims, and every action is written to an
append-only decision log.

---

## 9. MVP scope

The MVP is a PWA where signed-in users add and rate Nairobi businesses with emoji, text and photos, and owners can
claim pages to read private staff feedback.

### In the MVP

- PWA: installable, works on low-end Android, basic offline viewing of recently opened pages.
- **Email sign-in** (Supabase Auth: magic link and/or email OTP code). Browsing without an account.
- Business pages: add, search (name and handle), Near me with a map, duplicate check, suggest a merge, unique handles
  with redirects, branches.
- Rating: emoji scale, mood mix, offerings, fixed touchpoint list.
- Reviews: text and up to 4 photos with filters and face blur; "Same here" / "Not my experience" votes with relevance
  sorting.
- Public/private split with the people-mention warning.
- Claim flow (email code to a business-domain address, or document upload checked by a moderator).
- Owner view: held private feedback, replies to public reviews, page edits, one handle change.
- Report button, moderation queue, decision log.
- Limits: one rating per business per user every 30 days (A10); rate limits per account and device/IP.
- Terms of use, privacy policy pages, consent at sign-up, download-my-data and delete-my-account.

### Not in the MVP

- Phone number sign-in (later, per D8).
- Audio and video reviews.
- Rating people by name, free-text touchpoints.
- Paid business dashboard, analytics, billing (M-Pesa).
- Native Android/iOS apps.
- Social features: follows, feeds, public profiles, badges.
- Countries other than Kenya.

---

## 10. Data model (conceptual)

Names are guidance; AGENTS.md fixes the actual schema conventions.

| Entity | Key fields | Notes |
| --- | --- | --- |
| `profiles` | `id` (= auth user id), `display_name` (optional, never shown on reviews by default), `locale`, `created_at`, `role` (`user`/`moderator`/`admin`) | Email lives in Supabase Auth only. Leave room for a verified phone later. |
| `categories` | `id`, `slug`, `name_en`, `name_sw` | Seeded. |
| `businesses` | `id`, `handle`, `name`, `category_id`, `location` (PostGIS point), `address_text`, `parent_id` (brand/branch), `status` (`active`/`merged`/`hidden`), `merged_into_id`, `created_by`, `created_at` | `created_by` gives no rights. |
| `handle_redirects` | `old_handle`, `business_id`, `created_at` | Old handles resolve forever. |
| `reserved_handles` | `handle`, `reason`, `assigned_business_id` | Starter list of brands, public bodies, places. |
| `business_members` | `business_id`, `user_id`, `role` (`owner`/`manager`), `verified_at` | Only rows here can read private notes. |
| `claims` | `id`, `business_id`, `user_id`, `method` (`email`/`document`/`phone` later), `status`, `evidence_path`, `reviewed_by`, timestamps | |
| `offerings` | `id`, `business_id`, `name`, `kind` (`product`/`service`), `created_by` | |
| `touchpoints` | `id`, `key`, `label_en`, `label_sw` | Fixed seeded list. |
| `emoji_scale` | `key`, `emoji`, `label_en`, `label_sw`, `mood_group`, `score`, `sort_order`, `active` | Data, not code. |
| `ratings` | `id`, `user_id`, `business_id`, `offering_id` (nullable), `face_key`, `public_text` (nullable, ≤ 500), `status` (`published`/`hidden`/`pending`), `created_at` | Public part. One per business per user per 30 days. |
| `private_notes` | `id`, `rating_id`, `business_id`, `touchpoint_id`, `face_key` (optional), `text`, `contact_opt_in`, `status` (`held`/`delivered`/`read`), `expires_at`, `created_at` | Never exposed publicly. Business sees it without `user_id`. |
| `media` | `id`, `owner_user_id`, `rating_id` or `private_note_id`, `kind` (`photo` now), `visibility` (`public`/`private`), `status` (`processing`/`ready`/`rejected`/`moved_private`), `storage_path`, `thumb_path`, `width`, `height` | Originals never public. |
| `votes` | `rating_id`, `user_id`, `value` (+1/-1), `weight`, `created_at` | One per user per review. |
| `replies` | `id`, `rating_id` or `private_note_id`, `business_id`, `author_user_id`, `text`, `created_at` | Business replies. |
| `reports` | `id`, `target_type`, `target_id`, `reporter_id`, `reason`, `details`, `status`, `created_at` | |
| `moderation_actions` | `id`, `moderator_id`, `action`, `target_type`, `target_id`, `reason`, `created_at` | Append-only log. |
| `merge_suggestions` | `id`, `from_business_id`, `into_business_id`, `suggested_by`, `status` | |
| `business_stats` | `business_id`, counts per face and mood group, `rank_score`, `held_private_count`, `updated_at` | Materialised or recomputed on write. |

---

## 11. Legal and compliance (Kenya)

Not legal advice; the owner handles legal review and ODPC registration (D9). The code must still make compliance
possible:

- **Data Protection Act 2019:** collect the minimum (email now, phone later; no national ID numbers); consent at
  sign-up; let users download and delete their data; delete media when its review is removed; keep an audit trail.
- **Defamation risk:** clear terms, fast report and takedown, a right of reply for businesses, a log of every
  moderation decision.
- **Computer Misuse and Cybercrimes Act 2018:** support verified court/police data requests: give only what is
  ordered and log it (manual process; the decision log must record it).
- **Staff privacy:** no names, photos or badge numbers of staff in public; reviewers anonymous to businesses.
- **Data location:** where Supabase is hosted vs Kenya's cross-border transfer rules is an open question for the owner.

---

## 12. Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Fake or paid reviews; review bombing by rivals | High | One account per person (email now, phone later), device/IP limits, 30-day rating limit, pattern detection, "verified visit" later |
| Empty pages at launch | High | Seed key categories in a few Nairobi areas; WhatsApp/TikTok share cards |
| Staff named or shown publicly | High | Public/private split, people-mention check, face blur, people-media moved private |
| Business retaliates against a reviewer | High | Anonymous by default, contact only by opt-in, terms forbid retaliation |
| Defamation claims | Medium | Terms, takedown, right of reply, decision log |
| Fake claims of a business page | Medium | Verification, manual review of disputes |
| Duplicate business pages | Medium | Name + distance match on creation, merge suggestions, moderator merges |
| Vote brigading | Medium | Account to vote, one vote per review, low weight for new accounts, burst alerts, owner votes ignored, downvotes never hide |
| Handle squatting or misleading handles | Low | Handles belong to pages, reserved list, near-duplicate check |
| Moderation and storage cost grow with media | Medium | Photos only in MVP, compression, caps, automatic checks first |
| Emoji meaning differs between people | Low | Fixed set with labels, user testing |

---

## 13. Business model (later)

Public ratings stay free. Revenue comes from businesses paying for tools on top of their private feedback.

| Plan | For | Includes | Price idea |
| --- | --- | --- | --- |
| Free | Any claimed business | Read private feedback, reply, edit page | Free |
| Pro | Single-location businesses | Dashboard by touchpoint and month, alerts, export, mood trends | ~KES 1,000–2,000/month via M-Pesa (to test) |
| Multi-branch | Chains, banks, Saccos, telcos | Branch comparison, team views, API | Custom |

**Paid plans must never change public ratings or hide reviews.** Nothing paid is built in the MVP.

---

## 14. Roadmap

Each phase starts when the previous gate is met, not on a date.

| Phase | Focus | Ships | Gate |
| --- | --- | --- | --- |
| 0. Prepare (~4 weeks) | Validate | Emoji set tested with 20–30 people, terms and privacy policy, screen designs (legal by owner) | Emoji set and legal basics signed off |
| 1. MVP (~3 months) | Rate Nairobi businesses | Everything in section 9 | 1,000 monthly raters, 100 claimed businesses |
| 2. Voice and trust | Richer, trusted reviews | Phone OTP sign-in, audio reviews with transcripts, "verified visit", better fake detection, Swahili filters | Moderation keeps up within 48 h |
| 3. Business tools and video | First revenue | Pro dashboard, M-Pesa billing, video reviews with face blur | 10% of claimed businesses paying |
| 4. Grow | More places | Other Kenyan towns, East Africa; native app only if the PWA limits growth | Set after phase 3 |

---

## 15. Success metrics

North star: **ratings posted per week**.

| Metric | MVP target |
| --- | --- |
| Ratings posted per week | Grows week on week |
| Share of ratings with text or photos | ≥ 30% |
| Time to post a rating (signed in) | < 10 seconds |
| Monthly active raters | 1,000 by end of phase 1 |
| Businesses claimed | 100 by end of phase 1 |
| Private feedback delivered within 30 days | Most of it |
| Reports handled within 48 hours | 95% |
| PWA installs / visitors | Track from day one |

---

## 16. Open questions

Do not resolve these silently in code. Pick the safest reversible default, make it configurable, and note it in the PR.

1. Fixed face set (A8), or any face emoji grouped into moods behind the scenes?
2. Which faces, labels and scores go in the set?
3. Allow anonymous one-tap ratings with lower weight, or require an account (A4)?
4. Retention for held staff feedback: 6, 12 or 24 months (A9)?
5. Can a reviewer reveal their identity to the business (e.g. for a refund)? MVP: opt-in contact flag only.
6. Are public offices (government departments, hospital wards) rateable at launch?
7. Which Nairobi areas and categories to seed first?
8. Where to host data: Kenya, or abroad under the Act's transfer rules?
9. Who moderates at launch, and in which languages?
10. Can businesses reply once per review or many times? MVP: one reply per review, editable.
11. Final product name and trademark/domain availability.
12. Who manages handles for public places (parks) that no business will claim? MVP: moderators.
13. Should reviewers see who voted on their review? MVP: counts only.

---

Original plan document: https://claude.ai/artifact/2GJbBN6Q6hM78XrBK2ouqd
