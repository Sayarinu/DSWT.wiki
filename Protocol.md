This is the Wonder Trade v1 contract between the game and the server, and the rules that stop a Pokémon being lost or duplicated.

## In Short

- The DS can't use gRPC, so the game sends small fixed-layout binary messages over HTTPS (`POST /wt/v1`) to a C++ gateway. Behind the gateway, services talk gRPC privately ([`src/server/proto/trade.proto`](https://github.com/Sayarinu/DSWT/blob/main/src/server/proto/trade.proto)). [`src/shared/protocol/wire.py`](https://github.com/Sayarinu/DSWT/blob/main/src/shared/protocol/wire.py) checks message shapes for test clients.
- Each save **enrolls** once and gets a random save ID plus a secret credential that only it knows.
- Every change is an **operation** with its own ID and a counter. Retrying the same operation is always safe: the server returns the first answer.
- The server only reports a change as done once it's durably stored, including off-site. Until then it answers `PROCESSING`.
- The game writes every step to a **journal** in two unused flash sectors before it acts, so a crash at any point can be finished or recognised later.
- Retail GTS code and data are left untouched.

```text
 Game ──HTTPS──► Gateway (C++) ──gRPC──► Trade backend (C++) ──gRPC──► Legality validator (PKHeX.Core)
                                               │
                                     Matcher ──► PostgreSQL ledger ──► off-site backups
```

## Enrollment and Identity

The game stores a random 16-byte enrollment ID and a 32-byte credential, then enrolls. The server returns a random 16-byte save ID and keeps only a verifier: SHA-256 of ASCII `DSWT save credential v1`, a zero byte, the save ID and the credential, compared in constant time. Enrolling again with the same ID and credential returns the same identity; a different credential reveals nothing.

### Game Variants

Enroll's `build` u32 names the save's game: `family << 24 | version << 16 | language << 8 | revision`, using the games' own version and language IDs and the ROM header revision. US English Platinum clients send legacy code `1`; European English Platinum sends `0x020C020A`.

| Field | Values |
|---|---|
| Family / version | 1 DP: Diamond 10, Pearl 11 · 2 Platinum: 12 · 3 HGSS: HeartGold 7, SoulSilver 8 · 4 Black/White: White 20, Black 21 · 5 Black 2/White 2: White 2 22, Black 2 23 |
| Language | Japanese 1, English 2, French 3, Italian 4, German 5, Spanish 7, Korean 8 |
| Revision | 0–255 |

For example, `0x020C0201` is English Platinum Rev 1. Any other code is `INVALID_REQUEST`. The variant is stored with the identity and never changes; enrolling again with another variant is `CONFLICT`. Code `1` and the explicit English Platinum code match each other. Identities enrolled before variants existed are code `1`.

Families 1–3 are Gen IV and families 4–5 are Gen V. The two generations trade in separate pools: a Gen V save's Pokémon is validated as PK5, and its offers only ever pair with other Gen V offers.

## Operations and Counters

- Every change carries a nonzero 16-byte operation ID and a 64-bit counter, both saved by the game before sending. Counters start at 1.
- The server looks up the operation ID first. An identical retry returns the recorded result. The same ID with a different body is a conflict. The request hash is SHA-256 of frame bytes 0–39 plus 72 to the end, leaving out the credential.
- An accepted change or a definite rejection uses one counter. Authentication, format, rate and capacity failures don't. Gaps, stale counters and running out are refused; counters never wrap.
- Each identity has one change in flight and one pending trade, which also keeps copied saves in line. Reads don't use counters.

**Durability.** A change, its payload, ownership, result and event are written in one database transaction, and the log must be flushed and confirmed off-site before the server reports it as final. Until then the answer is `PROCESSING` with no body: the escrow is kept and nothing depends on it yet.

**History.** The server keeps every final result, payload, receipt and event, even after acknowledgement. `Reconcile` returns up to eight events after the client's cursor. The client checks a page, then saves its effects and new cursor in one journal write. A missing event, contradictory receipt or unknown state stops trading; it never allows deleting escrow, restoring a Pokémon or enrolling again.

## Matching

The matcher has no network endpoint. A database lock shared across replicas lets one worker choose at a time. Each pair takes the oldest eligible offer and a random offer from a different owner. One worker operation chooses up to eight pairs, each owner once, during the same off-site archive wait, and commits them together; a pair that changed meanwhile, such as by a cancellation, goes back to the queue.

At Submit, the validator reports which games can hold the Pokémon: bit 0 Diamond/Pearl, bit 1 Platinum, bit 2 HeartGold/SoulSilver, bit 3 Black/White, bit 4 Black 2/White 2. A family's bit is `1 << (family - 1)`. A Gen IV offer only carries bits 0–2 and a Gen V offer only bits 3–4, so the two pools never mix; any other set leaves Submit `UNAVAILABLE`. That set is stored with the offer and never changes. Two offers pair only if each owner's game is in the other offer's set. An offer nobody can take waits without blocking younger offers. Offers stored before this existed are Platinum-only.

Each offer records whether its owner allows custom Pokémon and whether
the validator required that permission. Matching requires permission in both
directions for custom deliveries, as well as destination compatibility.
Pre-existing offers and legacy Submit requests are strict. A queued offer's
preference is immutable and checked when reconstructing matches from the audit
journal.

Names are screened too. The validator checks the nickname, when the player gave one, and the original trainer's name against the Nintendo Switch word list, the newest games' online rules. Exact species names, official Pokémon terms and a reviewed list of innocent names it catches by accident (such as Lulu or grape) are exempt. Each offer records which screening rule it passed. The matcher pairs only offers that passed the current rule, and the backend screens older offers. An offer whose name fails is never delivered: the owner gets it back, as a return.

## DS Messages

HTTP/1.1 `POST /wt/v1`, `Content-Type: application/octet-stream`, one `Content-Length`. Successful replies advertise connection reuse with `X-DSWT-Visit: 1`. Patched games can request `Connection: keep-alive` for the remaining requests in a trade action. `Connection: close` works for every request. No redirects, chunking or compression. Headers up to 2 KiB, bodies up to 4 KiB. Connect and TLS within 30 s, an established request within 15 s, with no more than 5 s without progress. Credentials and raw bodies are never logged.

Version `2` is version `1` plus server returns. Version `3` adds the refusal reason. Version `4` is available for Submit and carries the offer's consent instead of the digest. Strict clients can continue sending version `3`. A reply repeats its request's version, and frames from earlier versions kept in a journal stay valid.

All integers are unsigned little-endian. IDs and digests are raw 16 and 32 bytes. Fields are serialised one by one, never as a C struct. Unknown versions, operations, results, nonzero reserved fields and inconsistent lengths are refused. A reply's opcode and request ID must match the request before it can affect a save.

### Request Header (72 Bytes Plus Counter)

| Offset | Bytes | Field |
|---:|---:|---|
| 0 | 4 | ASCII `WTDS` |
| 4 | 1 | Version `1` through `4` (version `4` is Submit only) |
| 5 | 1 | Operation |
| 6 | 2 | Body length |
| 8 | 16 | Request ID: the operation ID, or the enrollment ID |
| 24 | 16 | Save ID; zero only for Enroll |
| 40 | 32 | Credential; never zero |
| 72 | 8 | Counter; zero for Enroll and reads |

### Response Header (44 Bytes)

`WTDS`, version, opcode, body length, request ID, then result u16, refusal u16, the next counter u64 and the durable event high-water mark u64. Only `OK` has a body. Unauthenticated replies show zero counters.

The refusal field says why an offer came back, so the game can tell the player. It is zero unless the reply is version `3` or later and either an `ILLEGAL_POKEMON` reply to Submit or a successful Collect of an offer the server handed back. An `UNAUTHENTICATED` reply to any operation may carry 6 when the server has no such save:

| Value | Reason | Validator codes |
|---|---|---|
| 0 | Not given; the game shows its generic message | |
| 1 | Egg | `EGG_NOT_ALLOWED` |
| 2 | Holding Mail | `MAIL_NOT_ALLOWED` |
| 3 | No other game can hold it | `INCOMPATIBLE_FORM`, `INCOMPATIBLE_GAME` |
| 4 | Not legal | `ILLEGAL_*`, `INVALID_*` |
| 5 | Name not allowed | `INAPPROPRIATE_NAME` |
| 6 | Unknown save: registered with another server, only with `UNAUTHENTICATED` | |

When several codes apply, the first row wins. The server stores the reason with the refused Submit, so a retry replays it.

An HTTP 503 is retryable: resend the exact saved bytes after at least a second, with jitter. No error on its own allows restoring or discarding a Pokémon. `ILLEGAL_POKEMON` is a recorded rejection; `CONFLICT` may be an unrecorded ID clash. Before restoring an escrow, the client finds the operation's durable `REJECTED` event by operation ID and offered digest.

### Operations

| Op | Request body | Reply body |
|---|---|---|
| 1 Enroll | Build u32, hint length u8, 0–64 hint bytes | Save ID (16) |
| 2 Submit | Escrow generation u64, canonical PK4 or PK5 (136), then its digest (32) in versions 1–3 or consent u8 (0 or 1) in version 4 | Event u64, snapshot (138) |
| 3 Status | Trade ID (16); zero means the current trade | Snapshot (138), all zero if none |
| 4 Cancel | Trade ID (16) | Event u64, snapshot (138) |
| 5 Collect | Trade ID (16) | Snapshot (138), incoming PK4 or PK5 (136) |
| 6 Acknowledge | Trade ID, receipt ID, delivered digest, applied digest, journal generation u64 | Event u64, snapshot (138) |
| 7 Reconcile | After-event u64, limit u8 (1–8) | Count u8, has-more u8, page end u64, events |

For a version 4 Submit, the gateway computes SHA-256 over the 136 canonical
bytes. The backend binds an opted-in Submit to its consent value in the
mutation hash and retains the strict hash for older replays. The client retains
its exact saved request until it has the durable outcome.

**Snapshot (138 bytes):** trade ID, state u8, delivery kind u8, offered asset ID, offered digest, received asset ID, received digest, receipt ID, last event u64. Delivery kind is NONE 0 before a receipt, then MATCH 1 or RETURN 2, fixed from then on. A return's received fields equal its offered fields.

**Event (106 bytes):** sequence u64, kind u8, trade ID, operation ID, asset ID, payload digest, receipt ID, state u8. Sequences are contiguous. The largest page is 902 bytes.

### Canonical PK4

Exactly 136 decrypted, unshuffled bytes: personality u32, sanity u16 (zero), checksum u16, then blocks A, B, C and D. The checksum is the sum of the 64 u16 values in bytes 8–135, modulo 65536. Party extras, encrypted forms and automatic repairs are never sent. The full original party image stays in the game's escrow.

The [validator](https://github.com/Sayarinu/DSWT/blob/main/src/validator/README.md) checks strict Gen IV legality and returns a verdict, the payload hash, reason codes and which games can hold the Pokémon; it never returns a changed Pokémon. A validator failure means "unavailable", not "illegal". The server refuses Eggs and mail; the game refuses ball capsules and keeps your last usable Pokémon.

## Ownership

Every asset has a random server ID and exactly one owner. A payload digest identifies bytes, not a unique Pokémon: two legitimate Pokémon can be identical. Trade IDs, receipts and assets in a request must belong to the caller, and guessing other IDs reveals nothing. Only the matcher's internal role can match; the gateway can't, and the validator grants no ownership.

### Trade Steps

| Step | What must happen |
|---|---|
| Choose → escrow | The Pokémon stays in place until its image, canonical PK4, location, operation and before/after save digests are in both journal banks. |
| Escrow → submit-ready | Remove it, save both retail copies and verify them, keep the original in both journal banks. Only then send Submit. |
| Submit → queued | The server validates, then stores the offer, result and event together. A definite rejection lets the game restore the Pokémon: into its own slot if the save is unchanged since the escrow, otherwise into the first free party or PC slot, recorded first like a return. With no room it waits in the journal. |
| Queued → matched | Two distinct owners are locked in a fixed order; ownership swaps and both receipts are created together. |
| Queued → returned | Cancel races under the same locks. A committed match wins; otherwise the owner gets a return receipt. |
| Queued → returned by the server | An offer whose name screening failed goes back inside the owner's next version `2` request, under the same locks and recovery rule as a Cancel. Its `CANCELLED` event has no operation, because the owner used no counter. A version `1` client never gets one: its offer just waits unmatched until it cancels. |
| Collect | A read-only replay of the same receipt and payload. Full storage leaves it pending. |
| Collect → applied | Check the receipt and digest, and that this game can hold the Pokémon (species, form, item, ball); if not, nothing is recorded. Save the incoming bytes and slot images in both journals, import once into a free slot with normal trade effects (none for a return), save both retail copies, then record the applied receipt. |
| Applied → acknowledged | Send the saved acknowledgement. If the game applied the delivery at startup, it prepares the acknowledgement on the next visit, since it needs a fresh request ID. |

A submitted Pokémon is never restored on a timeout or `NOT_FOUND` alone. Only a recorded rejection, a return receipt, or proof that another operation used its counter allows it. That proof is the next durable event after the client's cursor carrying a different operation ID.

## The Journal

Each game reserves two unused 64 KiB flash sectors, at `0x30000` and `0x70000`, as mirrored journal banks. Each starts with one 4096-byte record:

- **Header:** `DSWJ`, version u16 `1` or `2`, phase u16, record size u32 `4096`, reserved u32, generation u64, 8 reserved bytes.
- **Identity:** save ID, credential, enrollment ID.
- **Progress:** next counter, event cursor, last applied receipt, last finished operation and its counter.
- **Transaction:** operation ID and counter, trade and receipt IDs, source and destination slots, delivery kind, save counters, and digests of the save before and after and of the original, incoming and applied Pokémon.
- **Images:** the original, destination-before and destination-after (236 bytes each), and outgoing and incoming canonical PK4 (136 each).
- **Transport:** a private section holding the 32-byte random seed.
- **Pending request:** the exact request bytes, saved before the first send and kept unchanged until their outcome is proven.
- SHA-256 over bytes 0–4059, then ASCII `CMIT`, written last.

Exact offsets are in [`src/client/core/save-layouts/save-layout.json`](https://github.com/Sayarinu/DSWT/blob/main/src/client/core/save-layouts/save-layout.json).

Version 2 stores a confirmed custom preference in byte 152 (1 off, 2 on).
In version 1 the byte is reserved and the preference is unset. The Companion
stores its setting on the SD card and attaches it when it creates a new Submit.

**Phases:** EMPTY 0, ENROLLING 1, IDLE 2, ESCROW 3, SUBMIT_READY 4, QUEUED 5, RECEIVED 6, APPLYING 7, APPLIED 8, RESTORING 9, RECOVERY_REQUIRED 10.

**Writing:** write the inactive bank, verify it and its tag, then mirror it before any destructive step. Never erase the only valid bank. The highest generation wins; two equal generations with different contents stop everything, and generations never wrap.

**Starting the game:** the game first finishes local steps. An interrupted removal reaches submit-ready, a rejected offer is restored, and a collected delivery is applied. Then normal play resumes while enrolling, submit-ready, queued, received, applied or restoring, since both save copies already exclude the offer or include the delivery. Steps that need the server finish on the next Wonder Trade visit. A save played since then must have save counters no older than the journal's. The game stops at the recovery screen only when a local step fails or recovery is required.

A new journal is only created in blank sectors, all `0x00` or all `0xFF`, or over what a cut first journal write left behind: banks with no valid seal whose fixed empty-record bytes are unchanged or erased. These are erased and checked first. Anything unknown is left for inspection.

## Save Layouts

Each layout file lists the verified cartridges and the pinned upstream it was taken from:

| Games | File | Retail blocks per half |
|---|---|---|
| Platinum (US Rev 0/1, Europe) | [`save-layout.json`](https://github.com/Sayarinu/DSWT/blob/main/src/client/core/save-layouts/save-layout.json) | General `0x0–0xCF2C`, boxes to `0x1F110`, 20-byte footers |
| HeartGold, SoulSilver (US) | [`save-layout-hgss.json`](https://github.com/Sayarinu/DSWT/blob/main/src/client/core/save-layouts/save-layout-hgss.json) | General `0x0–0xF628`, boxes `0xF700–0x21A10`, 16-byte footers |
| Diamond, Pearl (US Rev 5) | [`save-layout-dp.json`](https://github.com/Sayarinu/DSWT/blob/main/src/client/core/save-layouts/save-layout-dp.json) | General `0x0–0xC100`, boxes to `0x1E2E0`, 20-byte footers |

The second half mirrors the first at `+0x40000`, and the journal sectors are unused in every game. HeartGold and SoulSilver only save changed PC boxes, so the game marks every box changed before its two saves, and digests treat the box-changed flags as zero. Deleting the save erases the journals too, so it's gated like the other games' delete paths.

## Failure Cases

| Failure | Recovery |
|---|---|
| Before either escrow bank is written | The Pokémon stays; nothing is sent. |
| During a journal or bank write | Keep the other valid bank and repair before going on. Both invalid stops trading. If the very first journal write is cut, nothing has been sent or set aside yet, so the game erases it and starts over. |
| During a retail save before Submit | Startup recognises the before or after state and finishes the removal. Nothing is sent yet. |
| Submit arrives but the reply is lost | Resend the same saved request; never restore on a timeout. |
| Illegal Pokémon | The recorded rejection uses its counter; restore the Pokémon once. |
| Validator, storage or backups unavailable | Keep the escrow; nothing is restored or matched. |
| Match and cancel race | One outcome under locks; cancel can't reclaim a matched Pokémon. |
| Storage full when collecting | Keep the receipt and payload; no acknowledgement or overwrite. |
| Power loss while importing | Startup finishes or recognises the import once, then mirrors both saves and journals. |
| Acknowledgement stored but reply lost | Resend and reconcile; never insert a second copy. |
| The game loads an older or mixed save copy | Follow the journal's proven step or pause; never guess from one block or slot. |
| A copied or older save reconnects | Same identity and history; counters fence it and it reconciles first. |
| A copy's Submit loses its counter to another copy | Reconcile, restore its escrow once if the next event is another operation, then stay fenced. |
| Database restored behind acknowledged events | Pause until the off-site data catches up; never requeue or reissue. |

Deleting a whole save, rolling back before enrollment, editing or cloning saves outside the game, and losing every local copy can't be detected or undone by a DS patch. Copies keep whatever they held, and Collect is a read, so copies taken after submitting can each import the same delivery. A backup from before enrollment joins as a new player.
