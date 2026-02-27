# ProjectV — System Architecture Document

**AI-Powered Video Social Platform with Fact-Checking**
Version 1.0 | February 2026 | CONFIDENTIAL

---

## 1. Executive Summary

ProjectV is a video-first social media platform where users share short-form video content and optionally verify their claims using AI-powered fact-checking. The platform combines the familiar TikTok-style vertical video experience with a transparent trust layer, giving audiences the information they need to evaluate what they watch.

The core innovation is opt-in verification: creators choose whether to run their posts through an AI pipeline that extracts claims from speech, searches for sources, and attaches a trust verdict. This creates a social incentive toward truthfulness without forcing moderation or censorship.

### Key Principles

- **Trust through transparency, not censorship** — misleading content is labeled, never suppressed
- **Verification is opt-in** — creators choose to verify, audiences reward those who do
- **Video is the medium, conversation is the product** — people talk via video, discuss via comments
- **Simple and fast** — the AI pipeline must complete in under 90 seconds
- **English only at launch** — international expansion planned for later phases

---

## 2. Technology Stack

The system is split into two backend services (Node.js API and Python AI service) connected to managed infrastructure for video, auth, and storage.

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Mobile App | React Native (Expo) | iOS and Android client |
| API Layer | Node.js (Fastify) | Business logic, routing, job orchestration |
| AI Service | Python (FastAPI) | Transcription, claim extraction, fact-checking |
| Database | Supabase (PostgreSQL) | Users, posts, claims, verdicts, relationships |
| Auth | Supabase Auth | Email/phone sign-up, social login, session management |
| Vector Search | pgvector (via Supabase) | Claim similarity search for caching previous checks |
| Video Infra | Mux or Cloudflare Stream | Upload, transcoding, adaptive streaming, CDN delivery |
| Transcription | Deepgram Nova-2 | Audio-to-text with timestamps and speaker diarization |
| LLM (Extraction) | Claude Haiku or GPT-4o mini | Fast claim extraction from transcripts |
| LLM (Verdict) | Claude Sonnet or GPT-4o | Nuanced fact-checking with source analysis |
| Web Search | Brave Search or Tavily API | Real-time source retrieval for fact-checking |
| Job Queue | BullMQ + Redis | Async video processing pipeline |
| Moderation | Hive Moderation | Visual content scanning (nudity, violence, etc.) |
| ID Verification | Stripe Identity or Persona | Optional identity verification for checkmark badge |

---

## 3. System Architecture

### 3.1 High-Level Overview

The system consists of three main layers: the mobile client, the Node.js API (orchestration), and the Python AI service (intelligence). All data flows through Supabase, and video is handled by a managed video platform.

#### Request Flow

```
React Native App (Expo)
    │
    ├── REST API ───────────→ Node.js API (Fastify)
    │                           │
    ├── Video Upload ───────→ Mux / Cloudflare Stream
    │                           │
    └── Realtime (WS) ─────→ Supabase Realtime

Node.js API
    │
    ├── Read/Write ────────→ Supabase (Postgres)
    ├── Queue Jobs ────────→ BullMQ (Redis)
    └── AI Requests ───────→ Python AI Service (FastAPI)

Python AI Service
    │
    ├── Transcribe ────────→ Deepgram API
    ├── Extract Claims ────→ LLM (Haiku / GPT-4o mini)
    ├── Search Sources ────→ Brave Search / Tavily
    └── Fact-Check ────────→ LLM (Sonnet / GPT-4o)
```

---

### 3.2 Verification Pipeline

The verification pipeline is the core of ProjectV. It runs asynchronously when a user taps "Verify & Post" and must complete within 90 seconds to maintain a good user experience.

#### Pipeline Stages

| Stage | Service | Input | Output | Target Time |
|-------|---------|-------|--------|-------------|
| 1. Audio Extraction | Node.js Worker | Video file URL from Mux | Audio file (WAV/MP3) | < 5 sec |
| 2. Transcription | Deepgram Nova-2 | Audio file | Timestamped transcript with speaker IDs | < 10 sec |
| 3. Claim Extraction | LLM (fast model) | Full transcript text | Array of checkable claims with timestamps | < 8 sec |
| 4. Source Retrieval | Brave/Tavily (parallel) | Each claim text | Top 5 sources per claim | < 15 sec |
| 5. Fact-Check | LLM (strong model, parallel) | Claim + sources | Verdict, confidence score, summary, source links | < 15 sec |
| 6. Store Results | Supabase | All verdicts | Claims and verdicts linked to post | < 2 sec |

Stages 4 and 5 run in parallel across all claims. A video with 3 claims runs 3 source searches and 3 fact-checks simultaneously, not sequentially. This is critical for staying under the 90-second ceiling.

#### Verdict Definitions

| Verdict | Confidence | Meaning |
|---------|-----------|---------|
| Verified | ≥ 0.7 | Multiple reliable sources confirm the claim |
| Misleading | ≥ 0.7 | Claim is partially true but missing important context or overstated |
| Disputed | ≥ 0.7 | Reliable sources disagree with each other on this claim |
| Unverified | < 0.7 | Cannot find enough reliable sources to make a confident judgment |
| Opinion | N/A | Statement is subjective and not a factual claim — not checked |

#### Multi-Claim Posts

When a video contains multiple claims with different verdicts, the post displays the lowest-confidence verdict as the overall badge. Users can tap to see the breakdown of each individual claim. For example, if a video has two Verified claims and one Misleading claim, the overall badge shows Misleading with a note like "3 claims checked — tap for details."

#### Claim Extraction Prompt Design

The claim extraction step must reliably distinguish between factual claims and non-checkable content. The LLM is instructed to categorize each sentence as one of the following:

- **Factual claim** — a statement that can be verified against external sources (e.g., "Vitamin D cures depression")
- **Opinion** — a subjective statement reflecting personal views (e.g., "I think the economy feels bad")
- **Personal anecdote** — a first-person experience that cannot be externally verified (e.g., "I took it and felt better")
- **Vague statement** — too general to meaningfully check (e.g., "Things are getting worse")
- **Hyperbole or humor** — clearly not intended as literal fact (e.g., "I've told you a million times")

Only items categorized as factual claims proceed to the source retrieval and fact-checking stages. Compound claims (e.g., "The US spends more on healthcare than anyone and has the worst outcomes") are split into separate checkable claims.

#### Caching and Optimization

To reduce costs and improve speed, previously checked claims are cached using vector similarity via pgvector. When a new claim is extracted, the system first searches for semantically similar claims that have already been checked. If a match is found with high similarity (cosine similarity > 0.95), the cached verdict is reused instead of running a fresh web search and LLM call. This is especially effective for common claims that many users might repeat.

---

## 4. Database Schema

All data is stored in Supabase (PostgreSQL) with pgvector enabled for claim embeddings. Row-level security (RLS) policies enforce access control. Below are the core tables.

### 4.1 Users

| Column | Type | Description |
|--------|------|-------------|
| id | uuid (PK) | Primary key, matches Supabase Auth UID |
| username | varchar(30) | Unique handle |
| display_name | varchar(100) | Display name |
| avatar_url | text | Profile photo URL |
| bio | varchar(300) | Profile bio |
| is_id_verified | boolean | Whether user completed ID verification |
| verified_post_count | integer | Total posts submitted for verification |
| verified_success_count | integer | Posts that received Verified verdict |
| follower_count | integer | Denormalized follower count |
| following_count | integer | Denormalized following count |
| created_at | timestamptz | Account creation time |

Credibility score is calculated as (verified_success_count / verified_post_count * 100). This is computed on read, not stored, to stay consistent. Only displayed to the user in their private analytics. The score is not shown on public profiles.

### 4.2 Posts

| Column | Type | Description |
|--------|------|-------------|
| id | uuid (PK) | Post identifier |
| user_id | uuid (FK → users) | Post author |
| video_url | text | Mux/Cloudflare playback URL |
| video_asset_id | varchar | Mux/Cloudflare asset ID |
| caption | varchar(500) | Post caption |
| transcript | text | Full transcript from Deepgram (null if not verified) |
| is_verified | boolean | Whether user opted into verification |
| overall_verdict | varchar(20) | Lowest verdict across all claims (null if unverified) |
| verification_status | varchar(20) | pending / processing / complete / failed |
| appeal_used | boolean | Whether creator has used their one appeal |
| like_count | integer | Denormalized like count |
| comment_count | integer | Denormalized comment count |
| share_count | integer | Denormalized share count |
| view_count | integer | Total views |
| watch_time_avg | float | Average watch completion percentage |
| moderation_status | varchar(20) | clean / flagged / removed |
| created_at | timestamptz | Post creation time |

### 4.3 Claims

| Column | Type | Description |
|--------|------|-------------|
| id | uuid (PK) | Claim identifier |
| post_id | uuid (FK → posts) | Parent post |
| claim_text | text | The extracted claim |
| claim_type | varchar(20) | factual / opinion / anecdote / vague / hyperbole |
| start_time | float | Timestamp in video where claim begins (seconds) |
| end_time | float | Timestamp in video where claim ends (seconds) |
| verdict | varchar(20) | verified / misleading / disputed / unverified |
| confidence | float | AI confidence score (0.0 to 1.0) |
| summary | text | Human-readable explanation of the verdict |
| embedding | vector(1536) | Claim embedding for similarity search cache |
| created_at | timestamptz | When the claim was processed |

### 4.4 Sources

| Column | Type | Description |
|--------|------|-------------|
| id | uuid (PK) | Source identifier |
| claim_id | uuid (FK → claims) | Parent claim |
| title | varchar(500) | Source page title |
| url | text | Source URL |
| snippet | text | Relevant excerpt from the source |
| trust_level | varchar(20) | high / medium / low (based on domain reputation) |

### 4.5 Comments

| Column | Type | Description |
|--------|------|-------------|
| id | uuid (PK) | Comment identifier |
| post_id | uuid (FK → posts) | Parent post |
| user_id | uuid (FK → users) | Comment author |
| parent_comment_id | uuid (FK → comments) | For reply threads (null if top-level) |
| body | text | Comment text |
| is_verified | boolean | Whether commenter opted to verify |
| verdict | varchar(20) | Verdict if verified (null otherwise) |
| like_count | integer | Denormalized like count |
| created_at | timestamptz | Comment creation time |

### 4.6 Challenges

| Column | Type | Description |
|--------|------|-------------|
| id | uuid (PK) | Challenge identifier |
| post_id | uuid (FK → posts) | Challenged post |
| challenger_id | uuid (FK → users) | User who submitted the challenge |
| reason | text | Why the challenger disagrees with the verdict |
| status | varchar(20) | pending / processing / resolved |
| original_verdict | varchar(20) | Verdict before re-check |
| new_verdict | varchar(20) | Verdict after re-check (may be the same) |
| created_at | timestamptz | Challenge submission time |

### 4.7 Supporting Tables

Additional tables include: follows (user_id, followed_id), likes (user_id, post_id), comment_likes (user_id, comment_id), reports (user_id, post_id, reason, status), and notifications (user_id, type, reference_id, read, created_at). These follow standard social platform patterns and use composite primary keys where appropriate.

---

## 5. Feed Algorithm

### 5.1 For You Feed

The For You feed is the primary discovery mechanism. Posts are scored using a weighted formula that balances engagement, trust, and freshness.

#### Scoring Formula

```
score = (engagement × 0.60) + (trust × 0.25) + (freshness × 0.15)
```

#### Signal Breakdown

| Signal | Weight | Components |
|--------|--------|-----------|
| Engagement | 60% | Watch completion rate, likes, comments, shares, replays, follow-after-watch |
| Trust | 25% | Verified badge boost, creator credibility score (internal), no penalty for misleading |
| Freshness | 15% | Recency of post, trending velocity, new creator discovery boost |

Misleading posts are not suppressed. They appear in the feed with their label visible. The trust signal is additive only: verified posts and high-credibility creators get a boost, but unverified or misleading posts simply do not receive the bonus. Over time, if users naturally engage less with misleading content, the engagement signal will organically reduce its reach without explicit suppression.

#### Personalization

The feed also incorporates user-level personalization signals: topics the user engages with most, creators they frequently watch, and content formats they prefer (e.g., talking head vs. screen share). These are used as multipliers on the base score, not as primary ranking factors. At launch, a simpler version using topic-based collaborative filtering is sufficient.

### 5.2 Following Feed

The Following feed is strictly chronological. It shows all posts from accounts the user follows, sorted newest-first with no algorithmic ranking. This gives users a reliable, unfiltered view of content from people they chose to follow.

---

## 6. Content Moderation

Content moderation is separate from fact-checking. It handles safety violations like nudity, violence, hate speech, and spam. The approach is permissive: only the worst content is removed. Controversial opinions and misleading content stay up with labels.

### 6.1 Moderation Pipeline

Moderation runs asynchronously after a post goes live, in parallel with the verification pipeline if the user opted into that.

```
Post goes live immediately
    │
    ├── Hive Moderation scans video frames
    │       → Nudity, violence, gore, weapons detection
    │
    ├── LLM scans transcript (reuse from verification pipeline)
    │       → Hate speech, slurs, targeted harassment, threats
    │
    └── Results written to post.moderation_status
            → severe violation: auto-remove + notify creator
            → borderline: flag for manual review queue
            → clean: no action
```

### 6.2 Removal Criteria

| Action | Content Type |
|--------|-------------|
| Auto-Remove | Nudity/sexual content, graphic violence, direct threats, CSAM (zero tolerance), spam/scam |
| Flag for Review | Borderline harassment, suggestive but not explicit content, potential impersonation |
| No Action | Controversial opinions, heated debates, misleading claims (handled by fact-check), offensive humor |

### 6.3 User Reporting

Users can report any post by tapping a report button. Reports include a reason category (harassment, spam, nudity, violence, misinformation, other). Posts with multiple reports are escalated to higher priority in the manual review queue. Repeat offenders receive warnings, temporary suspensions, and eventually permanent bans through a graduated enforcement system.

---

## 7. Community Features

### 7.1 Comments

Comments are text-based and attached to video posts. They support threaded replies (one level deep). Commenters can optionally verify their comments using the same fact-checking pipeline (text claims only, skipping the audio step). Video creators can enable a "Require Verification" setting on their posts, which forces all commenters to verify their comments before they appear.

### 7.2 Challenges

Any user can challenge a verified post's verdict. Challenges are limited to 3 per user per day to prevent spam. When a challenge is submitted, the user provides a reason explaining why they believe the verdict is incorrect. This triggers a re-check: the original claim is re-run through the fact-checking pipeline with the challenger's context included as additional input to the LLM. Both the creator and the challenger are notified of the result.

### 7.3 Appeals

Creators get one appeal per post. If a creator disagrees with a verdict on their own post, they can tap "Appeal" to trigger a full re-run of the verification pipeline. This accounts for cases where the AI made an incorrect judgment, or where web sources have been updated since the original check. The new verdict replaces the old one and is final — no further appeals are allowed on that post.

### 7.4 Engagement

- **Likes** — single tap to like a post or comment
- **Shares** — copy link or share to external platforms
- **Reply threads** — one level of nesting under top-level comments
- **Follow/unfollow** — follow creators to see their content in the Following feed

---

## 8. User Profiles & Identity

### 8.1 Profile Structure

Profiles display: username, avatar, bio, follower/following counts, a grid of the user's videos, and optionally an ID-verified checkmark. Credibility scores are not shown publicly. Creators can view their own credibility stats in a private analytics section within settings.

### 8.2 Credibility System

Credibility is calculated as a simple weighted ratio: (verified_success_count / verified_post_count) × 100. This represents the percentage of a user's verified posts that received a "Verified" verdict. Only posts the user chose to verify count — unverified posts have no impact.

- **Minimum threshold:** credibility score is not calculated or used until a user has at least 5 verified posts
- **Internal use:** the score feeds into the feed algorithm's trust signal (25% weight)
- **Private visibility:** creators see their own score in settings, but it is never shown on public profiles
- **No decay:** the score is a lifetime ratio that updates with each new verified post

### 8.3 Identity Verification

- **Basic (default):** email or phone verification through Supabase Auth
- **ID Verified (optional):** users submit government ID through Stripe Identity or Persona, receive a checkmark badge on their profile
- The checkmark means "this is a real person" — it is separate from content credibility
- No expert tiers at launch — keep identity simple

---

## 9. App Structure & Navigation

### 9.1 Navigation

The app uses a bottom tab bar with four tabs:

| Tab | Screen | Description |
|-----|--------|-------------|
| Home | Feed | For You / Following toggle at top. Vertical swipe video feed. |
| Create | Camera/Upload | Record or upload video. Post Now or Verify & Post buttons. |
| Activity | Notifications | Likes, comments, follows, challenge results, verdict results. |
| Profile | User Profile | Video grid, settings, private credibility analytics. |

### 9.2 Core User Flows

**Watching Content:**
Open app → land on For You feed → swipe vertically through videos. Verified posts show a badge overlay (tap to see sources). Right side: like, comment, share, challenge buttons. Bottom: creator info, caption, verification badge.

**Posting (Unverified):**
Tap Create → record video or upload from gallery → add caption → tap "Post Now" → video goes live immediately with no labels.

**Posting (Verified):**
Tap Create → record video or upload from gallery → add caption → tap "Verify & Post" → "Checking your claims..." loading screen (30-90 seconds) → post goes live with verdict badge and sources attached.

**Challenge Flow:**
While watching a verified post → tap the verdict badge → tap "Challenge this verdict" → write reason → submit → re-check runs asynchronously → both creator and challenger notified of result.

**Appeal Flow:**
Creator views their post with a Misleading verdict → tap "Appeal" → full pipeline re-runs → new verdict replaces old one → result is final.

---

## 10. Cost Estimates Per Verified Video

The following are approximate per-video costs for a 60-second verified video with 2-3 claims. These will vary based on provider pricing and video length.

| Service | Estimated Cost | Notes |
|---------|---------------|-------|
| Deepgram Transcription | $0.01 | ~$0.0059/min for Nova-2 |
| LLM — Claim Extraction | $0.005 - $0.01 | Fast model, short prompt |
| Web Search (per claim) | $0.01 - $0.03 | 2-3 searches per claim |
| LLM — Fact-Check (per claim) | $0.01 - $0.02 | Strong model, longer prompt with sources |
| Video Hosting (Mux) | ~$0.03 | Storage + delivery per video |
| **Total per verified video** | **$0.07 - $0.15** | Varies with claim count and video length |

Unverified posts only incur the video hosting cost (~$0.03). The opt-in model significantly reduces overall costs since not every video hits the AI pipeline. Claim caching via pgvector further reduces costs for commonly repeated claims.

---

## 11. Phased Build Plan

### Phase 1: Foundation (Weeks 1-4)

- Supabase project setup: database schema, auth configuration, RLS policies
- Node.js API: user registration, authentication endpoints, basic CRUD
- React Native (Expo) project: navigation shell, auth screens, profile screen
- Video upload integration with Mux or Cloudflare Stream
- Basic video feed (chronological, no algorithm yet)

### Phase 2: Verification Pipeline (Weeks 5-8)

- Python AI service: FastAPI setup, Deepgram integration for transcription
- Claim extraction pipeline with LLM integration
- Web search integration (Brave or Tavily) for source retrieval
- Fact-checking LLM pipeline with verdict generation
- BullMQ job queue for async video processing
- Verification UI: "Verify & Post" flow, loading screen, verdict badge display, source list

### Phase 3: Feed & Discovery (Weeks 9-10)

- For You feed algorithm implementation (engagement + trust + freshness scoring)
- Following feed (chronological)
- Like, comment, share functionality
- Notification system for activity tab

### Phase 4: Community & Trust (Weeks 11-14)

- Challenge system: UI, re-check pipeline, notifications
- Appeal system: one-per-post re-run flow
- Comment verification (opt-in and creator-required modes)
- Content moderation: Hive integration for video, LLM for transcript text
- User reporting system with review queue
- ID verification integration (Stripe Identity or Persona)
- Claim caching with pgvector for cost optimization

### Phase 5: Polish & Launch (Weeks 15-16)

- Performance optimization: feed loading, video buffering, pipeline speed
- Private credibility analytics in user settings
- Onboarding flow for new users
- App Store and Google Play submission
- Beta testing with initial user group

---

*End of Document — ProjectV Architecture v1.0*