# Fantasy Padel Game

This repository is public, so nothing private goes in it.

The code is still a copy of an August 2025 version of the Fantasy UAE League
football app. The padel game exists only as a design in
`PADEL_FANTASY_GAME_DESIGN.md`: 5-player squads, one player per real pair, and a
new squad each tournament. Where the two disagree, the design document describes
what I want and the code describes what is there now. `TESTING_PLAN.md` and
`CHIP_TEST_GUIDE.md` are about the football app.

- Scripts and `prisma` commands use the `DATABASE_URL` in `.env`. Check that it
  is not a database another project uses before running anything that writes.
- Sign-in uses NextAuth (`src/lib/auth.ts`).

Checks: `npx prisma generate`, then `npx tsc --noEmit`. There are no automated
tests.
