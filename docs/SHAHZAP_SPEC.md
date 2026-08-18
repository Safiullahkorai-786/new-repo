# ShahZap — Product Specification v0.1

## Product
ShahZap is a privacy-first anonymous/pseudonymous social discovery product centered on random one-to-one chat, intelligent matching, language translation, gamified progression, rewards, geographic targeting, and strong moderation.

## Core principles
- Never interrupt an active conversation with an advertisement.
- Use age compatibility as the safety boundary; generation is an optional discovery preference.
- Keep exact age private by storing/displaying age bands.
- Interest matching has a configurable timeout, then falls back to a safe random match.
- Interface language and chat language are separate preferences.
- Profile customization unlocks progressively, but all uploaded content remains moderated.
- Rewards should favor meaningful activity and make abuse economically unattractive.
- Public SEO content is indexable; private conversations are not.
- Web is built mobile-first and should support PWA and later native apps.

## Matching order
1. Safety compatibility
2. Age compatibility
3. Gender preferences
4. Orientation preferences
5. Exclusions / blocks
6. Language compatibility
7. Generation preference
8. Interests
9. Country / region targeting
10. Random compatible fallback

## Age model
Private age bands:
- under_13: not eligible for random stranger chat
- 13_15: young-teen safety pool
- 16_17: older-teen safety pool
- 18_20: young-adult pool
- 21_29
- 30_44
- 45_59
- 60_plus

Exact bands and eligibility must receive a dedicated safety/legal review before public launch.

Generation labels are derived from age bands where appropriate and are never the primary safety control.

## Interest matching
Users choose a wait time: 5, 10, 15, 30, 45, or 60 seconds. ShahZap first seeks compatible interest matches. If none is available by the selected timeout, it falls back to the best safe random match.

## Languages
- `interface_language`: application UI language.
- `chat_language`: preferred conversation language.
- Translation stores the original message plus translated representation instead of replacing the original.

## Privacy controls
Users can separately control visibility of:
- display name
- avatar
- gender
- age band
- generation
- interests
- country
- online status

Users can opt out of the online directory while remaining eligible for random matching.

## Social
- Add Friend after conversations.
- Friend requests are accepted/declined without automatically revealing private identity information.
- Persistent friend messaging is a later milestone.
- Block is available from the first release.

## Trust & safety
Report reasons:
- harassment
- spam
- hate speech
- sexual content
- scam
- impersonation
- underage concern
- threatening behavior
- other

Required controls include rate limiting, anti-bot protection, spam detection, duplicate-message protection, temporary/permanent bans, blocked-user matching prevention, suspicious-account detection, and report throttling.

Recent completed conversations may be retained temporarily for moderation/abuse investigation and must be clearly described in the privacy policy.

## Progression economy
### ⚡ XP
Progression metric used for level calculation and activity progression.

### ⚡ Zap Points
Spendable gameplay resource for useful profile and convenience unlocks such as custom name, avatar, cosmetics, Chat Passes, streak protection, and small perks.

### 🌎 Region Credits
Spendable geographic targeting resource for country/region matching.

### 🎁 Time Passes
Temporary entitlements such as 30-minute, 24-hour, or 7-day ad-free Chat Pass access.

Example profile progression from the source discussion:
- launch: generated name + default avatar + basic interests
- 25 ZP: custom name
- 150 ZP: custom avatar
- 500 ZP: broader profile customization

Thresholds are configurable and must not weaken moderation.

## Chat Pass monetization
Preferred UX:
- User voluntarily watches a rewarded ad before starting a new chat session.
- One rewarded ad grants a 30-minute Chat Pass.
- No ads appear inside an active conversation.
- If the pass expires while a conversation is still active, the conversation is not interrupted.
- The entitlement/timer is server-side so refreshes and tab changes cannot reset it.
- Alternative acquisition paths can include Zap Points, earned rewards, and Premium.

## Referral concept
A referral becomes valuable after the invited user performs meaningful, verified activity rather than merely creating an account.

The source discussion proposed a milestone of 100 valid conversations, with both participants receiving Region Credits, Zap Points, a 7-day ad-free entitlement, and a badge. Final thresholds and anti-abuse rules remain configurable.

## SEO
Public, server-rendered content should include useful human-readable pages such as:
- home
- random chat
- anonymous chat
- how it works
- safety
- privacy
- FAQ
- blog

Technical SEO includes sitemap, Search Console, structured data, strong metadata, mobile-first rendering, and Core Web Vitals performance.

Private chat/profile data must not be exposed for indexing.

## Architecture direction
- Web-first, responsive/mobile-first.
- PWA-ready.
- Designed so Android/iOS clients can reuse the same backend and product rules later.
- Supabase/Postgres for core data and realtime capabilities.
- Cloudflare for edge/security capabilities.
- Secrets and privileged operations must remain server-side.

## Admin control
Admin should eventually be able to configure product rules without code changes, including:
- free gender matching
- free orientation matching
- country/region entitlement
- interest timeout choices
- Chat Pass duration
- retention settings
- online directory availability
- friend requests
- profile/avatar availability
- moderation and reward rules

## Current implementation status
The connected Supabase project has the initial ShahZap relational foundation, RLS, indexes, seed settings, and realtime message publication prepared. The current GitHub repository is an existing Node/Express starter, so application code should be migrated deliberately rather than assuming it is already a ShahZap application.

## Next build order
1. Establish the real ShahZap frontend foundation.
2. Connect Supabase Auth and profile onboarding.
3. Build matching preferences and safe matching service.
4. Build realtime chat.
5. Add block/report/moderation workflows.
6. Add progression/economy.
7. Add Chat Pass and rewards.
8. Add admin control plane.
9. Add SEO/public content and PWA.
10. Prepare mobile clients.
