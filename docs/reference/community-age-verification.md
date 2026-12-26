---
title: Community age verification reference
section: Development
order: 147
audience: dev, admin
stage: beta
id: orbiters.development.age-verification
domain: website
type: reference
owner: orbiters-docs
lastVerified: 2026-10-02
---

# Community age verification reference

The first phase records eligibility. It does not assign VRChat group roles,
restrict instances, issue bans or change SFW content rules.

## Data and decisions

Separate Sequelize tables hold `AgeStatus`, `AgeEvidence`, `AgeAudit`,
`VrchatAccount`, `VrchatConnection`, `AgeDiscordPolicy`,
`AgeDiscordObservation`, `VrchatServiceState`, `ManagedCommunity`, `CommunityManager`,
`VrchatFriendAcceptance` and `VrchatAnnouncement` records. Startup creates missing
tables without altering existing user columns or inferring age from old roles.
Subsequent schema changes to these tables require explicit migrations.

`AgeEvidence` is unique by user, source and source key. Manual and Furality
decisions are staff-managed. VRChat requires a verified link and the literal `18+` value from
`ageVerificationStatus`; `ageVerified`, `verified` and hidden values do not qualify.
Discord requires a trusted mapped role and a current, complete member snapshot.

The decision is `review_required` when a review hold exists, otherwise `verified`
when any active evidence exists, otherwise `unverified`. Reads recalculate the
persisted summary, including withdrawal after a Discord account change.

Completed evidence has no deadline. `AgeEvidences` stores `checkedAt` and no
`expiresAt`. VRChat observations refresh through explicit actions. Discord
memberships are refreshed after six hours; a failed refresh retains the previous
verification while the worker retries. Confirmed role removal, departure,
untrusted policy, unlinking and explicit staff revocation can still withdraw a
source. Independent sources remain separate and review holds still dominate.
Community overview counts use active evidence without a deadline. The count excludes
review-held members and covers current Discord presence or synchronized VRChat
adult-role membership, counting each person once. Account merges keep the latest
evidence check without adding an expiry.

The transactional `permanentAgeEvidence` startup migration removes the deadline
column. It restores a timer-only withdrawal only when its expiry audit follows
the evidence’s last update and the source still matches the linked VRChat account
or trusted Discord membership. Later withdrawals and changed Discord identities
stay inactive. Restoration is audited once and persisted decisions are refreshed.
Fresh and populated upgrade fixtures boot the backend twice.

The scheduler runs once per minute, processing up to twenty Discord memberships.
It does not poll VRChat profiles. It retries failed Discord checks after an
hour. Live member updates and full membership synchronization also feed the
verification observer. A missing bot can use the member's existing authorized
Discord OAuth connection. No user token is requested through the age UI.

## Concurrency and service access

User locks serialize decisions. Database uniqueness and an advisory lock protect
VRChat association and reassignment. A presence claim cannot move an existing link.
Background work on the same service account retries a busy lock after 50, 100,
200, 400 and 800 ms outside the transaction. If the lock is still busy the job
yields until its next tick. An operation that started and failed is still a failure.

Service-account operations share a database lock, encrypted cookie jar and
request pacing. Requests use a fixed HTTPS origin, ten-second timeout, no
redirects, and a bounded response size. Rate limits honor Retry-After with a
minimum one-minute pause. Exceptions do not return provider credentials or raw
HTTP configuration.

The provider integration uses the community-documented VRChat API. Confirm its
current behavior before changing endpoints or response handling. The app requests a public profile to show the account
before linking. Missing profile details do not prevent linking.

## HTTP surfaces

All endpoints use the normal backend base URL without an additional `/api`
prefix. Responses require authentication and use `Cache-Control: private,
no-store`.

| Prefix | Purpose | Permission |
| --- | --- | --- |
| `/age-verification/me` | Status, refresh, unlink | Current human member |
| `/age-verification/me/accounts` | List accounts, set primary, unlink and report | Member or tool session |
| `/age-verification/me/accounts/preview` and `/age-verification/me/accounts/claim` | Preview the account and link it on request | Member tool credential with app linking enabled |
| `/age-verification/admin/users` | Search, status/history, manual evidence and review hold | Moderator, admin or owner |
| `/age-verification/admin/users/:id/connection` | Associate, reassign or unlink a VRChat account | Admin or owner |
| `/age-verification/admin/servers` | Directory, searchable history, policy preview/save, server and member refresh | Admin or owner |
| `/age-verification/vrchat-service` | Shared account login, health, friends, groups and announcements | Admin or owner |
| `/vrchat-community/capabilities` | Current user's community ownership | Current member |
| `/community` | Create a named managed community | Current human member |
| `/community/:id/vrchat` | Community login, health, friends, groups and announcements | Community owner or explicit Community Admin; connection changes owner-only |

The configured primary administrator retains access. Developer rank alone does
not confer age-management or service-account permissions. Staff reasons are
limited to 500 characters. History responses contain the latest 100 actions.

## Discord synchronization and display

`POST /users/me/sync-discord-info` and the staff equivalent refresh profile,
memberships and role assignments. Responses include `discordSync` with server
and role-refresh counts, a partial-result flag and a display message. A profile
refresh can succeed while membership access is unavailable.

The complete OAuth guild list is paginated before reconciling departures. Login
profile snapshots are non-authoritative for departures. Role synchronization
repairs missing guild IDs and reuses existing user associations.

`POST /age-verification/admin/servers/:guildId/sync` refreshes the bot-accessible
role catalog and the requesting administrator's membership. The per-member
refresh updates general membership and role records as well as age observations.
Bot access is preferred; authorized OAuth membership data provides role IDs when
bot access is unavailable. Membership history responses include avatar metadata.

`GET /age-verification/vrchat-service/friends?page=0&offline=false` returns up to
24 saved sanitized profiles and a `hasMore` flag. It makes no provider request,
including when a snapshot is absent. It exposes no locations or credentials.
The logo asset is from [Simple Icons](https://simpleicons.org/?q=vrchat).

## Account links and community accounts

Orbiters - N4N0 offers the local VRChat account while the member plays. **Yes,
link it** records an unverified association. The preview says whether another
member holds the link without identifying that member. The server checks again
when saving. An account can hold five links and one can be primary.

A presence link can personalize account summaries, avatar ownership labels and
profile pictures. It cannot provide age evidence, move a link, authorize group
management, receive event invitations or unlock private sharing. Existing
verified links retain their status. Staff can review reports and reassign links.

Community account keys are assigned by the server as `user:<Orbiters ID>`.
The global Orbiters account uses `service`. Leadership is checked on every
community request and again inside the account transaction. Each scope has its
own encrypted state, transaction lock and request pacing. The User deletion hook
removes the owner's community session. Leadership changes are audited.

Both management prefixes expose `/groups`, `/group`, `/group/members` and
`/group/posts`. Members and posts use zero-based pages of 24. Selecting a group
requires current membership; posting rechecks membership and announcement
permissions. Announcements use VRChat's posts endpoint, preserving history.
Submissions include the selected group ID and a UUID request ID. A durable receipt
prevents retries after an uncertain provider result from duplicating a post.

## Saved snapshots and persistent pipeline

All management GET routes read saved state only, including cache misses, stale
snapshots, tab changes and pagination. Each resource exposes a distinct POST
refresh route: `/friends/refresh`, `/groups/refresh`, `/group/refresh`,
`/group/members/refresh` and `/group/posts/refresh`. Preserve the existing query
parameters for page and friend presence. A directory refresh retrieves one page,
without separately fetching group details. Selecting a group and publishing a
new announcement explicitly recheck the permissions needed for that action.
Confirmed or uncertain duplicate announcement submissions do not repeat REST calls.

Snapshots live inside the existing encrypted `VrchatServiceState.data` object,
isolated by account and group/page. No schema migration is needed. They survive
backend restarts. Stored metadata includes `loaded`, `syncedAt`, `updatedAt`,
`stale` and `partial`; absent snapshots must not be displayed as empty rosters.
Refreshes within ten seconds reuse the prior response under the account lock.
Failures retain saved data and mark it stale. Storage is bounded to 160 entries
and approximately 2 MiB per account, with oldest entries evicted first.

The backend maintains a VRChat pipeline connection for each configured, eligible
account independently of browser tabs. It reuses the encrypted auth cookie and
never calls REST to initialize or reconnect the socket. A database lease assigns
each scope to a worker, renewed by a local-only 30-second maintenance pass and
expiring after 90 seconds. Revoked leaders cannot access or persist further
updates. Cookie replacement, logout and deleted accounts close the old stream.
Reconnects back off to two minutes with jitter; recognized authentication failures
require an explicit reconnect instead of repeated login attempts.

Profile and friend events patch the saved display fields and presence. Group membership, role and
announcement events invalidate affected snapshots when their payload is not
complete enough to update them. Socket gaps also mark saved data stale; they
never start background REST reconciliation. VRChat does not provide a complete,
replayable roster or post-history stream. A live connection does not certify
that an entire member list or announcement history is current.

Authenticated `/events` streams on each management prefix read local snapshot
revisions every two seconds, allowing browsers to observe updates from whichever
worker owns the upstream socket. These local reads never invoke VRChat. Initial
page loads do not open extra upstream sockets.

Reference implementations reviewed: [VRCX pipeline handling](https://github.com/vrcx-team/VRCX/blob/master/src/services/websocket.js),
[VRCNext pipeline handling](https://github.com/shinyflvre/VRCNext/blob/main/Services/VRChatAPI/VRChatWebSocketService.cs)
and [VRCNext modal cache](https://github.com/shinyflvre/VRCNext/blob/main/Services/Helpers/ModalCacheHelper.cs).
Orbiters uses explicit refresh instead of their automatic REST follow-up patterns.

## Validation

The normal backend suite includes policy, transport and HTTP permission tests;
the frontend suite exercises member linking and moderator controls.

Database tests are opt-in and require an explicitly isolated disposable
PostgreSQL instance on localhost. Set `ENV_COMMON=true`, use database
`age_fixture`, and supply only that instance's connection values. Do not reuse a
developer or production database.

- `AGE_VERIFICATION_TEST_DATABASE=true`: run
  `node --test --test-concurrency=1 test/ageVerificationDatabase.test.js test/vrchatCommunityDatabase.test.js`
  after a fixture backend boot.
- `AGE_VERIFICATION_UPGRADE_TEST_DATABASE=true`: run
  `node --test test/ageVerificationUpgrade.test.js`. This creates and removes
  uniquely named fixture databases, testing fresh and populated installations
  with two backend boots each on port 4208.

Backend boots use `FAIL_FAST=true`, `EXIT_AFTER_DATABASE_INIT=true` and
`SKIP_EXTERNAL_STARTUP=true`. Provider interactions in automated tests are
stubbed; configuring a real service account and exercising email/TOTP remains a deployment acceptance step.
