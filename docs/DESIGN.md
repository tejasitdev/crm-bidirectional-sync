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

TBD

## 5. Inbound path (webhook → Postgres)

TBD

## 6. Outbound path (portal edit → Salesforce)

TBD. Capacity check at peak: 8 calls/s plus 10% retries ≈ 8.8 calls/s, which is 11% of the 80/s ceiling. Queue wait is negligible. End-to-end delay is how often the worker checks for work (about 1 s) plus the Salesforce response time (0.3–1 s). That is well under 30 s.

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

Realistic case: the portal averages about 3/s over a mixed 6-hour window.

```
3 × 21,600 = 64,800 pending calls
```

### Drain time

New portal edits keep arriving at 8/s during the drain, so the backlog only gets the spare capacity.

```
spare rate = 80 − 8 = 72 calls/s
worst case:  172,800 ÷ 72 = 2,400 s = 40 min
realistic:    64,800 ÷ 72 =   900 s = 15 min
at full cap: 172,800 ÷ (100 − 8) = 172,800 ÷ 92 ≈ 1,878 s ≈ 31 min   (not used: gives up the headroom)
```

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

**Order:** read Salesforce's changes before sending our backlog. Otherwise a portal edit queued 5 hours ago could overwrite a newer sales edit that we have not seen yet.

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
| Stale overwrite: a new edit to record R goes out, then R's older backlog entry overwrites it | Correctness bug, no time cost | Keep pending work per record. When R is sent, send the latest value of every pending field on R and retire R's backlog entries. This also saves calls. |
| New edit sent before Salesforce's missed changes are read (see "Order" above) | With A7 values: fast lane opens after the ~2 s reconcile, **+2 s** | With A7 IDs only: read R from Salesforce before writing it. That is 2 calls per new edit, so 16/s. The backlog gets 64/s. 172,800 ÷ 64 = 2,700 s = 45 min, so **+5 min**. Including the 259,200 reads: 432,000 ÷ 64 = 6,750 s ≈ 112.5 min against 432,000 ÷ 72 = 6,000 s = 100 min, so **+12.5 min**. |
| A portal burst starves the backlog | None at 8/s | Cap the fast lane at 40/s, so the backlog always gets at least 40/s. Above that, new edits queue too and A10 is breached. That breach should raise an alert. |
| Code complexity | Two lanes, per-record merging, a "reconciled" flag | If the client says new edits may wait (A10), skip the fast lane. |

## 11. What we watch, and when we call someone

TBD

## 12. Out of scope this weekend

TBD
