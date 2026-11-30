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
| `status` | `pending` or `sending` |
| `attempts`, `next_attempt_at` | Retry state; survives restarts |
| `created_at`, `updated_at` | Server clock |

A record has at most one `pending` row, enforced by a unique index on `(object_type, record_id)` where `status = 'pending'`. It also has at most one `sending` row.

**Merge rule for a new portal edit to record R:**
1. If R has a `pending` row, merge the edit into it field by field. A field in the new edit overwrites that field's value in the row. Other fields in the row stay as they are.
2. If R has no `pending` row, insert one, even when R has a `sending` row.
3. A `sending` row is never modified. It is already on the wire, and changing it would make the record of what we sent wrong.

**Rules this forces on the worker (my additions, to check):**
- The worker does not pick up R's `pending` row while R has a `sending` row. Otherwise two calls for R could race, and the older one could land last in Salesforce.
- If the `sending` row fails and will be retried while a `pending` row exists, fold it into the `pending` row. Fields already in the `pending` row keep their value because they are newer. Fields only in the failed row are added. The failed row is then deleted. This way one call carries both, and nothing older overwrites anything newer.
- On success, the `sending` row is deleted.

**Staleness check before every send.** In the same transaction that moves a row from `pending` to `sending`, lock R and check each queued field:
1. The current record table stores, for each field, the `field_history` id of its current value (schema TBD). Compare that id with the field's `version` in the row.
2. If they match, the queued value is still current, so keep the field.
3. If they differ, something newer won since we queued it, for example a sales edit applied by webhook or by the post-outage reconcile. Drop that field from the call. Nothing is lost: the portal edit is still in `field_history`.
4. If every field was dropped, delete the row and make no call. That saves budget.
5. Count the dropped fields as a metric. A sudden rise means many conflicts.

"Current" means whatever the conflict rule (§7) decided when it applied the newer edit. The check does not decide winners, it only refuses to undo them.

The check compares versions, not values, because of this sequence: portal sets city = Noida, sales sets Delhi, then sales sets Noida again. A value comparison would say the queued Noida is still current and send it. That is harmless but wasted, and it would come back as an echo webhook. A version comparison drops it correctly.

**Gap it does not close:** a sales edit made in Salesforce after our check but before our call lands. Postgres has not seen that edit yet, so no local check can catch it. Closing it needs a conditional update from Salesforce ("only if unchanged since X"), or the conflict rule in §7 settling it when that edit's webhook arrives. This is still open.

**Effect on the arithmetic:** the backlog is now bounded by the number of distinct records edited, not the number of edits. The 172,800 in §10 stays as the worst case, where every edit hits a different record.

### History log: `field_history`

One row per field per edit, from either side. It is append-only: no updates and no deletes.

| Column | Meaning |
|---|---|
| `object_type`, `record_id`, `field` | What changed |
| `old_value`, `new_value` | Before and after, as we saw them |
| `actor` | Salesforce: `changedBy` from the webhook. Portal: the signed-in user from the session, not from the request body |
| `source` | `salesforce` or `portal` |
| `occurred_at` | Salesforce: `occurredAt`. Portal: server clock at save |
| `recorded_at` | Server clock when we wrote the row |
| `origin_id` | Salesforce `eventId`, or our id for the portal save |
| `applied` | Whether this edit became the current value (false for an older edit that arrived late) |

A portal save writes the record, its `field_history` rows, and the `outbox` merge **in one Postgres transaction**. Merging in the queue therefore never loses history. If finance changes the city twice before the first change is sent, Salesforce gets one call with the second value, and the history keeps both edits with their actors and times.

## 5. Inbound path (webhook → Postgres)

TBD

## 6. Outbound path (portal edit → Salesforce)

TBD. The queue and its merge rule are in §4. Capacity check at peak: 8 calls/s plus 10% retries ≈ 8.8 calls/s, which is 11% of the 80/s ceiling. Queue wait is negligible. End-to-end delay is how often the worker checks for work (about 1 s) plus the Salesforce response time (0.3–1 s). That is well under 30 s.

## 7. Conflict rule (both sides change the same record)

TBD

## 8. Duplicate and out-of-order webhooks

TBD

## 9. Loop prevention

TBD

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
