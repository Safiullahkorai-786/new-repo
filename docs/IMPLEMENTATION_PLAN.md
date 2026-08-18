# ShahZap Implementation Plan

## Phase 0 — Foundation
- Product specification
- Repository cleanup/migration plan
- Environment variables
- Supabase client/server utilities
- TypeScript database types
- Design tokens and responsive shell

## Phase 1 — Identity & onboarding
- Anonymous/pseudonymous session
- Safe age-band onboarding
- Interface/chat language
- Gender/orientation preferences
- Interests
- Visibility controls
- Profile progression

## Phase 2 — Matching
- Presence
- Match queue
- Safety compatibility
- Preference scoring
- Interest timeout
- Random fallback
- Block avoidance

## Phase 3 — Realtime chat
- Conversation lifecycle
- Messages
- Translation adapter
- Chat Pass state
- Next/leave
- Report/block

## Phase 4 — Trust & safety
- Turnstile/anti-bot
- Rate limits
- Moderation queue
- Reports
- Bans
- Temporary conversation retention
- Admin audit trail

## Phase 5 — Gamification
- XP
- Levels
- Zap Points
- Region Credits
- Streaks
- Quests
- Achievements
- Reward ledger

## Phase 6 — Monetization
- Rewarded web ads
- 30-minute Chat Pass
- Premium
- Region targeting
- Referral milestones
- Anti-fraud rules

## Phase 7 — Admin
- Users
- Live presence
- Active chats
- Reports
- Moderation
- Rewards
- Ads
- Premium
- Configurable product rules
- Analytics

## Phase 8 — SEO/PWA
- Public server-rendered pages
- Metadata
- Sitemap
- Structured data
- Blog
- PWA manifest/service worker strategy
- Performance/Core Web Vitals

## Phase 9 — Mobile
- Reuse backend and product rules
- Android client
- iOS client
- Platform-appropriate advertising and safety controls

## Engineering rule
Each phase must be testable before moving to the next. No production deployment should expose unfinished safety-critical matching or moderation paths.
