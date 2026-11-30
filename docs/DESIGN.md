# Two-way sync of customers and contacts: Salesforce ↔ portal

Status: draft. Sections marked TBD are not written yet.

## 1. Assumptions and open questions

Each assumption has the question we would ask the client and what changes if the answer goes the other way.

### Load

**A1. Peak edit rate: 20 edits/s in total. 12/s come from Salesforce and 8/s from the portal.**
- Top-down estimate: 5,000,000 records × 2% touched per business day = 100,000 edits/day. 100,000 ÷ 36,000 s (a 10-hour day) ≈ 2.8/s average, and 5× that for peak ≈ 14/s.
- Bottom-up estimate: about 500 sales users plus 200 portal users, each saving about once a minute, gives 700 ÷ 60 ≈ 12/s.
- Rounded up to 20/s for margin. The 60/40 split between sides is a guess.
- *Question:* how many users are on each side, and how many edits per day?
- *If the answer is different:* only portal edits use the API budget. Once portal peak passes about 20/s, catch-up time grows sharply (see §10).

**A2. Quiet-hour rate: 0.5 edits/s (1,800/hour), of which 0.2/s comes from the portal.**
- *Question:* is there overnight batch activity?
- *If the answer is different:* little changes. The quiet rate only affects how cheap a quiet-hour outage is.

**A3. Bulk updates (Data Loader, mass edit) are outside the peak figure.**
- *Question:* do bulk updates fire one webhook per record?
- *If they do:* a 50,000-record update is a spike of a size we have not planned for. Inbound processing then needs its own queue so that it does not delay portal edits.

### API limits

**A4. We run outbound calls at 80 requests/s, which leaves 20% of the 100/s cap as headroom. Retries count inside the 80.**
- *Question:* does Salesforce also enforce a daily allowance or a limit on calls in flight at once?
- *If it does:* a 172,800-call drain may use a large share of a daily allowance. A limit on calls in flight would lower our real ceiling below 80/s. At 80/s with a 0.3 s response time, about 24 calls are open at once.

**A5. One portal edit becomes one API call. We do not assume a batch endpoint.**
- *Question:* is there a multi-record call, like Salesforce's collections API (up to 200 records per request), and does it count as one request?
- *If there is:* the drain is about 200× faster. The 6-hour backlog then clears in seconds, not 40 minutes.

**A6. A slow-down signal arrives as HTTP 429 with a Retry-After header.**
- *Question:* what is the exact signal, and do rejected calls count against the cap?

**A11. Salesforce also enforces a rolling 24-hour API allowance. We assume it is at least 500,000 calls, shared with no other integration. This is unconfirmed.**
- *Why it matters:* 80 requests/s sustained for a day would be 80 × 86,400 = 6,912,000 calls. A daily allowance would bind long before the per-second cap does.
- Our use per 24 hours:
  - Normal day: 100,000 edits × 40% from the portal = 40,000 calls, plus 10% retries ≈ **44,000 calls** (9% of the assumed allowance).
  - Worst day, with the portal at peak for the whole business day: 8 × 36,000 = **288,000 calls** (58%). An outage does not add to this, because the backlog is the same edits sent later.
  - Reconcile reads after an outage: about 130 calls if A7 holds as assumed, or 259,200 if the query returns IDs only. In the IDs-only case, a worst day plus reconcile is 547,200, which breaks 500,000.
  - A full 5,000,000-record re-read (no "changed since" query) does not fit in one day under any plausible allowance. It would have to be spread over several days.
- *Question:* what is the org's 24-hour allowance, is it rolling or calendar, and which other integrations draw from it?
- *If it is lower (for example 100,000):* the worst day breaks the allowance even without an outage. We would need the batch endpoint (A5), or we would hold the backlog at a lower rate and alert when 80% of the allowance is used.

### Outage recovery

**A7. Salesforce offers a "records changed since T" query that returns field values, 2,000 records per page.**
- *Question:* does this query exist? Does it return values or only IDs? Does it include who changed what?
- *If it returns IDs only:* every changed record costs one extra read. That is up to 259,200 calls, about 60 minutes.
- *If it does not exist at all:* we cannot tell which records changed. Recovery then means re-reading all 5,000,000 records: 5,000,000 ÷ 72 ≈ 69,400 s ≈ **19 hours**. Without that, missed Salesforce edits stay lost until someone edits the record again. (An earlier draft of these numbers assumed we could always list the changed IDs. That was wrong.)

**A8. The query returns only the current state, not each intermediate edit.**
- *Question:* can we read Salesforce field history through the API?
- *If we can't:* the history of Salesforce edits made during the outage is incomplete. We would know the final value and who changed the record last, but not the edits in between. The brief counts dropped history as a lost change, so this needs the client's acceptance.

**A9. When the Salesforce API is down, its webhooks are down as well, and Salesforce does not replay them.**
- *Question:* does Salesforce retry webhooks? For how long, and does it replay them after an outage?

### Latency target during catch-up

**A10. The 30-second target applies to every edit made while Salesforce is reachable, including edits made during catch-up. Edits made during the outage fall under the catch-up target instead.**
- *Why:* the brief says 30 s applies "while both systems are up". During catch-up both systems are up.
- *Question for the client:* while we drain the post-outage backlog, must new edits still reach Salesforce within 30 s? Or may they wait behind the backlog, which is up to about 40 minutes at our assumed rate?
- *If new edits may wait:* we drop the fast lane (§10) and use one first-in-first-out queue. That gives the same drain time with simpler code.

### Clocks and echoes

**A12. The Salesforce and portal clocks differ by at most ε = 2 s. Both are synced to network time.**
- *Question:* can we confirm Salesforce's clock accuracy? We will measure the offset ourselves from the HTTP `Date` header on every Salesforce response, which has 1-second resolution.
- *If the drift is larger:* the window where §7 has to guess widens. A measured offset above ε raises an alert (§11).

**A13. Every write we make comes back as a webhook (an echo) with `changedBy` = our integration user. The echo includes any field values that Salesforce automation (flows, triggers) changed during our write.**
- *Question:* does automation run as our integration user or as a separate automation user? Can an echo be lost?
- *If automation runs as another user:* we add that user to the echo match in §7. *If echoes can be lost:* the 15 s backstop read in §7 covers it, at one extra call per lost echo.

**A14. When a Salesforce edit did not see the portal value it competes with, and the two are within ε, Salesforce wins.** This is the only case where we compare clocks. A portal save that did not see the current value is rejected (§7), so it never reaches a clock comparison.
- *Why:* a tie then never forces a correction write, so sales users do not see their value flip.
- *Question:* should some fields belong to one side instead? For example, finance could own the billing city and sales the phone.
- *If yes:* a per-field owner replaces this tie rule. The rest of §7 is unchanged.

### Webhook delivery

**A15. A redelivered webhook carries the same `eventId` as the original, and Salesforce stops redelivering an event within 72 hours.**
- *Question:* is `eventId` stable across redeliveries? What is the longest gap between two deliveries of one event?
- *If `eventId` changes on redelivery:* we dedup on a content key instead: `(recordId, occurredAt, changedBy, hash of changedFields)`. Two genuinely different edits with all four equal are practically impossible.
- *If redelivery can come later than 72 hours:* we lengthen the dedup retention in §8 to match. The history guard in §8 stops duplicate history rows either way.

## 2. Systems, who calls whom, interfaces

TBD

## 3. Subproblems in build order

TBD

## 4. Data we store

The rest of the schema (current record tables, ID mapping, webhook dedup) is TBD. Two tables are fixed now, and they are kept separate on purpose. The **queue** holds what Salesforce still needs to receive, and it merges. The **history log** holds every edit that ever happened, and it never merges or deletes.

### Outbound queue: `outbox`

| Column | Meaning |
|---|---|
| `id` | Row id |
| `object_type`, `record_id` | The record this call will update |
| `fields` | JSON map of field → `{value, version}`. `version` is the `field_history` row id of the portal edit that set this value |
| `status` | `pending`, `sending` (call made, no answer yet) or `sent` (Salesforce accepted it, echo not yet matched) |
| `attempts`, `next_attempt_at` | Retry state; survives restarts |
| `created_at`, `updated_at` | Server clock |

A record has at most one `pending` row, enforced by a unique index on `(object_type, record_id)` where `status = 'pending'`. It also has at most one **in-flight** row, meaning `sending` or `sent`. A write stays in flight until its echo is matched (§7), not just until the HTTP response, because the echo is what tells us when the write landed.

**Merge rule for a new portal edit to record R:**
1. If R has a `pending` row, merge the edit into it field by field. A field in the new edit overwrites that field's value in the row. Other fields in the row stay as they are.
2. If R has no `pending` row, insert one, even when R has an in-flight row.
3. An in-flight row is never modified. It is already on the wire, and changing it would make the record of what we sent wrong, which breaks echo matching.

**Rules this forces on the worker (my additions, to check):**
- The worker does not pick up R's `pending` row while R has an in-flight row. Otherwise two calls for R could race, and the older one could land last in Salesforce.
- If the `sending` row fails and will be retried while a `pending` row exists, fold it into the `pending` row. Fields already in the `pending` row keep their value because they are newer. Fields only in the failed row are added. The failed row is then deleted. This way one call carries both, and nothing older overwrites anything newer.
- On HTTP success the row becomes `sent`. It is deleted when its echo is matched, or after the 15 s backstop read (§7).

**Staleness check before every send.** In the same transaction that moves a row from `pending` to `sending`, lock R and check each queued field. That transaction **commits before the HTTP call starts**, so the exact payload is on disk before Salesforce can echo it. The echo can arrive before the call returns.
1. The current record table stores, for each field, the `field_history` id of its current value (schema TBD). Compare that id with the field's `version` in the row.
2. If they match, the queued value is still current, so keep the field.
3. If they differ, something newer won since we queued it, for example a sales edit applied by webhook or by the post-outage reconcile. Drop that field from the call. Nothing is lost: the portal edit is still in `field_history`.
4. If every field was dropped, delete the row and make no call. That saves budget.
5. Count the dropped fields as a metric. A sudden rise means many conflicts.

"Current" means whatever the conflict rule (§7) decided when it applied the newer edit. The check does not decide winners, it only refuses to undo them.

The check compares versions, not values, because of this sequence: portal sets city = Noida, sales sets Delhi, then sales sets Noida again. A value comparison would say the queued Noida is still current and send it. That is harmless but wasted, and it would come back as an echo webhook. A version comparison drops it correctly.

**Gap it does not close on its own:** a sales edit made in Salesforce after our check but before our call lands. Postgres has not seen that edit yet, so no local check can catch it. §7 closes it after the fact: we track what Salesforce holds per field and send a correction when it disagrees with the winner.

**Effect on the arithmetic:** the backlog is now bounded by the number of distinct records edited, not the number of edits. The 172,800 in §10 stays as the worst case, where every edit hits a different record.

### History log: `field_history`

One row per field per edit, from either side. What happened (value, actor, times, source) is never changed or deleted. Only two columns are filled in later, and each only once: `applied`, when a parked edit is decided (§7), and `landed_at`, when a portal edit's echo is matched (§7). A unique constraint on `(source, origin_id, field)` means the same edit can never be recorded twice (§8).

| Column | Meaning |
|---|---|
| `object_type`, `record_id`, `field` | What changed |
| `old_value`, `new_value` | Before and after, as we saw them |
| `actor` | Salesforce: `changedBy` from the webhook. Portal: the signed-in user from the session, not from the request body |
| `source` | `salesforce` or `portal` |
| `occurred_at` | Salesforce: `occurredAt`. Portal: server clock at save |
| `recorded_at` | Server clock when we wrote the row |
| `origin_id` | Salesforce `eventId`, or our id for the portal save |
| `applied` | Whether this edit became the current value (false for an older edit that arrived late). Empty while parked |
| `landed_at` | Portal edits only: the echo's `occurredAt`, meaning when it landed in Salesforce (§7) |

A portal save writes the record, its `field_history` rows, and the `outbox` merge **in one Postgres transaction**. Merging in the queue therefore never loses history. If finance changes the city twice before the first change is sent, Salesforce gets one call with the second value, and the history keeps both edits with their actors and times.

## 5. Inbound path (webhook → Postgres)

TBD

## 6. Outbound path (portal edit → Salesforce)

TBD. The queue and its merge rule are in §4. Capacity check at peak: 8 calls/s plus 10% retries ≈ 8.8 calls/s, which is 11% of the 80/s ceiling. Queue wait is negligible. End-to-end delay is how often the worker checks for work (about 1 s) plus the Salesforce response time (0.3–1 s). That is well under 30 s.

## 7. Conflict rule (both sides change the same record)

Edits to different fields never conflict. Each field is decided on its own, so finance's city and sales' phone both survive. This section is about two edits to the **same field**.

### What we store per field

On the current record (the rest of the schema is still TBD):

| Field | Meaning |
|---|---|
| `value`, `version` | The current winner. `version` is its `field_history` row id |
| `occurred_at`, `source` | When the winner was made, on which clock (`salesforce` or `portal`) |
| `sf_value`, `sf_occurred_at` | What Salesforce holds, according to the Salesforce event with the highest `occurredAt` we have seen. Echoes of our own writes count as Salesforce events |

On each `field_history` row from a portal edit there is also `landed_at`: the `occurredAt` of that edit's echo, meaning when it landed in Salesforce, on Salesforce's clock. It is empty until the echo is matched.

### Which time field we use

| Edit | Time field | Clock | Also carries |
|---|---|---|---|
| Webhook | `occurredAt` | Salesforce | `changedBy` |
| Portal save | `occurred_at`, server clock at commit (never from the browser or the request) | Ours | Actor from the session, and the `version` of each field as the form loaded it (`base_version`) |

### The rule: incoming edit E against current winner W

**Step 1: did E see W?** If E's author had W in front of them, E is a deliberate change of W and wins, whatever the clocks say.

| E | W | E saw W when… |
|---|---|---|
| Portal save | Anything | `E.base_version == W.version`. The form showed W. |
| Salesforce edit | Portal edit | `W.landed_at < E.occurredAt`. W was in Salesforce when the sales user saved. Both times are on Salesforce's clock. |
| Salesforce edit | Salesforce edit | Same clock: compare `occurredAt` (out-of-order handling is in §8). |
| Portal save | Portal save | Saves lock the record and commit one at a time, so W is always visible to a form loaded after it. |

If W is a portal edit that is **still queued**, it has not reached Salesforce, so a sales edit E did not see it.

If W is a portal edit **in flight with no echo yet**, we cannot answer step 1. We **park E** (written to `field_history` as undecided) until W's echo arrives, then decide. If no echo arrives within **15 s**, we read the record from Salesforce once and use what it shows (A13). 15 s keeps the decision inside the 30 s target.

**Step 2: if E saw W, E wins.**

**Step 3: if E did not see W.**
- *E is a portal save, whatever side W came from:* **reject that field.** The user sees "City changed to Delhi by sales.user@… at 10:00:00", and can review and save again. Other fields in the same save whose versions are current are still saved, because different fields never conflict. No clock is consulted. The user is present, so they can decide better than a timestamp can.
- *E is a webhook (or reconcile result) against a portal W:* this is **the only cross-clock comparison**. The later one wins **only if it is later by more than ε = 2 s** (A12). Within ε we cannot tell the order, so **Salesforce wins** (A14). A webhook cannot be rejected back to its author, so it has to be decided by time.
- *E is a webhook against a Salesforce W:* same clock, compare `occurredAt` (§8).

**Step 4: record both.** The winner becomes current. The loser is in `field_history` with `applied = false`, so its value, actor and time are kept.

"Saw" on the Salesforce side means "was in Salesforce when the sales user saved". Salesforce does not tell us what was actually on that user's screen, so a page left open for an hour still counts as having seen the value. This is a limit of what we can know, not a choice.

### Full-record input: which fields actually changed

The post-outage reconcile query (A7) returns whole records with one record-level timestamp. A webhook may also carry the full record instead of only the changed fields; the brief leaves that open. In both cases most fields in the payload did not change. Treating them all as edits at the record's timestamp would be wrong.

> Sales changes only the phone during the outage. The reconcile returns the record with city = Pune and the phone change's timestamp. Our queued Noida is waiting. If city = Pune counted as a new Salesforce edit, it would beat Noida, and the staleness check would drop Noida. Finance's change would be lost to a value nobody edited.

**Rule:** for full-record input, check each field in this order:
1. **If the event is not newer than `sf_occurred_at`, skip the field.** We already know a later Salesforce state for it. A difference from `sf_value` here only means the value has moved on since this snapshot, not that this event changed it. Equal timestamps are skipped too.
2. **If its value equals `sf_value`, skip the field.** Salesforce still holds what we already knew.
3. **Otherwise it is a Salesforce edit.** It goes through steps 1–4.

A skipped field creates no edit, no history row and no conflict.

Changed-fields-only events are different. Every field they name was really changed by that event, so an older one still gets its one history row with `applied = false` (§8). Only full-record snapshots are skipped.

For changed-fields-only webhooks the payload already names what changed, so every field in it is an edit. If webhooks turn out to carry the full record, this same filter applies to them, so the design works under either answer.

**Limits of full-record input:**
- *The timestamp is the record's, not the field's.* A changed field gets the record's last-modified time, which may be later than when that field actually changed. In an ε comparison this can only make the Salesforce edit look newer, so the error leans towards Salesforce winning.
- *The actor is the record's last modifier,* who may not be the person who changed this field. History records it as "last modifier per reconcile", not as a confirmed actor (A8).
- *A → B → A in Salesforce during the outage* is invisible: the field equals `sf_value`, so it counts as unchanged. A queued portal value would then be sent over a sales edit that restored A. Only field history from Salesforce (A8) could close this.
- *Out-of-order full-record events lose changes in between.* Say event 1 (10:00, Asha) changes the city and event 2 (10:05, Ravi) changes the phone, and event 2 arrives first. Its snapshot shows the new city, which differs from `sf_value`, so the city change is recorded at 10:05 **under Ravi**. When event 1 arrives, it is older than `sf_occurred_at`, so it is skipped. The current value is right, but the history has the wrong actor and time for the city, and Asha's edit is not in it. This is the price of not writing false rows from stale snapshots.
- This is a strong reason to prefer changed-fields-only webhooks, which have neither problem. It is worth asking the client to configure that if they can.

### Worked examples

**Finance corrects a sales edit.** Sales sets city = Delhi at 10:00:00. Finance opens the record, sees Delhi, and saves Noida at 10:00:01. `base_version` = Delhi's version, so finance saw it and **Noida wins**. The two are 1 s apart, inside ε, but ε is never consulted.

**Sales corrects a portal edit.** Finance saves Noida at 10:00:00. It lands in Salesforce, and the echo says 10:00:01. Sales changes it to Delhi at 10:00:05 (Salesforce clock). `landed_at` 10:00:01 < 10:00:05, so sales saw Noida and **Delhi wins**.

**Finance's form is out of date.** Finance loaded the form before sales' Delhi edit existed and saves Noida 1 s after it. `base_version` ≠ Delhi's version, so finance did not see Delhi. **The city field is rejected**, and finance is shown "changed to Delhi by sales.user@… at 10:00:00". The 1 s gap is never looked at. If finance saves Noida again from the refreshed form, the first example applies and Noida wins.

**A webhook that did not see our value.** This is the only case decided by clocks. The correction timeline below shows it: Delhi arrives against a Noida it did not see, 1 s apart and within ε, so Delhi wins.

### Keeping Salesforce in line: corrections

The local rules decide the winner in Postgres. Salesforce can still hold something else. This happens when a sales edit lands between our staleness check (§4) and our call landing, so our older value overwrites it in Salesforce.

**Rule:** whenever the winner or `sf_value` changes for a field, compare them. If `value ≠ sf_value` and the record has no write in flight, queue a correction carrying the winner's value and version. The staleness check accepts it, because that version is current.

| Time | Event | Winner (Postgres) | `sf_value` |
|---|---|---|---|
| 10.0 ours | Finance saves Noida; check passes; payload committed; call starts | Noida | Pune |
| 11.0 SF | Sales sets Delhi in Salesforce | Noida | Pune |
| 12.0 SF | Our call lands and overwrites Delhi | Noida | Pune |
| — | Delhi webhook arrives. W = Noida is in flight with no echo, so it is parked | Noida | Delhi (11.0) |
| — | Echo of our write arrives, `occurredAt` 12.0. `landed_at` = 12.0 > 11.0, so sales did not see Noida. Concurrent, 1 s apart, within ε, **Delhi wins** | Delhi | Noida (12.0) |
| — | `value` Delhi ≠ `sf_value` Noida, so a correction is queued and sent | Delhi | Noida |
| — | Correction's echo arrives | Delhi | Delhi: agree, stop |

**Why it stops:** a correction is only queued while `value ≠ sf_value`, and its echo makes them equal. Another correction needs another disagreement, and only a new edit can cause one. As a safety net, if one field gets **more than 3 corrections in an hour**, we stop correcting it and alert. That catches automation we do not know about.

### Echoes and Salesforce automation

**Matching.** A webhook is an echo of our write when `changedBy` is our integration user (A13) and the record has an in-flight row. The payload was committed before the call (§4), so a match works even when the echo beats the HTTP response.

For each field in a matched echo:
- **Same value as we sent:** this confirms the write. Set `landed_at` on the edit's history row, and update `sf_value` / `sf_occurred_at`. It is not a new edit: no new history row, nothing queued.
- **Different value:** Salesforce automation changed what we sent, for example a flow reformatting `+919876543210` to `+91 98765 43210`. Update `sf_value` either way, and write a history row with `source = salesforce` and actor "Salesforce automation, on write by <portal user>". Then:
  - **If the edit we sent is still the winner** (its version is still the field's current `version`): **adopt Salesforce's value as the winner**, and set `value = sf_value`. They now agree, so nothing is corrected. Without this, we would send our format, the flow would reformat it, and we would correct it again, forever.
  - **If something newer has won since we sent it** (a later portal save, or a sales edit that beat it): do not adopt. The automation reformatted a value that is no longer current, so it must not overwrite the newer winner. The history row gets `applied = false`. The normal correction rule then sees `value ≠ sf_value` and sends the current winner. If automation reformats that one too, its echo comes back for an edit that *is* the winner, and is adopted, so this still stops.
- **A field we did not send:** if it differs from `sf_value`, it is an automation side effect: treat it as an ordinary Salesforce edit through steps 1–4. If it equals `sf_value`, it is unchanged (the full-record filter above), so ignore it.

An echo whose `occurredAt` is older than a Salesforce edit we already applied changes nothing. Both times are on Salesforce's clock, and the newer one stands.

The in-flight row ends when its echo is matched, or after the 15 s backstop read.

### Ties, collected

| Tie | Resolution |
|---|---|
| Webhook against a portal value it did not see, within ε | Salesforce wins (A14) |
| Exactly equal timestamps across clocks | Same as above: inside ε |
| Portal save against a value it did not see | Not a tie: the field is rejected, no clocks |
| Two Salesforce events with the same `occurredAt` | Higher `eventId` wins. Consistent, though not meaningful (§8) |
| Two portal saves | Cannot tie: the record lock serializes them, and history ids come from a sequence |

This rule also changes §9: an echo is never simply dropped. It updates `sf_value`, and either confirms our write or is adopted.

## 8. Duplicate and out-of-order webhooks

### Out of order (summary; the rules are in §7)

Salesforce events are compared with each other per field by `occurredAt`, on one clock. An event older than the current Salesforce winner is still a real edit. It gets **one** history row with `applied = false`, and changes neither `value` nor `sf_value` (`sf_value` only moves to a newer `occurredAt`). Ties on `occurredAt` go to the higher `eventId`. Against a portal value, §7 steps 1–3 apply.

That holds for changed-fields events. For **full-record** events, a field whose event is not newer than `sf_occurred_at` is skipped entirely, with no history row, because a stale snapshot does not show what that event changed. Some changes in between can be missed as a result (§7, "Full-record input").

### Duplicates: three layers

**Layer 1: the dedup table, checked first.**

```
processed_events
  event_id     text primary key     -- Salesforce eventId (A15)
  record_id    text
  occurred_at  timestamptz
  received_at  timestamptz          -- our clock; drives retention
```

Every webhook, including echoes and events the full-record filter turns into no-ops, does this **as the first statement of the transaction that applies it**:

```
INSERT INTO processed_events (...) VALUES (...) ON CONFLICT (event_id) DO NOTHING
```

- **1 row inserted:** new event. Apply it (§7) in the same transaction, commit, and then answer HTTP 200.
- **0 rows inserted:** duplicate. Roll back, answer HTTP 200, and do nothing else. We answer 200 so Salesforce stops redelivering; a 4xx might make it retry.
- **The transaction fails:** answer HTTP 5xx, so Salesforce redelivers and we try again from scratch.

**Same transaction as the change: yes, it has to be.** Both split orders fail:

| Order | Crash between the two steps | Result |
|---|---|---|
| Apply, commit, then mark as seen | Change applied, not marked | Redelivery applies it again: a second history row, and possibly a second correction |
| Mark as seen, commit, then apply | Marked, not applied | Redelivery is skipped as a duplicate: **the edit is lost** |
| Both in one transaction | Both happen or neither does | Redelivery is either skipped (both happened) or applied once (neither did) |

**Two copies arriving at the same moment** are handled by the same statement. The second `INSERT` waits on the first transaction's unique-index entry. If the first commits, the second gets a conflict and is a no-op. If the first rolls back, the second inserts and applies.

**Parked events (§7):** the dedup row is written in the transaction that parks the event, so a redelivery while it is parked is skipped.

**Retention: 7 days.** A15 assumes redelivery stops within 72 hours, so 7 days is more than double that. Rows are partitioned by `received_at` day, and a partition older than 7 days is dropped whole, which is cheaper than deleting row by row.

```
events/day (A1):   60,000 sales edits + ≤ 40,000 echoes   ≤ 100,000
7 days:            100,000 × 7                             =   700,000 rows
size:              700,000 × ~150 bytes (row + index)      ≈ 105 MB
worst days (A1):   (12 × 36,000) + (8 × 36,000) = 720,000/day
                   × 7 = 5,040,000 rows × 150 B             ≈ 760 MB
```

That is small for Postgres. The retention period is set by how long Salesforce can redeliver, not by space.

**Layer 2: history cannot hold the same edit twice, ever.** `field_history` has a unique constraint on `(source, origin_id, field)`. `origin_id` is the `eventId` for Salesforce edits and our save id for portal edits. History inserts use `ON CONFLICT DO NOTHING`. This covers what Layer 1 cannot:
- **A redelivery after the 7-day dedup row is gone.** That includes your case: an old event arriving again after a newer one was applied. Its first arrival wrote one history row with `applied = false`. The second arrival hits the constraint, so it writes no new row, and because it is older than the winner it changes nothing else.
- **A bug that bypasses Layer 1.**

**Layer 3: a late echo can't write history.** Echoes never write their own history row (§7): a confirmed echo only sets `landed_at` on the portal edit's row. A duplicate echo that arrives after its in-flight row has ended, and after its dedup row has expired, matches nothing. It may only move `sf_value` forward if its `occurredAt` is newer than `sf_occurred_at` (it will not be, since the original already did that), and it creates no history row and queues nothing.

### What a duplicate never does

- Write a second history row: prevented by Layer 1, and by Layer 2 forever.
- Move a field backwards: `value` and `sf_value` only change for a newer edit, by the §7 rules.
- Trigger a second correction: a correction only fires when `value ≠ sf_value`, and a duplicate changes neither.

## 9. Loop prevention

**Rule.** Only two things put a row in the outbox:
1. a portal save, and
2. a correction, which is queued only while a field's `value ≠ sf_value` (§7).

A webhook never queues anything directly. It updates `value` and/or `sf_value` by the §7 rules, and then the correction check runs. Every write we make comes back as an echo that sets `sf_value` to what we sent, so after the echo the two agree and nothing more is queued.

**Finance edits: sent once, the echo stops it.**

| Step | `value` | `sf_value` | Queued? |
|---|---|---|---|
| Finance saves city = Noida (§4: history row, outbox row) | Noida | Pune | yes, the save |
| Payload committed, call made (§4) | Noida | Pune | in flight |
| Echo arrives: `changedBy` = integration user, in-flight row matches (§7). Sets `landed_at`, no history row | Noida | Noida | no: they agree. **Stops.** |

**Sales edits: applied, never sent back.**

| Step | `value` | `sf_value` | Queued? |
|---|---|---|---|
| Sales sets city = Delhi; webhook arrives, deduped (§8), wins (§7) | Delhi | Delhi | no: one event set both |

The only way a sales edit leads to a write is if it *loses* under §7. Then `value ≠ sf_value`, and we send the winner back as a correction. That is a deliberate correction, not a loop, and its echo stops it the same way as in the first table.

**Echo arriving after the 15 s backstop.** The backstop read (§7) is processed exactly as the echo would have been. It ends the in-flight row, sets `sf_value` and `sf_occurred_at` from the record's last-modified time, and sets `landed_at` once. The real echo arriving later:
- is deduped as a new `eventId` (§8 Layer 1), but then matches no in-flight row, so it is a late echo (§8 Layer 3);
- writes **no history row**, because echoes never do;
- can only move `sf_value` forward if its `occurredAt` is newer than `sf_occurred_at`. It is not. The 15 s count starts when Salesforce accepts our call (`sent`, §4), so the write has already landed when we read, and the record time we read is at or after the moment it landed;
- leaves `landed_at` alone, because it is already set;
- queues nothing, since `value` and `sf_value` are unchanged.

**Our call times out.** Salesforce never says it accepted the call, so the row never reaches `sent` and the 15 s above never starts. We do not know whether the write landed. Only a timeout, or a connection dropped after the request went out, is unknown. A refused connection or an error status Salesforce returned did not land, and is simply retried with backoff.
- For an unknown outcome, **the 15 s counts from when we sent**. Then we read the record once.
- **The read shows our value:** it landed. Process the read as a backstop read (above): the in-flight row ends, and `sf_value` and `landed_at` are set. Our value can only be there if the write landed before the read, so a late echo is still older than the record time we read and changes nothing.
- **The read does not show our value:** process the read as full-record input (§7) to update `sf_value`, end the in-flight row, and let the normal rules decide. If our value is still the winner, `value ≠ sf_value`, so it is **resent once** as a correction, through the staleness check (§4).
- **Then the original lands late anyway:** its echo matches the resend's in-flight row and confirms the same value. The resend's own echo then arrives as a late echo and changes nothing. If the original lands after a newer sales edit, its echo makes `sf_value` our old value, and the §7 correction puts the winner back. Both paths end.
- **Cost:** at most 1 read and 1 resend per timeout, both counted against the rate cap. An update with the same values is harmless to repeat. This rule is for updates only. A resent *create* could make a duplicate record in Salesforce, so creates need their own idempotency key (§6).
- **During an outage the read fails too.** The row stays in flight and the read is retried with backoff, then done first when Salesforce comes back. That is one read per record with an unknown call, not one per backlog row, because only one call per record can be in flight.

**One extra check, which covers the backstop and any other race:** when the worker claims a correction row, it re-checks `value ≠ sf_value` in the same transaction as the staleness check (§4). If they already agree, for example because a late echo has just arrived, the correction is dropped without a call.

**Safety net (§7):** more than 3 corrections for one field in an hour stops corrections for that field and alerts. If an automation we don't know about makes a loop that the rules above miss, it is capped at 3 calls and reaches a person.

## 10. Six-hour Salesforce outage

### Backlog on disk

Worst case: the portal runs at peak (8/s) for the full 6 hours, and repeat edits to the same record are not merged.

```
8 edits/s × 21,600 s = 172,800 pending calls (stored in Postgres)
```

Typical case: the portal runs at its daily average. From A1, 100,000 edits/day × 40% from the portal = 40,000 portal edits over a 10-hour business day.

```
40,000 ÷ 36,000 s ≈ 1.1 edits/s
1.1 × 21,600 = 23,760 pending calls
```

This is still derived from A1, not measured. An outage that runs partly overnight would leave a smaller backlog.

### Drain time

New portal edits keep arriving during the drain at the same rate as in that case, so the backlog only gets the spare capacity.

```
worst case:  spare = 80 − 8   = 72 calls/s    172,800 ÷ 72   = 2,400 s = 40 min
typical:     spare = 80 − 1.1 = 78.9 calls/s   23,760 ÷ 78.9 ≈   301 s ≈  5 min
at full cap: 172,800 ÷ (100 − 8) = 172,800 ÷ 92 ≈ 1,878 s ≈ 31 min   (not used: gives up the headroom)
```

Both figures ignore the merge rule (§4) and the staleness check (§4). Each of those can only make the backlog smaller.

How the worst case depends on the portal's peak rate:

| Portal peak | Backlog after 6 h | Spare rate (80 − peak) | Drain time |
|---|---|---|---|
| 4/s | 86,400 | 76/s | 1,137 s ≈ 19 min |
| 8/s | 172,800 | 72/s | 2,400 s = 40 min |
| 20/s | 432,000 | 60/s | 7,200 s = 2 h |
| 40/s | 864,000 | 40/s | 21,600 s = 6 h |
| ≥ 80/s | — | ≤ 0 | never drains |

### Salesforce changes we missed

During the outage, 12/s × 21,600 s = 259,200 Salesforce edits produced no webhook.

- With A7 as assumed (values returned, 2,000 per page): 259,200 ÷ 2,000 ≈ 130 calls. At 72/s that takes about 2 s. This is an upper bound, because many edits hit the same records.
- With IDs only: 259,200 ÷ 72 = 3,600 s = 60 min of extra reads.
- With no such query: a full re-read takes about 19 h (see A7).

**Order:** read Salesforce's changes before sending our backlog. Reading them first is not enough on its own: it only puts the newer sales values into Postgres. The queue would still send the portal value it was holding. The staleness check in §4 is what stops that: before each call, every queued field is compared with the current value, and superseded fields are dropped. The reconcile gives the check something to compare against, and the check enforces it.

### Fast lane for new edits (depends on A10)

Under A10, an edit made during catch-up must reach Salesforce within 30 s. Behind a first-in-first-out backlog it would wait up to 40 minutes. The fast lane sends new edits ahead of the backlog.

**Drain time is unchanged.** Changing the order does not change the total work or the rate. In both cases we send 172,800 + 8t calls in t seconds at 80/s:

```
80t = 172,800 + 8t  →  t = 172,800 ÷ 72 = 2,400 s = 40 min
```

The only difference is who waits:
- With first-in-first-out, the backlog is sent first: 172,800 ÷ 80 = 2,160 s. In that time new edits pile up to 8 × 2,160 = 17,280, and those take another 17,280 ÷ 72 = 240 s. Total: 2,400 s. A new edit waits up to about 36–40 min.
- With the fast lane, a new edit waits seconds and the backlog finishes at the same 2,400 s.

**What it does cost:**

| Cost | Size | Mitigation |
|---|---|---|
| Stale overwrite: a new edit to record R goes out, then R's older backlog entry overwrites it | Correctness bug, no time cost | Handled by the `outbox` merge rule (§4): one `pending` row per record, merged field by field, so there is no older entry left behind to land later. This also saves calls. |
| New edit sent before Salesforce's missed changes are read (see "Order" above) | With A7 values: fast lane opens after the ~2 s reconcile, **+2 s** | With A7 IDs only: read R from Salesforce before writing it. That is 2 calls per new edit, so 16/s. The backlog gets 64/s. 172,800 ÷ 64 = 2,700 s = 45 min, so **+5 min**. Including the 259,200 reads: 432,000 ÷ 64 = 6,750 s ≈ 112.5 min against 432,000 ÷ 72 = 6,000 s = 100 min, so **+12.5 min**. |
| A portal burst starves the backlog | None at 8/s | Cap the fast lane at 40/s, so the backlog always gets at least 40/s. Above that, new edits queue too and A10 is breached. That breach should raise an alert. |
| Code complexity | Two lanes, per-record merging, a "reconciled" flag | If the client says new edits may wait (A10), skip the fast lane. |

## 11. What we watch, and when we call someone

TBD

## 12. Out of scope this weekend

TBD
