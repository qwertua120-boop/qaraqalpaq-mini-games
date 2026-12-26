# LudoX Arena — fresh rebuild

This is a separate rebuild, not a patch to the legacy Qaraqalpaq Mini Games interface.

## Current state
- Mobile-first dark navy/blue LudoX Arena interface.
- Ludo board layout and navigation for Home, Ludo, Friends, Tasks, Profile.
- Telegram WebApp SDK bootstrap and invite sharing.
- Daily task labels and VIP redemption target (16 diamonds / 30 days) are displayed as product requirements.

## Important limitations
This commit is a frontend prototype only. It does **not** yet implement authenticated multiplayer, matchmaking, server-authoritative dice/moves, persistence, friend requests, rewards, or admin APIs. The visible dice is a UI demonstration and must not be treated as a real match. No computer/AI opponents are included.

## Next implementation milestones
1. Supabase Edge Function: validate Telegram initData server-side.
2. Server-authoritative room lifecycle, human-only matchmaking, membership and turn validation.
3. Ludo rules engine on the server, including dice, legal moves, captures, safe cells and win state.
4. Persist game events and daily task counters; award diamonds idempotently.
5. Friends, private rooms, history, leaderboard, cosmetics and admin-only operations.
6. Integration tests and end-to-end Telegram Mini App testing.

## Deploy
This folder can be served as a static site. Publish directory: `.`. No build command is required.
